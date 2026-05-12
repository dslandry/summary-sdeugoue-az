# arima

## Summary

LLM-powered risk assessment for Sauron security issues. Uses Claude Sonnet 4.6 to analyze issue context and produce structured risk scores with rationale.

## Trigger

- **Type**: Event-driven (`LLMWorkflowEvent` via `llm_trigger` in `events.yaml`)
- **Payload**: `sauron_id`, `sauron_alias`, `deduplication_id`
- **Concurrency**: `@lock_task(ConcurrencyMode.SKIP)` with deduplication window

## Flow

1. Fetch Sauron issue data from Sauron service.
2. Load ontology mapping (`get_latest_mapping`); handle `MappingNotFoundError` gracefully.
3. Fetch related tickets (descriptions, human messages, filtered by team).
4. Build prompt with: sauron data, tickets, `ARIMA_USECASE_PROMPT`, team info, ontology, leadership notes.
5. Calculate thinking tokens based on sauron complexity.
6. Invoke Bedrock with **Claude Sonnet 4.6**.
7. Parse response as `ArimaAssessmentOutputModel` (Pydantic validation).
8. If validation fails: retry with feedback appended to prompt.
9. Update Sauron fields + add `arima` tag.
10. Write audit record to `SORTIFY_AUDIT_DDB` (key: `ARIMA#{write_time}`).

## Scores Produced

| Score | Description |
|-------|-------------|
| `baseRiskScore` | Inherent risk level of the issue |
| `controlImplementationFactor` | How well controls are implemented |
| `uncertaintyFactor` | Confidence/uncertainty in assessment |
| `dynamicRiskScore` | Composite dynamic risk |
| `dynamicRiskScoreNormalized` | Normalized for cross-issue comparison |

Also produces **rationale text** for: base risk, risk reduction, issue triaged, issue mitigated.

## Metrics (cloudsec)

| Period | Volume | Failures |
|--------|--------|----------|
| 30-day | 94,939 | 143 |
| 7-day | 27,191 | — |
| 1-day | 3,667 | — |
| Success rate | 99.85% | |

## Design Notes

- **Deduplication**: Prevents parallel assessments of same sauron
- **Validation retry**: Feeds validation errors back into prompt for self-correction
- **Dynamic thinking tokens**: Scales with sauron complexity
- **Chaining**: Tags issue `arima` → triggers `update_prioritization_score`
- **Analyzer state**: Writes `READY` or `ERROR` for downstream consumers
- **Shared audit table**: Uses same DDB table as Sortify with `ARIMA#` prefix

## Key Files

- `workers/workflows/arima/tasks.py` — `arima_assess_sauron`, `arima_update_sauron`, `arima_save_audit`
- `configuration/events.yaml` — event registration
