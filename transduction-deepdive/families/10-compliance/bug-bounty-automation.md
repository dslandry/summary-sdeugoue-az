# bug_bounty_automation — Bug Bounty Action Item Creation

## Identity
| Field | Value |
|-------|-------|
| Workflow | `bug_bounty_automation` |
| Role | Auto-create Action Items for fix validation on Bug Bounty-sourced issues |
| Trigger | `sauron_created`, `sauron_source_updated` |
| Model | None (deterministic) |
| Failure routing | CloudSec |

## Logic Flow
```
sauron_created / sauron_source_updated
  │
  ├─ Filter: Source == "Bug Bounty"
  │     └─ SKIP if tag bug_bounty_automation already present
  │
  ├─ Search existing Action Items (deduplication check)
  │     └─ SKIP if matching AI already exists
  │
  ├─ Create Action Item:
  │     Title: [Bug Bounty] Fix Validation Required - {alias}
  │     EDD: 7 days from creation
  │     Severity: Sev3
  │     Assignee: Issue requestor
  │
  ├─ Grant read permission to Bug Bounty team (not VAPT)
  │
  ├─ Tag Sauron case (bug_bounty_automation)
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Routes to Bug Bounty team specifically (not VAPT)
- 7-day EDD with Sev3 for fix validation tracking
- Dual-trigger: fires on creation and source changes (re-evaluates)
- Deduplicates by searching existing Action Items before creating

## Concurrency & Idempotency
- `@lock_task(ConcurrencyMode.WAIT)` keyed on sauron_id
- Tag-based + Action Item search for deduplication

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-received (cloudsec) | 3,209 |
| task-succeeded | — (metrics gap) |

**Note:** High received counts but no succeeded recorded — likely metrics instrumentation gap.

## Tenants
- CloudSec (primary)
