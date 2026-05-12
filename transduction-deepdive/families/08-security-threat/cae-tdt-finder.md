# cae_tdt_finder — Threat Detection Timestamp Extraction

## Identity
| Field | Value |
|-------|-------|
| Workflow | `cae_tdt_finder` |
| Role | Identify Threat Detection Timestamp (TDT) from CAE ticket content |
| Trigger | `sauron_created` |
| Model | Bedrock Claude |
| Failure routing | CAE/CloudSec |

## Logic Flow
```
sauron_created event
  │
  ├─ Validate ticket creator is known CAE system (ASEM/Agora)
  │   OR title matches known patterns → SKIP if neither
  │
  ├─ Fetch primary ticket content
  │
  ├─ Invoke Bedrock with TDT extraction prompt
  │
  ├─ Parse ISO 8601 timestamp from response
  │     └─ Returns "NOT_FOUND" if no timestamp exists
  │
  ├─ Write TDT to Sauron worklog entry
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Validates ticket origin (ASEM/Agora systems or known title patterns)
- Extracts structured ISO 8601 timestamps from unstructured text
- Gracefully handles missing timestamps with "NOT_FOUND" result
- TDT feeds into `cae_attribute_tagger` for timeline computation

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Tag-based deduplication

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 1,585 |

## Tenants
- CAE/CloudSec
