# Transduction's Value to CloudSec — Workflow-by-Workflow Mapping

## Executive Summary

Transduction processes ~55K events/day for CloudSec (51% of all Transduction volume). It automates the most time-consuming parts of the incident response lifecycle, directly impacting MTTD, MTTC, and engineer capacity.

CloudSec operates a 24/7 global oncall rotation across 4 shifts (SYD/DUB/IAD/SEA) with a maximum of 550 concurrent oncall issues. Without Transduction, each engineer would need to manually triage, investigate, reproduce, prioritize, fix-validate, and close issues — a process that historically took 30-60 minutes per issue. Transduction compresses this to seconds for routine cases and minutes for complex ones, enabling CloudSec to handle its volume without proportional headcount growth.

**Key Numbers:**
- ~55K events/day processed for CloudSec
- 51% of all Transduction platform volume
- 10 workflow families, 60+ individual workflows
- 30d total executions: ~20M+ across all families
- Directly feeds 8+ WBR/MBR dashboards

---

## Family 1: Clew (Investigation Automation)

### CloudSec Pain Point Addressed

Engineers spend 15-30 minutes per issue just understanding what happened. With ~55K events/day and 550 max oncall issues, they can't manually investigate everything. The investigation process requires:
- Reading the initial alert/ticket
- Determining what questions to ask
- Querying multiple internal tools (IP reputation, account metadata, code repos, CloudTrail)
- Synthesizing findings into a coherent narrative
- Making a triage decision (keep, drop, redirect, downgrade)

This is the single largest time sink in the CloudSec incident response lifecycle.

### How Transduction Helps

| Workflow | CloudSec Lifecycle Stage | Impact |
|----------|------------------------|--------|
| dqe_question_generator | Triage/Scoping | Generates investigation questions automatically — engineer doesn't have to think about what to ask |
| dqe_context_answerer / mitra_triage_question | Triage/Scoping | Answers questions using 25 tools (IP lookup, account info, code retrieval) — replaces manual research |
| dqe_judge | Triage | Evaluates answer quality with hallucination detection — ensures reliability |
| dqe_triage_decision | Triage | Recommends KEEP/DROP/DOWNGRADE/REDIRECT — reduces decision fatigue |
| llm_summary / llm_summary_persona | All stages | Generates per-persona summaries — managers get executive view, engineers get technical details |
| llm_q_and_a | Triage/Scoping | Extracts structured attributes (FedRAMP, NIS2, ontology) — enables automated downstream decisions |
| clew_investigation_plan | Scoping | Maps questions to runbook tasks — creates a structured investigation plan |
| clew_task_agent_orchestrator | Scoping/Mitigation | Dispatches AI agents to execute investigation tasks autonomously |
| clew_staleness_checker | All stages | Detects stalled investigations — prevents issues from falling through cracks |

### Detailed Workflow Chain

```
Event arrives → dqe_question_generator (what to investigate?)
            → dqe_context_answerer (gather evidence using 25 tools)
            → dqe_judge (is the evidence reliable?)
            → dqe_triage_decision (KEEP/DROP/DOWNGRADE/REDIRECT)
            → llm_summary (synthesize for humans)
            → clew_investigation_plan (what tasks remain?)
            → clew_task_agent_orchestrator (execute tasks autonomously)
            → clew_staleness_checker (is anything stuck?)
```

### Metrics Impact
- **MTTD:** Reduces from hours to minutes (automated triage decision)
- **Issues per Engineer:** Increases capacity by handling routine investigation automatically
- **Backlog:** Prevents queue growth by auto-dropping/redirecting non-CloudSec issues
- **30d volume:** 11.1M executions serving CloudSec
- **Drop rate:** Significant percentage of issues auto-dropped/redirected without human intervention

### Real-World Example
An alert fires for suspicious API activity in an AWS account. Without Clew, an engineer must:
1. Open the ticket (1 min)
2. Look up the account owner (2 min)
3. Check if the IP is known-malicious (3 min)
4. Review CloudTrail for context (10 min)
5. Determine if this is CloudSec's responsibility (5 min)
6. Write up findings (5 min)

