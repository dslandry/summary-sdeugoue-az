# task_suggestions_from_runbooks — Deep Dive

## Goal

Automatically suggest actionable tasks for a Sauron security issue by matching it against team runbooks stored in a vector knowledge base, then using an LLM to generate structured task creation suggestions.

## Triggers (events.yaml)

| Event | Notes |
|-------|-------|
| `sauron_created` | New issue created |
| `sauron_oncall_activity_updated` | Oncall activity changes |
| `llm_trigger` | Explicit LLM workflow trigger (restricted to `ord` tenant) |

## Core Logic — Pipeline

```
┌─────────────────────────┐
│ 1. extract_issue_main_keywords │  LLM call → concise keyword sentences (<1800 chars)
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 2. map_sauron_to_runbooks      │  Bedrock KB hybrid vector search (top-5), score threshold filter
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 3. generate_task_suggestions   │  LLM (TASKIFICATION_MODEL, temp=1, thinking tokens) → RunbookTaskCreationSuggestion[]
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 4. evaluate_task_creation      │  Async Celery task — validates & creates tasks in Sauron
└─────────────────────────┘
```

### Step Details

1. **extract_issue_main_keywords** — Builds a context prompt (related items, summary, oncall activities, ontology) and asks the LLM to produce a short keyword list summarizing the issue theme. Output capped at `BEDROCK_RETRIEVE_MAX_QUERY_LENGTH` (1800 chars). Control chars sanitized before KB query.

2. **map_sauron_to_runbooks** — Queries the `RUNBOOK_KB_NAME` Bedrock Knowledge Base using hybrid search. Filters results by a configurable `score_threshold` from `get_taskification_config()`. Loads runbook diagrams from S3. Deduplicates by runbook ID.

3. **generate_task_suggestions_from_runbooks** — Constructs a rich prompt including existing tasks (to avoid duplicates), runbook content, sauron context, and ontology. Uses extended thinking (`calculate_thinking_tokens`). Parses LLM output into `RunbookTaskCreationSuggestion` Pydantic models. Validates each suggestion's `runbook_id` against retrieved runbooks. Optionally writes thinking to a custom Sauron thread.

4. **evaluate_task_creation** — Called via `apply_async` (Celery). Receives the list of `TaskCreationSuggestion` objects + sauron_data. Handles final validation and task creation in Sauron.

## Tenants

| Tenant | Stage | Partition | Config |
|--------|-------|-----------|--------|
| **cloudsec** | PROD | AWS | `taskificationConfig: { alarmPeriodDays: 1 }` |

- The `llm_trigger` path is restricted to the `ord` tenant (early return for non-ord).
- The `sauron_created` / `sauron_oncall_activity_updated` paths work for any tenant that has the workflow enabled.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| **Two-stage LLM** (keywords → task gen) | Keeps KB query short & focused; avoids sending full issue context to vector search |
| **Hybrid search** (semantic + keyword) | Better recall for security domain terminology |
| **Score threshold filtering** | Configurable via `get_taskification_config()` — avoids low-relevance runbook noise |
| **Concurrency lock (SKIP mode)** | Prevents duplicate processing of the same issue; uses deduplication_id or sauron_id |
| **Async evaluate_task_creation** | Decouples suggestion generation from task creation; allows independent retry/scaling |
| **Extended thinking tokens** | Improves reasoning quality for complex multi-runbook scenarios |
| **Sanitize control chars** | Bedrock KB API rejects non-printable characters — defensive preprocessing |
| **Existing tasks in prompt** | Prevents suggesting duplicate tasks already created for the issue |
| **Custom thread logging** | Writes LLM thinking to Sauron thread for observability/debugging |
| **Diagram loading from S3** | Runbook diagrams provide visual context to the LLM for better task suggestions |
| **Temperature=0 for keywords, 1 for suggestions** | Deterministic extraction vs. creative task generation |
