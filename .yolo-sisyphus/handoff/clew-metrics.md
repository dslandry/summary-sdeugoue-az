# Clew Family Workflow CloudWatch Metrics

**Collected:** 2026-05-11T17:49 UTC
**Region:** us-east-1
**Profile:** transduction-workflows-service-prod-readonly

## Summary Table

| Workflow | 1 Day | 7 Days | 30 Days | Source |
|----------|------:|-------:|--------:|--------|
| dqe_question_generator | 116 | 1,043 | 3,209 | Transduction/WorkflowActions |
| dqe_context_answerer | 7,756 | 38,988 | 176,461 | Transduction/WorkflowActions |
| mitra_triage | 7,840 | 38,698 | 182,012 | CeleryMetrics (task-succeeded) |
| mitra_triage_question | 968 | 13,442 | 62,493 | Transduction/WorkflowActions (metric: mitra_triage) |
| dqe_judge | 65,468 | 438,298 | 1,620,905 | Transduction/WorkflowActions |
| dqe_triage_decision | 0 | 0 | 0 | NO METRICS FOUND |
| clew_investigation_plan | 79 | 348 | 1,131 | Transduction/WorkflowActions |
| clew_task_agent_orchestrator | 174 | 1,173 | 2,541 | CeleryMetrics (task-sent) |
| clew_staleness_checker | 37 | 476 | 1,877 | CeleryMetrics (task-succeeded) |
| llm_summary | 75,037 | 507,814 | 929,332 | Transduction/WorkflowActions |
| llm_summary_persona | 43,491 | 312,392 | 561,723 | Transduction/WorkflowActions |
| llm_q_and_a | 13,155 | 61,361 | 562,491 | Transduction/WorkflowActions (metric: LLMQ&AWorkflowQuestionsProcessed) |
| start_sauron_llm_workflow | 122,358 | 746,080 | 3,592,368 | CeleryMetrics (task-succeeded) |

## Notes

### Metric Discovery Details

- **Namespace `Transduction/WorkflowActions`**: Metric names ARE the workflow names (not "WorkflowInvocation"). Each metric has dimensions: `Tenant` + `Workflow`. Querying with only `Workflow` dimension returns 0; both dimensions are required. Results above are aggregated across all tenants.

- **Namespace `CeleryMetrics`**: Uses metric `celery_events_total` with dimensions: `Tenant`, `task`, `type`. Used for workflows not found in Transduction/WorkflowActions.

### Workflows with No Metrics
- **dqe_triage_decision**: No metrics found in either `Transduction/WorkflowActions` or `CeleryMetrics` namespaces. May not be deployed yet or uses a different name.

### Metric Name Quirks
- **mitra_triage_question**: In Transduction/WorkflowActions, the metric name is `mitra_triage` (not `mitra_triage_question`), but the Workflow dimension value is `mitra_triage_question`.
- **llm_q_and_a**: Uses custom metric names `LLMQ&AWorkflowQuestionsProcessed` and `LLMQ&AWorkflowAttributesProcessed` (not the workflow name itself). The QuestionsProcessed count is reported above.
- **clew_task_agent_orchestrator**: Only `task-sent` events found (no `task-succeeded`), suggesting tasks may be queued but not completing, or succeeded events use a different dimension.

### Tenants Observed (Transduction/WorkflowActions)
secops-risk-aws, cloudsec-china, secops-risk-corp, ord, cloudops-resp-eng, us-adc-incident, cloudops-sec-sup, corpsec, cloudsec, sdo-ops, cirt, smgs-escalations, aws-infrasec

### Top Workflows by 30-Day Volume
1. start_sauron_llm_workflow: 3,592,368
2. dqe_judge: 1,620,905
3. llm_summary: 929,332
4. llm_q_and_a: 562,491
5. llm_summary_persona: 561,723
6. mitra_triage: 182,012
7. dqe_context_answerer: 176,461
8. mitra_triage_question: 62,493
9. dqe_question_generator: 3,209
10. clew_task_agent_orchestrator: 2,541
11. clew_staleness_checker: 1,877
12. clew_investigation_plan: 1,131
13. dqe_triage_decision: 0
