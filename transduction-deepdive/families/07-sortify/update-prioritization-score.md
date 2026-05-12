# update_prioritization_score

## Summary

Event-driven workflow that recomputes the composite Prioritization Score whenever a source score (LOE, OHS, or ARIMA risk) is updated.

## Trigger

- **Type**: Event-driven (`sauron_updated` event in `events.yaml`)
- **Condition**: Fires when a Sauron issue is updated with `sortify` or `arima` tag AND source score fields changed.

## Flow

1. Receive `sauron_updated` event.
2. Check if the update added a `sortify` or `arima` tag.
3. Check if changed fields include source scores used by prioritization.
4. If both pass: recalculate `PRIORITIZATION_SCORE` only.
5. Update Sauron custom number field.
6. Write audit record to DynamoDB.

## Scoring Mechanics

**Prioritization Score** is a union/composite score:
- Reads `settings.weightages` mapping source score field names → multipliers.
- For each source score: `contribution = source_score_value × multiplier`.
- `raw_score = Σ(contributions)` → `final_score = calculate_final_score(raw_score, settings, is_union_score=True)`.

Source scores include:
- Level of Effort (from sortify)
- Operational Health Score (from sortify)
- Dynamic Risk Score Normalized (from ARIMA)

## Why It Exists

Sortify computes LOE + OHS. ARIMA computes risk scores. Both tag the issue after updating. This workflow reacts to those tags and combines all scores into a single prioritization number for triage.

## Metrics (cloudsec)

| Period | Volume | Failures |
|--------|--------|----------|
| 30-day | 1,515,507 | 0 |
| 7-day | 418,114 | 0 |
| 1-day | 61,082 | 0 |
| Daily avg | ~50,517 | 100% success |

Highest-volume workflow in the Sortify family.

## Design Notes

- Purely reactive — never runs on a schedule
- Lightweight: only reads existing scores and applies weightages
- Idempotent: skips update if composite score unchanged
- Configuration via DynamoDB (weightages tunable without deploy)
- Zero failures over 30 days

## Key Files

- `workers/workflows/sortify/events.py` — event handler
- `lib/workflows/sortify/sortify_scoring.py` — `calculate_prioritization_score`
- `configuration/events.yaml` — event routing
