# Transduction Workflow Families — Focused Deep Dive

> Reclassified per feedback. Families that matter for interview prep.

---

## Family 1: Clew — Automated Investigation System

**Business Value:** Fully automated security incident investigation — from generating questions to answering them, judging quality, making triage decisions, and dispatching agents to execute tasks.

### Pipeline

```
Incident Created
    │
    ▼
┌─ DQE Question Generator ─────────────────────────────────────────────┐
│ Generates investigation questions (baseline templates + LLM-generated)│
│ Creates Sauron action items per question                              │
│ Emits: dqe_unanswered_questions event                                │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Mitra Context Answerer (Strands Agent, Claude Sonnet 4) ─────────────┐
│ Fans out: one task per unanswered question                             │
│ Agent uses enrichment tools (IP lookup, account info, code retrieval)  │
│ Writes answers to CLEW custom thread on each action item               │
│ Emits: dqe_answers_ready event                                         │
└────────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ DQE Judge ───────────────────────────────────────────────────────────┐
│ Evaluates answer quality (confidence score, hallucination detection)   │
│ Closes answered questions                                              │
│ Triggers: LLM Summary (re-summarize with new data)                    │
│ Triggers: Triage Decision                                              │
└───────────────────────────────────────────────────────────────────────┘
    │
    ├──► LLM Summary (personas fan-out, see below)
    │
    ▼
┌─ Triage Decision ────────────────────────────────────────────────────┐
│ Consolidates analyzers: WatchWood, ARIMA risk, redirect analysis      │
│ Recommends: KEEP_ON_BOARD | DROP_AND_CLOSE | DOWNGRADE | REDIRECT     │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Task Agent Orchestrator ─────────────────────────────────────────────┐
│ Maps DQE questions → runbook tasks (Investigation Plan)               │
│ Dispatches specialized agents (cloud_sec_tasks_agent)                  │
│ Handles dependency ordering between tasks                              │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Staleness Checker ──────────────────────────────────────────────────┐
│ Monitors for stalled investigations (no progress in 30 min)           │
└───────────────────────────────────────────────────────────────────────┘
```

### Workflows
- `dqe_question_generator` — Generate investigation questions
- `dqe_context_answerer` — Answer questions (Mitra agent)
- `mitra_triage` / `mitra_triage_question` — Per-question fan-out answering
- `dqe_judge` — Evaluate answers, trigger downstream
- `dqe_triage_decision` — Consolidate analyzers, recommend action
- `clew_investigation_plan` — Map questions ↔ tasks
- `clew_task_agent_orchestrator` — Dispatch agents for task execution
- `clew_staleness_checker` — Detect stalled investigations
- `llm_summary` / `llm_summary_persona` — Summarize investigation state

### LLM Summary & Personas (Part of Clew)

The LLM Summary is triggered by the DQE Judge after evaluating answers. It produces per-persona summaries:

```
llm_summary (orchestrator)
    │ loads tenant config → finds matching TemplateRule
    │ calls template_rule.get_personas(sauron) → filters excluded
    │
    ├──► llm_summary_persona("EXECUTIVE") 
    ├──► llm_summary_persona("DEFAULT")
    ├──► llm_summary_persona("WSM_SERVICE_TEAM")
    ├──► llm_summary_persona("WSM_ENGINEER")
    └──► llm_summary_persona("MITRA_TRIAGE")
              │
              ▼
         Each persona independently:
         1. Build context (tickets, team, comments, DQE answers)
         2. Generate structured prompt from PersonaSections
         3. Call LLM (Bedrock Claude)
         4. Parse response into sections
         5. Post as separate Sauron comment (tagged with persona name)
```

**Persona Config:** Each persona has `prompt_sections` (TextSection, QuestionsSection, StructuredTimelineSection), `context_builder_strategies`, `exclude_if` conditions, and `auto_update_config`.

**Key:** No merge step — each persona produces an independent comment. Concurrency controlled via `@lock_task(sauron_id, persona_name)`.

---

## Family 2: Mitra — AI Triage Agent

**Business Value:** Autonomous investigation agent that answers security questions using tools, replacing manual analyst research.

```
dqe_unanswered_questions event
    │
    ▼
mitra_triage (orchestrator)
    │ fetches all unanswered questions
    │ fans out:
    ├──► mitra_triage_question(question_1)
    ├──► mitra_triage_question(question_2)
    └──► mitra_triage_question(question_N)
              │
              ▼
         Strands Agent (Claude Sonnet 4, 10K thinking tokens)
         Tools: IP lookup, access key details, account info,
                S3 bucket details, employee lookup, code retrieval,
                pipeline info
              │
              ▼
         Structured output: LLMAnswer (answer, explanation,
                            sources, confidence, missing_info)
              │
              ▼
         Store answer → emit dqe_answers_ready → write audit trail
```

