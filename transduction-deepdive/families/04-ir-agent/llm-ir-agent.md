# llm_ir_agent — Autonomous IR Investigation Agent

## Identity
| Field | Value |
|-------|-------|
| Workflow | `llm_ir_agent` |
| Role | Autonomous agent that executes IR investigation tasks using tools |
| Trigger | `llm_ir_agent` event (`LLMWorkflowEvent`) |
| Model | `global.anthropic.claude-sonnet-4-5-20250929-v1:0` (temperature=0) |
| Failure routing | `PLATFORM_SDE`, `SEV_3` |

## Trigger Payload
- `sauron_id` — incident identifier
- `sauron_alias` — human-readable alias
- `deduplication_id` — concurrency key (SKIP mode)

## Logic Flow
```
LLMWorkflowEvent received
  │
  ├─ Fetch Sauron data (context, team, ontology, updates)
  │
  ├─ Query Taskification tasks (tagged action items)
  │
  ├─ Build prompt layers:
  │     ├─ System: IR agent instructions
  │     ├─ User: Sauron context + task summary
  │     └─ Tools: gated by tenant/stage config
  │
  ├─ Run Strands Agent → IRAgentOutput
  │     ├─ summary: str
  │     └─ worklog_entries: list[WorklogEntryOutput]
  │
  ├─ Post-processing:
  │     ├─ Write worklog to each processed action item
  │     ├─ Set need_a_human=true on unprocessed tasks
  │     └─ Post summary as bot oncall activity comment
  │
  └─ Return
```

## Structured Output

```python
class IRAgentOutput(BaseModel):
    summary: str
    worklog_entries: list[WorklogEntryOutput]

class WorklogEntryOutput(BaseModel):
    task_id: str
    action_id: str
    tool_name: str
    status: ToolExecutionStatus
    reasoning: str
    parameters: dict
    result: str
    error_message: str | None
```

## Tools (8 total, tenant-gated)

| Tool | Purpose |
|------|---------|
| `call_cloudhound` | Create/reuse CloudHound case for log analysis |
| `enrich_with_polymer` | Enrich AWS_ACCOUNT, IP, ACCESS_KEY, S3_BUCKET |
| `add_comment_on_ticket` | Post findings to ticket worklog thread |
| `query_cloudwatch_logs` | Run CW Insights queries (max 30 poll attempts) |
| `query_cloudwatch_metrics` | Fetch metric statistics |
| `list_cloudwatch_metric_dimensions` | Discover available dimensions |
| `get_code_from_gitfarm` | Retrieve source file content |
| `create_code_fix_for_issue` | Submit auto-fix CR via Xmog/Ironhide |

## Concurrency & Idempotency
- `ConcurrencyMode.SKIP` — prevents parallel runs on same dedup ID
- `TOURNESOL_FIX_CREATION_ATTEMPTED_TAG` — prevents duplicate code fix submissions
- CloudHound reuses existing case IDs

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-sent (all tenants) | 598,281 |
| ord: succeeded | 84,189 (84.2%) |
| ord: retried | 12,237 |
| ord: failed | 3,608 |

## Key Files
```
agents/
├── config.py              # Tenant tool gating (TENANT_TOOL_CONFIG)
├── ir_agent.py            # Workflow entry, prompt generation, orchestration
├── ir_agent_models.py     # IRAgentOutput, WorklogEntryOutput
└── ir_agent_tools.py      # IRAgentTools class with @tool methods
```
