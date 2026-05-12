# Sortify & ARIMA CloudWatch Metrics

**Source:** CeleryMetrics namespace | Profile: transduction-workflows-service-prod-readonly | Region: us-east-1
**Collected:** 2026-05-11

## Discovered Tasks

| Task | Full Name |
|------|-----------|
| arima | arima |
| arima_no_ontology | arima_no_ontology |
| sortify_schedule | sortify_schedule |
| sortify_process_single_sauron | transduction_lambda.workers.workflows.sortify.utils.sortify_process_single_sauron |
| update_prioritization_score | update_prioritization_score |

## Active Tenant

Only **cloudsec** has activity for these workflows. `ord` and `corpsec` returned no datapoints.

## Successful Task Executions (cloudsec)

| Task | 30-day | 7-day | 1-day | Daily avg (30d) |
|------|--------|-------|-------|-----------------|
| update_prioritization_score | 1,515,507 | 418,114 | 61,082 | ~50,517 |
| sortify_process_single_sauron | 277,869 | 69,259 | 10,302 | ~9,262 |
| arima | 94,939 | 27,191 | 3,667 | ~3,165 |
| sortify_schedule | 722 | 170 | 24 | ~24 |
| arima_no_ontology | 0 | — | — | inactive |

## Failures (30-day, cloudsec)

| Task | Failed | Success Rate |
|------|--------|--------------|
| arima | 143 | 99.85% (143 / 95,082 total) |
| sortify_process_single_sauron | 0 | 100% |
| update_prioritization_score | 0 | 100% |
| sortify_schedule | 0 | 100% |

## Key Observations

- **update_prioritization_score** is the highest-volume workflow (~61K/day, ~50K avg over 30d)
- **sortify_process_single_sauron** is the core sortify processing task (~10K/day)
- **arima** runs ~3.6K/day with a 99.85% success rate (143 failures in 30d)
- **sortify_schedule** is a low-frequency orchestrator (~24/day)
- **arima_no_ontology** appears inactive (no datapoints in 30d)
- All activity is concentrated in the **cloudsec** tenant
