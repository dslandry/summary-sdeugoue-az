# Security Threat Family — Overview

## Summary

Eight workflows that respond to security threats across phishing, hostile accounts, IOC extraction, threat detection, noise filtering, fraud, and forensic analysis. All run on the `cloudsec` tenant. Five use Bedrock LLMs (Claude) for classification or extraction tasks.

## Workflow Architecture

```
            SECURITY THREAT RESPONSE

sauron_created
    |
    +---> phishybot_v2 (email classification: PHISHING/SPAM/LEGIT)
    +---> hostile_account (hostile AWS account enrichment)
    +---> cae_ioc_extraction (extract IOCs: IPs, domains, hashes)
    +---> cae_tdt_finder (threat detection tagging)
    +---> watchwood_filtering (noise/false positive filtering)
    |
sauron_oncall_activity_updated
    +---> cae_attribute_tagger (tag threat attributes)
    +---> cae_ioc_extraction (re-extract on activity)
    |
sauron_attachments_updated
    +---> arf_analysis_bot (analyze email attachments)
    |
fraud_notification_created
    +---> mitigate_fraud_notification (automated fraud response)
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Tag-based idempotency | All workflows check for already-processed tags before executing |
| `@lock_task` concurrency | SKIP or WAIT modes prevent duplicate parallel processing |
| LLM for classification | 5/8 workflows use Bedrock Claude for unstructured text analysis |
| Multi-trigger IOC extraction | Re-extracts on activity/field/summary changes to catch new data |
| Confidence thresholds | IOC extraction requires ≥80% AI confidence for validation |
| Structured output formats | Pydantic models enforce parseable results from LLM calls |

## Common Patterns

- **Concurrency:** `@lock_task` with `ConcurrencyMode.SKIP` or `WAIT`
- **Idempotency:** Tag-based deduplication (check if workflow tag already exists)
- **LLM usage:** phishybot_v2, cae_ioc_extraction, cae_tdt_finder, watchwood_filtering, arf_analysis_bot
- **Metrics:** All emit `workflow_action_metric` via standard instrumentation
- **Results:** All return `WorkflowResult` (Success or Skipped with reason)

## Metrics (30-day, cloudsec tenant)

| Workflow | Successes/month |
|----------|----------------|
| watchwood_filtering | 1,327,161 |
| cae_ioc_extraction | 414,926 |
| cae_attribute_tagger | 60,440 |
| hostile_account | 1,704 |
| cae_tdt_finder | 1,585 |
| mitigate_fraud_notification | 8 |
| phishybot_v2 | 0 (inactive) |

**⚠️ Observations:**
- All activity on `cloudsec` tenant only — no events on `ord`, `corpsec`, or `cirt`.
- `watchwood_filtering` dominates at ~1.3M/month (support escalation volume).
- `phishybot_v2` has zero successes — likely inactive or migrated.
- Fraud workflows show minimal activity (8 events/month).

## Event Trigger Mapping

| Event | Workflows |
|-------|-----------|
| `sauron_created` | phishybot_v2, cae_ioc_extraction, cae_tdt_finder, watchwood_filtering |
| `sauron_oncall_categories_updated` | hostile_account |
| `sauron_oncall_activity_updated` | cae_ioc_extraction |
| `sauron_custom_fields_updated` | cae_attribute_tagger, cae_ioc_extraction |
| `sauron_summary_updated` | cae_attribute_tagger, cae_ioc_extraction |
| `sauron_oncall_state_updated` | watchwood_filtering |
| `sauron_attachments_updated` | arf_analysis_bot |
| `fraud_notification_received` | mitigate_fraud_notification |

## Workflows

| Workflow | Description |
|----------|-------------|
| [`phishybot_v2`](./phishybot-v2.md) | LLM email classification (phishing/spam/legit) |
| [`hostile_account`](./hostile-account.md) | AWS resource inventory for compromised accounts |
| [`cae_ioc_extraction`](./cae-ioc-extraction.md) | IOC extraction via Claude from CAE cases |
| [`cae_tdt_finder`](./cae-tdt-finder.md) | Threat Detection Timestamp extraction |
| [`cae_attribute_tagger`](./cae-attribute-tagger.md) | Timeline attribute computation + account enrichment |
| [`watchwood_filtering`](./watchwood-filtering.md) | Support escalation behavior classification |
| [`mitigate_fraud_notification`](./mitigate-fraud-notification.md) | Failed fraud mitigation escalation |
| [`arf_analysis_bot`](./arf-analysis-bot.md) | Forensic scan analysis (ClamAV/YARA/Wolverine) |