With Clew, all of this happens in <60 seconds, and the engineer sees a summary + recommendation.

---

## Family 2: Reprobot (Vulnerability Reproduction)

### CloudSec Pain Point Addressed

Verifying if a vulnerability is actually exploitable requires setting up test environments, writing PoC code, and executing safely. This takes hours per issue. The challenges include:
- Creating isolated test infrastructure (CloudFormation stacks)
- Writing proof-of-concept exploit code
- Executing safely without affecting production
- Interpreting results correctly
- Re-verifying after fixes are applied

Many vulnerabilities reported are theoretical — Reprobot confirms which ones are actually exploitable.

### How Transduction Helps

| Workflow | Lifecycle Stage | Impact |
|----------|----------------|--------|
| reprobot_test_plan | Scoping | Auto-generates test plan from issue context — determines what to test and how |
| reprobot_workflow | Scoping/Mitigation | Generates CFN templates + checker code via AI — creates the entire test harness |
| execute_reprobot_workflow | Scoping | Executes in sandbox, confirms VULNERABLE/SECURE — provides definitive answer |
| reprobot_execution_schedule | Remediation | Daily re-verification catches regressions — ensures fixes stay fixed |

### Safety Architecture

Reprobot operates with a 5-layer safety model:
1. **Sandboxed AWS accounts** — never touches production
2. **CFN-only infrastructure** — fully declarative, fully teardown-able
3. **Time-bounded execution** — auto-destroys after test window
4. **Code review gate** — generated code reviewed before execution
5. **Result validation** — checker code independently confirms state

### Metrics Impact
- **TTM (Time to Mitigation):** Faster confirmation = faster mitigation start
- **Issue Cost:** Eliminates hours of manual reproduction work per issue
- **Quality:** 5-layer safety prevents accidental exposure
- **Regression Detection:** Daily re-runs catch issues that reappear after fix

### Real-World Example
A CVE is reported affecting an AWS service's IAM policy evaluation. Without Reprobot:
- Engineer spends 2-3 hours setting up test account, writing exploit, running it
- May get it wrong due to complexity

With Reprobot:
- AI generates CFN stack + checker in minutes
- Executes in sandbox, returns VULNERABLE/SECURE with evidence
- Re-runs daily until fix is confirmed

---

## Family 3: Akatsuki (Risk Analysis)

### CloudSec Pain Point Addressed

Risk assessment is subjective and inconsistent across engineers and shifts. Different analysts may assess the same issue differently because:
- Risk tolerance varies by individual
- Context awareness varies by experience level
- Time pressure during oncall leads to shortcuts
- No standardized framework enforced consistently

This inconsistency affects prioritization, escalation decisions, and resource allocation.

### How Transduction Helps

Akatsuki uses a sequential 3-agent pipeline:

```
Agent 1: Threat Assessment
  → Analyzes attack vector, exploitability, threat actor capability
  → Outputs: threat_score, attack_complexity, actor_sophistication

Agent 2: Impact Assessment  
  → Analyzes blast radius, data sensitivity, service criticality
  → Outputs: impact_score, affected_customers, data_classification

Agent 3: Risk Synthesis
  → Combines threat + impact into unified risk score
  → Outputs: overall_risk, confidence_level, recommended_severity
```

Key design decisions:
- **Sequential execution** ensures each agent builds on prior analysis
- **Temporal consistency** — all agents analyze the same data snapshot (no mid-analysis changes)
- **Confidence scoring** — output includes how confident the model is
- **Unified markdown report** — human-readable output for engineer review

### Metrics Impact
- **Consistency:** Standardized risk assessment across all 4 shifts (SYD/DUB/IAD/SEA)
- **MTTD:** Faster severity determination — no waiting for senior engineer opinion
- **Escalation Quality:** Better risk scores = fewer false escalations to leadership
- **Audit Trail:** Every assessment is documented with reasoning

