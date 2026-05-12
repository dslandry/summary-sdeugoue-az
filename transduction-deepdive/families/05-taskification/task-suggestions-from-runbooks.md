# task_suggestions_from_runbooks

## Goal

Suggest actionable tasks for a Sauron issue by matching it against team runbooks in a vector knowledge base, then using an LLM to generate structured task creation suggestions.

## Trigger

| Event | Notes |
|-------|-------|
| `sauron_created` | New issue created |
| `sauron_oncall_activity_updated` | Oncall activity changes |
| `llm_trigger` | Explicit invocation (restricted to `ord` tenant) |

## Core Logic

```
1. extract_issue_main_keywords    → LLM extracts keywords (<1800 chars, temp=0)
2. map_sauron_to_runbooks         → Bedrock KB hybrid search (top-5), score threshold filter
3. generate_task_suggestions      → LLM (TASKIFICATION_MODEL, temp=1, thinking tokens)
4. evaluate_task_creation         → Async Celery task validates & creates tasks in Sauron
```

**Step details:**
- **Keywords**: Context prompt (related items, summary, ontology) → short keyword list. Control chars sanitized.
- **KB search**: Hybrid (semantic + keyword). Score threshold from `get_taskification_config()`. Loads runbook diagrams from S3. Deduplicates by runbook ID.
- **Generation**: Rich prompt with existing tasks (avoid duplicates), runbook content, ontology. Extended thinking. Parses into `RunbookTaskCreationSuggestion` Pydantic models. Validates runbook_id against retrieved set.
- **Evaluation**: Celery `apply_async` — decoupled from suggestion generation.

## Tenants

| Tenant | Config |
|--------|--------|
| cloudsec | `taskificationConfig: { alarmPeriodDays: 1 }` |
| ord | `llm_trigger` path only |

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Two-stage LLM (keywords → generation) | Keeps KB query short & focused |
| Hybrid search | Better recall for security terminology |
| Score threshold filtering | Configurable — avoids low-relevance noise |
| Concurrency lock (SKIP mode) | Prevents duplicate processing |
| Async evaluate_task_creation | Independent retry/scaling |
| Extended thinking tokens | Better reasoning for multi-runbook scenarios |
| Existing tasks in prompt | Prevents duplicate suggestions |
| temp=0 keywords, temp=1 suggestions | Deterministic extraction vs creative generation |

## Metrics (30d)

- **cloudsec**: 107K succeeded, 0 failed
- **ord**: 165K succeeded, 0 failed
- Sub-tasks: extract_keywords ~117K, map_to_runbooks ~117K, generate_suggestions ~117K

## Code References

- `src/transduction_lambda/workers/workflows/taskification/task_suggestions_from_runbooks.py`
- `src/transduction_lambda/workers/workflows/taskification/consts.py`
- `configuration/events.yaml`