---

## Family 3: Reprobot — Automated Vulnerability Reproduction

**Business Value:** Automatically confirms whether vulnerabilities are exploitable by generating and executing sandbox code.

```
LLM trigger (feasibility attribute set) OR API trigger (manual)
    │
    ▼
┌─ Feasibility Gate ───────────────────────────────────────────────────┐
│ Checks is_reproducible attribute, blocks ASEM/Embargo/detection       │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Test Plan (LLM) ───────────────────────────────────────────────────┐
│ Generates structured test plan (steps, resources, validation)         │
│ Validates plan is "automatable"                                       │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Code Generation (Strands Agent, Claude Sonnet) ─────────────────────┐
│ Generates: CloudFormation template + Python checker script             │
│ Self-validation feedback loop (up to max_ai_loop_iterations)          │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Safety Checks ──────────────────────────────────────────────────────┐
│ • Blocked CFN resources (CloudFront)                                  │
│ • Blocked IAM permissions (public exposure)                           │
│ • Public exposure checks (Lambda URLs, ALBs, API GW, SGs)            │
│ • IAM overprivilege checks (wildcard principals/actions)              │
│ • Checker script validation (no subprocess, no writes, no eval)       │
│ • Defense-in-depth: IAM Deny on checker Lambda role                   │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Sandbox Execution ──────────────────────────────────────────────────┐
│ Deploy CFN to sandbox account → run checker Lambda                    │
│ Result: VULNERABLE | SECURE | INCONCLUSIVE | ERROR                    │
│ On failure: feed errors back to code gen (retry)                      │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Scheduled Re-verification ──────────────────────────────────────────┐
│ Daily scan re-executes active definitions                             │
│ Detects if previously-mitigated vulns reappear                        │
└───────────────────────────────────────────────────────────────────────┘
```

### Workflows
- `reprobot_test_plan` — LLM trigger, generates test plan
- `reprobot_workflow` — Full pipeline orchestrator
- `execute_reprobot_workflow` — Code execution in sandbox
- `reprobot_execution_schedule` — Daily re-verification

---

## Family 4: Akatsuki — Multi-Agent Risk Analysis

**Business Value:** Coordinated risk analysis solving temporal inconsistency — all agents analyze the same data version in one execution.

```
LLM trigger → akatsuki_analysis
    │
    ▼ (sequential pipeline, shared context)
┌─ Agent 1: QuantumStates ─────────────────────────────────────────────┐
│ Runs first. Can ABORT entire pipeline if confidence too low.          │
│ Extracts additional context for downstream agents.                    │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Agent 2: Arima ─────────────────────────────────────────────────────┐
│ Time-series/forecasting risk analysis                                  │
│ Produces dynamic risk scores                                           │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Agent 3: Gatekeeper ────────────────────────────────────────────────┐
│ Final validation gate                                                  │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Consistency Validation ─────────────────────────────────────────────┐
│ Cross-agent agreement check                                            │
│ If FAIL: skip Sauron updates, still write report                      │
│ Output: unified markdown report + confidence scores                    │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Family 5: IR Agent — Investigation & Response

**Business Value:** Reads tasks from incidents and autonomously executes investigation actions using tools.

```
LLM trigger → llm_ir_agent
    │
    ▼
Single Strands Agent (Claude Sonnet 4.5)
    │
    Tools:
    ├── call_cloudhound (log analysis)
    ├── enrich_with_polymer (account/IP enrichment)
    ├── add_comment_on_ticket (write findings)
    ├── query_cloudwatch_logs (CloudWatch Insights)
    ├── query_cloudwatch_metrics (metrics queries)
    ├── list_cloudwatch_metric_dimensions (discovery)
    └── get_code_from_gitfarm (source code retrieval)
    │
    ▼
Reads taskification tasks → executes via tools → writes worklog entries
Tasks not processable → marked need_a_human=true
```

---

## Family 6: Taskification — AI Task Management

**Business Value:** Automatically suggests, prioritizes, and closes investigation tasks based on runbooks and incident context.

```
┌─ Task Suggestion ────────────────────────────────────────────────────┐
│ Trigger: sauron_created, oncall_activity_updated, llm_trigger         │
│                                                                        │
│ 1. extract_issue_main_keywords (LLM summarizes incident)              │
│ 2. map_sauron_to_runbooks (Bedrock KB hybrid vector search)           │
│ 3. generate_task_suggestions_from_runbooks (LLM produces tasks)       │
│ 4. evaluate_task_creation (creates action items in Sauron)            │
└───────────────────────────────────────────────────────────────────────┘

