# watchwood_filtering — Support Escalation Behavior Classification

## Identity
| Field | Value |
|-------|-------|
| Workflow | `watchwood_filtering` |
| Role | Classify AWS Support escalations as expected or unexpected behavior |
| Trigger | `sauron_created`, `sauron_oncall_state_updated` |
| Model | LLM agent (Bedrock Claude + http_request tool) |
| Failure routing | Support Security / WatchWood |

## Logic Flow
```
sauron_created / sauron_oncall_state_updated
  │
  ├─ Filter: only "Support Escalation" / "SupportSec Escalation" sources
  │     └─ SKIP if different source
  │
  ├─ Build assessment prompt (title/summary/severity)
  │
  ├─ Invoke WatchWood assessment agent:
  │     ├─ LLM reasoning
  │     └─ http_request tool (AWS docs lookup)
  │
  ├─ Classify: EXPECTED_BEHAVIOR or UNEXPECTED
  │
  ├─ Write analyzer output + custom thread
  │
  ├─ If UNEXPECTED: create action item for human review
  │
  ├─ Tag with watchwood_filtering_assessed
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Highest-volume workflow in the family (~1.3M/month)
- Agent has `http_request` tool to query AWS documentation for context
- Creates action items only for UNEXPECTED classifications (human review)
- Filters strictly on "Support Escalation" source types

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Tag-based: skips if `watchwood_filtering_assessed` already present

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 1,327,161 |

## Tenants
- Support Security / WatchWood (cloudsec)
