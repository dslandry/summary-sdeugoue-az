# tasks_from_leadership_note

## Goal

Automatically create action items from leadership review comments on Sauron reviews, ensuring questions and requests from leadership are tracked as tasks.

## Trigger

- **Event**: `sauron_review_notes_updated` — leadership adds/updates review notes

## Core Logic

```
1. Extract         → Pull reviewNotes from Sauron → LeadershipComment list
2. Filter (3 conditions):
   a. Not literal "Moved to appendix." text
   b. No existing teamInternal action item linked to that comment_id
   c. LLM classifies comment as question/request (Bedrock, thinking tokens)
3. Create tasks    → Severity 3, due = next business day, tagged
```

**Task creation details:**
- Stores `comment_id` and `comment_author` in `customFields` for deduplication
- Adds `TAG_ADDED_BY_WORKFLOW` tag to both Sauron and action item
- Stage/state configurable via `get_prompt_config()`

**LLM classification:** Uses extended quota with thinking tokens. Returns `True`/`False` via `<analysis>` tag. On failure, defaults to `False` (conservative — skip comment).

## Tenants

Tenant-aware via Sauron client context. Active primarily on cloudsec (2,164 executions in 30d).

## Design Choices

| Choice | Rationale |
|--------|-----------|
| LLM intent classification | Robust detection of questions/requests vs informational notes |
| Dedup via customFields.comment_id | Prevents duplicate tasks on re-trigger |
| Default to False on LLM failure | Conservative — better to miss than duplicate |
| Severity 3 + next business day | Reasonable urgency without over-alerting |
| No concurrency lock | Idempotent due to dedup check |
| Extended thinking tokens | Better classification accuracy |

## Metrics (30d)

- **cloudsec**: 2,164 succeeded, 2 failed (0.09%)
- **ord**: 0 (not active)

## Code References

- `src/transduction_lambda/workers/workflows/taskification/tasks_from_leadership_note.py`
- `configuration/events.yaml`
