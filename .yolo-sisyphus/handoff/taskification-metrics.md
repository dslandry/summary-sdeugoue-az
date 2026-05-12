# Taskification CloudWatch Metrics (30-day, collected 2026-05-11)

Profile: `transduction-workflows-service-prod-readonly` | Region: `us-east-1`

## Found Celery Tasks (CeleryMetrics namespace)

24 taskification-related tasks discovered.

## CeleryMetrics — Succeeded/Failed (30d sum)

| Task | cloudsec succeeded | cloudsec failed | ord succeeded | ord failed |
|------|-------------------|----------------|---------------|------------|
| delete_runbook_knowledge_db | 0 | 0 | 0 | 0 |
| extract_action_items_from_comments | 0 | 0 | 0 | 0 |
| extract_action_items_from_ticket_description | 0 | 0 | 0 | 0 |
| prioritize_tasks | 1,514,866 | 0 | 368,795 | 0 |
| task_closure_by_taskification | 210,442 | 49 | 173,154 | 0 |
| task_suggestions_from_runbooks | 107,186 | 0 | 164,746 | 0 |
| tasks_from_leadership_note | 2,164 | 2 | 0 | 0 |
| ...runbook_knowledge.utils.sync_knowledge_base | 24 | 0 | 0 | 0 |
| ...evaluate_task_creation._get_suggestion_decisions | 1,864 | 0 | 1,912 | 0 |
| ...evaluate_task_creation._process_suggestion_decisions | 1,864 | 0 | 1,912 | 0 |
| ...evaluate_task_creation._save_to_audit_ddb | 1,864 | 0 | 1,912 | 0 |
| ...evaluate_task_creation._update_task_worklog_with_reasoning | 3,226 | 1 | 1,501 | 1 |
| ...evaluate_task_creation.evaluate_task_creation | 12,280 | 0 | 126,749 | 0 |
| ...prioritize_tasks._get_always_prioritized_tasks | 32,969 | 0 | 1,156 | 0 |
| ...prioritize_tasks._get_prioritized_tasks | 32,989 | 0 | 1,158 | 0 |
| ...prioritize_tasks._prioritize_tasks | 33,047 | 0 | 1,327 | 0 |
| ...prioritize_tasks._tag_always_prioritized_tasks | 32,969 | 0 | 1,156 | 0 |
| ...prioritize_tasks._tag_new_prioritized_tasks | 32,964 | 54 | 1,156 | 3 |
| ...prioritize_tasks._update_prioritized_tasks | 32,996 | 0 | 1,158 | 0 |
| ...prioritize_tasks.prioritize_tasks_direct_call | 2,018 | 0 | 445 | 0 |
| ...task_suggestions_from_runbooks.extract_issue_main_keywords | 7,074 | 20 | 110,186 | 12 |
| ...task_suggestions_from_runbooks.generate_task_suggestions_from_runbooks | 7,051 | 0 | 110,319 | 0 |
| ...task_suggestions_from_runbooks.map_sauron_to_runbooks | 7,039 | 35 | 110,192 | 1 |
| update_runbook_knowledge_db | 24 | 0 | 0 | 0 |

## Transduction/WorkflowActions Namespace (30d)

| Metric | cloudsec | ord |
|--------|----------|-----|
| task_suggestions_from_runbooks | No data | No data |
| prioritize_tasks | No data | No data |
| task_closure_by_taskification | No data | No data |
| extract_action_items_from_comments | No data | No data |

> Note: The Transduction/WorkflowActions namespace returned no datapoints for any metric/tenant combination with the specified dimensions (Tenant + Workflow).

## Summary

- **Top volume tasks (cloudsec):** `prioritize_tasks` (1.51M), `task_closure_by_taskification` (210K), `task_suggestions_from_runbooks` (107K)
- **Top volume tasks (ord):** `prioritize_tasks` (369K), `task_closure_by_taskification` (173K), `task_suggestions_from_runbooks` (165K)
- **Failure rates are extremely low** — highest is `_tag_new_prioritized_tasks` at 54 failures / 32,964 successes (0.16%) on cloudsec
- **tasks_from_leadership_note** only active on cloudsec (2,164 succeeded, 2 failed)
- **evaluate_task_creation** shows high volume on ord (126K) vs cloudsec (12K)
- **Transduction/WorkflowActions** namespace had no data with the queried dimensions
