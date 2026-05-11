# Workflow Structure and Inter-Workflow Calls

## Directory Structure (70+ workflow modules)

```
workflows/
├── action_item_ticket_sync/
├── adc_impact/
├── add_permissions/
├── agents/                          (ir_agent, ir_agent_tools)
├── akatsuki/                        (orchestrator + agents: arima, gatekeeper, quantum_states)
├── analyzer_notification/
├── appsec_one_click/
├── arf_analysis_bot/
├── arima/
├── asem_automation/
├── autoclose/
├── autoflags/                       (flag_unmitigated_asem, flag_unresolved_handovers, clear_flagging_reason)
├── automated_quality_review/
├── bot_oncall_activity/
├── bug_bounty/
├── cache_code_review/
├── cae_attribute_tagger/
├── cae_ioc_extraction/
├── cae_tdt_finder/
├── categorize_finding/
├── category_automation_securityinbox/
├── chloe_pushpin/
├── clew/                            (task_agent_orchestrator/)
├── clew_investigation_plan/
├── clew_staleness_checker/
├── cloudhound/
├── cloudsec_action_item_help/
├── cloudsec_pushpin_upload/
├── code_review_debug/
├── compliance/                      (fedramp + lib/)
├── custom_thread_cache/
├── cve/                             (broadcast, enrich, suggest_team)
├── daily_ticket_announcement/
├── docs_generator/
├── doc_wiki_update/
├── downgrade/                       (detect, reescalate, report, cleanup)
├── dqe/                             (judge/, context_answerer/, question_generator/, triage_decision/)
├── embargo/                         (date_notification, lift_notification, notify_lifts, compliance, early_alert)
├── employee/
├── extract_action_items/
├── fix_validation/                  (cr_validation, cr_in_ticket_validation/)
├── fraud/
├── gatekeeper_of_mordor/
├── genai_abuse/
├── handshake_flagging/
├── hollow_detector/
├── hostile_account/
├── improve_action_item_wording/
├── infrastructure_closure/
├── involved_services/
├── isengard_suspicious_caller/
├── issue_redirect_suggestion/
├── llm/                             (q_and_a/, summary/, trigger, execute, start_*, ticket_permission_checker)
├── maps/
├── maps_prioritization/
├── mirador/
├── mitra/                           (mitra_triage, orchestrator, lib/tools)
├── move_checked_in_ticket_to_pending/
├── nis2_one_click/
├── oncall_activity/
├── open_s3_bucket_enrichment/
├── oracle_bot/
├── paragram_notifier/
├── pending_requests_from_service_team/
├── phishybot_v2/
├── pipeline_cr_tracker/
├── post_outbound_tickets_to_incoming/
├── privatize_related_tickets/
├── quantum_states/                  (configs: cloudsec, corpsec, ord)
├── regsci/
├── reprobot/                        (workflow, execute, schedule, execution/, safety, generate_code)
├── runbook_knowledge/
├── salt_mine_categorization/
├── sauron_ontology/                 (mapping_update, tasks/, services/, adapters/, interfaces/)
├── sauron_related_item/
├── secops_risk_handoff/
├── sev2_downgrade/
├── smgs_esc/                        (auto_tcorp_comment, update_responsible_time_zone)
├── sortify/
├── star/
├── tag_based_notification/
├── tag_based_workflows/             (framework + actions: slack, oncall, runbook, attributes)
├── tag_synchronization/
├── taskification/                   (prioritize_tasks, evaluate_task_creation, task_closure, suggestions)
├── tasks_from_leadership_note/
├── ticket_enrichment/               (framework + filters + actions)
├── ticket_to_sauron_synchronization/
├── tournesol/                       (fix_creation/, fix_tracking/, issue_introduction/)
├── transduction_oncall_companion/
├── triage_assignment_sync/
├── triage_sauron_issue/
├── tuxedo_categoriser/
├── vapt_determination/
├── watchwood/
├── wrong_team_redirection/
├── consts.py
├── prompts.py
├── tasks.py
└── __init__.py
```

Total: ~350 Python files across 70+ workflow directories.

---

## Inter-Workflow Calls (`.delay()` dispatches)

