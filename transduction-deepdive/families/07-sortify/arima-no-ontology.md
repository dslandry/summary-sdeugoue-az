# arima_no_ontology

## Summary

Variant of the ARIMA workflow that performs LLM risk assessment **without ontology mapping**. Serves as a fallback when ontology data is unavailable.

## Trigger

- **Type**: Event-driven (`LLMWorkflowEvent` via `llm_trigger` in `events.yaml`)
- **Concurrency**: Same deduplication/locking as `arima`

## Flow

Same as `arima` except:
- **Skips** ontology lookup entirely (no `get_latest_mapping` call).
- All other steps identical: fetch sauron → fetch tickets → build prompt → invoke Claude Sonnet 4.6 → validate → update → audit.

## Relationship to `arima`

- Both registered under `llm_trigger` event in `events.yaml`.
- Both produce the same 5 numeric scores + rationale text.
- Both tag the issue `arima` → triggers `update_prioritization_score`.
- Difference: `arima_no_ontology` omits ontology context from the LLM prompt.

## When Used

Intended for cases where ontology mapping is not available for the issue's domain. Provides graceful degradation — assessment proceeds with reduced context rather than failing entirely.

## Metrics (cloudsec)

| Period | Volume | Failures |
|--------|--------|----------|
| 30-day | 0 | — |
| 7-day | — | — |
| 1-day | — | — |
| Status | ⚠️ **Inactive** | No datapoints in 30 days |

## Design Notes

- Currently inactive — all assessments appear to route through `arima` (with ontology)
- May indicate ontology coverage is sufficient for all current issues
- Code exists and is registered; could activate if ontology gaps emerge
- Shares all infrastructure: same audit table, same output schema, same downstream chaining

## Key Files

- `workers/workflows/arima/tasks.py` — same file as `arima`
- `configuration/events.yaml` — registered alongside `arima`
