# Execution Plan: Transduction Workflow Deep Dive (v2)

## Objective
Produce interview-ready documentation for each workflow family with:
- ASCII architecture diagrams showing how workflows wire together
- Per-workflow deep dives (trigger, logic, goal, tenants, tradeoffs, metrics)
- Production metrics from AWS CloudWatch (best-effort)
- Log insights where available

---

## Key Decisions (from feedback)
- `llm_q_and_a` included in Clew (answers questions using Sauron context + SauronLlmAttributesConfiguration)
- Mitra merged into Clew (Mitra IS the answerer inside DQE pipeline)
- Metrics: best-effort. Signal which workflows lack metrics for later decision.
- Execution order: as listed (01→10)
- Diagrams: ASCII art

---

## Output Structure
```
transduction-deepdive/families/
├── 01-clew/
│   ├── overview.md
│   ├── dqe-question-generator.md
│   ├── dqe-context-answerer.md       (Mitra agent)
│   ├── mitra-triage.md
│   ├── mitra-triage-question.md
│   ├── dqe-judge.md
│   ├── dqe-triage-decision.md
│   ├── clew-investigation-plan.md
│   ├── clew-task-agent-orchestrator.md
│   ├── clew-staleness-checker.md
│   ├── llm-summary.md
│   ├── llm-summary-persona.md
│   └── llm-q-and-a.md
├── 02-reprobot/
│   ├── overview.md
│   ├── reprobot-test-plan.md
│   ├── reprobot-workflow.md
│   ├── execute-reprobot-workflow.md
│   └── reprobot-execution-schedule.md
├── 03-akatsuki/
│   ├── overview.md
│   └── akatsuki-analysis.md
├── 04-ir-agent/
│   ├── overview.md
│   └── llm-ir-agent.md
├── 05-taskification/
│   ├── overview.md
│   ├── task-suggestions-from-runbooks.md
│   ├── prioritize-tasks.md
│   ├── task-closure-by-taskification.md
│   ├── extract-action-items-from-comments.md
│   ├── extract-action-items-from-ticket-description.md
│   ├── tasks-from-leadership-note.md
│   ├── update-runbook-knowledge-db.md
│   └── delete-runbook-knowledge-db.md
├── 06-tournesol/
│   ├── overview.md
│   ├── tournesol-issue-introduction.md
│   ├── tournesol-fix-creation.md
│   ├── tournesol-fix-tracking.md
│   ├── tournesol-fix-tracking-cr-merged.md
│   ├── tournesol-fix-tracking-xmog-failure.md
│   ├── cr-validation.md
│   └── cr-in-ticket-validation.md
├── 07-sortify/
│   ├── overview.md
│   ├── sortify-schedule.md
│   ├── update-prioritization-score.md
│   ├── arima.md
│   └── arima-no-ontology.md
├── 08-security-threat/
│   ├── overview.md
│   ├── phishybot-v2.md
│   ├── hostile-account.md
│   ├── cae-ioc-extraction.md
│   ├── cae-tdt-finder.md
│   ├── cae-attribute-tagger.md
│   ├── watchwood-filtering.md
│   ├── mitigate-fraud-notification.md
│   └── arf-analysis-bot.md
├── 09-vulnerability-management/
│   ├── overview.md
│   ├── enrich-sauron-cve.md
│   ├── broadcast-cve-update-to-saurons.md
│   ├── suggest-team-for-cve.md
│   ├── star-classification-sauron.md
│   ├── star-classification-outbound.md
│   ├── vapt-engagement-determination.md
│   └── sev2-downgrade-assessment.md
└── 10-compliance/
    ├── overview.md
    ├── fedramp-compliance-workflow.md
    ├── nis2-one-click.md
    ├── appsec-one-click.md
    ├── bug-bounty-automation.md
    └── automated-quality-review.md
```

---

## Per-Workflow File Template

