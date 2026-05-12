# prioritize_tasks

## Goal

Re-prioritize open action items on a Sauron issue when the assignee changes, using LLM reasoning that accounts for the assignee's timezone and current operational shift.

## Trigger

- **Event**: `sauron_updated` (guard: `set.assignee` change only)
- **Skip**: assignee is `nobody`, `integtest`, or absent

## Core Logic

```
1. Deduplication       → Coalesces rapid assignee changes (countdown delay, prod only)
2. Context gathering   → Team, ticket updates, assignee timezone, current shift, open tasks
3. LLM prioritization  → Claude Sonnet 4.6, temp=0, extended quota (sticky per alias)
4. Tag management      → Bulk remove old tags → re-tag with priority + reason
```

**Shift buckets (UTC):** SYD 01–07, DUB 07–13, IAD 13–19, SEA 19–01

**Tag flow:**
1. Bulk remove `PRIORITIZED_TASK_TAG` from all previously-prioritized tasks
2. Wait for bulk update completion
3. Tag new LLM-prioritized tasks with priority + reason (truncated to 1024 chars)
4. Force-tag `WATCHWOOD_WORKFLOW_TAG` tasks at priority 10 (always-prioritized)

## Tenants

Global — applies to all tenants processing `sauron_updated` events. Uses `self.tenant.team_id` at runtime.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Deduplication with countdown | Prevents LLM spam on rapid reassignment flips |
| Shift-based context in prompt | Helps LLM understand operational urgency |
| Assignee timezone resolution | Polymer lookup → pycountry → pytz |
| Bulk remove → re-tag pattern | Clears stale priorities atomically |
| Always-prioritized (Watchwood) | Security findings must never be deprioritized |
| temperature=0 | Deterministic prioritization |
| 900s time_limit | Generous timeout for LLM + bulk update |
| `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` | Suppresses user notifications for automated changes |

## Metrics (30d)

- **cloudsec**: 1,515K succeeded, 0 failed
- **ord**: 369K succeeded, 0 failed
- Sub-tasks: `_prioritize_tasks` ~34K, `_get_prioritized_tasks` ~34K, `_tag_new_prioritized_tasks` 54 failures (0.16%)

## Code References

- `src/transduction_lambda/workers/workflows/taskification/prioritize_tasks.py`
- `src/transduction_lambda/workers/workflows/taskification/consts.py`
- `configuration/events.yaml` (under `sauron_updated`)
