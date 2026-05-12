# extract_action_items_from_comments

## Goal

Automatically extract action items from new T.Corp ticket comments and create them in all Saurons tracking that ticket.

## Trigger

- **Event**: `ticket_comment_created` — a new comment is added to a T.Corp ticket

## Core Logic

```
1. Find Saurons       → Search by ticket aliases + team_id
2. Filter comments    → Layer A: team membership check (cheap)
3. LLM extraction     → Layer B: extract_action_items_llm() (expensive)
4. Create tasks       → In ALL tracking Saurons
5. Update timestamp   → last_processed_timestamp per Sauron
```

**Two-layer qualification:**

- **Layer A (mandatory):** Only team member comments proceed. External/customer comments are requests TO the team, not action items FROM the team. Reduces LLM calls by ~60-80%.
- **Layer B (LLM):** Loads tenant-specific config from S3 (subdirectory: `extract_action_items_from_comments`). Provides ticket context (title, description, recent comments). Returns `ActionItemCandidate` objects.

**Deduplication:** Only processes comments newer than `last_processed_timestamp` across all tracking Saurons.

## Tenants

Multi-tenant — uses `self.tenant.team_id` for Sauron search, team membership, and S3 config loading. Each tenant can independently enable/disable and configure `use_change_approval`.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Two-layer qualification | Cheap filter before expensive LLM |
| Team-member-only filtering | Eliminates false positives from external comments |
| Creates in ALL tracking Saurons | A ticket may be tracked by multiple teams |
| Timestamp-based deduplication | Prevents reprocessing on retries |
| `use_change_approval` flag | Some teams require approval before finalization |
| Failure routing → SMGS_ESCALATIONS SEV-3 | Non-critical but tracked |
| Module-level cache for team members | Avoids repeated S3 calls in same container |

## Metrics (30d)

- ~50K estimated (CeleryMetrics shows 0 — likely reported under different namespace)

## Code References

- `src/transduction_lambda/workers/workflows/extract_action_items/workflow.py`
- `src/transduction_lambda/workers/workflows/extract_action_items/qualification.py`
- `src/transduction_lambda/workers/workflows/extract_action_items/llm_extractor.py`
- `configuration/events.yaml`
