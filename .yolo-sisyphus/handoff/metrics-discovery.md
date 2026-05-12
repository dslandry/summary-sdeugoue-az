# CloudWatch Metrics Discovery — Transduction Workflows

**Account:** transduction-workflows-service-prod-readonly  
**Region:** us-east-1  
**Date:** 2026-05-11

---

## All Transduction-Related Namespaces (23 found, all recently active)

| Namespace | Metric Count | Key Dimensions |
|-----------|-------------|----------------|
| `CeleryMetrics` | 7,949 | Tenant, task, type |
| `Transduction` | 4 | Tenant, Workflow |
| `Transduction/ActionItemCache` | — | — |
| `Transduction/Bedrock` | — | — |
| `TransductionBedrockUsage` | — | — |
| `Transduction/Celery` | 51 | (none) |
| `Transduction/CLEW` | — | — |
| `Transduction/Concurrency` | 134 | Tenant, Workflow |
| `Transduction/CustomThreadCache` | — | — |
| `Transduction/DowngradedTicket` | — | — |
| `Transduction/EmployeeHierarchyEnrichment` | — | — |
| `Transduction/EpoxyEngage` | — | — |
| `Transduction/ExtractActionItems` | — | — |
| `Transduction/FailureHandling` | — | — |
| `Transduction/LLMSummary` | — | — |
| `Transduction/OncallActivity` | — | — |
| `Transduction/PipelinesApi` | — | — |
| `Transduction/Platform` | 2,641 | Tenant, Workflow, event_source, ingest_origin |
| `Transduction/Polymer` | — | — |
| `Transduction/Sauron` | — | — |
| `Transduction/SDK` | — | — |
| `Transduction/Slack` | — | — |
| `Transduction/Tickety` | — | — |
| `Transduction/WorkflowActions` | 353 | Tenant, Workflow |
| `TransductionWorkflows/Deduplication` | — | Tenant, Workflow |

---

## Key Namespace Details

### `Transduction/WorkflowActions` (353 metrics)

**Dimensions:** `Tenant`, `Workflow`

**Unique Metric Names (135+):**
- action_item_ticket_sync
- akatsuki_agent_failure / akatsuki_analysis_completed / akatsuki_pipeline_total_time_ms
- appsec_quicklink_generated
- ArimaAssessmentSuccess / ArimaAssessmentValidationError
- asem_automation / asem_source_category_detection
- cae_attribute_tagger / cae_ioc_extraction / cae_tdt_finder
- categorize_action_items_llm_workflow
- clew_investigation_plan
- close_tasks / create_tasks / discard_tasks
- cut_ticket
- DetectDowngradedTicket / DowngradedReportSent / ReescalateDowngradedTicket
- dqe_context_answerer / dqe_judge / dqe_question_generator
- drift_detected / drift_fix_failed / drift_flagged / drift_resolved / no_drift_detected
- embargo_compliance_check / EmbargoFlagSauron / EmbargoUpdateSauronPriority
- execute_reprobot
- FixValidationCrApproved / FixValidationCrNotApproved / FixValidationFailure / FixValidationTaskCreated
- gatekeeper_analysis_completed
- identify_team_to_engage
- invoke_automated_runbook
- level_of_effort_calculation / level_of_effort_first_calculation
- LLMQ&AWorkflowAttributesProcessed / LLMQ&AWorkflowQuestionsProcessed
- llm_summary / llm_summary_persona
- maps_prioritized / link_sauron_to_maps
- mitra_triage
- oncall_activity
- operational_health_score_calculation / operational_health_score_first_calculation
- pipeline_cr_tracker_success / pipeline_cr_tracker_failure_*
- prioritization_score_calculation / prioritization_score_first_calculation
- ReproBot-CodeGenerated / ReproBot-CodeGenerationTimeMs / ReproBot-DeploymentCompleted / ReproBot-ExecutionCompleted / ReproBot-FeasibilityCompleted / ReproBot-PipelineError / ReproBot-TestPlanGenerated / ReproBot-TimeToCodeGenFromSauronCreationMs
- salt_mine_categorization / salt_mine_outbound_ticket_processing / salt_mine_resolver_group_added
- sauron_analyzed / SauronClosed / SauronIssueTriaged / SauronLLMWorkflowActionItemProcessed / SauronUpdateSuccess
- send_slack_notification
- sev2_downgrade_approve / sev2_downgrade_assessment / sev2_downgrade_deny / sev2_downgrade_review
- SIMIssueAssigneeTriaged / SIMIssueSeverityUpdated / SIMIssueTagTriaged / SIMIssueWorklogTriaged
- star_classification
- started / success / SuccessfulExecution
- SyncFromSIMToSauron
- tournesol_fix_creation.* / tournesol_fix_tracking.* / tournesol_issue_introduction
- transduction_oncall_companion
- update_action_item_attribute / update_issue_attribute
- watchwood_filtering / watchwood_filtering.expected_behavior / watchwood_filtering.unexpected_behavior
- wrong_team_redirection.* (redirect, notify, validate, etc.)

