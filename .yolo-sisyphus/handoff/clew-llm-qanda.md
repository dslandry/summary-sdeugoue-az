# llm_q_and_a Workflow — Deep Dive

## Goal
Extract structured attributes from Sauron security issues by asking LLM-powered questions against ticket/sauron context, then persist answers and trigger downstream actions (tags, custom fields, action items, ontology ingestion).

## Trigger
- **Event**: `llm_trigger` in `events.yaml` → invokes `llm_q_and_a`
- **Retrofit**: `retrofit_trigger_q_and_a` → invokes `retrofit_llm_q_and_a` (re-runs Q&A on existing issues with low priority via `message_group_id="llm_q_and_a_retrofit"`)

## Core Logic (7 Steps)

### Step 1 — Validation
Fetch Sauron details; skip if not found.

### Step 2 — Ticket Fetching (Chord Pattern)
- If scopes include `all` + `all+cr`: fetch **all** related tickets in parallel using a **Celery chord**.
  - Each ticket is fetched in a separate Celery task (`fetch_single_ticket` / `fetch_single_ticket_by_id_and_type`).
  - Chord callback (`llm_q_and_a_with_fetched_tickets`) receives the aggregated list.
- If only a single `ticket_id` is provided (no full access scopes): fetch that ticket directly.
- Retrofit mode: pulls ticket IDs from `sauron["relatedItems"]` + `sauron["primaryItem"]`.

### Step 3 — Team Configuration
Fetch team config from Sauron service → get oncall engineers and triage questions (enabled only for `cloudsec` tenant in beta/prod).

### Step 4 — Attribute Configuration (from S3 via SauronLlmAttributesConfiguration)
- Questions stored in S3 at `llm/tenants/{team_id}/questions`.
- Each question is an `AttributeConfiguration` with: `attribute_name`, `type` (string/bool/list/date/ontology/choices…), `prompt`, `scope`, optional `condition`, `actions`, `choices`.
- Grouped by scope (`all`, `all+cr`, `sauron`, `ticket`).
- Conditions use `mongoquery` to filter based on sauron/ticket state.

### Step 5 — Question Preparation
- `fetch_questions_by_scope()` builds context per scope and renders questions with XML tags.
- XML tags are generic (`question0`, `question1`…) to prevent attribute names from influencing LLM output.
- Conditional attributes are evaluated and skipped if condition doesn't match.

### Step 6 — LLM Invocation & Persistence
- `invoke_questions_by_scope()` calls the LLM with context + rendered questions.
- Answers saved to DynamoDB via `save_answers_to_ddb` (standard attributes) and `save_ontology_answers_to_ddb` (ontology type → parsed and ingested).
- Triage questions answered and pushed back to Sauron service (only for `cloudsec`).

### Step 7 — Attribute Processing (Actions)
- `process_attributes_llm_workflow` triggered asynchronously.
- Groups attributes by action type → executes Sauron operations:
  - `custom_team_attribute` — set custom fields
  - `tags` — add tags
  - `create_task` — create action items (with permanent lock to prevent duplicates)
  - `flag_issue` — flag sauron with worklog
  - `create_custom_thread` — write to custom thread
  - `invoke_lambda_async` — invoke external lambda

## Design Choices

### Deduplication
- `@workflow(deduplication_window_seconds=DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS)` prevents duplicate processing.
- `@lock_task(ConcurrencyMode.SKIP)` with `deduplication_id` ensures only one execution per sauron event at a time.
- Action items use `permanent_lock_manager` to prevent re-creation on re-runs.

### Chord Pattern for Parallelism
Celery chord fetches all tickets in parallel, then aggregates results into the callback. This avoids sequential ticket fetching bottlenecks.

### Round-Robin (Retrofit)
Retrofit uses `message_group_id="llm_q_and_a_retrofit"` for SQS FIFO ordering, ensuring low-priority backfill doesn't starve real-time events.

### Scope-Based Question Grouping
Questions are scoped to control what context the LLM sees:
- `all` / `all+cr` — full sauron + all tickets context
- `sauron` — sauron metadata only
- `ticket` — individual ticket context

### Conditional Attributes
`mongoquery`-based conditions on sauron/ticket state allow teams to define questions that only fire for specific issue types or states.

## Tenants with LLM Q&A Enabled
- `cloudsec` (+ triage questions)
- `pipeline-test`
- `ord`
- `cirt`
- `cloudsec-china`
- `smgs-escalations`
- `aws-infrasec`

## Key Files
| File | Purpose |
|------|---------|
| `workers/workflows/llm/q_and_a/llm_q_and_a_workflow.py` | Main orchestrator |
| `workers/workflows/llm/q_and_a/process_attributes_llm_workflow.py` | Post-Q&A action execution |
| `workers/workflows/llm/q_and_a/retrofit_llm_q_and_a_workflow.py` | Backfill entry point |
| `SauronLlmAttributesConfiguration/src/.../models.py` | `AttributeConfiguration` schema, question rendering, grouping |
| `configuration/events.yaml` | Event-to-workflow mapping |
| `TransductionWorkflowsCDK/lib/config/tenants.ts` | Per-tenant workflow enablement |
