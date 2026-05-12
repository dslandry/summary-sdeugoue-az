# tournesol_fix_tracking_cr_merged — CR Merged Handler

## Identity
| Field | Value |
|-------|-------|
| Workflow | `tournesol_fix_tracking_cr_merged` |
| Role | Handle XMOG CR merged event: update tracking, deprecate workspace |
| Trigger | `xmog_cr_merged` event |
| Forced workflow name | `tournesol` |
| Failure routing | OPRES team, SEV-3 |

## Trigger Payload
- XMOG workspace event with CR ID and workspace identifier

## Logic Flow
```
xmog_cr_merged received
  │
  ├─ Update tracking DDB table with state + CR ID
  │
  ├─ Deprecate XMOG workspace (clean up resources)
  │
  ├─ Emit metric: tournesol_fix_tracking.cr_merged
  │
  └─ Return
```

## Key Design Choices
- Always deprecates workspace on terminal states to clean up XMOG resources
- Minimal logic — merge is a success terminal state, no Sauron updates needed
- Tracking table update provides audit trail of workspace lifecycle

## Metrics (30d)
| Metric | Value |
|--------|-------|
| Included in tournesol_fix_tracking totals | (event-driven, low volume) |

## Key Files
```
workflows/tournesol/fix_tracking/tasks.py
```
