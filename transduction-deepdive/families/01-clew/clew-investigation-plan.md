# CLEW Investigation Plan

## Goal
Bridge DQE strategic questions and Taskification tactical tasks. Uses an LLM to semantically map "what do we need to know?" to "what are we doing about it?", producing a structured investigation plan with progress tracking.

## Trigger
`actionitem_created` event — filters to `teamInternal == true` only. Uses `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` keyed on `(sauronId, teamInternal)` to deduplicate burst creates.

## Core Logic

```
Event received (action_item with teamInternal=true)
  → Gather context:
      - DQE Questions: filter by SAURON_TAG_ADDED_BY_WORKFLOW + type=="Question"
      - Tasks: all action items MINUS DQE/FedRAMP/CloudHound items
  → LLM Mapping (mapper.py):
      - Serialize questions + tasks + sauron context
      - Invoke Bedrock (model auto-selected by token size)
      - Parse → InvestigationPlanMapping: {question_id: [{task_id, rationale, confidence}]}
      - Sanitize: remove hallucinated task IDs not in actual set
      - Transform: dynamic_question_id → action_item_id
  → Store mapping as JSON in CLEW custom thread comment (create-or-update)
  → Calculate progress:
      - Per-question: 80% × (completed_tasks/total_tasks) + 20% × question_closed
      - Overall: average across all questions
  → Write progress to Sauron custom field: investigation_plan_progress
```

## Tenants (2/25)
`cloudsec`, `ord`

## Metrics (30d)
- **2,951** succeeded, **0** failed (0% failure rate)
- ~79 executions/day
- Namespace: `Transduction/CLEW`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| WAIT_IF_FIRST concurrency | Burst action items → one plan generation; others wait and reuse |
| Hallucination sanitization | LLM may invent task IDs; post-processing removes invalid refs |
| CLEW thread storage (not custom field) | Plan JSON can be large; thread comments have higher size limits |
| Progress as custom field | Lightweight numeric for dashboards without parsing full plan |
| Confidence threshold ≥0.5 | Avoids weak/tangential mappings cluttering the plan |
| `force_regenerate=True` default | Ensures fresh mapping (questions/tasks may have changed) |
| Excludes FedRAMP + CloudHound tasks | Compliance/automated tasks, not investigative work |
| Failure routing → OPRES, SEV 2.5 | Moderate operational importance |

## Key Files
- `workers/workflows/clew_investigation_plan/investigation_plan_workflow.py` — entry point
- `lib/workflows/investigation_plan/mapper.py` — LLM invocation + sanitization
- `lib/workflows/investigation_plan/progress.py` — progress formula
- `lib/workflows/investigation_plan/storage.py` — CLEW thread CRUD
- `lib/workflows/investigation_plan/models.py` — Pydantic models