---

## Family 4: IR Agent (Task Execution)

### CloudSec Pain Point Addressed

Once investigation tasks are identified, engineers must manually execute them: query CloudWatch, look up accounts, check code, verify configurations. Each task takes 5-15 minutes, and a single issue may have 5-10 tasks. This creates a bottleneck where:
- Engineers spend more time executing tasks than thinking about security
- Tasks pile up during busy shifts
- Handoffs between shifts lose context on task status

### How Transduction Helps

The IR Agent is an autonomous agent that:
1. Reads assigned tasks from action items
2. Determines which tools are needed
3. Executes using 8 integrated tools:
   - CloudWatch Logs query
   - Account metadata lookup
   - Code repository search
   - IAM policy analysis
   - Network configuration check
   - Service catalog lookup
   - CloudTrail event retrieval
   - Configuration state check
4. Writes findings back to the action item
5. Marks tasks it can't handle as `need_a_human=true`

### Human-in-the-Loop Design

The IR Agent explicitly knows its limits:
- If a task requires judgment (e.g., "assess if this is malicious"), it flags for human review
- If tool access fails, it reports the failure rather than guessing
- All outputs are written as findings, not as decisions — humans still decide

### Metrics Impact
- **Issues per Engineer:** Frees engineer time for complex tasks requiring human judgment
- **Action Item Pathologies:** Reduces stale/lapsed items by auto-completing routine tasks
- **598K tasks processed/30d** — massive volume of automated task execution
- **Shift Handoff Quality:** Tasks completed during off-hours, ready for next shift review

---

## Family 5: Taskification (Task Management)

### CloudSec Pain Point Addressed

Action Item pathologies are a WBR metric. The problems include:
- Engineers forget to create tasks for required investigation steps
- Tasks aren't prioritized correctly for the current shift/timezone
- Tasks go stale (no updates, missed ECDs)
- Action items mentioned in comments never get formalized
- Leadership review notes don't get converted to trackable tasks
- Runbook knowledge becomes outdated

These pathologies directly impact CloudSec's operational health metrics.

### How Transduction Helps

| Workflow | Pain Point | Impact |
|----------|-----------|--------|
| task_suggestions_from_runbooks | Engineers forget steps | Auto-suggests tasks from matched runbooks — ensures nothing is missed |
| prioritize_tasks | Wrong priority for shift | LLM ranks by timezone/shift/issue stage — SYD shift gets SYD-relevant tasks first |
| task_closure_by_taskification | Stale tasks | Auto-closes completed tasks — keeps action item list clean |
| extract_action_items_from_comments | Missed action items | Extracts tasks from ticket comments — captures informal commitments |
| tasks_from_leadership_note | Leadership requests lost | Creates tasks from review notes — ensures leadership direction is tracked |
| update_runbook_knowledge_db | Outdated runbooks | Keeps KB current for task suggestions — improves suggestion quality over time |

### Shift-Aware Prioritization

Taskification's prioritize_tasks workflow considers:
- **Current shift timezone** (SYD/DUB/IAD/SEA)
- **Issue lifecycle stage** (new issues get triage tasks first)
- **Engineer specialization** (routes crypto issues to crypto-experienced engineers)
- **ECD proximity** (tasks near deadline get boosted)
- **Dependency chains** (blocked tasks deprioritized)

### Metrics Impact
- **AI Pathologies:** Directly reduces ECD violations, lapsed ECDs, stale items
- **1.88M prioritizations/30d** — every assignee change triggers re-prioritization
- **Shift-aware:** Considers SYD/DUB/IAD/SEA rotation
- **Runbook Compliance:** Ensures standard operating procedures are followed

---

## Family 6: Tournesol (Fix Validation & Creation)

### CloudSec Pain Point Addressed