| Source Workflow | Calls (via `.delay()`) | Target Task |
|---|---|---|
| **oracle_bot/process_query** | `process_partial_queries.delay(...)` | Self (fan-out for IPs, DNS, S3) |
| **llm/q_and_a/process_attributes_llm_workflow** | `process_attributes_update_sauron.delay(...)` | Downstream attribute processors |
| | `process_attributes_create_action_items.delay(...)` | |
| | `process_attributes_flag_sauron_payload.delay(...)` | |
| | `process_attributes_create_custom_threads.delay(...)` | |
| **llm/q_and_a/llm_q_and_a_workflow** | `llm_q_and_a_with_fetched_tickets.delay(...)` | Self (after chord) |
| | `process_attributes_llm_workflow.delay(...)` | → process_attributes_llm_workflow |
| **llm/q_and_a/retrofit_llm_q_and_a_workflow** | `llm_q_and_a.delay(...)` | → llm_q_and_a_workflow |
| **llm/summary/llm_summary_workflow** | `llm_summary_persona.delay(...)` | Self (per-persona dispatch) |
| **autoclose/autoclose_sev3** | `send_slack_message.delay(...)` | → shared slack task |
| **reprobot/reprobot_workflow** | `reprobot_code_generation.delay(...)` | Self (code gen step) |
| | `reprobot_execute_code.delay(...)` | → execute_reprobot_workflow |
| **reprobot/schedule** | `execute_reproduction.delay(...)` | → execute_reprobot_workflow |
| **reprobot/execute_reprobot_workflow** | `reprobot_execute_code.delay(...)` | Self (retry/re-execute) |
| **embargo/embargo_date_notification** | `send_slack_notification.delay(...)` | → shared slack notification |
| **embargo/embargo_notify_lifts** | `send_slack_notification.delay(...)` | → shared slack notification |
| **embargo/embargo_lift_notification** | `_process_embargo_lift_tickets.delay(...)` | Self (batch processing) |
| | `send_slack_notification.delay(...)` | → shared slack notification |
| **hollow_detector/schedule** | `_analyze_single_sauron.delay(...)` | Self (fan-out) |
| **pending_requests_from_service_team/workflow** | `_process_pending_requests.delay(...)` | Self |
| | `write_audit_entries_to_s3_table.delay(...)` | → s3_table_export task |
| **daily_ticket_announcement/tasks** | `post_service_team_announcement.delay(...)` | Self (per-team dispatch) |
| **mitra/mitra_triage** | `mitra_triage_question.delay(...)` | Self (per-question fan-out) |
| **oncall_activity/auto_update_oncall_activity** | `_process_sauron_oncall_activity.delay(...)` | Self |
| **tournesol/fix_creation/tasks** | `tournesol_fix_creation.delay(...)` | Self (retry after SecureTrace) |
| **runbook_knowledge/delete_runbook_knowledge_db** | `sync_knowledge_base.delay(...)` | → shared KB sync |
| **runbook_knowledge/update_runbook_knowledge_db** | `sync_knowledge_base.delay(...)` | → shared KB sync |
| **taskification/prioritize_tasks** | `_prioritize_tasks.delay(...)` | Self |
| **clew/task_agent_orchestrator/orchestrator** | `agent_task.delay(...)` | → agent task execution |
| **dqe/judge/workflow** | `llm_summary.delay(...)` | → llm/summary workflow |
| | `triage_decision.delay(...)` | → dqe/triage_decision |

---

## Celery Chaining Patterns (chord, group, chain)

| Workflow | Pattern | Description |
|---|---|---|
| **llm/q_and_a/llm_q_and_a_workflow** | `chord` | Fetch tickets in parallel → then process with fetched data |
| **llm/ticket_permission_checker_scheduler** | `group` | Parallel add-watcher tasks |
| **autoclose/autoclose_sev3** | `group` | Process multiple saurons in parallel |
| **gatekeeper_of_mordor/tasks** | `group` | Batch-analyze saurons with staggered delays |
| **hostile_account/hostile_account_workflow** | `chord` + `group` | Parallel account enrichment → aggregate callback |
| **open_s3_bucket_enrichment** | `chain` | Enrich → process result sequentially |
| **embargo/embargo_date_notification** | `group` | Parallel ticket updates |
| **embargo/embargo_lift_notification** | `group` | Parallel ticket updates |
| **sortify/schedule** | `group` | Parallel per-sauron scoring |
| **maps_prioritization/schedule** | `group` | Parallel priority computation |
| **pipeline_cr_tracker** | `chord` | Process CRs in parallel → aggregate results |
| **sev2_downgrade/sev2_downgrade_automation** | `group` | Parallel ticket processing |
| **cve/broadcast_cve_update_to_saurons** | `chord` + `group` | Update all saurons → callback |
| **sauron_ontology/mapping_update** | `chain` | Sequential enrichment pipeline |
| **taskification/prioritize_tasks** | `chain` | Sequential task prioritization steps |

---

## Key Cross-Workflow Dependencies

```
dqe/judge ──────────→ llm/summary
                   └→ dqe/triage_decision

llm/q_and_a ────────→ process_attributes_llm_workflow
retrofit_llm_q_and_a → llm_q_and_a

reprobot/workflow ──→ reprobot/execute_reprobot_workflow
reprobot/schedule ──→ reprobot/execute_reprobot_workflow

autoclose ──────────→ shared: send_slack_message
embargo/* ──────────→ shared: send_slack_notification

runbook_knowledge/* → shared: sync_knowledge_base
pending_requests ───→ s3_table_export: write_audit_entries_to_s3_table
```
