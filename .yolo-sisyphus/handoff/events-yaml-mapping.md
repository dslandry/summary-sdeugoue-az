# Events-to-Workflows Mapping (events.yaml)

**Source:** `/home/sdeugoue/workplace/Transduction/src/TransductionLambda/configuration/events.yaml`
**No workflow registry/catalog file found** — the events.yaml itself serves as the sole event-to-workflow mapping.

---

## Summary Statistics

- **Total event types defined:** ~180+
- **Event types with at least one workflow:** ~50
- **Event types with empty workflow lists (`[]`):** ~130+
- **Unique workflows referenced:** ~100+

---

## Event Categories (Top-Level Entities)

| Entity Prefix | Description |
|---|---|
| `sauron_*` | Security issue tracking (oncall issues) |
| `actionitem_*` | Action items / tasks |
| `handoff_*` | Handoff events (zone transitions) |
| `change_approval_*` | Change approval workflow |
| `runbook_*` | Runbook lifecycle |
| `team_*` | Team configuration changes |
| `large_scale_operation_*` | Large-scale operations |
| `comment_*` | Comments on issues |
| `ontology_mapping_*` | Ontology mapping changes |
| `ticket_*` | External ticket system events |
| `outbound_ticket_*` | Outbound ticket events |
| `maps_message_*` | MAPS messaging |
| `llm_trigger` | LLM-based workflow triggers |
| `retrofit_trigger_*` | Retrofit triggers |
| `bridges_*` | Bridges data transfer events |
| `fraud_notification_*` | Fraud notifications |
| `cve_*` | CVE updates |
| `dqe_*` | Data Quality Engine events |
| `xmog_*` | XMOG code review events |
| `code_review_*` | Code review lifecycle |
| `genai_abuse_*` | GenAI abuse detection |
| `analyzer_output_*` | Analyzer output events |

---

## Events with Active Workflows

### sauron_created (30 workflows)
- phishybot_v2
- process_sauron_related_items
- start_sauron_llm_workflow
- embargo_date_notification
- embargo_lift_notification
- task_suggestions_from_runbooks
- bug_bounty_automation
- asem_source_category_detection
- infrastructure_closure_automation
- category_automation_securityinbox
- secops_risk_handoff_handle_sauron_creation
- categorize_finding
- appsec_one_click
- transduction_oncall_companion
- tag_synchronization_sauron
- smgs_esc_update_responsible_time_zone
- smgs_esc_auto_tcorp_comment
- watchwood_filtering
- cae_tdt_finder
- enrich_sauron_cve
- cae_ioc_extraction
- isengard_suspicious_caller_akid_enrichment
- star_classification_sauron
- vapt_engagement_determination
- enrich_reporter_director
- enrich_sauron_involved_services
- clew_staleness_checker
- extract_action_items_from_ticket_description
- salt_mine_categorization
- tuxedo_categoriser

### sauron_updated (11 workflows)
- start_sauron_llm_workflow
- embargo_date_notification
- embargo_lift_notification
- update_prioritization_score
- prioritize_tasks
- asem_source_category_detection
- categorize_finding
- star_classification_sauron
- open_s3_bucket_enrichment
- enrich_sauron_involved_services
- salt_mine_categorization

### sauron_last_assignee_acknowledged_at_updated (1 workflow)
- hollow_detector_reanalysis

### sauron_assignee_updated (2 workflows)
- quantum_states_analysis
- triage_assignment_sync

### sauron_attachments_updated (1 workflow)
- arf_analysis_bot

### sauron_custom_fields_updated (1 workflow)
- handshake_update_flagging_reason

### sauron_dates_updated (2 workflows)
- add_permissions_on_close
- chloe_pushpin

### sauron_flagged_updated (2 workflows)
- clear_flagging_reason_on_unflag
- handshake_track_flagging

### sauron_oncall_activity_updated (5 workflows)
- task_suggestions_from_runbooks
- task_closure_by_taskification
- quantum_states_analysis
- cae_attribute_tagger
- cae_ioc_extraction

### sauron_oncall_categories_updated (8 workflows)
- infrastructure_closure_automation
- wrong_team_redirection
- suggest_team_for_cve
- add_permissions_from_categories
- category_automation_securityinbox
- asem_ticket_aws_resource_enrichment
- hostile_account
- triage_sauron_issue

### sauron_oncall_state_updated (2 workflows)
- link_sauron_to_maps
- cloudsec_pushpin_upload

### sauron_primary_item_updated (2 workflows)
- process_sauron_related_items
- enrich_sauron_cve

### sauron_related_items_updated (10 workflows)
- process_sauron_related_items
- cr_validation
- add_permissions_from_related_items
- enrich_sauron_cve
- privatize_related_tickets
- vapt_engagement_determination
- post_outbound_tickets_to_incoming
- enrich_sauron_involved_services
- link_sauron_to_maps
- salt_mine_categorization

### sauron_review_notes_updated (1 workflow)
- tasks_from_leadership_note