```markdown
# {Workflow Name}

## Goal
One-paragraph business purpose.

## Trigger Mechanism
- Type: Event-driven | Scheduled | API-triggered
- Events: [list from events.yaml]
- Schedule: (cron expression + frequency if @scheduled_workflow)

## Core Business Logic
Step-by-step:
1. Input data
2. Processing steps
3. Output/side effects
4. Calls to other workflows (.delay(), event emission)

## Tenants Enabled
- List of tenants
- Total count: N/25

## Design Choices & Tradeoffs
| Decision | Chose | Over | Why | Tradeoff |
|----------|-------|------|-----|----------|

## Production Impact & Metrics

### Real Impact (what matters)
- Saurons processed: X/day, Y/week, Z/month
- Tickets involved: X/day, Y/week, Z/month
- Action items created/modified: X/day, Y/week, Z/month
- Unique tenants active: N
- (workflow-specific): e.g., CVEs enriched, CRs validated, tasks suggested, etc.

### Operational Metrics
- Invocations: X/day, Y/week, Z/month (or "⚠️ NO METRICS AVAILABLE")
- Success rate: X%
- Failure rate: X% (DLQ messages)
- Avg execution time: Xs
- P99 execution time: Xs

### Error Patterns & Log Insights
- Top error types (from logs)
- Retry frequency
- DLQ accumulation trends

### Timeframe Breakdown
| Metric | Per Day | Per Week | Per Month |
|--------|---------|----------|-----------|
| Saurons processed | | | |
| Tickets involved | | | |
| Invocations | | | |
| Errors | | | |

## Code References
- Main file: `path/to/workflow.py`
- Key dependencies: [list]
```

---

## Execution Strategy

### Phase Pattern (per family)

