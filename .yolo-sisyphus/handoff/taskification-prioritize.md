# prioritize_tasks Workflow — Deep Dive

## Goal
Automatically re-prioritize open action items (tasks) for a Sauron issue whenever the assignee changes, using LLM-based reasoning that accounts for the assignee's timezone and current operational shift.

## Trigger
- **Event**: `sauron_updated` (defined in `events.yaml`)
- **Guard**: Only proceeds if the audit trail change is `set.assignee`
- **Skip conditions**: assignee is `nobody`, `integtest`, or absent

## Core Logic (Celery chain pipeline)

### 1. Deduplication (prod only)
Uses `DeduplicationManager` to coalesce rapid assignee changes. If already scheduled, skips; otherwise schedules with a countdown delay.

### 2. Context Gathering (`_prioritize_tasks`)
- Fetches team name + engineers via `get_sauron_team_name_and_engineers`
- Retrieves ticket updates (descriptions, human messages in prod)
- Resolves assignee's country → timezone via Polymer employee lookup + `pycountry` + `pytz`
- Determines **current shift** (UTC-hour buckets):
  - `SYD` 01:00–07:00 UTC
  - `DUB` 07:00–13:00 UTC
  - `IAD` 13:00–19:00 UTC
  - `SEA` 19:00–01:00 UTC
- Fetches all open tasks in taskification format
- Builds a rich LLM prompt including: issue stage, assignee context, ontology, oncall activities, related items, summary

### 3. LLM Prioritization (`_get_prioritized_tasks`)
- Invokes **Claude Sonnet 4.6** (`TASKIFICATION_MODEL`) with `temperature=0`
- Uses `ExtendedQuota` with sticky key per sauron_alias
- Parses response into `PrioritizedTask` Pydantic models (task_id, priority, reason)
- Validates that suggested task IDs exist in the open task set

### 4. Tag Management (`_update_prioritized_tasks` chain)
1. **Bulk remove** `PRIORITIZED_TASK_TAG` from all previously-prioritized tasks on the issue
2. **Wait** for bulk update completion (`check_bulk_update_status`)
3. **Tag new** LLM-prioritized tasks with tag + custom fields (`priority`, `prioritization_reason`)
4. **Always-prioritized tasks**: finds tasks tagged with `WATCHWOOD_WORKFLOW_TAG` and force-tags them at priority 10
5. Truncates reason to 1024 chars (`SAURON_CTA_MAX_LENGTH`) if exceeded

## Tenants
- Registered globally via `events.yaml` under `sauron_updated` — applies to **all tenants** that process sauron updates (no per-tenant gating visible in config)
- Uses `self.tenant.team_id` and `self.tenant.name` at runtime for team-scoped operations

## Key Design Choices

| Choice | Rationale |
|--------|-----------|
| Deduplication with countdown | Prevents LLM spam on rapid reassignment flips |
| Shift-based context | Helps LLM understand operational urgency relative to global rotation |
| Assignee timezone in prompt | Enables time-sensitive prioritization (e.g., EOD deadlines) |
| Bulk remove → re-tag pattern | Ensures stale priorities are cleared atomically before new ones applied |
| Always-prioritized (Watchwood) | Certain task types (security findings) must never be deprioritized |
| temperature=0 | Deterministic prioritization for consistency |
| Celery chains | Async pipeline with ordered dependencies; allows retries per step |
| 900s time_limit | Generous timeout for LLM + bulk update latency |
| SEV-2.5 failure routing | Platform SDE team owns failures |
| `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` | Suppresses user notifications for automated tag changes |

## File Locations
- **Workflow**: `src/transduction_lambda/workers/workflows/taskification/prioritize_tasks.py`
- **Constants**: `src/transduction_lambda/workers/workflows/taskification/consts.py`
- **Event config**: `configuration/events.yaml` (under `sauron_updated`)
- **Tests**: `test/workers/workflows/taskification/test_prioritize_tasks.py`
