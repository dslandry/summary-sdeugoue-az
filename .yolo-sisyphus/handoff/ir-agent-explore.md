# IR Agent (`llm_ir_agent`) Deep Dive

## Goal
Automated Incident Response agent that reads tasks from Sauron issues, executes tools to complete those tasks, writes worklog entries back to Sauron, and flags tasks needing human attention.

## Trigger
- Event name: `llm_ir_agent` (listed in `events.yaml` alongside `task_closure_by_taskification` and `fedramp_compliance_workflow`)
- Input: `LLMWorkflowEvent` containing `sauron_id`, `sauron_alias`, `deduplication_id`
- Deduplication: Uses `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` + `ConcurrencyMode.SKIP` lock

## Core Logic Flow

1. **Fetch Sauron data** — `sauron_client.get_sauron(id=...)`
2. **Generate prompt** — Builds system prompt + user prompt layers:
   - Sauron context (team, ontology, ticket updates, related items)
   - Human prompt (hardcoded IR agent instructions)
   - Task summary layer (queries tasks tagged by taskification workflow)
3. **Run Strands Agent** — `Agent(system_prompt, model, tools)` with:
   - Model: `global.anthropic.claude-sonnet-4-5-20250929-v1:0` (temperature=0)
   - Structured output: `IRAgentOutput` (summary + worklog_entries)
   - Max iterations: 10 (defined but not explicitly passed — strands default)
4. **Post-processing**:
   - For each worklog entry → `sauron_client.update_action_item(id=task_id, worklog=...)`
   - Sets `need_a_human=true` on tasks NOT processed by the agent
   - Posts agent summary as bot oncall activity comment

## Tools Available (8 total)

| Tool | Description |
|------|-------------|
| `call_cloudhound` | Creates/reuses CloudHound case, adds entities for log analysis |
| `enrich_with_polymer` | Enriches AWS_ACCOUNT, IP_ADDRESS, ACCESS_KEY, S3_BUCKET via Polymer API |
| `add_comment_on_ticket` | Posts a comment to a ticket thread (WORKLOG thread) |
| `query_cloudwatch_logs` | Runs CloudWatch Insights queries with polling (max 30 attempts) |
| `query_cloudwatch_metrics` | Fetches CloudWatch metric statistics (get_metric_statistics) |
| `list_cloudwatch_metric_dimensions` | Lists available dimensions for a namespace/metric |
| `get_code_from_gitfarm` | Retrieves source file content from GitFarm via Polymer |
| `create_code_fix_for_issue` | Submits automated code fix via Xmog/Ironhide (Tournesol) — creates CR for review |

## Tenant Configuration (config.py)

Tools are gated per tenant+stage:

| Tenant | Stage | Enabled Tools |
|--------|-------|---------------|
| `ord` | `prod` | `get_code_from_gitfarm`, `create_code_fix_for_issue` |
| `cloudsec` | `beta` | `call_cloudhound`, `enrich_with_polymer` |

If no tools are enabled for a tenant/stage, agent execution is skipped entirely.

## Tenants Using the Workflow
- **cloudsec** — confirmed in Hydra test config (`transductionWorkflowsCloudResponse.json`) with `llm_ir_agent` in workflows list
- **ord** — has tool config in `config.py` for prod stage

## Structured Output Model (`IRAgentOutput`)

```python
class IRAgentOutput(BaseModel):
    summary: str                           # Agent's analysis summary
    worklog_entries: list[WorklogEntryOutput]  # One per tool executed
```

Each `WorklogEntryOutput` contains: `task_id`, `action_id`, `tool_name`, `status`, `reasoning`, `parameters`, `result`, `error_message`, `sauron_alias`, `sauron_id`.

## Design Choices

1. **Strands Agent framework** — Uses `strands` library with `BedrockModel` for tool-use orchestration
2. **Class-based tools** — `IRAgentTools` class holds Sauron context; methods decorated with `@tool`
3. **Per-tenant tool gating** — Only exposes tools relevant to each tenant/stage (defense in depth)
4. **Task-centric design** — Agent must reference `task_id` in every tool call; validates against actual action items
5. **Worklog-driven audit trail** — Every tool execution produces a worklog entry written back to Sauron
6. **Human-in-the-loop flag** — Unprocessed tasks get `need_a_human=true` custom field
7. **Idempotency guards** — `TOURNESOL_FIX_CREATION_ATTEMPTED_TAG` prevents duplicate fix submissions; CloudHound reuses existing case IDs
8. **Structured output** — Forces LLM to produce parseable `IRAgentOutput` via Pydantic model
9. **Failure routing** — SEV-3 to PLATFORM_SDE builder team on failure
10. **Concurrency control** — `ConcurrencyMode.SKIP` prevents parallel runs on same dedup ID

## File Layout

```
agents/
├── __init__.py
├── config.py              # Tenant tool gating (TENANT_TOOL_CONFIG)
├── ir_agent.py            # Workflow entry point, prompt generation, agent orchestration
├── ir_agent_models.py     # IRAgentOutput, WorklogEntryOutput, ToolExecutionStatus
└── ir_agent_tools.py      # IRAgentTools class with all @tool methods
```
