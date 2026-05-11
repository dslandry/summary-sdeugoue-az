# All TransductionLambda Workflows

Generated: 2026-05-11

**Total: 161 workflow decorator usages** (138 @workflow + 23 @scheduled_workflow)
**Unique workflow functions: ~120** (some share forced_workflow_name)

Base path: `/home/sdeugoue/workplace/Transduction/src/TransductionLambda/src/transduction_lambda/workers/`

---

## @workflow Decorated Functions (97)

| # | Workflow Name | Function | File |
|---|---|---|---|
| 1 | `dummy` | `dummy` | `monitoring/tasks.py:26` |
| 2 | `oracle_bot_process_query` | `process_query_entry` | `workflows/oracle_bot/process_query.py:31` |
| 3 | `oracle_bot_receive_query` | `receive_query_entry` | `workflows/oracle_bot/receive_query.py:190` |
| 4 | `oracle_bot_store_results` | `store_results_entry` | `workflows/oracle_bot/store_results.py:21` |
| 5 | `WORKFLOW_NAME` (triage_assignment_sync) | `triage_assignment_sync` | `workflows/triage_assignment_sync/triage_assignment_sync_workflow.py:141` |
| 6 | `llm_q_and_a` | `llm_q_and_a` | `workflows/llm/q_and_a/llm_q_and_a_workflow.py:68` |
| 7 | `llm_q_and_a_attribute_processing` | `trigger_attribute_processing_if_needed` | `workflows/llm/q_and_a/llm_q_and_a_workflow.py:227` |
| 8 | `start_sauron_llm_workflow` | `start_sauron_llm_workflow` | `workflows/llm/start_sauron_llm_workflow.py:18` |
| 9 | `categorize_action_items_llm_workflow` | `categorize_action_items_llm_workflow` | `workflows/llm/categorize_action_items_llm_workflow.py:26` |
| 10 | `execute_llm_summary` | `execute_llm_summary_workflow` | `workflows/llm/execute_llm_summary_workflow.py:16` |
| 11 | `start_sauron_actionitems_llm_workflow` | `start_sauron_actionitems_llm_workflow` | `workflows/llm/start_sauron_actionitems_llm_workflow.py:17` |
| 12 | `start_outbound_ticket_llm_workflow` | `start_outbound_ticket_llm_workflow` | `workflows/llm/start_outbound_ticket_llm_workflow.py:19` |
| 13 | `start_sauron_comments_llm_workflow` | `start_sauron_comments_llm_workflow` | `workflows/llm/start_sauron_comments_llm_workflow.py:18` |
| 14 | `llm_summary` | `llm_summary` | `workflows/llm/summary/llm_summary_workflow.py:86` |
| 15 | `llm_summary_persona` | `llm_summary_persona` | `workflows/llm/summary/llm_summary_workflow.py:127` |
| 16 | `autoclose_sev3` | `autoclose_sev3` | `workflows/autoclose/autoclose_sev3.py:32` |
| 17 | `ticket_enrichment` | `ticket_enrichment` | `workflows/ticket_enrichment/ticket_enrichment.py:18` |
| 18 | `WORKFLOW_NAME` (regsci_tagging) | `regsci_tagging` | `workflows/regsci/regsci_tagging_workflow.py:27` |
| 19 | `post_outbound_tickets_to_incoming` | `post_outbound_tickets_to_incoming` | `workflows/post_outbound_tickets_to_incoming/post_outbound_tickets_to_incoming.py:219` |
| 20 | `update_prioritization_score` | `update_prioritization_score` | `workflows/sortify/events.py:30` |
| 21 | `cae_attribute_tagger` | `cae_attribute_tagger` | `workflows/cae_attribute_tagger/cae_attribute_tagger.py:66` |
| 22 | `REPROBOT_WORKFLOW_NAME` (reprobot) | `reprobot_workflow` | `workflows/reprobot/reprobot_workflow.py:469` |
| 23 | `execute_reprobot` | `execute_reprobot_workflow` | `workflows/reprobot/execute_reprobot_workflow.py:24` |
| 24 | `process_sauron_related_items` | `process_sauron_related_items_workflow` | `workflows/sauron_related_item/process_related_items_workflow.py:28` |
| 25 | `embargo_date_notification` | `embargo_date_notification` | `workflows/embargo/embargo_date_notification.py:43` |
| 26 | `embargo_lift_notification` | `embargo_lift_notification` | `workflows/embargo/embargo_lift_notification.py:33` |
| 27 | `link_pace_to_sauron` | `link_pace_to_sauron` | `workflows/maps/link_pace_to_sauron.py:21` |
| 28 | `link_maps_to_sauron` | `link_maps_to_sauron` | `workflows/maps/link_maps_to_sauron.py:61` |
| 29 | `WORKFLOW_NAME` (link_sauron_to_maps) | `link_sauron_to_maps` | `workflows/maps/link_sauron_to_maps.py:23` |
| 30 | `improve_action_item_wording_from_api_call` | `improve_action_item_wording_from_api_call` | `workflows/improve_action_item_wording/workflow.py:32` |
| 31 | `WORKFLOW_NAME` (improve_action_item_wording) | `improve_action_item_wording` | `workflows/improve_action_item_wording/workflow.py:44` |
| 32 | `cae_ioc_extraction` | `cae_ioc_extraction_workflow` | `workflows/cae_ioc_extraction/cae_ioc_extraction_workflow.py:117` |
| 33 | `vapt_engagement_determination` | `vapt_engagement_determination` | `workflows/vapt_determination/vapt_determination_workflow.py:56` |
| 34 | `WORKFLOW_NAME` (extract_action_items_from_ticket_description) | `extract_action_items_from_ticket_description` | `workflows/extract_action_items/extract_action_items_from_ticket_description.py:109` |
| 35 | `extract_action_items_from_comments` | `extract_action_items_from_comments` | `workflows/extract_action_items/workflow.py:41` |
| 36 | `WORKFLOW_NAME` (hostile_account) | `hostile_account` | `workflows/hostile_account/hostile_account_workflow.py:87` |
| 37 | `watchwood_filtering` | `watchwood_filtering_workflow` | `workflows/watchwood/watchwood_filtering.py:187` |
| 38 | `tag_based_workflows_dispatcher` | `tag_based_workflows_dispatcher` | `workflows/tag_based_workflows/framework.py:40` |
| 39 | `WORKFLOW_NAME` (open_s3_bucket_enrichment) | `open_s3_bucket_enrichment` | `workflows/open_s3_bucket_enrichment/open_s3_bucket_enrichment_workflow.py:36` |
| 40 | `hollow_detector_single_analysis` | `hollow_detector_single_analysis` | `workflows/hollow_detector/hollow_detector_workflow.py:48` |
| 41 | `hollow_detector_reanalysis` | `hollow_detector_reanalysis` | `workflows/hollow_detector/hollow_detector_workflow.py:79` |
| 42 | `star_classification_sauron` | `star_classification_sauron` | `workflows/star/star_classification.py:25` |
| 43 | `star_classification_outbound` | `star_classification_outbound` | `workflows/star/star_classification.py:58` |
| 44 | `clear_flagging_reason_on_unflag` | `clear_flagging_reason_on_unflag` | `workflows/autoflags/clear_flagging_reason_on_unflag.py:35` |
| 45 | `flag_unmitigated_asem_findings` | `flag_unmitigated_asem_findings` | `workflows/autoflags/flag_unmitigated_asem_findings.py:36` |
| 46 | `flag_unresolved_appsec_handovers` | `flag_unresolved_appsec_handovers` | `workflows/autoflags/flag_unresolved_handovers.py:39` |
| 47 | `pending_requests_from_service_team` | `pending_requests_from_service_team` | `workflows/pending_requests_from_service_team/workflow.py:34` |
| 48 | `enrich_reporter_director` | `enrich_reporter_director` | `workflows/employee/enrich_reporter_director.py:19` |
| 49 | `tag_synchronization_sauron` | `tag_synchronization_from_sauron_create` | `workflows/tag_synchronization/tag_synchronization.py:16` |
| 50 | `cloudsec_pushpin_upload` | `cloudsec_pushpin_upload` | `workflows/cloudsec_pushpin_upload/cloudsec_pushpin_upload_workflow.py:43` |
| 51 | `WORKFLOW_NAME` (wrong_team_redirection) | `wrong_team_redirection` | `workflows/wrong_team_redirection/wrong_team_redirection_workflow.py:76` |
| 52 | `llm_ir_agent` | `ir_agent` | `workflows/agents/ir_agent.py:154` |
| 53 | `mitra_triage` | `mitra_triage` | `workflows/mitra/mitra_triage.py:64` |
| 54 | `mitra_triage_question` | `mitra_triage_question` | `workflows/mitra/mitra_triage.py:106` |
| 55 | `warm_comment_index_cache` | `warm_comment_index_cache` | `workflows/custom_thread_cache/warm_comment_cache.py:19` |
| 56 | `categorize_finding` | `categorize_finding` | `workflows/categorize_finding/categorize_finding.py:126` |
| 57 | `WORKFLOW_NAME` (transduction_oncall_companion) | `transduction_oncall_companion` | `workflows/transduction_oncall_companion/oncall_companion.py:135` |
| 58 | `WORKFLOW_NAME` (arima) | `arima` | `workflows/arima/tasks.py:181` |
| 59 | `{WORKFLOW_NAME}_no_ontology` (arima_no_ontology) | `arima_no_ontology` | `workflows/arima/tasks.py:214` |
| 60 | `salt_mine_categorization` | `salt_mine_categorization` | `workflows/salt_mine_categorization/salt_mine_categorization_workflow.py:27` |
| 61 | `cloudhound_ticket_ingestion` | `cloudhound_ticket_ingestion` | `workflows/cloudhound/ticket_ingestion.py:186` |
| 62 | `cloudhound_outbound_ticket_ingestion` | `cloudhound_outbound_ticket_ingestion` | `workflows/cloudhound/ticket_ingestion.py:241` |
| 63 | `appsec_one_click` | `appsec_one_click` | `workflows/appsec_one_click/tasks.py:38` |
| 64 | `clew_investigation_plan` | `clew_investigation_plan` | `workflows/clew_investigation_plan/investigation_plan_workflow.py:138` |
| 65 | `detect_risked_downgraded_ticket` | `detect_risked_downgraded_ticket` | `workflows/downgrade/detect_downgraded_ticket.py:22` |
| 66 | `quantum_states_analysis_from_create_action_item` | `quantum_states_analysis_from_create_action_item` | `workflows/quantum_states/quantum_states_analysis.py:96` |
| 67 | `quantum_states_analysis_from_update_action_item` | `quantum_states_analysis_from_update_action_item` | `workflows/quantum_states/quantum_states_analysis.py:108` |
| 68 | `quantum_states_analysis` | `quantum_states_analysis` | `workflows/quantum_states/quantum_states_analysis.py:121` |
| 69 | `cr_validation` | `cr_validation` | `workflows/fix_validation/cr_validation.py:272` |
| 70 | `cr_in_ticket_validation` | `cr_in_ticket_validation` | `workflows/fix_validation/cr_in_ticket_validation/workflow.py:110` |
| 71 | `fedramp_compliance_workflow` | `fedramp_compliance_workflow` | `workflows/compliance/fedramp.py:26` |
| 72 | `maps_prioritization` | `prioritize_maps_request` | `workflows/maps_prioritization/maps_prioritization_workflow.py:64` |
| 73 | `maps_prioritization_on_schedule` | `prioritize_on_schedule` | `workflows/maps_prioritization/maps_prioritization_workflow.py:146` |
| 74 | `handshake_track_flagging` | `handshake_track_flagging` | `workflows/handshake_flagging/handshake_flagging_workflow.py:106` |
| 75 | `handshake_update_flagging_reason` | `handshake_update_flagging_reason` | `workflows/handshake_flagging/handshake_flagging_workflow.py:139` |
| 76 | `sev2_downgrade_assessment` | `sev2_downgrade_assessment` | `workflows/sev2_downgrade/sev2_downgrade_automation.py:53` |
| 77 | `WORKFLOW_NAME` (tuxedo_categoriser) | `tuxedo_categoriser` | `workflows/tuxedo_categoriser/tuxedo_categoriser.py:47` |
| 78 | `cloudsec_action_item_help` | `cloudsec_action_item_help` | `workflows/cloudsec_action_item_help/cloudsec_action_item_help.py:43` |
| 79 | `triage_sauron_issue` | `triage_sauron_issue` | `workflows/triage_sauron_issue/triage_sauron_issue.py:65` |
| 80 | `mitigate_fraud_notification` | `mitigate_fraud_notification` | `workflows/fraud/mitigate_fraud_notification.py:38` |
| 81 | `update_sauron_issue_ontology` | `update_sauron_issue_ontology` | `workflows/sauron_ontology/mapping_update.py:19` |
| 82 | `cae_tdt_finder` | `cae_tdt_finder` | `workflows/cae_tdt_finder/cae_tdt_finder.py:87` |
| 83 | `tag_based_notification` | `tag_based_notification_workflow` | `workflows/tag_based_notification/tag_based_notification.py:46` |
| 84 | `WORKFLOW_NAME` (smgs_esc_update_responsible_time_zone) | `smgs_esc_update_responsible_time_zone` | `workflows/smgs_esc/smgs_esc_update_responsible_time_zone/responsible_zone_automation.py:226` |
| 85 | `WORKFLOW_NAME` (smgs_esc_auto_tcorp_comment) | `smgs_esc_auto_tcorp_comment` | `workflows/smgs_esc/smgs_esc_auto_tcorp_comment/auto_tcorp_comment.py:182` |
| 86 | `adc_impact_assessment_workflow` | `adc_impact_assessment_workflow` | `workflows/adc_impact/adc_impact_assessment.py:14` |
| 87 | `oncall_activity` | `oncall_activity` | `workflows/oncall_activity/oncall_activity_workflow.py:50` |
| 88 | `bug_bounty_automation` | `bug_bounty_automation` | `workflows/bug_bounty/bug_bounty_automation.py:63` |
| 89 | `bug_bounty_tag_source_updater` | `bug_bounty_tag_source_updater` | `workflows/bug_bounty/bug_bounty_tag_handler.py:30` |
| 90 | `issue_redirect_suggestion` | `issue_redirect_suggestion` | `workflows/issue_redirect_suggestion/workflow.py:21` |
| 91 | `infrastructure_closure_automation` | `infrastructure_closure_automation` | `workflows/infrastructure_closure/infrastructure_closure_automation.py:58` |
| 92 | `isengard_suspicious_caller_akid_enrichment` | `isengard_suspicious_caller_akid_enrichment` | `workflows/isengard_suspicious_caller/akid_enrichment.py:144` |
| 93 | `emit_analyzer_output_updated` | `emit_analyzer_output_updated` | `workflows/analyzer_notification/workflow.py:13` |
| 94 | `secops_risk_handoff_handle_ticket` | `secops_risk_handoff_handle_ticket` | `workflows/secops_risk_handoff/secops_risk_handoff_handle_ticket.py:31` |
| 95 | `secops_risk_handoff_action_item_tagging` | `secops_risk_handoff_action_item` | `workflows/secops_risk_handoff/secops_risk_handoff_handle_action_item_tagging.py:68` |
| 96 | `secops_risk_handoff_handle_sauron_creation` | `secops_risk_handoff_handle_sauron_creation` | `workflows/secops_risk_handoff/secops_risk_handoff_handle_sauron_creation.py:34` |
| 97 | `WORKFLOW_NAME` (bot_oncall_activity) | `bot_oncall_activity` | `workflows/bot_oncall_activity/bot_oncall_activity.py:27` |
| 98 | `cache_code_review` | `cache_code_review` | `workflows/cache_code_review/cache_code_review.py:9` |
| 99 | `WORKFLOW_NAME` (tournesol_issue_introduction) | `tournesol_issue_introduction` | `workflows/tournesol/issue_introduction/tasks.py:127` |
| 100 | `WORKFLOW_NAME` (tournesol_fix_tracking_1) | `tournesol_fix_tracking` | `workflows/tournesol/fix_tracking/tasks.py:44` |
| 101 | `WORKFLOW_NAME` (tournesol_fix_tracking_2) | `tournesol_fix_tracking_2` | `workflows/tournesol/fix_tracking/tasks.py:69` |
| 102 | `WORKFLOW_NAME` (tournesol_fix_tracking_3) | `tournesol_fix_tracking_3` | `workflows/tournesol/fix_tracking/tasks.py:93` |
| 103 | `WORKFLOW_NAME` (delete_runbook_knowledge_db) | `delete_runbook_knowledge_db` | `workflows/runbook_knowledge/delete_runbook_knowledge_db.py:16` |
| 104 | `WORKFLOW_NAME` (update_runbook_knowledge_db) | `update_runbook_knowledge_db` | `workflows/runbook_knowledge/update_runbook_knowledge_db.py:23` |
| 105 | `WORKFLOW_NAME` (privatize_related_tickets) | `privatize_related_tickets` | `workflows/privatize_related_tickets/privatize_related_tickets.py:51` |
| 106 | `code_review_debug` | `code_review_debug` | `workflows/code_review_debug/code_review_debug.py:15` |
| 107 | `WORKFLOW_NAME` (asem_source_category_detection) | `asem_source_category_detection` | `workflows/asem_automation/asem_source_category_detection.py:463` |
| 108 | `asem_ticket_aws_resource_enrichment` | `asem_ticket_aws_resource_enrichment` | `workflows/asem_automation/asem_automation_workflow.py:38` |
| 109 | `WORKFLOW_NAME` (ticket_to_sauron_synchronization) | `ticket_to_sauron_synchronization` | `workflows/ticket_to_sauron_synchronization/ticket_to_sauron_synchronization.py:18` |
| 110 | `WORKFLOW_NAME` (task_suggestions_from_runbooks) | `task_suggestions_from_runbooks` | `workflows/taskification/task_suggestions_from_runbooks.py:54` |
| 111 | `WORKFLOW_NAME` (task_closure) | `task_closure` | `workflows/taskification/task_closure.py:50` |
| 112 | `WORKFLOW_NAME` (prioritize_tasks) | `prioritize_tasks` | `workflows/taskification/prioritize_tasks.py:84` |
| 113 | `enrich_sauron_cve` | `enrich_sauron_cve` | `workflows/cve/enrich_sauron_cve.py:57` |
| 114 | `broadcast_cve_update_to_saurons` | `broadcast_cve_update_to_saurons` | `workflows/cve/broadcast_cve_update_to_saurons.py:25` |
| 115 | `suggest_team_for_cve` | `suggest_team_for_cve` | `workflows/cve/suggest_team_for_cve.py:45` |
| 116 | `WORKFLOW_NAME` (phishybot_v2) | `phishybot_v2` | `workflows/phishybot_v2/phishybot_v2.py:55` |
| 117 | `WORKFLOW_NAME` (clew_staleness_checker) | `clew_staleness_checker` | `workflows/clew_staleness_checker/clew_staleness_checker.py:37` |
| 118 | `WORKFLOW_NAME` (clew_task_agent_1) | `clew_task_agent_orchestrator` | `workflows/clew/task_agent_orchestrator/orchestrator.py:130` |
| 119 | `WORKFLOW_NAME` (clew_task_agent_2) | `clew_task_agent_orchestrator_2` | `workflows/clew/task_agent_orchestrator/orchestrator.py:146` |
| 120 | `WORKFLOW_NAME` (automated_quality_review) | `automated_quality_review` | `workflows/automated_quality_review/automated_quality_review_workflow.py:64` |
| 121 | `tasks_from_leadership_note` | `tasks_from_leadership_note` | `workflows/tasks_from_leadership_note/workflow.py:24` |
| 122 | `WORKFLOW_NAME` (arf_analysis_bot) | `arf_analysis_bot` | `workflows/arf_analysis_bot/arf_analysis_bot.py:150` |
| 123 | `nis2_one_click` | `nis2_one_click` | `workflows/nis2_one_click/tasks.py:184` |
| 124 | `add_permissions_from_tags` | `add_permissions_from_tags` | `workflows/add_permissions/add_permissions_unified.py:153` |
| 125 | `add_permissions_from_categories` | `add_permissions_from_categories` | `workflows/add_permissions/add_permissions_unified.py:184` |
| 126 | `add_permissions_on_close` | `add_permissions_on_close` | `workflows/add_permissions/add_permissions_unified.py:215` |
| 127 | `add_permissions_from_related_items` | `add_permissions_from_related_items` | `workflows/add_permissions/add_permissions_unified.py:250` |
| 128 | `WORKFLOW_NAME` (enrich_involved_services) | `enrich_involved_services` | `workflows/involved_services/enrich_involved_services.py:50` |
| 129 | `WORKFLOW_NAME` (action_item_ticket_sync) | `action_item_ticket_sync` | `workflows/action_item_ticket_sync/action_item_ticket_sync.py:54` |
| 130 | `WORKFLOW_NAME` (dqe_context_answerer) | `dqe_context_answerer` | `workflows/dqe/context_answerer/workflow.py:176` |
| 131 | `WORKFLOW_NAME` (dqe_question_generator) | `dqe_question_generator` | `workflows/dqe/question_generator/workflow.py:120` |
| 132 | `WORKFLOW_NAME` (dqe_judge) | `dqe_judge` | `workflows/dqe/judge/workflow.py:120` |
| 133 | `WORKFLOW_NAME` (dqe_triage_decision) | `dqe_triage_decision` | `workflows/dqe/triage_decision/workflow.py:154` |
| 134 | `WORKFLOW_NAME` (chloe_pushpin_ioc_extraction) | `chloe_pushpin_ioc_extraction` | `workflows/chloe_pushpin/ioc_extraction_workflow.py:75` |
| 135 | `WORKFLOW_NAME` (chloe_comment_handler) | `chloe_comment_handler` | `workflows/chloe_pushpin/chloe_comment_handler.py:37` |
| 136 | `akatsuki_analysis` | `akatsuki_analysis` | `workflows/akatsuki/akatsuki_orchestrator.py:61` |
| 137 | `WORKFLOW_NAME` (genai_abuse_ingestion) | `genai_abuse_ingestion` | `workflows/genai_abuse/genai_abuse_ingestion.py:97` |
| 138 | `category_automation_securityinbox` | `category_automation_securityinbox` | `workflows/category_automation_securityinbox/category_automation_securityinbox.py:49` |

