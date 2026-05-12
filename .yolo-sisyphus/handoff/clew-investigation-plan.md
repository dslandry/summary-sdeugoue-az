# CLEW Investigation Plan Workflow — Deep Dive

## Goal

Bridge the gap between **DQE (Dynamic Question Engine)** strategic questions and **Taskification** tactical tasks. The workflow uses an LLM to semantically map "what do we need to know?" to "what are we doing about it?", producing a structured investigation plan that tracks progress toward answering each question.

## Trigger

- **Event:** `actionitem_created` (defined in `events.yaml`)
- **Filter:** Only processes **internal** action items (`teamInternal == true`); external items are skipped.
- **Deduplication:** Uses `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` keyed on `(sauronId, teamInternal)` to avoid redundant runs when multiple action items fire in quick succession for the same Sauron.

## Core Logic

### 1. Context Gathering (`_gather_investigation_plan_context`)
- Fetches all action items for the Sauron.
- **DQE Questions:** Filters by `tags == SAURON_TAG_ADDED_BY_WORKFLOW` AND `type == "Question"`.
- **Taskification Tasks:** All action items MINUS DQE-tagged, Question-type, FedRAMP-tagged, and CloudHound items.

### 2. LLM Mapping (`map_questions_to_tasks` in `mapper.py`)
- Builds a prompt with serialized questions + tasks + Sauron context (via `sauron_context_prompt_items_producer`).
- Invokes Bedrock (model auto-selected by token size via `get_model_and_flags_for_content`).
- Prompt asks the LLM to produce `InvestigationPlanMapping` JSON: `{question_id: [{task_id, rationale, confidence}]}`.
- **Sanitization:** Removes hallucinated task IDs not present in the actual task set.
- **ID Transform:** Converts `dynamic_question_id` → `action_item_id` for storage.

### 3. Storage (`storage.py`)
- Stores the mapping as JSON in a **CLEW custom thread comment** on the Sauron.
- Custom field `type = "investigation_plan"` identifies the comment.
- Supports create-or-update semantics (searches for existing comment first).
- Dual-path: Workers infrastructure (comments_fetcher/writer/updater) vs. legacy direct Sauron client.

### 4. Progress Tracking (`progress.py`)
- **Per-question formula:**
  - 80% weight: `completed_mapped_tasks / total_mapped_tasks` (80% if no tasks mapped)
  - 20% weight: question itself is closed
- **Overall:** Average across all questions → stored in Sauron custom field `investigation_plan_progress`.

## Tenants

Enabled for (from `TransductionWorkflowsCDK/lib/config/tenants.ts`):
- **cloudsec** (appears twice — likely prod + gamma/beta stages)
- **ord** (appears twice — likely prod + gamma/beta stages)

## Design Choices

| Choice | Rationale |
|--------|-----------|
| `ConcurrencyMode.WAIT_IF_FIRST` lock | Multiple action items created in burst → only one plan generation runs; others wait and reuse result |
| Dependency injection via `WorkflowDependencies` NamedTuple | Testability — all external calls (Bedrock, Sauron) are injectable |
| Hallucination sanitization | LLM may invent task IDs; post-processing removes invalid references |
| CLEW thread storage (not custom field) | Plan JSON can be large; custom thread comments have higher size limits than custom fields |
| Progress as custom field | Lightweight numeric value for dashboards/queries without parsing the full plan |
| Confidence threshold in prompt (≥0.5) | Avoids weak/tangential mappings cluttering the plan |
| `force_regenerate=True` default | Ensures fresh mapping on each trigger (questions/tasks may have changed) |
| Failure routing → OPRES team, SEV 2.5 | Indicates moderate operational importance |
| Excludes FedRAMP + CloudHound tasks | These are compliance/automated tasks, not investigative work |

## File Map

```
workers/workflows/clew_investigation_plan/
  investigation_plan_workflow.py   — Workflow entry point, orchestration, Sauron update

lib/workflows/investigation_plan/
  mapper.py    — DQE/task fetching, LLM invocation, response parsing, sanitization
  plan.py      — Orchestrates generate + store, metrics emission
  progress.py  — Progress formula (80% tasks + 20% question closure)
  storage.py   — CLEW thread CRUD (create/update/get investigation plan comment)
  models.py    — Pydantic models: TaskMapping, InvestigationPlanMapping, Metadata
  prompts.py   — LLM prompt template for mapping
  task.py      — Task dataclass for serialization
```
