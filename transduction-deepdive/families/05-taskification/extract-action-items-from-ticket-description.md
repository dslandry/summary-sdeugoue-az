# extract_action_items_from_ticket_description

## Goal

One-time extraction of action items from a T.Corp ticket description when a new Sauron issue is created.

## Trigger

- **Event**: `sauron_created` — a new Sauron issue is created

## Core Logic

```
1. Extract ticket ID    → From Sauron's primaryItem field
2. Idempotency check    → Skip if last_processed_timestamp already set
3. Fetch description    → Tickety API
4. Validate length      → config.description_min_length (default 50 chars)
5. LLM extraction       → extract_action_items_llm() (subdirectory: extract_action_items_from_description)
6. Create tasks         → In the newly-created Sauron
7. Update timestamp     → last_processed_timestamp
```

**No Layer A needed** — the ticket description is always from the ticket creator (implicitly a team member or relevant party).

**Description wrapped as** `TextContent` with `source=CommentSource.TICKET_DESCRIPTION` to differentiate from comment-based extraction in the shared LLM pipeline.

## Tenants

Multi-tenant — same tenant-scoped config loading as the comments workflow but with separate S3 subdirectory for independent prompt tuning.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Separate workflow from comments | Different LLM prompts optimized for structured vs conversational text |
| Separate config subdirectory | Independent prompt tuning per extraction mode |
| Idempotency guard | `last_processed_timestamp` prevents duplicate extraction on retries |
| Min length check | Avoids wasting LLM calls on trivially short descriptions |
| One-time on creation | Description doesn't change — no need for re-extraction |
| Failure routing → SMGS_ESCALATIONS SEV-3 | Non-critical but tracked |

## Metrics (30d)

- CeleryMetrics: 0 succeeded (likely reported under different namespace or low volume)

## Code References

- `src/transduction_lambda/workers/workflows/extract_action_items/extract_action_items_from_ticket_description.py`
- `src/transduction_lambda/workers/workflows/extract_action_items/llm_extractor.py`
- `src/transduction_lambda/workers/workflows/extract_action_items/models.py`
- `configuration/events.yaml`
