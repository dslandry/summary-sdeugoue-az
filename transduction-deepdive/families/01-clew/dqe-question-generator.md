# DQE Question Generator

## Goal

Generates open investigation questions for Sauron incidents and persists them as Sauron action items. Does **not** answer questions — only creates/updates them, then triggers the Context Answerer workflow to provide answers.

## Trigger Mechanism

- **Type:** Event-driven
- **Events:** `llm_trigger` (via `LLMWorkflowEvent`)
- **Input:** `sauron_id`, `event_timestamp_ms`, `deduplication_id`

## Core Business Logic

1. **Fetch Sauron** — retrieve incident by `sauron_id`
2. **Load existing questions** — read current DQE action items, deduplicate (`clean_duplicate_questions`)
3. **Load baseline questions** — tenant-specific static set, filtered by Sauron's `oncallCategories`
4. **Check capacity** — compare existing count vs `config.max_generated_questions`
5. **Generate new questions (LLM)** — if capacity exists, call `generate_new_questions_only()` with context and relevance threshold `HIGH_RELEVANCE_SCORE`
6. **Merge** — combine existing + baseline + new into unified list
7. **Sync to Sauron** — update existing action items in-place; create new ones with summary, tags, custom fields
8. **Emit downstream event** — for each new action item, emit `DQEUnansweredQuestionEvent` on topic `dqe_unanswered_questions` → triggers **dqe_context_answerer**
9. **Emit metrics** — `QuestionGeneratorDuration`, `QuestionGeneratorExecution`, `QuestionsGenerated`

## Tenants Enabled

3/25 tenants: **cloudsec** (prod+beta), **ord** (prod+beta), **pipeline-test**

## Design Choices & Tradeoffs

| Pattern | Detail |
|---------|--------|
| Concurrency lock | `@lock_task(ConcurrencyMode.WAIT_IF_FIRST)` keyed on `deduplication_id` |
| Capacity gating | Won't call LLM if no capacity — saves cost |
| Notification suppression | Sauron writes use `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` |
| Category filtering | Baseline questions pruned by oncall categories before merge |
| Idempotent sync | Existing questions updated in-place; new ones created — safe to re-run |
| Failure routing | Routed to `BuilderTeam.OPRES` at `SEV_2_5` |

## Production Impact & Metrics

| Metric | Value |
|--------|-------|
| 30d succeeded | 293,912 |
| 30d failed | 1,182 (0.40%) |
| Per day (CW) | ~116 |
| Per week | ~1,043 |
| Namespace | `Transduction/CLEW` |

Output: Investigation questions persisted as Sauron action items.

## Code References

| Component | Location |
|-----------|----------|
| Workflow handler | `transduction_lambda/workflows/clew/dqe_question_generator/` |
| Question engine | `transduction_lambda/lib/dynamic_question_engine/` |
| Event config | `events.yaml` → `llm_trigger` |
| Downstream event | `DQEUnansweredQuestionEvent` → `dqe_unanswered_questions` topic |
| Ontology mapping | `sauron_llm_attributes_configuration` |
