# DQE Question Generator — Deep Dive

## Goal (Business Purpose)
Generates open investigation questions for Sauron incidents and persists them as Sauron action items. It does **not** answer questions — it only creates/updates them, then triggers the Context Answerer workflow to provide answers.

## Trigger Mechanism
- **Event type:** `llm_trigger` (listed in `events.yaml`)
- **Input:** `LLMWorkflowEvent` containing `sauron_id`, `event_timestamp_ms`, `deduplication_id`
- **No cron/schedule** — purely event-driven, triggered when an LLM workflow event fires.

## Core Business Logic (Step by Step)
1. **Fetch Sauron** — retrieves the incident object by `sauron_id`.
2. **Load existing questions** — reads current DQE action items from Sauron, deduplicates them (`clean_duplicate_questions`).
3. **Load baseline questions** — tenant-specific static question set; filtered by Sauron's `oncallCategories`.
4. **Check capacity** — compares existing count vs `config.max_generated_questions` to determine how many new questions can be added.
5. **Generate new questions (LLM)** — if capacity exists, calls `generate_new_questions_only()` with context (tickets, team, ontology) and a relevance threshold of `HIGH_RELEVANCE_SCORE`.
6. **Merge** — combines existing + baseline + new into a unified list.
7. **Sync to Sauron** — for each question:
   - If already exists → `update_action_item` (updates fields, title, stage).
   - If new → `create_action_item` (creates action item with summary, tags, custom fields).
8. **Emit downstream event** — for each newly created action item, emits `DQEUnansweredQuestionEvent` on topic `dqe_unanswered_questions` → triggers **dqe_context_answerer**.
9. **Emit metrics** — `QuestionGeneratorDuration`, `QuestionGeneratorExecution`, `QuestionsGenerated`.

## Tenants Enabled
- **cloudsec** (prod + beta)
- **ord** (prod + beta)
- **pipeline-test**

## Design Choices Visible in Code
| Pattern | Detail |
|---------|--------|
| **Concurrency lock** | `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` keyed on `deduplication_id` — prevents parallel runs for same incident |
| **Failure routing** | Routed to `BuilderTeam.OPRES` at `SEV_2_5` severity |
| **Notification suppression** | All Sauron writes include `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` to avoid spamming oncall |
| **Capacity gating** | Won't call LLM if no capacity — saves cost |
| **Category filtering** | Baseline questions pruned by Sauron's oncall categories before merge |
| **Idempotent sync** | Existing questions updated in-place; new ones created — safe to re-run |
| **Metrics namespace** | `Transduction/CLEW` — indicates this is part of the CLEW product |

## Inter-Workflow Calls
| Type | Target | Mechanism |
|------|--------|-----------|
| **Event emission** | `dqe_context_answerer` | `self.event_emitter.emit(DQEUnansweredQuestionEvent, "dqe_unanswered_questions")` |
| **No `.delay()` calls** | — | This workflow does not chain via delay |
| **Upstream trigger** | `llm_trigger` event group | Shared with `arima`, `llm_summary`, `issue_redirect_suggestion`, etc. |

## Key Dependencies
- `transduction_lambda.lib.dynamic_question_engine` — question generation, configuration, constants
- `sauron_llm_attributes_configuration` — ontology mapping
- Sauron service — action item CRUD
- LLM (via `generate_new_questions_only`) — question generation with relevance scoring
