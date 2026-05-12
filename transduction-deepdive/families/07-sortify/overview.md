# Sortify Family — Overview

## Purpose

Rule-based + LLM-powered prioritization system for Sauron security issues. Computes scores to help oncall teams triage and prioritize work.

## Architecture

```
            SORTIFY PRIORITIZATION SYSTEM

    Scheduled (periodic)          Event-driven
         |                             |
         v                             v
  sortify_schedule              update_prioritization_score
  (batch: all open issues)      (triggered by tag addition)
         |                             ^
         v                             |
  Compute LOE + OHS              Recompute composite
  per issue                      PRIORITIZATION_SCORE
         |                             |
         v                             |
  Tag issue "sortify" ------>----------+
                                       ^
                                       |
  arima / arima_no_ontology            |
  (LLM risk assessment)                |
         |                             |
         v                             |
  Compute dynamic risk scores          |
  Tag issue "arima" --------->---------+

  Three Scores:
    1. Level of Effort (LOE) - work required
    2. Operational Health Score (OHS) - operational state
    3. Prioritization Score - weighted composite (includes ARIMA)
```

## Workflows

| Workflow | Type | Trigger | Purpose |
|----------|------|---------|---------|
| `sortify_schedule` | Scheduled | Cron | Batch-compute LOE + OHS for all open issues |
| `update_prioritization_score` | Event | `sauron_updated` (tag added) | Recompute composite Prioritization Score |
| `arima` | Event | `LLMWorkflowEvent` | LLM risk assessment with ontology |
| `arima_no_ontology` | Event | `LLMWorkflowEvent` | LLM risk assessment without ontology |

## Metrics (30-day, cloudsec tenant)

| Workflow | Volume (30d) | Daily avg | Failures | Success Rate |
|----------|-------------|-----------|----------|--------------|
| update_prioritization_score | 1,515,507 | ~50,517 | 0 | 100% |
| sortify_process_single_sauron | 277,869 | ~9,262 | 0 | 100% |
| arima | 94,939 | ~3,165 | 143 | 99.85% |
| sortify_schedule | 722 | ~24 | 0 | 100% |
| arima_no_ontology | 0 | — | — | ⚠️ inactive |

## Design Patterns

- **Fan-out parallelism**: Celery `group` for parallel per-issue processing
- **DynamoDB-driven config**: Weightages/thresholds tunable without deploys
- **Tag-based chaining**: Sortify/ARIMA tag issues → triggers `update_prioritization_score`
- **Andon cords**: Env-var kill switches per score type
- **Idempotent updates**: Skips writes when scores unchanged
- **Shared audit trail**: Both workflows write to `SORTIFY_AUDIT_DDB` (60-day TTL)
- **Graceful degradation**: Per-issue error isolation; `arima_no_ontology` fallback

## Active Tenants

Only **cloudsec** has activity. `ord` and `corpsec` show no datapoints.

## Key Files

| File | Purpose |
|------|---------|
| `workers/workflows/sortify/schedule.py` | Scheduled batch entry point |
| `workers/workflows/sortify/events.py` | Event-driven prioritization update |
| `workers/workflows/sortify/utils.py` | Core processing + fan-out |
| `lib/workflows/sortify/sortify_scoring.py` | All score calculation functions |
| `lib/workflows/sortify/sortify_settings.py` | DynamoDB settings repository |
| `workers/workflows/arima/tasks.py` | ARIMA LLM workflow |
| `configuration/events.yaml` | Event routing config |
