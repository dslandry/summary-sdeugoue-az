# delete_runbook_knowledge_db

## Goal

Remove runbook markdown and diagram from S3 and trigger Bedrock Knowledge Base re-sync to keep the vector store consistent with active runbooks.

## Trigger

- **Event**: `runbook_deleted` — a runbook is removed from the system

## Core Logic

```
1. Delete markdown   → S3 delete {RUNBOOK_S3_MARKDOWN_FOLDER}/{runbook_id}
2. Delete diagram    → S3 delete {RUNBOOK_S3_DIAGRAM_FOLDER}/{runbook_id}
3. Sync KB           → sync_knowledge_base.delay(tenant_name) — async re-ingestion
```

Simple and idempotent — no LLM involved.

## Tenants

Multi-tenant — same bucket resolution as `update_runbook_knowledge_db`.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| No concurrency lock | Deletes are idempotent |
| Async KB sync | Same pattern as update workflow |
| No LLM | Nothing to generate — pure cleanup |
| Uses `self.s3_client` directly | Slight inconsistency with update (which uses S3Helper) |
| Failure routing → PLATFORM_SDE SEV-2.5 | Same as update workflow |

## Metrics (30d)

- **cloudsec**: 0 succeeded, 0 failed
- **ord**: 0

## Code References

- `src/transduction_lambda/workers/workflows/taskification/runbook_knowledge/delete_runbook_knowledge_db.py`
- `src/transduction_lambda/workers/workflows/taskification/runbook_knowledge/utils.py`
- `configuration/events.yaml`
