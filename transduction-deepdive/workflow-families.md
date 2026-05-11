# Transduction Workflows — Families, Call Patterns & Business Value

> ~120 unique workflows grouped into 14 automation families

---

## Family 1: LLM Intelligence Engine (14 workflows)

**Business Value:** Automates analysis that would take analysts 15-30 min per incident using AI/LLM.

```
┌─ Triggers ─────────────────────────────────────────────────────────────┐
│ sauron_created/updated → start_sauron_llm_workflow (router)            │
│ actionitem_created/updated → start_sauron_actionitems_llm_workflow     │
│ outbound_ticket_modified → start_outbound_ticket_llm_workflow          │
│ comment_created/updated → start_sauron_comments_llm_workflow           │
└────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ LLM Orchestration ───────────────────────────────────────────────────┐
│ start_sauron_llm_workflow ──→ llm_trigger event ──→ dispatches to:    │
│   • llm_summary → llm_summary_persona (per-persona fan-out)           │
│   • llm_q_and_a → process_attributes_llm_workflow (actions)           │
│   • arima / arima_no_ontology (risk scoring)                          │
│   • fedramp_compliance_workflow                                        │
│   • adc_impact_assessment_workflow                                     │
│   • oncall_activity                                                    │
│   • issue_redirect_suggestion                                          │
│   • task_suggestions_from_runbooks                                     │
│   • task_closure_by_taskification                                      │
│   • reprobot_test_plan                                                 │
│   • akatsuki_analysis (multi-agent orchestrator)                       │
│   • llm_ir_agent (investigation agent)                                 │
└────────────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Downstream Actions ──────────────────────────────────────────────────┐
│ process_attributes_update_sauron (write attributes back)               │
│ process_attributes_create_action_items (create tasks)                   │
│ process_attributes_flag_sauron_payload (flag issues)                   │
│ process_attributes_create_custom_threads (create threads)              │
│ categorize_action_items_llm_workflow (categorize tasks)                │
│ improve_action_item_wording (rewrite task text)                        │
│ cloudsec_action_item_help (help with action items)                     │
└────────────────────────────────────────────────────────────────────────┘
```

**Workflows:** start_sauron_llm_workflow, start_sauron_actionitems_llm_workflow, start_outbound_ticket_llm_workflow, start_sauron_comments_llm_workflow, llm_summary, llm_summary_persona, llm_q_and_a, execute_llm_summary, arima, arima_no_ontology, fedramp_compliance_workflow, adc_impact_assessment_workflow, categorize_action_items_llm_workflow, improve_action_item_wording

---

## Family 2: DQE — Dynamic Question Engine (4 workflows)

**Business Value:** AI-driven investigation pipeline that generates questions, finds answers from context, and judges quality with hallucination detection.

```
llm_trigger → dqe_question_generator
                    │
                    ▼ (produces dqe_unanswered_questions event)
              dqe_context_answerer (Strands agent)
                    │
                    ▼ (produces dqe_answers_ready event)
              dqe_judge
                    │
                    ├──→ llm_summary (trigger re-summarization)
                    └──→ dqe_triage_decision (routing decision)
```

**Workflows:** dqe_question_generator, dqe_context_answerer, dqe_judge, dqe_triage_decision

---

## Family 3: Triage & Routing (10 workflows)

**Business Value:** Automatically routes incidents to the correct team, suggests redirections, and manages handoffs.

```
sauron_created ──→ categorize_finding (initial categorization)
                ├─→ triage_sauron_issue (assign to team)
                ├─→ wrong_team_redirection (redirect if wrong)
                ├─→ issue_redirect_suggestion (LLM-based suggestion)
                ├─→ transduction_oncall_companion (oncall helper)
                ├─→ category_automation_securityinbox (inbox routing)
                ├─→ salt_mine_categorization (categorization)
                └─→ tuxedo_categoriser (categorization)

sauron_assignee_updated ──→ triage_assignment_sync
                         └─→ quantum_states_analysis (state tracking)

team_delegated_completed ──→ flag_unresolved_appsec_handovers
                           └─→ flag_unmitigated_asem_findings
```

**Workflows:** categorize_finding, triage_sauron_issue, wrong_team_redirection, issue_redirect_suggestion, transduction_oncall_companion, category_automation_securityinbox, salt_mine_categorization, tuxedo_categoriser, triage_assignment_sync, quantum_states_analysis

---

