# dqe_judge Workflow — Deep Dive

## Goal

Evaluate all collected answers to a Dynamic Question Engine (DQE) question and produce a **Verdict** — deciding whether the question is resolved, assigning a confidence score, and updating the Sauron action item accordingly.

## Trigger

- **Event:** `dqe_answers_ready` (defined in `events.yaml`)
- **Input:** `DQEAnswersReadyEvent` containing `action_item_id`, `sauron_alias`, `sauron_id`, `event_timestamp_ms`
- **Concurrency:** `WAIT_IF_FIRST` lock per `action_item_id` — serializes concurrent evaluations for the same question.

## Core Logic

### 1. Data Gathering
- Fetches the action item from Sauron.
- Parses the question via `QuestionWithAnswers.from_task()`.
- Retrieves all CLEW thread comments as `Answer` objects (human + automation).

### 2. Judge Agent (LLM)
- Creates a **Strands Agent** (`create_judge_agent`) using:
  - Model: `MITRA_MODEL_ID` (Bedrock) with extended thinking enabled (10k budget tokens).
  - Structured output: `Verdict` Pydantic model.
  - System prompt: JSON Sauron context + judge-specific instructions.
  - No tools — pure evaluation.
- Prompt (`build_verdict_prompt`): formats question + all answers (tagged HUMAN/AUTO with confidence).
- Returns a `Verdict` with: `answer_summary`, `context_provides_answer`, `evidence_provided`, `investigation_confidence_score` (0-10), `is_closed`, `worklog_summary`, `sources`, `missing_info`.

### 3. Advisor Pipeline (`_run_advisor_pipeline`)

Three sequential stages:

#### a) Pattern Checks (deterministic anti-hallucination)
- Checkers: `FAKE_USER`, `SUSPICIOUS_LINK`, `DATE_HALLUCINATION`
- Runs against `answer_summary + worklog_summary` with answer context as ground truth.
- Returns list of flagged hallucination texts (empty = clean).

#### b) Advisor Review (LLM self-correction)
- Only runs if pattern checks flagged issues.
- Feeds hallucination list back to the **same agent** (conversation history preserved, `clear=False`).
- Loops up to **2 rounds** (`MAX_ADVISOR_ROUNDS`).
- If still unclean after 2 rounds: caps confidence at 5.0, sets `is_closed=False`, appends warning.

#### c) Polish (deterministic content bar raiser)
- `ContentBarRaiserManager` checks for customer names, discouraged words.
- Auto-regenerates `answer_summary` section if issues found.

### 4. Apply Verdict
- Updates action item: state → "Complete" (if closed) or "New".
- Writes worklog summary, custom fields (confidence level, sources, timestamps).
- Tracks `CLEW_MINIMAL_ANSWER_FIELD` timestamp when ≥2 automation answers lead to closure.

### 5. Metrics
- `JudgeDuration`, `JudgeExecution`, `QuestionsClosed`, `JudgeConfidence`, `JudgeSources` — all under `Transduction/CLEW` namespace.
- `CLEWMinimalAnswerDuration` — time from event to minimal-answer milestone.

## Downstream Triggers

After verdict is applied, the workflow fires **two** downstream workflows:

1. **`llm_summary.delay(llm_event)`** — regenerates the overall LLM summary for the Sauron.
2. **`triage_decision.delay(llm_event)`** — re-evaluates triage/routing based on new information.

Both receive an `LLMWorkflowEvent` with `DeduplicationType.SAURON`.

## Tenants / Configuration

- Registered as `DQE_JUDGE = 'dqe_judge'` in `TransductionWorkflowsCDK/lib/config/workflows.ts`.
- Failure routing: `PLATFORM_SDE` team, `SEV_2_5` severity.
- Deduplication window: `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS`.
- Tenant config directory was not found at the expected path (may have been restructured); the workflow uses `self.tenant.team_id` at runtime.

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Extended thinking (10k tokens) | Complex multi-answer synthesis needs reasoning space |
| Structured output (`Verdict` Pydantic) | Type-safe, deterministic field extraction from LLM |
| Deterministic checks before LLM revision | Cheap pattern matching catches obvious hallucinations without burning LLM tokens |
| Same-agent revision (clear=False) | Agent retains full context (question + answers + first verdict) for coherent self-correction |
| Max 2 advisor rounds then downgrade | Prevents infinite loops; graceful degradation over hard failure |
| NullConversationManager | Manual control of message history (clear/keep) rather than auto-truncation |
| WAIT_IF_FIRST concurrency lock | Prevents duplicate evaluations racing on the same action item |
| Confidence cap (AI-only ≤ 8.0) | Human confirmation required for highest confidence — encoded in model field description |
| Fires llm_summary + triage_decision | Judge verdict changes the information landscape; downstream must re-evaluate |

## File Map

```
dqe/judge/
├── workflow.py   — orchestration, apply_verdict, metrics, downstream dispatch
├── advisor.py    — invoke_judge, run_pattern_checks, run_advisor_review, polish_answer_summary
├── agent.py      — create_judge_agent (Bedrock model config, system prompt)
├── model.py      — Verdict pydantic model, custom field serialization
└── prompt.py     — build_verdict_prompt (question + answers formatting)
```