Verifying that a code fix actually resolves the security issue requires:
- Security expertise to understand the vulnerability
- Code review skills to evaluate the fix
- Testing knowledge to confirm the fix works
- Tracking ability to follow fixes across multiple CRs and packages

With hundreds of active issues, each potentially requiring multiple code changes across multiple teams, manual tracking is unsustainable.

### How Transduction Helps

| Workflow | Lifecycle Stage | Impact |
|----------|----------------|--------|
| tournesol_issue_introduction | Eradication | Identifies vulnerable packages automatically — knows what needs fixing |
| tournesol_fix_creation | Eradication | Generates repair instructions + submits to XMOG — creates the fix request |
| tournesol_fix_tracking | Eradication/Remediation | Tracks CR lifecycle (produced → merged → failed) — knows fix status |
| cr_validation | Remediation | LLM validates if CR actually fixes the issue — catches incomplete fixes |
| cr_in_ticket_validation | Remediation | Multi-CR holistic security analysis — ensures all attack vectors addressed |

### Fix Lifecycle Tracking

```
Issue identified → tournesol_issue_introduction (what packages are affected?)
              → tournesol_fix_creation (generate fix instructions, submit to XMOG)
              → tournesol_fix_tracking (monitor CR: produced → reviewed → merged/failed)
              → cr_validation (does this CR actually fix the vulnerability?)
              → cr_in_ticket_validation (across ALL CRs, is the issue fully resolved?)
```

### Metrics Impact
- **MTTC (Mean Time to Close):** Faster fix validation = faster closure
- **VoF (Verification of Fix):** Automated instead of manual review — scales to hundreds of CRs
- **Builder Engagement:** Tracks service team fix delivery — identifies teams that are slow to respond
- **Fix Quality:** Catches incomplete fixes before closure — prevents reopens

---

## Family 7: Sortify (Prioritization)

### CloudSec Pain Point Addressed

With 550 max oncall issues, engineers need to know which issues to work on first. Manual prioritization is inconsistent because:
- New issues arrive constantly, changing relative priority
- Issue severity can change as investigation reveals new information
- Different engineers have different mental models for priority
- No single score captures all relevant factors (risk, effort, age, compliance deadline)

### How Transduction Helps

Sortify computes 3 complementary scores:

1. **Level of Effort (LoE):** How much work remains to resolve this issue
   - Considers: number of open tasks, complexity of remaining work, team responsiveness
   
2. **Operational Health:** How well is this issue being managed
   - Considers: staleness, ECD compliance, update frequency, assignee engagement

3. **Prioritization Score:** What should be worked on next
   - Considers: risk score, LoE, operational health, compliance deadlines, customer impact

Additional capabilities:
- **ARIMA dynamic risk scoring** — LLM-powered risk assessment that adapts over time
- **Event-driven recomputation** — scores update when issue state changes
- **Scheduled batch scoring** — periodic refresh for all open issues ensures nothing drifts

### Metrics Impact
- **Oncall Statistics/Prioritization:** Directly feeds the prioritization dashboard used by oncall engineers
- **Issues per Engineer:** Engineers work highest-impact issues first — maximizes value per hour
- **1.83M score updates/30d** — continuous re-prioritization as state changes
- **Shift Handoff:** Incoming shift sees correctly prioritized queue immediately

---

## Family 8: Security Threat Response

### CloudSec Pain Point Addressed

Specific threat types (phishing, hostile accounts, IOCs) have well-defined response playbooks but still require manual execution. The challenges:
- High volume of alerts, many are false positives
- IOC extraction from unstructured text is tedious
- Hostile account investigation requires querying multiple AWS services
- Email attachment analysis requires specialized forensic tools
- Threat categorization is repetitive but important for metrics

### How Transduction Helps