## Family 4: Ticket Lifecycle & Synchronization (8 workflows)

**Business Value:** Keeps Sauron issues in sync with external ticket systems, manages ticket state transitions.

```
ticket_* events ──→ ticket_to_sauron_synchronization (bidirectional sync)
                 ├─→ ticket_enrichment (add context to tickets)
                 └─→ autoclose_sev3 (auto-close qualifying tickets)

actionitem_* events ──→ action_item_ticket_sync (sync action items ↔ tickets)

outbound_ticket_modified ──→ post_outbound_tickets_to_incoming
                           └─→ pending_requests_from_service_team

sauron_related_items_updated ──→ process_sauron_related_items
                               └─→ privatize_related_tickets
```

**Workflows:** ticket_to_sauron_synchronization, ticket_enrichment, autoclose_sev3, action_item_ticket_sync, post_outbound_tickets_to_incoming, pending_requests_from_service_team, process_sauron_related_items, privatize_related_tickets

---

## Family 5: Enrichment & Context Building (10 workflows)

**Business Value:** Automatically enriches incidents with contextual data from 10+ services, saving analysts manual lookup time.

```
sauron_created ──→ enrich_sauron_involved_services (which AWS services?)
              ├──→ enrich_reporter_director (who reported? their manager?)
              ├──→ enrich_sauron_cve (CVE details)
              ├──→ isengard_suspicious_caller_akid_enrichment (access key info)
              ├──→ open_s3_bucket_enrichment (S3 bucket details)
              ├──→ asem_ticket_aws_resource_enrichment (AWS resource details)
              └──→ tag_synchronization_sauron (sync tags)

ticket_* events ──→ cloudhound_ticket_ingestion (cloud resource discovery)
                 └─→ cloudhound_outbound_ticket_ingestion

sauron_related_items_updated ──→ enrich_sauron_cve (re-enrich on new items)
```

**Workflows:** enrich_sauron_involved_services, enrich_reporter_director, enrich_sauron_cve, isengard_suspicious_caller_akid_enrichment, open_s3_bucket_enrichment, asem_ticket_aws_resource_enrichment, tag_synchronization_sauron, cloudhound_ticket_ingestion, cloudhound_outbound_ticket_ingestion, asem_source_category_detection

---

## Family 6: Security Threat Response (8 workflows)

**Business Value:** Automated response to specific security threats — phishing, hostile accounts, IOCs, fraud.

```
sauron_created ──→ phishybot_v2 (phishing detection & response)
              ├──→ hostile_account (hostile AWS account handling)
              ├──→ cae_ioc_extraction (extract IOCs: IPs, domains, hashes)
              ├──→ cae_tdt_finder (threat detection)
              ├──→ cae_attribute_tagger (tag threat attributes)
              └──→ watchwood_filtering (filter noise)

fraud_notification_created ──→ mitigate_fraud_notification

sauron_attachments_updated ──→ arf_analysis_bot (analyze attachments)
```

**Workflows:** phishybot_v2, hostile_account, cae_ioc_extraction, cae_tdt_finder, cae_attribute_tagger, watchwood_filtering, mitigate_fraud_notification, arf_analysis_bot

---

## Family 7: Vulnerability Management (7 workflows)

**Business Value:** Tracks CVEs, manages embargoes, determines VAPT engagement, and classifies severity.

```
sauron_created ──→ enrich_sauron_cve (CVE enrichment)
              ├──→ star_classification_sauron (severity classification)
              └──→ vapt_engagement_determination (VAPT needed?)

cve_updated ──→ broadcast_cve_update_to_saurons (notify all affected)

sauron_tags_updated ──→ suggest_team_for_cve (route to right team)

outbound_ticket_modified ──→ star_classification_outbound
                           └─→ sev2_downgrade_assessment
```

**Workflows:** enrich_sauron_cve, broadcast_cve_update_to_saurons, suggest_team_for_cve, star_classification_sauron, star_classification_outbound, vapt_engagement_determination, sev2_downgrade_assessment

---

## Family 8: Compliance & Governance (6 workflows)

**Business Value:** Automated compliance checks for FedRAMP, NIS2, AppSec — ensures regulatory requirements are met.

```
llm_trigger ──→ fedramp_compliance_workflow (FedRAMP assessment)
sauron_tags_updated ──→ nis2_one_click (NIS2 notification check)
sauron_created ──→ appsec_one_click (AppSec compliance)
              └──→ bug_bounty_automation (bug bounty program)
                   bug_bounty_tag_source_updater (tag management)

sauron_tags_updated ──→ automated_quality_review (quality gates)
```

