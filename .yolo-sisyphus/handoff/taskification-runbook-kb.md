# Deep Dive: Runbook Knowledge DB & Tasks from Leadership Note

## 1. update_runbook_knowledge_db

### Goal
Convert runbook data into markdown + Mermaid diagram, store in S3, and sync to Bedrock Knowledge Base for RAG retrieval.

### Triggers (events.yaml)
- `runbook_created` → `update_runbook_knowledge_db`
- `runbook_content_updated` → `update_runbook_knowledge_db`

### Core Logic
1. **Concurrency**: Uses `@lock_task(ConcurrencyMode.WAIT)` keyed on `sauron_data["id"]` — serializes updates per runbook.
2. **Markdown conversion**: `RunbookModel.create_from_typed_dict(sauron_data)` → `runbook_model.format()` produces markdown representation.
3. **Mermaid diagram generation**: Calls Bedrock (Claude Sonnet 4.5, temp=0) with a system prompt instructing it to produce a flowchart from the runbook steps. Output extracted via `<output>` XML tags.
4. **S3 storage**: Two objects written to tenant assets bucket:
   - `{RUNBOOK_S3_MARKDOWN_FOLDER}/{runbook_id}` — formatted markdown
   - `{RUNBOOK_S3_DIAGRAM_FOLDER}/{runbook_id}` — Mermaid diagram text
5. **Bedrock KB sync**: `sync_knowledge_base.delay(tenant_name)` — async ingestion start for the data source (skippable via `sync_kb_data_source=False`).

### Tenants
- Multi-tenant: bucket resolved via `get_tenant_assets_s3()`, account via `TENANT_AWS_ACCOUNT` env var.

### Design Choices
- Failure routing: `PLATFORM_SDE` team, severity SEV-2.5.
- LLM model pinned to `CLAUDE_SONNET_4_5_MODEL`.
- Diagram generation is synchronous within the workflow; KB sync is deferred/async.
- `ExpectedBucketOwner` enforced on all S3 operations (cross-account safety).

---

## 2. delete_runbook_knowledge_db

### Goal
Remove runbook markdown + diagram from S3 and trigger KB re-sync.

### Triggers
- `runbook_deleted` → `delete_runbook_knowledge_db`

### Core Logic
1. Deletes `{RUNBOOK_S3_MARKDOWN_FOLDER}/{runbook_id}` from tenant S3.
2. Deletes `{RUNBOOK_S3_DIAGRAM_FOLDER}/{runbook_id}` from tenant S3.
3. Calls `sync_knowledge_base.delay(tenant_name)` to refresh the KB data source.

### Design Choices
- No concurrency lock (deletes are idempotent).
- Same failure routing as update (PLATFORM_SDE, SEV-2.5).
- Uses `self.s3_client` directly (vs. `S3Helper` in update) — slight inconsistency.

---

## 3. tasks_from_leadership_note

### Goal
Automatically create action items (tasks) from leadership review comments on Sauron reviews.

### Trigger
- `sauron_review_notes_updated` → `tasks_from_leadership_note`

### Core Logic
1. **Extract**: Pulls `reviewNotes` from the Sauron typed dict → `LeadershipComment` list.
2. **Filter** (3 conditions):
   - Not the literal "Moved to appendix." text.
   - No existing `teamInternal` action item already linked to that `comment_id`.
   - LLM classification confirms the comment is a question or request (Bedrock with thinking tokens, returns `True`/`False` via `<analysis>` tag).
3. **Create tasks**: For each qualifying comment:
   - Creates a Sauron action item with severity 3, due date = next business day.
   - Stores `comment_id` and `comment_author` in `customFields` for deduplication.
   - Adds `TAG_ADDED_BY_WORKFLOW` tag to both the Sauron and the action item.

### Tenants
- Tenant-aware via Sauron client context (inherited from `WorkflowTask`).

### Design Choices
- LLM-based intent classification with extended quota and thinking tokens — robust but expensive per comment.
- Deduplication via `customFields.comment_id` search prevents duplicate tasks on re-trigger.
- Graceful degradation: if LLM call fails, defaults to `False` (skip comment) — conservative.
- Task stage/state configurable via `get_prompt_config()`.
- No concurrency lock (idempotent due to dedup check).

---

## Summary Table

| Workflow | Trigger | LLM Used | S3 | KB Sync | Concurrency |
|----------|---------|----------|-----|---------|-------------|
| update_runbook_knowledge_db | runbook_created, runbook_content_updated | Claude Sonnet 4.5 (diagram) | Write markdown + diagram | Yes (async) | WAIT lock per ID |
| delete_runbook_knowledge_db | runbook_deleted | None | Delete markdown + diagram | Yes (async) | None |
| tasks_from_leadership_note | sauron_review_notes_updated | Bedrock (classification) | None | None | None |
