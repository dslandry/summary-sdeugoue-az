# Tournesol & Fix Validation CloudWatch Metrics (30-day)

**Collected:** 2026-05-11T18:23 UTC  
**Profile:** transduction-workflows-service-prod-readonly | **Region:** us-east-1

## Discovered Celery Tasks (CeleryMetrics namespace)

1. cr_in_ticket_validation
2. cr_validation
3. fix_validation_pipeline_tracker
4. ingest_xmog
5. tournesol_fix_creation
6. tournesol_fix_tracking
7. tournesol_fix_tracking_xmog_failure
8. tournesol_issue_introduction
9. tournesol_issue_introduction_poller
10. tournesol_issue_introduction_update_saurons_with_secure_trace_results

## CeleryMetrics — celery_events_total (task-succeeded, 30d Sum)

| Task | cloudsec | ord |
|------|----------|-----|
| cr_in_ticket_validation | 0 (metric exists, no datapoints) | 0 (metric exists, no datapoints) |
| cr_validation | 0 (metric exists, no datapoints) | **685.0** |
| fix_validation_pipeline_tracker | **201.0** | **199.0** |
| ingest_xmog | **1,594.0** | **9,429.0** |
| tournesol_fix_creation | **390.0** | 0 (metric exists, no datapoints) |
| tournesol_fix_tracking | **209.0** | **145.0** |
| tournesol_fix_tracking_xmog_failure | **64.0** | 0 (metric exists, no datapoints) |
| tournesol_issue_introduction | **47,440.0** (47434 + 6) | **58,947.0** (58945 + 2) |
| tournesol_issue_introduction_poller | **2,882.0** | 0 (metric exists, no datapoints) |
| tournesol_issue_introduction_update_saurons_with_secure_trace_results | **121.0** | 0 (metric exists, no datapoints) |

## Transduction/WorkflowActions namespace (30d Sum)

All 5 metrics exist for both tenants but returned **no datapoints** in the 30-day window:

| Metric | cloudsec | ord |
|--------|----------|-----|
| tournesol_issue_introduction | no data | no data |
| tournesol_fix_creation | no data | no data |
| tournesol_fix_tracking | no data | no data |
| cr_validation | no data | no data |
| cr_in_ticket_validation | no data | no data |

## Key Observations

- **tournesol_issue_introduction** is the highest-volume task (~47K cloudsec, ~59K ord in 30d)
- **ingest_xmog** is second highest (~1.6K cloudsec, ~9.4K ord)
- **cr_validation** only has data for ord tenant (685 successes)
- **tournesol_fix_creation** only has data for cloudsec (390 successes)
- **Transduction/WorkflowActions** namespace metrics exist but have no recent datapoints — may indicate these are emitted with different dimensions or the workflow action emission was disabled/changed
- Several tasks show activity only on one tenant, suggesting tenant-specific workflow configurations
