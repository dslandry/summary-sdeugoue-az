# tournesol_fix_tracking_xmog_failure — XMOG Failure Handler

## Identity
| Field | Value |
|-------|-------|
| Workflow | `tournesol_fix_tracking_xmog_failure` |
| Role | Handle XMOG failure event: post failure to Sauron, deprecate workspace |
| Trigger | `xmog_failure` event |
| Forced workflow name | `tournesol` |
| Failure routing | OPRES team, SEV-3 |

## Trigger Payload
- XMOG workspace event with failure details and workspace identifier

## Logic Flow
```
xmog_failure received
  │
  ├─ Update tracking DDB table with failure state
  │
  ├─ Deprecate XMOG workspace (clean up resources)
  │
  ├─ handle_xmog_permanent_failure():
  │     ├─ Get SecureTrace record for context
  │     ├─ Write failure message to Sauron custom thread
  │     └─ If no SecureTrace record → assume handled by ir_agent
  │
  ├─ Emit metric: tournesol_fix_tracking.no_cr_produced
  │
  └─ Return
```

## Key Design Choices
- Always deprecates workspace on terminal states to clean up XMOG resources
- Posts failure context to Sauron custom thread for visibility
- Gracefully handles missing SecureTrace records (assumes ir_agent path)
- `TrackingRecordNotFoundError` raised if DDB record missing

## Metrics (30d)
| Metric | Value |
|--------|-------|
| cloudsec succeeded | 64 |
| ord succeeded | 0 |

## Key Files
```
workflows/tournesol/fix_tracking/tasks.py
```
