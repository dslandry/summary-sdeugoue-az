# nis2_one_click — NIS2 Incident Reporting Quicklinks

## Identity
| Field | Value |
|-------|-------|
| Workflow | `nis2_one_click` |
| Role | Generate pre-filled ticket URLs for EU NIS2 directive incident reporting |
| Trigger | `sauron_tags_updated` (activates on `NIS2` or `ROC_Escalation` tag) |
| Model | None (deterministic) |
| Failure routing | CloudSec |

## Logic Flow
```
sauron_tags_updated
  │
  ├─ Filter: tags include NIS2 or ROC_Escalation (READY_TAGS)
  │     └─ SKIP if COMPLETED_TAG already present
  │
  ├─ Extract Sauron case details (source, category, state, related items)
  │
  ├─ Build pre-filled ticket URL from OUTBOUND_TICKET_TEMPLATE
  │     └─ Placeholders for manual completion by SecOps staff
  │
  ├─ Route to ROC CTI:
  │     CTI: AWS Security Assurance/ROC-Obligations/Incident Reporting-Security
  │     Resolver group: AWS RegOps-Operations
  │     Assignee: ROC-OnCall
  │
  ├─ Post quicklink to Sauron case
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Generates quicklinks (not auto-creates tickets) for human review
- Targets EU NIS2 regulatory compliance reporting
- Routes to ROC (Regulatory Operations Center) team
- Tag-gated: only fires on NIS2/ROC_Escalation tags

## Concurrency & Idempotency
- Tag-based: checks for `COMPLETED_TAG` before processing
- No explicit lock

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 37 |
| task-received (ord/cirt) | ~10K+ |
| task-succeeded (ord/cirt) | 0 (metrics gap) |

**Note:** High received counts on ord/cirt with 0 succeeded — likely metrics instrumentation gap, not actual failures.

## Tenants
- CloudSec (primary), ord/cirt (metrics gap)
