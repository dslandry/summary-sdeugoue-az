# CLEW Task Agent Orchestrator

## Goal
Orchestrate automated execution of Sauron action-item tasks by routing each open task to the appropriate specialist agent, respecting inter-task dependencies inferred by an LLM planner.

## Trigger
`actionitem_created` event with two entry points:
- `task_agent_orchestrator_from_action_item` — raw ActionItemTypeDef from event bus
- `task_agent_orchestrator_from_llm_trigger` — LLMWorkflowEvent (allows other workflows to kick off orchestration)

Both extract `sauron_id` and delegate to `_orchestrate`.

## Core Logic

```
Event received (sauron_id)
  → Fetch & Enrich:
      - Get incident action items (exclude Questions + non-team-internal)
      - Load prior agent answers from CLEW thread per task
      - Build TaskWithAnswers list
  → LLM Dispatch Planning (Strands Agent):
      - Model: MITRA_MODEL_ID, temperature=1, thinking budget=10,000
      - System prompt: route tasks with runbook_id → cloud_sec_tasks_agent
      - Infer inter-task dependencies from titles/summaries/stages
      - Output: TaskAgentMappingList (structured output)
        [{task_id, agent_name, can_run_now, reasoning}]
  → Dispatch:
      - For each entry where can_run_now=true:
        - Lookup agent in _AGENT_DISPATCH dict
        - Call agent_task.delay(action_item=...) (async Celery dispatch)
      - Skip tasks with unmet dependencies or unknown agents
```

## Tenants (1/25)
`cloudsec` (newer workflow, single-tenant deployment)

## Metrics (30d)
- **2,541** task-sent events (dispatch-only metric)
- Namespace: `Transduction/CLEW`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| LLM as planner, not executor | Orchestrator decides *what* to run; specialist agents do the work |
| ConcurrencyMode.SKIP | One orchestration per incident at a time; concurrent invocations dropped |
| Re-entrant design | Safe to re-trigger; closed tasks excluded, dependencies re-evaluated |
| Structured output | Pydantic models + `structured_output` for type-safe plan extraction |
| Thinking enabled (10k) | Complex dependency reasoning across multiple tasks |
| Extensible agent registry | New agent = enum value + task function + `_AGENT_DISPATCH` entry |
| Sticky quota key per sauron | Spreads Bedrock load via `extended_quota_manager` |
| Failure routing → SEV-3 | Lower severity; newer experimental workflow |

## Current Agents
| Agent | Status |
|-------|--------|
| `cloud_sec_tasks_agent` | Stub/no-op — logs and returns |

## Key Files
- `clew/task_agent_orchestrator/orchestrator.py` — entry points + dispatch loop
- `clew/task_agent_orchestrator/models.py` — Task, AgentName enum, TaskAgentMapping
- `clew/task_agent_orchestrator/prompt.py` — ORCHESTRATOR_SYSTEM_PROMPT
- `clew/task_agent_orchestrator/utils.py` — Sauron fetch, CLEW thread loading
- `clew/task_agent_orchestrator/agents/cloud_sec_tasks_agent.py` — stub agent
