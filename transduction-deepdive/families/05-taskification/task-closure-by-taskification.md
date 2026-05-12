# task_closure_by_taskification

## Goal

Evaluate open tasks on a Sauron issue and close/discard those that are complete or abandoned, reducing manual toil for oncall engineers.

## Trigger

| Event | Notes |
|-------|-------|
| `sauron_oncall_activity_updated` | New oncall activity logged |
| `llm_trigger` | Explicit invocation |

## Core Logic

```
1. Fetch open tasks     → get_open_tasks_for_taskification (skip if none)
2. Build LLM context    → Related tickets, oncall activities, ontology, team, summary
3. LLM evaluation       → TASKIFICATION_MODEL, temp=0, extended quota (sticky per alias)
4. Apply closure        → State transitions + worklog reasoning
```

**Closure states & actions:**

| LLM State | Action |
|-----------|--------|
| `Abandoned` | Update worklog → discard action item entirely |
| `Complete` (or closing_states) | Update state, add `TAG_ADDED_BY_TASKIFICATION_TASK_CLOSURE_WORKFLOW`, record assignee |
| `Not_started` / `In_progress` | Update state only (no closure) |

**Worklog behavior:** Writes reasoning entry; overwrites prior worklog from this workflow (reuses ID) to avoid duplicates.

## Tenants

Multi-tenant — appears in cloudsec and ord event lists. Tenant-specific config in `config/cloudsec.py` and `config/ord.py`.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` | Prevents duplicate concurrent evaluations |
| temperature=0 | Deterministic, reproducible closure decisions |
| Sticky extended quota per alias | Fair rate-limit distribution |
| Worklog ID reuse | Avoids spamming action item history on re-runs |
| Abandoned → discard (not close) | Abandoned ≠ closed; removed from active view |
| Tag on closure | Enables auditing of auto-closed tasks |
| `sauron_assignee_when_closed` field | Tracks who was responsible at closure time |
| Failure routing → PLATFORM_SDE SEV-2.5 | Non-critical but monitored |

## Metrics (30d)

- **cloudsec**: 210K succeeded, 49 failed (0.02%)
- **ord**: 173K succeeded, 0 failed

## Code References

- `src/transduction_lambda/workers/workflows/taskification/task_closure_by_taskification.py`
- `src/transduction_lambda/workers/workflows/taskification/consts.py`
- `configuration/events.yaml`
