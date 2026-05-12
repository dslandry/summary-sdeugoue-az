# clew_task_agent_orchestrator — Deep Dive

## Goal
Orchestrate automated execution of Sauron action-item tasks for CloudSec security incidents by routing each open task to the appropriate specialist agent, respecting inter-task dependencies.

## Trigger
- **Event:** `actionitem_created` (defined in `events.yaml`)
- **Entry points:**
  - `task_agent_orchestrator_from_action_item` — receives raw `ActionItemTypeDef` from the event bus.
  - `task_agent_orchestrator_from_llm_trigger` — receives an `LLMWorkflowEvent` (allows other LLM workflows to kick off orchestration).
- Both entry points extract `sauron_id` and delegate to `_orchestrate`.

## Core Logic

### 1. Fetch & Enrich Tasks
1. Call Sauron API to get the incident's action items (filters out Questions and non-team-internal items).
2. For each task, load prior agent answers from the **CLEW thread** (custom comment thread named `"CLEW"` on the action item).
3. Build `TaskWithAnswers` list (task metadata + historical answers).

### 2. LLM-Based Dispatch Planning
- Uses **Strands Agent** with Bedrock model (`MITRA_MODEL_ID`, temperature=1, thinking budget 10 000 tokens).
- System prompt instructs the LLM to:
  - Route tasks with a `runbook_id` → `cloud_sec_tasks_agent`.
  - Infer inter-task dependencies from titles/summaries/stages.
  - Mark `can_run_now=true/false` per task.
- Output: `TaskAgentMappingList` (structured output via `agent.structured_output`).

### 3. Dispatch
- Iterates the plan; for each entry where `can_run_now=true`:
  - Looks up the agent task in `_AGENT_DISPATCH` dict.
  - Calls `agent_task.delay(action_item=...)` (async Celery-style dispatch).
- Skips tasks that can't run yet or have unknown agents.

## Agent Types (current)
| AgentName | Implementation | Status |
|-----------|---------------|--------|
| `cloud_sec_tasks_agent` | `agents/cloud_sec_tasks_agent.py` | **Stub / no-op** — logs and returns |

## Dependency Handling
- Entirely LLM-inferred from task metadata (title, summary, stage, closed status).
- No explicit dependency graph stored; the orchestrator re-evaluates on every invocation.
- Tasks whose dependencies are still open get `can_run_now=false` and are skipped.

## Concurrency & Deduplication
- `@lock_task(ConcurrencyMode.SKIP)` keyed on `sauron_id` — only one orchestration per incident at a time; concurrent invocations are dropped.
- LLM trigger variant adds `deduplication_window_seconds` (default window) to avoid rapid re-fires.

## Tenants / CDK Config
- Registered as `CLEW_TASK_AGENT_ORCHESTRATOR` in `TransductionWorkflowsCDK/lib/config/workflows.ts`.
- No tenant-specific overrides found (single-tenant deployment under OpRes/CloudSec).

## Design Choices
1. **LLM as planner, not executor** — the orchestrator only decides *what* to run; specialist agents do the work.
2. **Structured output** — uses Pydantic models + `structured_output` for type-safe plan extraction.
3. **Re-entrant** — safe to re-trigger; closed tasks are excluded, dependency analysis is re-run each time.
4. **Extensible agent registry** — adding a new agent = add enum value + task function + entry in `_AGENT_DISPATCH`.
5. **Thinking enabled** — 10k-token thinking budget for complex dependency reasoning.
6. **Quota management** — uses `extended_quota_manager` with sticky key per sauron to spread Bedrock load.
7. **Failure routing** — SEV-3 to OpRes builder team on failure.

## File Map
```
clew/task_agent_orchestrator/
├── orchestrator.py   — entry points, agent construction, dispatch loop
├── models.py         — Task, TaskWithAnswers, AgentName enum, TaskAgentMapping
├── prompt.py         — ORCHESTRATOR_SYSTEM_PROMPT (routing + dependency rules)
├── utils.py          — Sauron fetch, CLEW thread answer loading, enrichment
└── agents/
    └── cloud_sec_tasks_agent.py  — stub agent (no-op)
```
