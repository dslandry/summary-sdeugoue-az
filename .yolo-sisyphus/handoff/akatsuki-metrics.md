# akatsuki_analysis CloudWatch Metrics (30-day, us-east-1)

**Collected:** 2026-05-11 | **Profile:** transduction-workflows-service-prod-readonly

## CeleryMetrics — task-received (total invocations, 30d)

| Tenant | Count |
|--------|-------|
| aws-infrasec | 91,010 |
| cloudsec | 78,130 |
| cloudops-sec-sup | 45,572 |
| cloudops-resp-eng | 45,407 |
| ord | 35,828 |
| corpsec | 30,593 |
| us-adc-incident | 10,416 |
| cirt | 5,776 |
| sdo-ops | 4,053 |
| smgs-escalations | 2,291 |
| epoxy | 1,569 |
| cloudsec-china | 1,139 |
| err | 222 |
| secops-risk-corp | 60 |
| secops-risk-aws | 38 |
| **TOTAL** | **352,104** |

## CeleryMetrics — task outcomes (cloudsec only had outcome data)

| Type | Count |
|------|-------|
| task-succeeded | 14 |
| task-failed | 28 |
| task-retried | 12 |

**Note:** Only `cloudsec` tenant emitted succeeded/failed/retried metrics in the last 30 days. Other tenants have `task-received`/`task-sent`/`task-started` but no terminal-state metrics — likely the task is long-running or outcomes are tracked differently.

## Transduction/WorkflowActions (cloudsec tenant, 30d)

| Metric | Value |
|--------|-------|
| akatsuki_analysis_completed | 13 |
| akatsuki_validation_pass | 13 |
| akatsuki_validation_needs_revision | 2,089 |
| akatsuki_agent_failure | 1 |
| akatsuki_pipeline_total_time_ms (sum) | 8,251,167,371 |
| akatsuki_pipeline_total_time_ms (avg) | ~109.8s |

## Key Observations

1. **High volume:** ~352K task invocations across 15 tenants in 30 days. Top consumers: aws-infrasec, cloudsec, cloudops-sec-sup, cloudops-resp-eng.
2. **Low completion rate (cloudsec):** 78,130 received → 14 succeeded + 28 failed. Most tasks appear to not reach terminal Celery state (possibly long-running async or tracked via WorkflowActions instead).
3. **Validation loop:** 2,089 `needs_revision` vs 13 `validation_pass` suggests the workflow frequently loops through revision cycles before completing.
4. **Pipeline latency:** Average ~110s per pipeline execution.
5. **Only cloudsec has WorkflowActions metrics** — other tenants may use a different namespace or haven't been onboarded to this metric set.
