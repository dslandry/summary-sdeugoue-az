# update_runbook_knowledge_db

## Goal

Convert runbook data into markdown + Mermaid diagram, store in S3, and sync to Bedrock Knowledge Base for RAG retrieval by `task_suggestions_from_runbooks`.

## Trigger

| Event | Notes |
|-------|-------|
| `runbook_created` | New runbook added |
| `runbook_content_updated` | Existing runbook modified |

## Core Logic

```
1. Lock              → @lock_task(ConcurrencyMode.WAIT) keyed on runbook ID
2. Convert           → RunbookModel.create_from_typed_dict() → .format() → markdown
3. Generate diagram  → Bedrock (Claude Sonnet 4.5, temp=0) → Mermaid flowchart
4. Store in S3       → {RUNBOOK_S3_MARKDOWN_FOLDER}/{id} + {RUNBOOK_S3_DIAGRAM_FOLDER}/{id}
5. Sync KB           → sync_knowledge_base.delay(tenant_name) — async ingestion
```

**Diagram generation:** System prompt instructs LLM to produce a Mermaid flowchart from runbook steps. Output extracted via `<output>` XML tags.

**S3 safety:** `ExpectedBucketOwner` enforced on all operations (cross-account protection).

## Tenants

Multi-tenant — bucket resolved via `get_tenant_assets_s3()`, account via `TENANT_AWS_ACCOUNT` env var.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| WAIT concurrency lock per ID | Serializes updates to same runbook |
| Claude Sonnet 4.5 for diagrams | High-quality Mermaid generation |
| Async KB sync | Decouples S3 write from ingestion latency |
| `sync_kb_data_source=False` option | Allows batch updates without per-write sync |
| ExpectedBucketOwner | Cross-account safety |
| Failure routing → PLATFORM_SDE SEV-2.5 | Monitored but non-critical |

## Metrics (30d)

- **cloudsec**: 24 succeeded, 0 failed
- **ord**: 0
- `sync_knowledge_base`: 24 calls

## Code References

- `src/transduction_lambda/workers/workflows/taskification/runbook_knowledge/update_runbook_knowledge_db.py`
- `src/transduction_lambda/workers/workflows/taskification/runbook_knowledge/utils.py`
- `configuration/events.yaml`
