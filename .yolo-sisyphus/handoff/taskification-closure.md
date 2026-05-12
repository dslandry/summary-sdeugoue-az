# task_closure_by_taskification — Deep Dive

## Goal
Automatically evaluate open tasks (action items) on a Sauron issue and close/discard those that are complete or abandoned, reducing manual toil for oncall engineers.

## Triggers
1. **`sauron_oncall_activity_updated`** — fires when new oncall activity is logged on an issue.
2. **`llm_trigger`** — explicit LLM workflow invocation (e.g., from UI or orchestration).

## Core Logic Flow

### 1. Fetch Open Tasks
- Calls `get_open_tasks_for_taskification_in_sauron_format` and `…_in_taskification_format` for the given `sauron_alias`.
- Skips workflow if no open tasks exist.

### 2. Build Context for LLM
- Gathers: related tickets (human messages only), oncall activities, ontology mappings, team members, issue summary.
- Uses `sauron_context_prompt_items_producer` with cache-aware prompt builder.
- Appends a use-case-specific prompt from `get_task_closure_suggestion_prompt`.

### 3. LLM Evaluation
- Invokes Bedrock with `TASKIFICATION_MODEL` at temperature=0 (deterministic).
- Uses `ExtendedQuota` with sticky key per sauron_alias.
- Parses response into `TaskClosureSuggestion` Pydantic models (task_id, state, reason).
- Deduplicates by task_id (first wins).

### 4. Closure States & Actions
| LLM-suggested state | Action |
|---|---|
| `"Abandoned"` (COMMON_ABANDONED_STATE) | Update worklog → then **discard** the action item entirely |
| State in `closing_states` (default: `["Complete"]`) | Update state, add tag `TAG_ADDED_BY_TASKIFICATION_TASK_CLOSURE_WORKFLOW`, record assignee at closure |
| Other valid state (`Not_started`, `In_progress`) | Update state only (no closure) |

### 5. Worklog Reasoning
- Every suggestion writes a worklog entry: `**Task state assessment reasoning**\n\n{reason}`.
- If a prior worklog from this workflow exists, it **overwrites** (reuses the worklog ID) instead of appending duplicates.
- Notifications suppressed via `ADMIN_SUPPRESS_NOTIFICATIONS_MCM`.

## Tenants
Appears in at least **two tenant event lists** in `events.yaml` (alongside workflows like `quantum_states_analysis`, `fedramp_compliance_workflow`). Tenant-specific config overrides live in `config/cloudsec.py` and `config/ord.py`.

## Design Choices
| Choice | Rationale |
|---|---|
| `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` | Prevents duplicate concurrent evaluations for the same issue |
| Temperature = 0 | Deterministic, reproducible closure decisions |
| Sticky extended quota per alias | Fair rate-limit distribution across issues |
| Worklog ID reuse | Avoids spamming action item history on re-runs |
| `COMMON_ABANDONED_STATE` handled separately via `discard_action_item` | Abandoned ≠ closed; it's fully removed from active view |
| Tag on closure | Enables auditing/filtering of auto-closed tasks |
| `sauron_assignee_when_closed` custom field | Tracks who was responsible when automation closed the task |
| Failure routing → PLATFORM_SDE at SEV_2_5 | Non-critical but monitored; won't page on-call |
| Non-prod oncall activity injection | Enables integ tests with robot-generated activities |