| Workflow | Threat Type | Impact |
|----------|------------|--------|
| watchwood_filtering | Noise/false positives | Filters 1.3M events/30d — reduces queue noise by eliminating known-benign patterns |
| cae_ioc_extraction | IOCs | Extracts IPs/domains/hashes automatically (414K/30d) — feeds threat intelligence |
| hostile_account | Hostile AWS accounts | Parallel resource inventory (EC2/RDS/S3/Lambda/IAM) — complete picture in seconds |
| cae_attribute_tagger | Threat attributes | Tags RCET/IAT/TDT/AET for categorization — enables metric tracking |
| arf_analysis_bot | Email attachments | ClamAV/YARA/Wolverine forensic analysis — automated malware detection |

### Volume Impact

The numbers tell the story:
- **1.3M events filtered by watchwood** — these would otherwise hit the engineer queue
- **414K IOCs extracted** — each would take 2-5 minutes manually
- **Hostile account inventory** — queries 6+ AWS services in parallel vs. sequential manual lookup

### Metrics Impact
- **MTTD:** Automated detection and classification — threats identified in seconds
- **Backlog:** watchwood_filtering prevents 1.3M false positives from reaching engineers
- **CAE Dashboard:** Directly feeds the Confirmed Actor Access Events dashboard
- **Threat Intelligence:** IOC extraction feeds downstream blocking/monitoring systems

---

## Family 9: Vulnerability Management

### CloudSec Pain Point Addressed

CVE tracking, severity classification, and team routing are repetitive tasks that don't require deep security expertise but consume significant time:
- New CVEs arrive daily and must be assessed
- Each CVE must be matched to affected internal services
- Severity must be classified consistently
- Issues must be routed to the correct service team
- Sev2 issues consume disproportionate oncall attention

### How Transduction Helps

| Workflow | Impact |
|----------|--------|
| enrich_sauron_cve | Auto-extracts CVE IDs from linked tickets — ensures CVE tracking is complete |
| broadcast_cve_update | Notifies all affected Saurons when CVE data changes — keeps all stakeholders current |
| suggest_team_for_cve | Routes CVEs to correct service team — reduces misdirected issues |
| star_classification | SMGS severity classification — consistent severity across all CVEs |
| sev2_downgrade_assessment | LLM assesses if Sev2 can be safely downgraded — reduces unnecessary oncall load |

### Sev2 Downgrade Logic

The sev2_downgrade_assessment workflow is particularly valuable because:
- Sev2 issues require immediate oncall attention (pager)
- Many Sev2s are over-classified due to conservative initial assessment
- Each unnecessary Sev2 disrupts engineer focus for 30+ minutes
- LLM assessment considers: actual exploitability, affected scope, existing mitigations
- Downgrade recommendation includes reasoning for audit trail

### Metrics Impact
- **Issue Source Analysis:** Feeds the SEV2 Issue Source dashboard
- **Wrong Team Redirect:** Reduces misdirected issues (MLOPS SMGS dashboard)
- **Sev2 Downgrade:** Reduces unnecessary Sev2 load on oncall — preserves engineer focus
- **CVE Coverage:** Ensures no CVE falls through tracking gaps

---

## Family 10: Compliance

### CloudSec Pain Point Addressed

Regulatory compliance (FedRAMP, NIS2) requires specific documentation and reporting that's tedious but mandatory:
- FedRAMP requires specific incident response timelines and documentation
- NIS2 (EU regulation) requires specific reporting formats and timelines
- AppSec handoffs require formal ticket creation with specific fields
- Bug bounty submissions need tracking and response SLAs

Non-compliance has organizational consequences — these aren't optional.

### How Transduction Helps

| Workflow | Regulation | Impact |
|----------|-----------|--------|
| fedramp_compliance_workflow | FedRAMP | Auto-assesses compliance from ticket activity — flags issues approaching deadline |
| nis2_one_click | NIS2 (EU) | Generates pre-populated reporting quicklinks — reduces reporting from 30min to 1 click |
| appsec_one_click | AppSec | Generates outbound ticket quicklinks — standardizes handoff format |
| bug_bounty_automation | Bug Bounty | Manages submissions automatically — ensures SLA compliance |

### Compliance Timeline Automation

