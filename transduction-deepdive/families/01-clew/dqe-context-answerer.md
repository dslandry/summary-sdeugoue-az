# DQE Context Answerer

## Purpose
Answer open security questions from Sauron context using Claude Sonnet 4. Pure context-in/answer-out — no tools, no multi-turn memory.

## Trigger
`dqe_unanswered_questions` event (emitted by `dqe_question_generator`)

## Core Logic

```
Event received (sauron_id, sauron_alias)
  → Fetch Sauron object via get_sauron()
  → Extract processable questions (skip closed/Triage-stage)
  → Build context (ticket updates, team info, ontology via cache-pointed content blocks)
  → Batch questions (15 per call)
  → For each batch:
      Strands Agent → Claude Sonnet 4 (us.anthropic.claude-sonnet-4-6)
        - Extended thinking (10,000 budget tokens)
        - Structured output: BatchAnswerResponse
        - No tools, NullConversationManager, CacheConfig(strategy="auto")
  → Persist each answer: upsert_clew_answer(action_item_id, answer)
  → Emit dqe_answers_ready per answered question
```

## Event Flow
| Direction | Workflow | Event |
|-----------|----------|-------|
| Upstream → | `dqe_question_generator` | `dqe_unanswered_questions` |
| Parallel ← | `mitra_triage_question` | also triggered by `dqe_unanswered_questions` |
| Downstream → | `dqe_judge` | `dqe_answers_ready` |

## Tenants (3/25)
`cloudsec`, `ord`, `pipeline-test`

## Metrics (30d)
- **186,329** succeeded, **1,380** failed (0.74% failure rate)
- ~7,756 executions/day
- Namespace: `Transduction/CLEW`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| No tools | Pure context-only answering; all info pre-loaded as prompt |
| Batch size = 15 | Balances 16,384 output token limit vs latency |
| Extended thinking (10k) | Chain-of-thought for complex security questions |
| Structured output | `BatchAnswerResponse` → list of `MappedLLMAnswer`, no parsing |
| WAIT_IF_FIRST concurrency | `@lock_task` prevents duplicate processing per sauron_id |
| Prompt caching | Large context prefix (tickets/ontology) cached via Bedrock |
| Dedup window | Avoids re-processing within short time window |
| Quota manager / sticky key | Per-sauron_id boto session for rate-limit fairness |

## Key Files
- `dqe/context_answerer/workflow.py` — single file, no separate tools/config
- `mitra/lib/constants.py` — model ID
- `events.yaml` — event routing
- `TransductionWorkflowsCDK/lib/config/tenants.ts` — tenant enablement
