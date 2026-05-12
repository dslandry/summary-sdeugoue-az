# cae_attribute_tagger — Timeline Attribute Computation

## Identity
| Field | Value |
|-------|-------|
| Workflow | `cae_attribute_tagger` |
| Role | Compute CAE timeline attributes and enrich with account data |
| Trigger | `sauron_custom_fields_updated`, `sauron_summary_updated` |
| Model | None (computation-driven) |
| Failure routing | CAE/CloudSec |

## Logic Flow
```
sauron_custom_fields_updated / sauron_summary_updated
  │
  ├─ Validate AWS_CloudSec_CAE tag → SKIP if missing
  │
  ├─ Extract timestamps from custom fields:
  │     cae_rcet, cae_iat, cae_tdt
  │
  ├─ Derive computed attributes:
  │     ├─ AET (Analyst Engagement Time)
  │     └─ TDTA (TDT Accuracy)
  │
  ├─ Enrich with account data (up to 10 accounts):
  │     ├─ affected_env
  │     ├─ primary_owner
  │     ├─ org
  │     └─ is_smgs
  │
  ├─ Write all attributes to Sauron custom fields
  │
  └─ Return WorkflowResult.Success
```

## Timeline Attributes
| Attribute | Description |
|-----------|-------------|
| RCET | Report Creation/Event Time |
| IAT | Initial Assessment Time |
| TDT | Threat Detection Timestamp (from `cae_tdt_finder`) |
| AET | Analyst Engagement Time (derived) |
| TDTA | TDT Accuracy (derived) |

## Key Behavior
- Triggered by field/summary updates (downstream of `cae_tdt_finder`)
- Enriches up to 10 AWS accounts per ticket
- Writes computed attributes back to Sauron custom fields

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Tag-based deduplication via `AWS_CloudSec_CAE` validation

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 60,440 |

## Tenants
- CAE/CloudSec
