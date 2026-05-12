# CLEW Staleness Checker

## Goal
Monitor Sauron issues in Triage stage to detect stalled investigation progress. Flags issues where no question/task activity has occurred within a rolling 30-minute window.

## Trigger
Self-scheduling polling loop via `scheduled_clew_staleness_checker.apply_async(countdown=1800)` — runs every 30 minutes per Sauron issue. Also listed in `events.yaml` as a workflow event.

## Core Logic

```
Scheduled invocation (sauron_id)
  → Gate Conditions (skip if any true):
      - Sauron NOT in Triage stage → skip
      - No investigation plan exists → mark PROGRESSING, reschedule
      - No triage questions found → mark PROGRESSING, reschedule
  → Staleness Detection (threshold: 30 min):
      For each triage question + mapped tasks, check if ANY:
        - Question created within last 30 min
        - Question closed within last 30 min
        - Mapped task created within last 30 min
        - Mapped task closed within last 30 min
      If ANY activity found → state = PROGRESSING
      If NONE found → state = STALL
  → Update Sauron custom fields:
      - clew_staleness_checker_state → "stall" | "progressing"
      - clew_staleness_checker_reasoning → human-readable explanation
      - clew_staleness_checker_last_run → ISO timestamp
  → Reschedule self for next 30-min check
```

## Tenants (2/25)
`cloudsec`, `ord`

## Metrics (30d)
- **1,877** succeeded, **0** failed (0% failure rate)
- Self-scheduling every 30 min per active Triage issue
- Namespace: `Transduction/CLEW`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Self-scheduling (Celery countdown) | Lifecycle tied to Sauron issue; no external cron needed |
| Stateless per invocation | Re-fetches all action items + investigation plan each run |
| Early-exit pattern | Multiple short-circuit returns for non-applicable states |
| Enum-based state | `StalenessState` enum ensures consistent field values |
| 30-min threshold | Matches scheduling interval; detects stalls within one cycle |
| Fail-safe routing | Failures route to OpRes team at SEV-3 |
| Custom fields (not thread) | Lightweight state for dashboards/alerting |

## Key Files
- `workers/workflows/clew_staleness_checker/` — workflow implementation
- `configuration/events.yaml` — event registration
- `TransductionWorkflowsCDK/lib/config/tenants.ts` — tenant enablement