┌─ Task Prioritization ────────────────────────────────────────────────┐
│ Trigger: sauron assignee change                                        │
│                                                                        │
│ 1. Determine current shift (SYD/DUB/IAD/SEA by UTC hour)             │
│ 2. Gather open tasks + issue context                                   │
│ 3. LLM ranks by priority (considers timezone, shift, issue stage)     │
│ 4. Tag tasks with priority number + reason                             │
└───────────────────────────────────────────────────────────────────────┘

┌─ Task Auto-Closure ──────────────────────────────────────────────────┐
│ Trigger: llm_trigger, oncall_activity_updated                          │
│                                                                        │
│ 1. Fetch open tasks + full issue context                               │
│ 2. LLM evaluates each task → closure state + reason                   │
│ 3. Close/discard tasks, log reasoning                                  │
└───────────────────────────────────────────────────────────────────────┘

┌─ Runbook Knowledge Base ─────────────────────────────────────────────┐
│ Trigger: runbook_created / runbook_content_updated / runbook_deleted   │
│                                                                        │
│ • Convert runbook → markdown + Mermaid diagram (LLM)                  │
│ • Store in S3 → sync Bedrock Knowledge Base                           │
│ • Used by task suggestion retrieval (vector search)                    │
└───────────────────────────────────────────────────────────────────────┘
```

### Workflows
- `task_suggestions_from_runbooks` — Suggest tasks from matched runbooks
- `prioritize_tasks` — LLM-based priority ranking
- `task_closure_by_taskification` — Auto-close completed tasks
- `extract_action_items_from_ticket_description` — Extract tasks from descriptions
- `extract_action_items_from_comments` — Extract tasks from comments
- `tasks_from_leadership_note` — Extract tasks from leadership notes
- `update_runbook_knowledge_db` / `delete_runbook_knowledge_db` — KB management

---

## Family 7: Tournesol & Fix Validation

**Business Value:** End-to-end automated fix creation for security vulnerabilities — from identifying vulnerable code to producing and tracking code reviews.

```
┌─ Issue Introduction ─────────────────────────────────────────────────┐
│ Trigger: ontology_mapping_sauron_updated                               │
│ Extracts code packages from ontology → submits to SecureTrace API     │
│ Stores tracking records (status: PENDING)                              │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Fix Creation (Scheduled Poller) ────────────────────────────────────┐
│ Polls SecureTrace results from SQS                                     │
│ If high-confidence vulnerability found:                                │
│   1. Generate repair instructions via LLM                              │
│   2. Extract version set from package                                  │
│   3. Submit to XMOG (code-change engine) with repair context           │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ Fix Tracking (Event-Driven) ────────────────────────────────────────┐
│ Listens to XMOG status events:                                         │
│   • CR Produced → link CR to Sauron, create "Review CR" task          │
│   • CR Merged → update tracking, deprecate workspace                  │
│   • Failure → post failure message, deprecate workspace               │
└───────────────────────────────────────────────────────────────────────┘

┌─ CR Validation (Separate) ───────────────────────────────────────────┐
│ cr_validation: CR added to Sauron → LLM checks if CR fixes the issue │
│ cr_in_ticket_validation: CR in ticket → multi-CR security analysis    │
│   → confidence scores, residual risk report                            │
└───────────────────────────────────────────────────────────────────────┘
```

### Key Integrations
- **SecureTrace** — Vulnerability source analysis
- **XMOG** — Automated code modification engine (produces CRs)
- **Bedrock LLM** — Repair instructions, fix validation

### Workflows
- `tournesol_issue_introduction` — Identify vulnerable packages
- `tournesol_fix_creation` — Generate and submit fixes
- `tournesol_fix_tracking` / `_cr_merged` / `_xmog_failure` — Track fix lifecycle
- `cr_validation` — Validate CR fixes the security issue
- `cr_in_ticket_validation` — Multi-CR analysis in tickets

---

## Family 8: Sortify — Prioritization & Risk Scoring

**Business Value:** Computes priority scores for incidents so analysts work on the most important issues first.

```
┌─ Scheduled Scoring ──────────────────────────────────────────────────┐
│ Periodic batch: computes LOE + OHS for all open issues                │
│ Tags issues with "sortify" tag after update                            │
└───────────────────────────────────────────────────────────────────────┘
    │
    ▼ (tag event triggers)
