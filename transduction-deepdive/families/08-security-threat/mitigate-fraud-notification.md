# mitigate_fraud_notification — Fraud Mitigation Escalation

## Identity
| Field | Value |
|-------|-------|
| Workflow | `mitigate_fraud_notification` |
| Role | Escalate failed fraud mitigation requests to resolver groups |
| Trigger | `fraud_notification_received` |
| Model | None (rule-based) |
| Failure routing | Fraud team |

## Logic Flow
```
fraud_notification_received event
  │
  ├─ Check status → SKIP if status ≠ FAILED
  │
  ├─ Validate audit_ticket_id exists → SKIP if missing
  │
  ├─ Build escalation message:
  │     ├─ error_type
  │     └─ error_message
  │
  ├─ Post CORRESPONDENCE comment to ticket
  │
  ├─ Update ticket:
  │     ├─ CTI
  │     ├─ severity
  │     ├─ resolver_group
  │     └─ status (per config)
  │
  ├─ Handle AccessDeniedException separately
  │
  ├─ Emit success metric
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Only processes FAILED fraud mitigation notifications
- Redirects tickets to appropriate resolver groups based on error type
- Special handling for AccessDeniedException (different escalation path)
- Rule-based (no LLM) — deterministic routing logic

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Status check prevents re-processing non-FAILED notifications

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 8 |

**Note:** Low volume reflects infrequent fraud mitigation failures.

## Tenants
- Fraud team (per `fraud_notification.tenant_name`)
