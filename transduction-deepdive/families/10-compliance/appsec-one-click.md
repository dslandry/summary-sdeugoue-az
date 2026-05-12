# appsec_one_click — AppSec Outbound Ticket Quicklinks

## Identity
| Field | Value |
|-------|-------|
| Workflow | `appsec_one_click` |
| Role | Generate quicklinks for SecOps to create outbound tickets from inbound AppSec Sev2 incidents |
| Trigger | `sauron_created` |
| Model | None (deterministic) |
| Failure routing | CloudSec |

## Logic Flow
```
sauron_created
  │
  ├─ Filter: SKIP if already tagged with opres_sea_1_click
  │
  ├─ Retrieve inbound ticket from primaryItem
  │
  ├─ extract_cti_from_description()
  │     └─ Posts warning to ticket if CTI invalid
  │
  ├─ Validate CTI well-formedness
  │
  ├─ Resolve resolver group for extracted CTI
  │
  ├─ Generate pre-filled ticket creation URL
  │
  ├─ Tag Sauron case as processed (opres_sea_1_click)
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Highest-volume compliance workflow (1,587 successes/month)
- Migrated from an automated runbook to Transduction workflow
- Extracts CTI from ticket description, validates, resolves target team
- Posts warning if CTI is malformed (graceful degradation)
- Resolver group: `AWS SecOps Evaluation`

## Concurrency & Idempotency
- Tag-based: checks for `opres_sea_1_click` tag before processing
- No explicit lock

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 1,587 |
| task-failed (cloudsec) | 0 |
| Success rate | 100% ✅ |

## Tenants
- CloudSec (primary)
