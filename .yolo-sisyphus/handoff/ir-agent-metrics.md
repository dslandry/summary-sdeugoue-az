# llm_ir_agent CloudWatch Metrics (30-day, us-east-1)

**Collected:** 2026-05-11 | **Namespace:** CeleryMetrics | **Task:** `llm_ir_agent`

## Task Invocations (task-sent, 30d)

| Tenant | Count |
|--------|-------|
| aws-infrasec | 227,895 |
| ord | 99,981 |
| cloudsec | 94,648 |
| cloudops-sec-sup | 55,052 |
| cloudops-resp-eng | 49,898 |
| corpsec | 39,795 |
| us-adc-incident | 12,972 |
| cirt | 7,106 |
| sdo-ops | 4,604 |
| smgs-escalations | 2,773 |
| epoxy | 1,738 |
| cloudsec-china | 1,471 |
| err | 248 |
| secops-risk-corp | 60 |
| secops-risk-aws | 40 |
| **TOTAL** | **598,281** |

## Task Outcomes (30d) — Only `ord` has succeeded/retried/failed data

| Type | Count |
|------|-------|
| task-succeeded | 84,189 |
| task-retried | 12,237 |
| task-failed | 3,608 |
| **Total (sent)** | **99,981** |

**ord success rate:** 84.2% (84,189 / 99,981 sent)

## Notes

- Only the `ord` tenant has `task-succeeded`, `task-retried`, and `task-failed` metrics emitted in the last 30 days. Other tenants only show `task-sent`, `task-received`, and `task-started`.
- The `Transduction/WorkflowActions` namespace has `llm_ir_agent` metric listed but returned no datapoints for the 30-day window.
- `aws-infrasec` is the highest-volume tenant by invocations (227,895 tasks sent).