**Workflows:** fedramp_compliance_workflow, nis2_one_click, appsec_one_click, bug_bounty_automation, bug_bounty_tag_source_updater, automated_quality_review

---

## Family 9: Embargo Management (5 workflows)

**Business Value:** Ensures teams never miss embargo deadlines through automated notifications and compliance checks.

```
sauron_created/updated ──→ embargo_date_notification (deadline alerts)
                        └─→ embargo_lift_notification (lift alerts)

Scheduled:
  embargo_early_alert (daily check for upcoming embargoes)
  embargo_notify_lifts (daily check for lifted embargoes)
  embargo_compliance_check (compliance verification)
```

**Workflows:** embargo_date_notification, embargo_lift_notification, embargo_early_alert, embargo_notify_lifts, embargo_compliance_check

---

## Family 10: Taskification & Action Items (6 workflows)

**Business Value:** AI-powered task creation, prioritization, and lifecycle management from incident context.

```
sauron_created ──→ task_suggestions_from_runbooks (suggest tasks from playbooks)
              └──→ extract_action_items_from_ticket_description

sauron_oncall_activity_updated ──→ task_closure_by_taskification (auto-close done tasks)
                                └─→ task_suggestions_from_runbooks

actionitem_created ──→ quantum_states_analysis_from_create_action_item

sauron_review_notes_updated ──→ tasks_from_leadership_note

Scheduled: prioritize_tasks (periodic re-prioritization)
```

**Workflows:** task_suggestions_from_runbooks, task_closure_by_taskification, prioritize_tasks, extract_action_items_from_ticket_description, extract_action_items_from_comments, tasks_from_leadership_note

---

## Family 11: Tournesol & Fix Validation (6 workflows)

**Business Value:** Tracks code fixes for security issues end-to-end — from CR creation to merge to validation.

```
sauron_related_items_updated ──→ cr_validation (validate CR fixes the issue)

outbound_ticket_modified ──→ cr_in_ticket_validation (CR in ticket?)

ontology_mapping_sauron_updated ──→ tournesol_issue_introduction (introduce to fix system)

xmog_cr_produced ──→ tournesol_fix_tracking (track fix progress)
xmog_cr_merged ──→ tournesol_fix_tracking_cr_merged
xmog_failure ──→ tournesol_fix_tracking_xmog_failure

Scheduled: tournesol_fix_creation (create fixes proactively)
```

**Workflows:** cr_validation, cr_in_ticket_validation, tournesol_issue_introduction, tournesol_fix_tracking, tournesol_fix_tracking_cr_merged, tournesol_fix_tracking_xmog_failure, tournesol_fix_creation

---

## Family 12: Notifications & Reporting (8 workflows)

**Business Value:** Keeps teams informed through Slack, daily digests, and automated reports.

```
sauron_tags_updated ──→ tag_based_notification (configurable alerts)
                     └─→ tag_based_workflows_dispatcher (trigger actions from tags)

comment_created ──→ bot_oncall_activity (track oncall work)
               └──→ emit_analyzer_output_updated (notify on analysis)

Scheduled:
  daily_ticket_announcement_scheduler (daily digest)
  paragram_notifier (periodic notifications)
  auto_update_oncall_activity (oncall metrics)
  send_downgrader_report (downgrade report)
```

**Workflows:** tag_based_notification, tag_based_workflows_dispatcher, bot_oncall_activity, emit_analyzer_output_updated, daily_ticket_announcement_scheduler, paragram_notifier, auto_update_oncall_activity, send_downgrader_report

---

## Family 13: MAPS & Prioritization (5 workflows)

**Business Value:** Links incidents to MAPS (prioritization system) and computes priority scores for triage ordering.

```
maps_message_updated ──→ link_maps_to_sauron (link MAPS → Sauron)
                      ├─→ link_pace_to_sauron (link PACE → Sauron)
                      └─→ maps_prioritization (compute priority)

sauron_oncall_state_updated ──→ link_sauron_to_maps (link Sauron → MAPS)

sauron_updated ──→ update_prioritization_score (sortify score)

Scheduled:
  sortify_schedule (periodic re-scoring)
  maps_prioritization_schedule (periodic priority computation)
```