```
┌─ Step A: Parallel Explore (subagent swarm) ──────────────────────────┐
│ 1 agent per workflow:                                                  │
│   • Read workflow source code                                          │
│   • Lookup events.yaml for triggers                                    │
│   • Check CDK tenant config for enablement                            │
│   • Extract business logic flow                                        │
│   • Identify inter-workflow calls                                      │
│   • Find design decisions (code comments, commit messages)            │
└───────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step B: Metrics & Impact Collection (2-3 subagents) ────────────────┐
│ Best-effort. Multiple timeframes (day/week/month). Focus on IMPACT:   │
│                                                                        │
│ Agent B1 — Real Impact Metrics:                                        │
│   • Saurons processed per day/week/month (from executions DDB or logs)│
│   • Tickets involved per day/week/month                                │
│   • Action items created/modified                                      │
│   • Workflow-specific impact (CVEs enriched, CRs validated, etc.)     │
│   • Unique tenants with activity                                       │
│                                                                        │
│ Agent B2 — Operational Metrics:                                        │
│   • CloudWatch invocation counts (1d, 7d, 30d periods)                │
│   • Error counts + DLQ message counts                                  │
│   • Execution duration (avg, P99)                                      │
│                                                                        │
│ Agent B3 — Log Insights:                                               │
│   • Recent execution logs (patterns, errors, retries)                  │
│   • CloudWatch Logs Insights queries for impact data                   │
│   • DynamoDB scan for execution counts (if accessible)                 │
│                                                                        │
│ Signal: "⚠️ NO METRICS" for workflows without data                    │
└───────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step C: Synthesis (orchestrator writes files) ──────────────────────┐
│   • Write overview.md with ASCII architecture diagram                  │
│   • Write per-workflow .md files from agent results                    │
│   • Flag gaps for user review                                          │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Detailed Task List (Execution Order)

### Pre-flight: Metrics Discovery
- Spawn 1 agent to discover available CloudWatch namespaces and metric names
- Query: `aws cloudwatch list-metrics --namespace "Transduction/WorkflowActions"` + alternatives
- Also: `aws logs describe-log-groups --log-group-name-prefix "/aws/ecs"` or similar
- Discover DynamoDB table structures (executions, ingested-events) for impact queries
- Identify which metrics capture real impact (saurons processed, tickets involved)
- Result: confirmed namespace + available metric dimensions + log groups + DDB tables for all subsequent iterations

---

### Iteration 1: Family 01 — Clew + Mitra + LLM Summary + Q&A (13 workflows)

**Step A — Explore (spawn 12 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | dqe_question_generator | `dqe/question_generator/workflow.py` + events.yaml + tenant config |
| 2 | dqe_context_answerer | `dqe/context_answerer/workflow.py` + Mitra agent config |
| 3 | mitra_triage | `mitra/mitra_triage.py` (orchestrator portion) |
| 4 | mitra_triage_question | `mitra/mitra_triage.py` (per-question) + tools |
| 5 | dqe_judge | `dqe/judge/workflow.py` + advisor pipeline |
| 6 | dqe_triage_decision | `dqe/triage_decision/workflow.py` + analyzers |
| 7 | clew_investigation_plan | `clew_investigation_plan/investigation_plan_workflow.py` |
| 8 | clew_task_agent_orchestrator | `clew/task_agent_orchestrator/orchestrator.py` |
| 9 | clew_staleness_checker | `clew_staleness_checker/clew_staleness_checker.py` |
| 10 | llm_summary | `llm/summary/llm_summary_workflow.py` + persona config |
| 11 | llm_summary_persona | persona definitions + context builders + sections |
| 12 | llm_q_and_a | `llm/q_and_a/llm_q_and_a_workflow.py` + SauronLlmAttributesConfiguration |

**Step B — Metrics (spawn 2 agents):**
- Agent 1: CloudWatch metrics for all 13 workflow names
- Agent 2: Log insights (recent executions, error patterns)

**Step C — Write:** overview.md + 13 workflow files

---

### Iteration 2: Family 02 — Reprobot (4 workflows)

**Step A — Explore (spawn 4 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | reprobot_workflow | `reprobot/reprobot_workflow.py` (main orchestrator) |
| 2 | execute_reprobot | `reprobot/execute_reprobot_workflow.py` + `safety.py` |
| 3 | reprobot_test_plan | `reprobot/generate_code.py` + test plan logic |
| 4 | reprobot_schedule | `reprobot/schedule.py` + execution/ + DDB models |

**Step B — Metrics (1 agent):** CloudWatch + logs for reprobot workflows
**Step C — Write:** overview.md + 4 workflow files

---

### Iteration 3: Family 03 — Akatsuki (1 workflow)

**Step A — Explore (spawn 2 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | akatsuki_orchestrator | `akatsuki/akatsuki_orchestrator.py` + config |
| 2 | akatsuki_sub_agents | Agent implementations (arima, gatekeeper, quantum_states) |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 1 workflow file

---

### Iteration 4: Family 04 — IR Agent (1 workflow)

**Step A — Explore (spawn 2 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | ir_agent_workflow | `agents/ir_agent.py` — workflow + agent logic |
| 2 | ir_agent_tools | Tool implementations (cloudhound, polymer, CW, gitfarm) |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 1 workflow file

---

### Iteration 5: Family 05 — Taskification (8 workflows)

**Step A — Explore (spawn 8 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | task_suggestions_from_runbooks | `taskification/task_suggestions_from_runbooks.py` |
| 2 | prioritize_tasks | `taskification/prioritize_tasks.py` |
| 3 | task_closure | `taskification/task_closure.py` |
| 4 | extract_from_comments | `extract_action_items/workflow.py` |
| 5 | extract_from_description | `extract_action_items/extract_action_items_from_ticket_description.py` |
| 6 | tasks_from_leadership | `tasks_from_leadership_note/workflow.py` |
| 7 | update_runbook_kb | `runbook_knowledge/update_runbook_knowledge_db.py` |
| 8 | delete_runbook_kb | `runbook_knowledge/delete_runbook_knowledge_db.py` |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 8 workflow files

---

### Iteration 6: Family 06 — Tournesol (7 workflows)

**Step A — Explore (spawn 7 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | issue_introduction | `tournesol/issue_introduction/tasks.py` |
| 2 | fix_creation | `tournesol/fix_creation/tasks.py` |
| 3 | fix_tracking | `tournesol/fix_tracking/tasks.py` (all 3 variants) |
| 4 | cr_validation | `fix_validation/cr_validation.py` |
| 5 | cr_in_ticket_validation | `fix_validation/cr_in_ticket_validation/workflow.py` |
| 6 | securetrace_integration | SecureTrace client + DDB models |
| 7 | xmog_integration | XMOG client + workspace definitions |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 7 workflow files

---

### Iteration 7: Family 07 — Sortify (4 workflows)

**Step A — Explore (spawn 4 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | sortify_schedule | `sortify/schedule.py` + scoring utils |
| 2 | update_prioritization_score | `sortify/events.py` + settings repo |
| 3 | arima | `arima/tasks.py` (arima workflow) |
| 4 | arima_no_ontology | `arima/tasks.py` (no_ontology variant) + DDB models |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 4 workflow files

---

### Iteration 8: Family 08 — Security Threat (8 workflows)

**Step A — Explore (spawn 8 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | phishybot_v2 | `phishybot_v2/phishybot_v2.py` |
| 2 | hostile_account | `hostile_account/hostile_account_workflow.py` |
| 3 | cae_ioc_extraction | `cae_ioc_extraction/cae_ioc_extraction_workflow.py` |
| 4 | cae_tdt_finder | `cae_tdt_finder/cae_tdt_finder.py` |
| 5 | cae_attribute_tagger | `cae_attribute_tagger/cae_attribute_tagger.py` |
| 6 | watchwood_filtering | `watchwood/watchwood_filtering.py` |
| 7 | mitigate_fraud | `fraud/mitigate_fraud_notification.py` |
| 8 | arf_analysis_bot | `arf_analysis_bot/arf_analysis_bot.py` |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 8 workflow files

---

### Iteration 9: Family 09 — Vulnerability Management (7 workflows)

**Step A — Explore (spawn 7 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | enrich_sauron_cve | `cve/enrich_sauron_cve.py` |
| 2 | broadcast_cve | `cve/broadcast_cve_update_to_saurons.py` |
| 3 | suggest_team_for_cve | `cve/suggest_team_for_cve.py` |
| 4 | star_classification_sauron | `star/star_classification.py` |
| 5 | star_classification_outbound | `star/star_classification.py` (outbound) |
| 6 | vapt_determination | `vapt_determination/vapt_determination_workflow.py` |
| 7 | sev2_downgrade | `sev2_downgrade/sev2_downgrade_automation.py` |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 7 workflow files

---

### Iteration 10: Family 10 — Compliance (5 workflows)

**Step A — Explore (spawn 5 agents):**
| Agent | Target | Reads |
|-------|--------|-------|
| 1 | fedramp | `compliance/fedramp.py` + `compliance/lib/` |
| 2 | nis2_one_click | `nis2_one_click/tasks.py` |
| 3 | appsec_one_click | `appsec_one_click/tasks.py` |
| 4 | bug_bounty | `bug_bounty/bug_bounty_automation.py` + tag handler |
| 5 | automated_quality_review | `automated_quality_review/automated_quality_review_workflow.py` |

**Step B — Metrics (1 agent):** CloudWatch + logs
**Step C — Write:** overview.md + 5 workflow files

---

## Summary

| # | Family | Workflows | Explore Agents | Metrics/Impact Agents | Files Produced |
|---|--------|-----------|---------------|----------------------|----------------|
| 01 | Clew (+ Mitra + LLM Summary + Q&A) | 13 | 12 | 3 | 14 |
| 02 | Reprobot | 4 | 4 | 2 | 5 |
| 03 | Akatsuki | 1 | 2 | 2 | 2 |
| 04 | IR Agent | 1 | 2 | 2 | 2 |
| 05 | Taskification | 8 | 8 | 2 | 9 |
| 06 | Tournesol | 7 | 7 | 2 | 8 |
| 07 | Sortify | 4 | 4 | 2 | 5 |
| 08 | Security Threat | 8 | 8 | 2 | 9 |
| 09 | Vulnerability Mgmt | 7 | 7 | 2 | 8 |
| 10 | Compliance | 5 | 5 | 2 | 6 |
| **TOTAL** | | **58** | **59** | **21** | **68** |

**Total subagent invocations:** ~59 (explore) + ~21 (metrics/impact) + 1 (pre-flight) = **~81 subagent calls**
**Total files produced:** 68 (58 workflow files + 10 overview files)
**Execution:** 10 iterations + 1 pre-flight, sequential by family

---

## Metrics & Impact Query Strategy

### Philosophy: Impact Over Invocations
Raw invocation counts don't tell the story. We need to answer:
- "How many security incidents does this workflow touch?"
- "How many tickets/action items does it create or modify?"
- "What's the real-world effect on analyst workload?"

### Timeframes (all queries run for 3 periods)
- **Daily:** last 24 hours (operational pulse)
- **Weekly:** last 7 days (trend)
- **Monthly:** last 30 days (capacity planning / interview talking point)

### Query Sources (in priority order)

**1. CloudWatch Custom Metrics (primary)**
```bash
# Saurons processed (if emitted as metric)
aws cloudwatch get-metric-statistics \
  --namespace "Transduction/WorkflowActions" \
  --metric-name "SauronsProcessed" \
  --dimensions Name=workflow_name,Value={WORKFLOW_NAME} \
  --start-time {START} --end-time {END} \
  --period 86400 --statistics Sum \
  --profile transduction-workflows-service-prod-readonly --region us-east-1

