# tournesol_fix_tracking — CR Produced Handler

## Identity
| Field | Value |
|-------|-------|
| Workflow | `tournesol_fix_tracking` |
| Role | Handle XMOG CR produced event: link CR to Sauron, create review task |
| Trigger | `xmog_cr_produced` event |
| Forced workflow name | `tournesol` |
| Failure routing | OPRES team, SEV-3 |

## Trigger Payload
- XMOG workspace event with CR ID and workspace identifier

## Logic Flow
```
xmog_cr_produced received
  │
  ├─ Update tracking DDB table with state + CR ID
  │
  ├─ handle_cr_produced():
  │     ├─ Get tracking record → get Sauron
  │     ├─ If Sauron doesn't already have a fix:
  │     │     ├─ Write achievement message to Sauron custom thread
  │     │     ├─ Add CR as related item on Sauron
  │     │     └─ Create action item: "Review LLM fix validation results"
  │     │           (severity = min(3, sauron_severity), stage=Mitigation, teamInternal=True)
  │     └─ Emit metric: tournesol_fix_tracking.cr_produced
  │
  └─ Return
```

## Key Design Choices
- Adding CR as related item on Sauron triggers `sauron_related_items_updated` → fires `cr_validation` automatically
- Uses custom thread for Sauron communication (keeps fix tracking messages grouped)
- `TrackingRecordNotFoundError` raised if DDB record missing (data inconsistency signal)
- Suppresses notifications via `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` custom field

## Metrics (30d)
| Metric | Value |
|--------|-------|
| cloudsec succeeded | 209 |
| ord succeeded | 145 |

## Key Files
```
workflows/tournesol/fix_tracking/tasks.py
```