**Workflows:** link_maps_to_sauron, link_pace_to_sauron, link_sauron_to_maps, maps_prioritization, update_prioritization_score, sortify_schedule, maps_prioritization_schedule

---

## Family 14: Specialized / Team-Specific (15 workflows)

**Business Value:** Team-specific automations for CloudSec, SecOps, SMGS, CorpSec, and others.

```
CloudSec:
  cloudsec_pushpin_upload (IOC upload to Pushpin)
  cloudsec_action_item_help (action item assistance)
  chloe_pushpin (IOC extraction + pushpin)
  chloe_comment_handler (comment-based IOC handling)

SecOps Risk:
  secops_risk_handoff_handle_sauron_creation
  secops_risk_handoff_handle_ticket
  secops_risk_handoff_action_item_tagging

SMGS:
  smgs_esc_update_responsible_time_zone
  smgs_esc_auto_tcorp_comment

Downgrade Management:
  detect_risked_downgraded_ticket
  reescalated_risked_downgraded_ticket (scheduled)
  cleanup_reesaclated_downgraded_ticket_history (scheduled)

Other:
  oracle_bot_process_query / oracle_bot_store_results (cross-partition queries)
  genai_abuse_ingestion (GenAI abuse detection)
  infrastructure_closure_automation (auto-close infra issues)
  add_permissions_from_tags / categories / related_items / on_close
  handshake_track_flagging / handshake_update_flagging_reason
  hollow_detector_single_analysis / hollow_detector_reanalysis (scheduled)
  move_checked_in_ticket_to_pending (scheduled)
```

---

## Mitra & Clew — AI Agent Systems (5 workflows)

**Business Value:** Next-gen AI agents that autonomously investigate and triage security incidents.

```
llm_trigger ──→ mitra_triage (orchestrator)
                    └──→ mitra_triage_question (per-question fan-out)

dqe_unanswered_questions ──→ mitra_triage_question

actionitem_created ──→ clew_investigation_plan (plan investigation)
                   └─→ clew_task_agent_orchestrator (execute plan)

sauron_created ──→ clew_staleness_checker (detect stale investigations)
```

---

## ReproBot — Automated Reproduction (3 workflows)

**Business Value:** Automatically generates and executes reproduction code for security vulnerabilities.

```
llm_trigger ──→ reprobot_test_plan
reprobot_workflow ──→ reprobot_code_generation ──→ execute_reprobot_workflow

Scheduled: reprobot_execution_schedule (periodic re-execution)
```

---

## Summary: Workflow Count by Family

| # | Family | Workflows | Trigger Type |
|---|--------|-----------|-------------|
| 1 | LLM Intelligence Engine | 14 | Event-driven |
| 2 | DQE (Dynamic Question Engine) | 4 | Chained pipeline |
| 3 | Triage & Routing | 10 | Event-driven |
| 4 | Ticket Lifecycle & Sync | 8 | Event-driven |
| 5 | Enrichment & Context | 10 | Event-driven |
| 6 | Security Threat Response | 8 | Event-driven |
| 7 | Vulnerability Management | 7 | Event-driven |
| 8 | Compliance & Governance | 6 | Event-driven |
| 9 | Embargo Management | 5 | Event + Scheduled |
| 10 | Taskification & Action Items | 6 | Event + Scheduled |
| 11 | Tournesol & Fix Validation | 7 | Event + Scheduled |
| 12 | Notifications & Reporting | 8 | Event + Scheduled |
| 13 | MAPS & Prioritization | 7 | Event + Scheduled |
| 14 | Specialized / Team-Specific | 15+ | Mixed |
| — | Mitra & Clew (AI Agents) | 5 | Event-driven |
| — | ReproBot (Reproduction) | 3 | Event + Scheduled |
| | **TOTAL** | **~120** | |

---

## Key Architectural Patterns

1. **Router → Dispatcher → Worker**: `start_sauron_llm_workflow` → emits `llm_trigger` → individual LLM workflows
2. **Event Chaining**: DQE pipeline (question → answer → judge → decision)
3. **Fan-out**: `llm_summary` → multiple `llm_summary_persona` tasks in parallel
4. **Chord (parallel + callback)**: `hostile_account` enriches accounts in parallel → aggregates
5. **Scheduled + Event hybrid**: Embargo workflows fire on events AND run on schedule
6. **Multi-event convergence**: `quantum_states_analysis` triggered by 5+ different event types
7. **Cross-workflow delegation**: `dqe_judge` → triggers `llm_summary` (different family)