# Workflow invocations (3 timeframes: 1d, 7d, 30d windows)
# Workflow errors (same pattern)
```

**2. CloudWatch Logs Insights (for impact data)**
```bash
aws logs start-query \
  --log-group-name "/aws/ecs/prod-{tenant}-worker" \
  --start-time {EPOCH_START} --end-time {EPOCH_END} \
  --query-string 'fields @timestamp, @message
    | filter @message like /workflow_name={WORKFLOW_NAME}/
    | filter @message like /sauron_id/
    | stats count_distinct(sauron_id) as unique_saurons, count() as executions by bin(1d)'
  --profile transduction-workflows-service-prod-readonly --region us-east-1
```

**3. DynamoDB Executions Table (if accessible)**
```bash
aws dynamodb query \
  --table-name "executions" \
  --key-condition-expression "workflow_name = :wf AND created_at > :start" \
  --expression-attribute-values '{":wf":{"S":"{WORKFLOW_NAME}"},":start":{"S":"{ISO_DATE}"}}' \
  --select COUNT \
  --profile transduction-workflows-service-prod-readonly --region us-east-1
```

**4. SQS DLQ Depth (error signal)**
```bash
aws sqs get-queue-attributes \
  --queue-url "https://sqs.us-east-1.amazonaws.com/140023396519/prod-{tenant}-workflow-{workflow_name}-dlq" \
  --attribute-names ApproximateNumberOfMessages \
  --profile transduction-workflows-service-prod-readonly --region us-east-1