┌─ Event-Driven Prioritization Score ──────────────────────────────────┐
│ Trigger: "sortify" or "arima" tag added                                │
│ Computes composite PRIORITIZATION_SCORE from weighted sources          │
└───────────────────────────────────────────────────────────────────────┘

┌─ ARIMA Risk Assessment (LLM) ────────────────────────────────────────┐
│ Trigger: llm_trigger                                                   │
│ Produces: baseRiskScore, controlImplementationFactor,                  │
│           uncertaintyFactor, dynamicRiskScore (normalized)              │
│ Tags issue with "arima" → triggers Sortify recomputation              │
└───────────────────────────────────────────────────────────────────────┘

Three Scores:
  1. Level of Effort (LOE) — work required to resolve
  2. Operational Health Score (OHS) — operational state
  3. Prioritization Score — weighted composite (includes ARIMA)
```

### Workflows
- `sortify_schedule` — Periodic batch scoring
- `update_prioritization_score` — Event-driven recomputation
- `arima` / `arima_no_ontology` — LLM risk assessment

---

## Family 9: Security Threat Response

**Business Value:** Automated detection and response to specific security threats.

| Workflow | What It Does |
|----------|-------------|
| `phishybot_v2` | LLM classifies emails as PHISHING/SPAM/LEGITIMATE, tags Sauron |
| `hostile_account` | Extracts hostile AWS account → gathers resources (EC2, RDS, S3) in parallel → posts worklog + Slack |
| `cae_ioc_extraction` | Extracts IOCs (IPs, domains, hashes) via LLM with ≥80% confidence → creates PushPin tickets |
| `cae_tdt_finder` | Threat detection and tagging |
| `cae_attribute_tagger` | Tags threat attributes on incidents |
| `watchwood_filtering` | Filters noise/false positives |
| `mitigate_fraud_notification` | Automated fraud response |
| `arf_analysis_bot` | Analyzes email attachments (ARF format) |

---

## Family 10: Vulnerability Management

**Business Value:** Tracks CVEs, classifies severity, and routes vulnerabilities to correct teams.

| Workflow | What It Does |
|----------|-------------|
| `enrich_sauron_cve` | Scans linked tickets for CVE IDs → enriches Sauron custom fields |
| `broadcast_cve_update_to_saurons` | When CVE data updates, notifies all affected Saurons |
| `suggest_team_for_cve` | Routes CVE to correct team based on categories/tags |
| `star_classification_sauron` | SMGS severity classification (high/medium confidence) |
| `star_classification_outbound` | Same for outbound tickets |
| `vapt_engagement_determination` | Determines if VAPT (pen test) engagement needed |
| `sev2_downgrade_assessment` | Assesses if Sev2 can be safely downgraded |

---

## Family 11: Compliance & Governance

**Business Value:** Automated regulatory compliance checks (FedRAMP, NIS2, AppSec).

| Workflow | What It Does |
|----------|-------------|
| `fedramp_compliance_workflow` | LLM assesses incident against FedRAMP requirements with hallucination detection |
| `nis2_one_click` | Generates pre-populated quicklinks for NIS2 incident reporting to service teams |
| `appsec_one_click` | Generates quicklinks for AppSec outbound tickets (CTI extraction → resolver group lookup) |
| `bug_bounty_automation` | Manages bug bounty program submissions |
| `automated_quality_review` | Quality gates on incident handling |

---

## Cross-Family Connections

```
                    ┌─────────────────────────────────────────┐
                    │           CLEW (Investigation)           │
                    │  DQE → Mitra → Judge → Triage Decision  │
                    └──────────┬──────────────┬───────────────┘
                               │              │
                    ┌──────────▼──┐    ┌──────▼──────────┐
                    │ LLM Summary │    │  Taskification   │
                    │ (Personas)  │    │ (Task Lifecycle) │
                    └─────────────┘    └────────┬────────┘
                                                │
                                       ┌────────▼────────┐
                                       │    IR Agent      │
                                       │ (Execute Tasks)  │
                                       └─────────────────┘

    ┌──────────────┐         ┌──────────────┐
    │   Akatsuki   │         │   Sortify    │◄── ARIMA scores
    │ (Risk Report)│         │(Prioritize)  │
    └──────────────┘         └──────────────┘

    ┌──────────────┐         ┌──────────────┐
    │   Reprobot   │         │  Tournesol   │
    │(Reproduce)   │         │ (Fix & Track)│
    └──────────────┘         └──────────────┘
```