### sauron_severity_updated (3 workflows)
- quantum_states_analysis
- chloe_pushpin
- triage_sauron_issue

### sauron_source_updated (2 workflows)
- bug_bounty_automation
- watchwood_filtering

### sauron_summary_updated (1 workflow)
- quantum_states_analysis

### sauron_tags_updated (10 workflows)
- nis2_one_click
- tag_based_notification
- tag_based_workflows_dispatcher
- bug_bounty_tag_source_updater
- suggest_team_for_cve
- add_permissions_from_tags
- cae_ioc_extraction
- chloe_pushpin
- cloudsec_pushpin_upload
- automated_quality_review

### sauron_worklog_updated (3 workflows)
- quantum_states_analysis
- cae_attribute_tagger
- chloe_pushpin

### actionitem_created (8 workflows)
- categorize_action_items_llm_workflow
- quantum_states_analysis_from_create_action_item
- cloudsec_action_item_help
- improve_action_item_wording
- start_sauron_actionitems_llm_workflow
- action_item_ticket_sync
- clew_investigation_plan
- clew_task_agent_orchestrator

### actionitem_updated (3 workflows)
- start_sauron_actionitems_llm_workflow
- secops_risk_handoff_action_item_tagging
- quantum_states_analysis_from_update_action_item

### actionitem_assignee_updated (1 workflow)
- action_item_ticket_sync

### actionitem_dates_updated (1 workflow)
- action_item_ticket_sync

### actionitem_primary_item_updated (1 workflow)
- action_item_ticket_sync

### actionitem_state_updated (1 workflow)
- action_item_ticket_sync

### actionitem_title_updated (1 workflow)
- action_item_ticket_sync

### runbook_created (1 workflow)
- update_runbook_knowledge_db

### runbook_deleted (1 workflow)
- delete_runbook_knowledge_db

### runbook_content_updated (1 workflow)
- update_runbook_knowledge_db

### team_delegated_completed (3 workflows)
- flag_unresolved_appsec_handovers
- flag_unmitigated_asem_findings
- embargo_early_alert

### comment_created (4 workflows)
- start_sauron_comments_llm_workflow
- bot_oncall_activity
- chloe_comment_handler
- warm_comment_index_cache
- emit_analyzer_output_updated

### comment_updated (4 workflows)
- start_sauron_comments_llm_workflow
- bot_oncall_activity
- warm_comment_index_cache
- emit_analyzer_output_updated

### ontology_mapping_sauron_updated (3 workflows)
- update_sauron_issue_ontology
- tournesol_issue_introduction
- regsci_tagging

### ticket_ticket_created (4 workflows)
- ticket_to_sauron_synchronization
- cloudhound_ticket_ingestion
- isengard_suspicious_caller_akid_enrichment
- ticket_enrichment

### ticket_tag_created (1 workflow)
- ticket_to_sauron_synchronization

### ticket_comment_created (2 workflows)
- cloudhound_ticket_ingestion
- extract_action_items_from_comments

### ticket_status_updated (1 workflow)
- autoclose_sev3

### ticket_description_updated (1 workflow)
- isengard_suspicious_caller_akid_enrichment

### ticket_assigned_resolver_group_updated (1 workflow)
- ticket_to_sauron_synchronization

### ticket_assignee_updated (1 workflow)
- ticket_to_sauron_synchronization

### ticket_tag_removed (1 workflow)
- ticket_to_sauron_synchronization

### outbound_ticket_modified (8 workflows)
- cr_in_ticket_validation
- pending_requests_from_service_team
- start_outbound_ticket_llm_workflow
- secops_risk_handoff_handle_ticket
- sev2_downgrade_assessment
- star_classification_outbound
- cloudhound_outbound_ticket_ingestion
- detect_risked_downgraded_ticket

### maps_message_updated (3 workflows)
- link_maps_to_sauron
- link_pace_to_sauron
- maps_prioritization

### llm_trigger (14 workflows)
- issue_redirect_suggestion
- llm_q_and_a
- llm_summary
- arima_no_ontology
- arima
- llm_ir_agent
- task_closure_by_taskification
- fedramp_compliance_workflow
- adc_impact_assessment_workflow
- dqe_question_generator
- dqe_context_answerer
- mitra_triage
- oncall_activity
- akatsuki_analysis
- task_suggestions_from_runbooks
- reprobot_test_plan

### retrofit_trigger_q_and_a (1 workflow)
- retrofit_llm_q_and_a

### bridges_receiver_transfer_succeeded (2 workflows)
- oracle_bot_store_results
- oracle_bot_process_query

### fraud_notification_created (1 workflow)
- mitigate_fraud_notification

### cve_updated (1 workflow)
- broadcast_cve_update_to_saurons

### dqe_unanswered_questions (2 workflows)
- dqe_context_answerer
- mitra_triage_question

### dqe_answers_ready (1 workflow)
- dqe_judge

### xmog_cr_produced (1 workflow)
- tournesol_fix_tracking

### xmog_cr_merged (1 workflow)
- tournesol_fix_tracking_cr_merged