```

### Workflow-Specific Impact Metrics
| Family | Impact Metric | How to Measure |
|--------|--------------|----------------|
| Clew | Questions generated, answers produced, triage decisions made | CW metrics or log parsing |
| Reprobot | Vulnerabilities confirmed (VULNERABLE/SECURE/INCONCLUSIVE) | DDB scan or CW metric |
| Taskification | Tasks suggested, tasks closed, tasks prioritized | CW metrics |
| Tournesol | CRs produced, CRs merged, fixes validated | DDB tracking table |
| Sortify | Issues scored, priority recalculations triggered | CW metrics or DDB audit |
| Security | Phishing classified, IOCs extracted, hostile accounts processed | CW metrics |
| Vulnerability | CVEs enriched, teams suggested, downgrades assessed | CW metrics |
| Compliance | FedRAMP assessments completed, NIS2 links generated | CW metrics |

### Fallback Strategy
If CloudWatch metrics unavailable:
1. Try CloudWatch Logs Insights (parse structured logs)
2. Try DynamoDB executions table (count rows)
3. Try SQS queue metrics (ApproximateNumberOfMessagesVisible over time)
4. Mark as "⚠️ NO METRICS AVAILABLE — needs instrumentation"

---

## Metrics Gap Tracking

Each overview.md will include a section:

```markdown
## Metrics Availability

| Workflow | Metrics Available | Impact Data | Notes |
|----------|:-:|:-:|-------|
| dqe_question_generator | ✅ | ✅ | 150 saurons/day, 450/week |
| mitra_triage_question | ⚠️ | ❌ | No CloudWatch metrics found |
| ... | | | |
```

This allows you to decide which workflows need additional instrumentation.
