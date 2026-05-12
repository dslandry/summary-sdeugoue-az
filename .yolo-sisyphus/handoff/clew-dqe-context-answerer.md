# DQE Context Answerer Workflow — Deep Dive

## Goal
Answer open security investigation questions using Sauron context (tickets, ontology, attachments) via a Strands/Mitra agent, persist answers to CLEW, and emit events for downstream judging.

## Trigger
- **Event:** `dqe_unanswered_questions` (defined in `events.yaml`)
- **Input models:** `DQEUnansweredQuestionEvent` or `LLMWorkflowEvent` (carries `sauron_id`, `sauron_alias`, `event_timestamp_ms`)

## Core Logic (Step by Step)
1. **Resolve event** — accept either `DQEUnansweredQuestionEvent` or `LLMWorkflowEvent`.
2. **Fetch Sauron** — call `get_sauron(sauron_id)` to retrieve the full Sauron object.
3. **Extract questions** — `get_questions_in_workflow_format()` returns existing questions with answers; filter to processable ones via `_should_process` (skip closed questions still in Triage stage).
4. **Build context** — gather related ticket updates (`get_sauron_ticket_updates`), team info, and assemble prompt items via `get_user_prompt_with_cache` using `sauron_context_prompt_items_producer`.
5. **Batch answering** — split questions into batches of 15 (`CONTEXT_ANSWERER_BATCH_SIZE`). For each batch:
   - Create a fresh `Agent` (Strands) with the Mitra model (`us.anthropic.claude-sonnet-4-6`), extended thinking (10 000 budget tokens), structured output (`BatchAnswerResponse`), and no tools.
   - Invoke agent with JSON-formatted questions; parse structured `BatchAnswerResponse`.
6. **Persist & emit** — for each answered question:
   - `upsert_clew_answer(action_item_id, answer)` writes to CLEW.
   - Emit `dqe_answers_ready` event (consumed by `dqe_judge` workflow).
7. **Metrics** — emit duration, execution count, and questions-answered metrics to `Transduction/CLEW` namespace.

## Tenants Enabled
| Tenant | Notes |
|--------|-------|
| `cloudsec` | Appears twice (likely gamma + prod) |
| `pipeline-test` | Test tenant |
| `ord` | Appears twice (likely gamma + prod) |

## Design Choices
| Choice | Rationale |
|--------|-----------|
| **Strands Agent with structured output** | Forces well-typed `BatchAnswerResponse` (list of `MappedLLMAnswer`) — no free-form parsing needed. |
| **No tools on agent** | Pure context-in / answer-out; all context pre-loaded into the conversation as cache-pointed content blocks. |
| **Batch size = 15** | Balances token budget (max 16 384 output tokens) against latency per invocation. |
| **Extended thinking enabled** (10 000 budget) | Allows chain-of-thought reasoning for complex security questions without exposing it in output. |
| **`NullConversationManager`** | Single-turn; no memory needed between batches. |
| **`CacheConfig(strategy="auto")`** | Leverages Bedrock prompt caching for the large context prefix (tickets, ontology). |
| **`@lock_task` with `ConcurrencyMode.WAIT_IF_FIRST`** | Prevents duplicate processing for the same `sauron_id`; second invocation waits for first to finish. |
| **Deduplication window** | Uses `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` to avoid re-processing within a short window. |
| **Quota manager / sticky key** | Routes to a specific boto session per `sauron_id` for rate-limit fairness. |

## Inter-Workflow Calls
| Direction | Workflow | Event |
|-----------|----------|-------|
| **Upstream →** | `dqe_question_generator` | Emits `dqe_unanswered_questions` which triggers this workflow |
| **Parallel ←** | `mitra_triage_question` | Also triggered by `dqe_unanswered_questions` |
| **Downstream →** | `dqe_judge` | Triggered by `dqe_answers_ready` emitted per answered question |

## Key Files
- `workflow.py` — sole file in `dqe/context_answerer/` (no separate tools/config)
- `mitra/lib/constants.py` — `MITRA_MODEL_ID = "us.anthropic.claude-sonnet-4-6"`
- `events.yaml` — event routing
- `TransductionWorkflowsCDK/lib/config/tenants.ts` — tenant enablement