For FedRAMP specifically:
- Monitors issue timeline against FedRAMP reporting requirements
- Alerts when deadlines approach
- Pre-populates required documentation fields
- Tracks compliance status across all FedRAMP-scoped issues

### Metrics Impact
- **Regulatory Regime Dashboard:** Directly feeds compliance tracking — leadership visibility
- **AppSec Handoffs:** Tracks handoff status — ensures nothing falls between teams
- **Issue Cost:** Reduces time spent on compliance paperwork from 30+ minutes to <5 minutes
- **Audit Readiness:** Automated documentation means always audit-ready

---

## Summary: Transduction's Impact on CloudSec Metrics

| CloudSec Metric | Transduction Families That Impact It | Mechanism |
|----------------|--------------------------------------|-----------|
| MTTD | Clew (auto-triage), Security Threat (auto-detect), Sortify (prioritize) | Automated detection + classification eliminates human latency |
| MTTC | Tournesol (fix validation), Taskification (auto-close tasks), Clew (auto-drop) | Faster fix verification + automated task completion |
| TTM | Reprobot (fast confirmation), IR Agent (auto-execute tasks) | Automated reproduction + task execution |
| Issues per Engineer | ALL families (automation frees capacity) | Every automated action is one less manual action |
| AI Pathologies | Taskification (task management), Clew (staleness detection) | Proactive task management prevents pathologies |
| Backlog Size | Security Threat (filter noise), Clew (auto-redirect/drop) | Noise filtering + auto-disposition |
| Drop/Close Rates | Clew (triage_decision), Taskification (task_closure) | Automated decisions + automated closure |
| Builder Engagement | Tournesol (tracks service team fixes) | Visibility into fix delivery timelines |
| Issue Cost | ALL families (reduce manual effort per issue) | Automation reduces per-issue human time |
| Human-to-Automated Ratio | ALL families (Transduction IS the automation layer) | Every workflow execution is automated work |

---

## The Compound Effect

Transduction's value isn't just the sum of individual workflows — it's the compound effect of automation across the entire lifecycle:

```
Without Transduction (per issue):
  Triage: 15-30 min (manual investigation)
  Scoping: 30-60 min (manual reproduction, risk assessment)
  Prioritization: 5-10 min (manual scoring)
  Task Management: 10-20 min (create, prioritize, track tasks)
  Fix Validation: 20-40 min (manual code review)
  Compliance: 15-30 min (manual documentation)
  TOTAL: 95-190 minutes per issue

With Transduction (per issue):
  Triage: <1 min (automated, human reviews recommendation)
  Scoping: 5-10 min (Reprobot confirms, human validates)
  Prioritization: 0 min (automated, continuous)
  Task Management: 2-5 min (human reviews suggestions)
  Fix Validation: 2-5 min (human reviews LLM assessment)
  Compliance: <1 min (one-click generation)
  TOTAL: 10-22 minutes per issue
```

**That's a 5-10x efficiency improvement per issue**, enabling CloudSec to handle 55K events/day with a team that would otherwise need to be 5-10x larger.

---

## Volume Summary (30-day)

| Family | 30d Executions | Key Volume Metric |
|--------|---------------|-------------------|
| Clew | 11.1M | Investigation automation at scale |
| Taskification | 1.88M | Every assignee change triggers reprioritization |
| Sortify | 1.83M | Continuous score recomputation |
| Security Threat | 1.3M+ | watchwood filtering alone |
| IR Agent | 598K | Autonomous task execution |
| Vulnerability Mgmt | 414K+ | IOC extraction volume |
| Reprobot | ~50K | Sandbox executions (resource-intensive) |
| Tournesol | ~100K | CR tracking and validation |
| Akatsuki | ~50K | Risk assessments |
| Compliance | ~30K | Regulatory workflow triggers |

**Total: ~17.3M+ workflow executions per 30 days serving CloudSec**

This is the automation layer that makes CloudSec's operational model viable at scale.