---

### `Transduction/Platform` (2,641 metrics)

**Dimensions:** `Tenant`, `Workflow`, `event_source`, `ingest_origin`

**Unique Metric Names:**
- `CodeReviewNotTracked`
- `IngestionDuration`
- `IngestionStartToWorkflowStartDuration`
- `IngestionToWorkflowStartDuration`
- `RateLimiter-IncrementUsage-time`
- `TransductionIngestions`

---

### `Transduction/Concurrency` (134 metrics)

**Dimensions:** `Tenant`, `Workflow`

**Unique Metric Names:**
- `LockAcquiredAfterWait`
- `LockRedisError`
- `LockReleaseTime`
- `LockSkipped`
- `LockWaiterSkipped`

---

### `CeleryMetrics` (7,949 metrics)

**Dimensions:** `Tenant`, `task`, `type`

**Unique Metric Names:**
- `celery_events_total`

---

### `Transduction/Celery` (51 metrics)

**Dimensions:** (none)

**Unique Metric Names:**
- `AppConfigFailure-{tenant}` (per-tenant)
- `SoftShutdownAbsence-{tenant}`
- `JsonFormatterFailure-{tenant}`

---

### `TransductionWorkflows/Deduplication`

**Dimensions:** `Tenant`, `Workflow`

**Unique Metric Names:**
- `DeduplicationCount`

---

### `Transduction` (root namespace, 4 metrics)

**Dimensions:** `Tenant`, `Workflow`

**Unique Metric Names:**
- `CeleryRetryTicketCreationFailure`

---

## AWS Managed Namespaces (relevant)

### `AWS/ECS` (filtered: ServiceName=corpsec-worker-service)
- `CPUUtilization`
- `MemoryUtilization`

### Other AWS namespaces in account
AWS/ApiGateway, AWS/DynamoDB, AWS/EC2, AWS/ECS, AWS/ElastiCache, AWS/Events, AWS/Lambda, AWS/Logs, AWS/RDS, AWS/S3, AWS/SNS, AWS/SQS, AWS/States, ECS/ContainerInsights, LambdaInsights

---

## Summary

- **Primary workflow metrics:** `Transduction/WorkflowActions` (135+ unique action metrics, dimensioned by Tenant+Workflow)
- **Platform/ingestion metrics:** `Transduction/Platform` (ingestion durations, rate limiting)
- **Celery task metrics:** `CeleryMetrics` (7,949 time-series for celery_events_total by task+type)
- **Concurrency/locking:** `Transduction/Concurrency` (lock acquisition, skips, errors)
- **Deduplication:** `TransductionWorkflows/Deduplication`
- **Common dimensions:** `Tenant` and `Workflow` are the primary dimensions across all custom namespaces
