# sortify_schedule

## Summary

Scheduled orchestrator that batch-computes Level of Effort and Operational Health Score for all open Sauron issues.

## Trigger

- **Type**: Scheduled (`@scheduled_workflow`, cron)
- **Scope**: Queries open issues matching scope (`ONCALL`, `ALL`, or `INTEG`)

## Flow

1. Query Sauron service for open issues matching configured scope.
2. Build `SortifyContext` (current oncall zone, triage question count, team members).
3. Fan out `sortify_process_single_sauron` as Celery `group` for parallel processing.
4. Each task computes LOE + OHS per issue.
5. Update Sauron custom number fields + add `sortify` tag.
6. Write audit record to DynamoDB.

## Scores Computed

### Level of Effort (LOE)
Weighted sum of quantitative indicators:
- `createdDays`, `countTasks`, `countActionItems`, `countActionItemEcdChanges`
- `countRelatedItems`, `countShiftsWorked`, `leadershipTask`, `leadershipNoteExists`
- `oncallEmbargoLift`, `pcThreadExists`, `wsmReportMetadataStatus`
- Dynamic: `CTA,*` (Custom Team Attributes)

Formula: `raw_score = Σ(indicator_value × weightage)` → capped by min/max from settings.

### Operational Health Score (OHS)
Boolean indicators (~30+) × weightage. Categories:
- Ticket age thresholds, stale activity, action item health
- Task health, triage completeness, embargo/priority
- Missing metadata, dynamic prefix indicators (`currentOncallState:*`, `currentSeverity:*`)

Includes additional normalization step + **worklog guidance** (remediation suggestions).

## Configuration

- Weightages and thresholds stored in `SORTIFY_SETTINGS_DDB` (DynamoDB).
- `SortifySettings` model: `score_name`, `score_variables`, `weightages`, `min_score`, `max_score`.
- Andon cord: `RISK_SCORE_ANDON` env var disables scoring without deploy.

## Metrics (cloudsec)

| Period | sortify_schedule | sortify_process_single_sauron |
|--------|-----------------|-------------------------------|
| 30-day | 722 | 277,869 |
| 7-day | 170 | 69,259 |
| 1-day | 24 | 10,302 |
| Failures | 0 | 0 |

## Design Notes

- Fan-out ratio: ~24 schedule runs → ~10K individual processings/day
- Per-sauron try/except prevents one failure from blocking batch
- Idempotent: `get_update_destinations` skips writes when scores unchanged
- Tags issue after update → triggers `update_prioritization_score` event

## Key Files

- `workers/workflows/sortify/schedule.py` — entry point
- `workers/workflows/sortify/utils.py` — `sortify_process_single_sauron`
- `lib/workflows/sortify/sortify_scoring.py` — `calculate_level_of_effort`, `calculate_operational_health_score`
