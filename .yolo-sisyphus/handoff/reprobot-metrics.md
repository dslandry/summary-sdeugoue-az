# Reprobot CloudWatch Metrics Report

**Collected:** 2026-05-11T18:03 UTC  
**Profile:** transduction-workflows-service-prod-readonly  
**Region:** us-east-1

---

## 1. Transduction/WorkflowActions Namespace

**Dimensions filter:** `Workflow=reprobot`

**list-metrics result:** Empty (`[]`) — no metrics found with just the Workflow dimension.

### Per-Tenant Stats (30d, metric=reprobot, Workflow=reprobot)

| Tenant   | 30-day Sum |
|----------|-----------|
| cloudsec | No data   |
| ord      | No data   |
| corpsec  | No data   |

> The namespace exists (text output returned "reprobot") but no datapoints in the last 30 days.

---

## 2. CeleryMetrics Namespace — Reprobot Tasks Discovered

Tasks containing "reprobot":
- `execute_reprobot`
- `reprobot_test_plan`
- `transduction_lambda.workers.workflows.reprobot.reprobot_workflow.reprobot_code_generation`
- `transduction_lambda.workers.workflows.reprobot.reprobot_workflow.reprobot_execute_code`

---

## 3. CeleryMetrics Stats (Tenant=cloudsec)

### execute_reprobot

| Period | Succeeded | Failed | Success Rate |
|--------|-----------|--------|--------------|
| 30-day | 49        | 3      | 94.2%        |
| 7-day  | 26        | 1      | 96.3%        |

### reprobot_test_plan

| Period | Succeeded   | Failed | Success Rate |
|--------|-------------|--------|--------------|
| 30-day | 189,481*    | 0      | 100%         |
| 7-day  | 52,232      | 0      | 100%         |

*30-day total = 189,462 + 19 (two datapoints spanning the period boundary)

### reprobot_code_generation

| Period | Succeeded | Failed | Success Rate |
|--------|-----------|--------|--------------|
| 30-day | 569       | 1      | 99.8%        |
| 7-day  | 206       | 0      | 100%         |

### reprobot_execute_code

| Period | Succeeded | Failed | Success Rate |
|--------|-----------|--------|--------------|
| 30-day | 411       | 2      | 99.5%        |
| 7-day  | 220       | 1      | 99.5%        |

---

## Summary

| Task | 30d Total | 30d Fail Rate | 7d Total | 7d Fail Rate |
|------|-----------|---------------|----------|--------------|
| execute_reprobot | 52 | 5.8% | 27 | 3.7% |
| reprobot_test_plan | 189,481 | 0% | 52,232 | 0% |
| reprobot_code_generation | 570 | 0.2% | 206 | 0% |
| reprobot_execute_code | 413 | 0.5% | 221 | 0.5% |

**Overall health:** Reprobot workflows are healthy. `reprobot_test_plan` is the highest-volume task (~52K/week). Failure rates are very low across all tasks (<6% worst case on the low-volume `execute_reprobot` task).
