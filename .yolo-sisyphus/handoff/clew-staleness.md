# Clew Staleness Checker Workflow

## Goal
Monitors Sauron issues in **Triage** stage to detect stalled investigation progress. Flags issues where no question/task activity has occurred within a rolling 30-minute window.

## Trigger
- Listed in `events.yaml` as a workflow event (alongside `extract_action_items_from_ticket_description` and `salt_mine_categorization`).
- Self-schedules via `scheduled_clew_staleness_checker.apply_async(countdown=1800)` — a polling loop every 30 minutes.

## Core Logic

### Gate Conditions (skip if any true)
1. Sauron issue is **not** in `Triage` stage → skip.
2. No investigation plan exists → mark `PROGRESSING`, reschedule.
3. No triage questions found → mark `PROGRESSING`, reschedule.

### Staleness Detection (threshold: 30 minutes)
Iterates triage questions and their mapped tasks. Considers the issue **progressing** if ANY of:
- A question was **created** within the last 30 min.
- A question was **closed** within the last 30 min.
- A task (linked via investigation plan) was **created** within the last 30 min.
- A task was **closed** within the last 30 min.

If none of the above → marks state as **STALL**.

### Actions Taken
- Updates three custom fields on the Sauron issue:
  - `clew_staleness_checker_state` → `"stall"` or `"progressing"`
  - `clew_staleness_checker_reasoning` → human-readable explanation
  - `clew_staleness_checker_last_run` → ISO timestamp
- Always reschedules itself for the next 30-min check.

## Tenants
| Tenant | Team |
|--------|------|
| `cloudsec` | AWS Security Operations |
| `ord` | AWS Security OpRes |

## Design Choices
- **Self-scheduling polling loop**: Uses Celery `apply_async(countdown=1800)` rather than an external cron, keeping lifecycle tied to the Sauron issue.
- **Stateless per invocation**: Re-fetches all action items and investigation plan each run; no local state beyond Sauron custom fields.
- **Fail-safe routing**: Failures route to OpRes team at SEV-3 severity.
- **Early-exit pattern**: Multiple short-circuit returns for non-applicable states (wrong stage, no plan, no questions) to minimize API calls.
- **Enum-based state**: `StalenessState` enum ensures consistent field values (`stall`/`progressing`).
