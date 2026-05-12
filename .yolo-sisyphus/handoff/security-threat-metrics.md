# Security Threat Workflow Metrics (30-day)

**Source:** CloudWatch `CeleryMetrics` namespace  
**Profile:** transduction-workflows-service-prod-readonly | us-east-1  
**Period:** 2026-04-11 → 2026-05-11

## Task Successes (task-succeeded events, 30d sum)

| Task | Tenant | Count |
|------|--------|-------|
| watchwood_filtering | cloudsec | 1,327,161 |
| cae_ioc_extraction | cloudsec | 414,926 |
| cae_attribute_tagger | cloudsec | 60,440 |
| hostile_account | cloudsec | 1,704 |
| cae_tdt_finder | cloudsec | 1,585 |
| ingest_fraud | cloudsec | 8 |
| mitigate_fraud_notification | cloudsec | 8 |
| phishybot_v2 | (none) | 0 |

## Observations

- **All activity concentrated on `cloudsec` tenant** — no task-succeeded events found for `ord`, `corpsec`, or `cirt` tenants across any of these tasks.
- **watchwood_filtering** is the highest-volume workflow (~1.3M successes/month).
- **cae_ioc_extraction** is second at ~415K/month.
- **phishybot_v2** has metric dimensions registered (14 tenants) but zero task-succeeded events in the last 30 days — may be inactive or using a different event type.
- **Fraud workflows** (ingest_fraud, mitigate_fraud_notification) show minimal activity (8 each).

## Tasks Discovered

```
cae_attribute_tagger
cae_ioc_extraction
cae_tdt_finder
hostile_account
ingest_fraud
mitigate_fraud_notification
phishybot_v2
watchwood_filtering
```