---

## @scheduled_workflow Decorated Functions (23)

| # | Workflow Name | Function | File |
|---|---|---|---|
| 1 | `close_team_saurons` | `close_team_saurons` | `monitoring/sauron_management.py:174` |
| 2 | `ticket_permission_checker` | `ticket_permission_checker` | `workflows/llm/ticket_permission_checker_scheduler.py:14` |
| 3 | `gatekeeper_of_mordor` | `gatekeeper_of_mordor` | `workflows/gatekeeper_of_mordor/tasks.py:27` |
| 4 | `cloudsec_mirador_exceptions` | `process_pending_mirador_exceptions` | `workflows/mirador/process_pending_exceptions.py:24` |
| 5 | `sortify_schedule` | `sortify_schedule` | `workflows/sortify/schedule.py:19` |
| 6 | `REPROBOT_EXECUTION_SCHEDULE_NAME` | `reprobot_execution_schedule` | `workflows/reprobot/schedule.py:20` |
| 7 | `embargo_early_alert` | `embargo_early_alert` | `workflows/embargo/embargo_early_alert.py:41` |
| 8 | `embargo_notify_lifts` | `embargo_notify_lifts` | `workflows/embargo/embargo_notify_lifts.py:25` |
| 9 | `embargo_compliance_check` | `embargo_compliance_check` | `workflows/embargo/embargo_compliance_check.py:48` |
| 10 | `hollow_detector_schedule` | `hollow_detector_schedule` | `workflows/hollow_detector/schedule.py:27` |
| 11 | `WORKFLOW_NAME` (docs_wiki_update) | `docs_wiki_update_all` | `workflows/doc_wiki_update/docs_wiki_update.py:239` |
| 12 | `daily_ticket_announcement_scheduler` | `daily_ticket_announcement_scheduler` | `workflows/daily_ticket_announcement/tasks.py:41` |
| 13 | `WORKFLOW_NAME` (docs_generator) | `doc_generator_all_workflows` | `workflows/docs_generator/docs_generator.py:192` |
| 14 | `send_downgrader_report` | `send_downgrader_report` | `workflows/downgrade/send_downgrader_report.py:30` |
| 15 | `cleanup_reesaclated_downgraded_ticket_history` | `cleanup_reesaclated_downgraded_ticket_history` | `workflows/downgrade/cleanup_reesaclated_downgraded_ticket_history.py:17` |
| 16 | `reescalated_risked_downgraded_ticket` | `reescalated_risked_downgraded_ticket` | `workflows/downgrade/reescalate_downgraded_ticket.py:44` |
| 17 | `maps_prioritization_schedule` | `maps_prioritization_schedule` | `workflows/maps_prioritization/schedule.py:16` |
| 18 | `PIPELINE_TRACKER_WORKFLOW_NAME` | `pipeline_tracker_schedule` | `workflows/pipeline_cr_tracker/schedule.py:20` |
| 19 | `paragram_notifier` | `paragram_notifier` | `workflows/paragram_notifier/paragram_notifier_workflow.py:219` |
| 20 | `auto_update_oncall_activity` | `auto_update_oncall_activity` | `workflows/oncall_activity/auto_update_oncall_activity.py:17` |
| 21 | `WORKFLOW_NAME` (move_checked_in_ticket_to_pending) | `move_checked_in_ticket_to_pending` | `workflows/move_checked_in_ticket_to_pending/workflow.py:60` |
| 22 | `WORKFLOW_NAME` (tournesol_fix_creation) | `tournesol_fix_creation` | `workflows/tournesol/fix_creation/tasks.py:241` |
| 23 | `WORKFLOW_NAME` (automated_quality_review_schedule) | `automated_quality_review_schedule` | `workflows/automated_quality_review/schedule.py` |

---

## Summary

- **Total @workflow**: 138 decorator usages (97 actual workflow functions + multiline decorators)
- **Total @scheduled_workflow**: 23 scheduled workflow functions
- **Grand Total**: ~120 unique workflow functions (some share forced_workflow_name)
- **Unique forced_workflow_names**: ~85 (multiple functions can map to same workflow via forced_workflow_name)