### xmog_failure (1 workflow)
- tournesol_fix_tracking_xmog_failure

### code_review_created (2 workflows)
- code_review_debug
- cache_code_review

### code_review_revision_created (2 workflows)
- code_review_debug
- cache_code_review

### code_review_published (2 workflows)
- code_review_debug
- cache_code_review

### code_review_closed (2 workflows)
- code_review_debug
- cache_code_review

### code_review_approved (1 workflow)
- code_review_debug

### code_review_approvals_overridden (1 workflow)
- code_review_debug

### code_review_comments_published (1 workflow)
- code_review_debug

### code_review_approval_revoked (1 workflow)
- code_review_debug

### genai_abuse_ingested (1 workflow)
- genai_abuse_ingestion

---

## Workflow Chaining / Cross-Event Patterns

Several workflows appear across multiple events, suggesting chaining or shared logic:

| Workflow | Triggered By Events |
|---|---|
| `process_sauron_related_items` | sauron_created, sauron_primary_item_updated, sauron_related_items_updated |
| `start_sauron_llm_workflow` | sauron_created, sauron_updated |
| `quantum_states_analysis` | sauron_assignee_updated, sauron_oncall_activity_updated, sauron_severity_updated, sauron_summary_updated, sauron_worklog_updated |
| `enrich_sauron_cve` | sauron_created, sauron_primary_item_updated, sauron_related_items_updated |
| `enrich_sauron_involved_services` | sauron_created, sauron_updated, sauron_related_items_updated |
| `chloe_pushpin` | sauron_dates_updated, sauron_severity_updated, sauron_tags_updated, sauron_worklog_updated |
| `cae_ioc_extraction` | sauron_created, sauron_oncall_activity_updated, sauron_tags_updated |
| `task_suggestions_from_runbooks` | sauron_created, sauron_oncall_activity_updated, llm_trigger |
| `action_item_ticket_sync` | actionitem_created, actionitem_assignee_updated, actionitem_dates_updated, actionitem_primary_item_updated, actionitem_state_updated, actionitem_title_updated |
| `ticket_to_sauron_synchronization` | ticket_ticket_created, ticket_tag_created, ticket_assigned_resolver_group_updated, ticket_assignee_updated, ticket_tag_removed |
| `infrastructure_closure_automation` | sauron_created, sauron_oncall_categories_updated |
| `bug_bounty_automation` | sauron_created, sauron_source_updated |
| `salt_mine_categorization` | sauron_created, sauron_updated, sauron_related_items_updated |
| `star_classification_sauron` | sauron_created, sauron_updated |
| `vapt_engagement_determination` | sauron_created, sauron_related_items_updated |
| `link_sauron_to_maps` | sauron_oncall_state_updated, sauron_related_items_updated |
| `cloudsec_pushpin_upload` | sauron_oncall_state_updated, sauron_tags_updated |
| `suggest_team_for_cve` | sauron_oncall_categories_updated, sauron_tags_updated |
| `isengard_suspicious_caller_akid_enrichment` | sauron_created, ticket_ticket_created, ticket_description_updated |
| `task_closure_by_taskification` | sauron_oncall_activity_updated, llm_trigger |
| `code_review_debug` | code_review_created, code_review_revision_created, code_review_published, code_review_closed, code_review_approved, code_review_approvals_overridden, code_review_comments_published, code_review_approval_revoked |
| `cache_code_review` | code_review_created, code_review_revision_created, code_review_published, code_review_closed |
| `tournesol_fix_tracking` | xmog_cr_produced (+ related xmog events for merged/failure) |

### Explicit Event Chaining

1. **DQE Pipeline:** `llm_trigger` → `dqe_question_generator` → (produces) `dqe_unanswered_questions` → `dqe_context_answerer` → (produces) `dqe_answers_ready` → `dqe_judge`
2. **XMOG/Tournesol Pipeline:** `xmog_cr_produced` → `tournesol_fix_tracking`, `xmog_cr_merged` → `tournesol_fix_tracking_cr_merged`, `xmog_failure` → `tournesol_fix_tracking_xmog_failure`
3. **Oracle Bot Pipeline:** `bridges_receiver_transfer_succeeded` → `oracle_bot_store_results` / `oracle_bot_process_query`
4. **Comment → Analyzer:** `comment_created/updated` → `emit_analyzer_output_updated` → (produces) `analyzer_output_updated` (currently empty)
5. **Runbook Knowledge:** `runbook_created` / `runbook_content_updated` → `update_runbook_knowledge_db`; `runbook_deleted` → `delete_runbook_knowledge_db`

---

## Notes

- No separate `workflow_registry`, `workflow_catalog`, or `WORKFLOW*` files exist in the TransductionLambda directory.
- The events.yaml is the **single source of truth** for event-to-workflow routing.
- Workflows are referenced by name (string identifiers); their implementations live elsewhere in the codebase.
- Many field-level update events (e.g., `sauron_title_updated`, `sauron_team_updated`) have empty workflow lists, meaning they are tracked but not acted upon.
