# DQE Judge

## Purpose
Evaluate answer quality, detect hallucinations, and trigger downstream workflows (`llm_summary` + `triage_decision`). Produces a **Verdict** with confidence score for each DQE question.

## Trigger
`dqe_answers_ready` event (emitted by `dqe_context_answerer`)

## Core Logic

```
Event received (action_item_id, sauron_alias, sauron_id)
  → Fetch action item from Sauron
  → Parse QuestionWithAnswers, retrieve all CLEW thread comments
  → Judge Agent (Strands, Bedrock extended thinking 10k):
      - Structured output: Verdict pydantic model
      - Fields: answer_summary, confidence_score (0-10), is_closed, sources, etc.
      - AI confidence capped at 8.0 (human needed for higher)
  → Advisor Pipeline:
      a) Pattern checks: FAKE_USER, SUSPICIOUS_LINK, DATE_HALLUCINATION
      b) If flagged → same-agent revision (clear=False, up to 2 rounds)
         - Still unclean after 2 rounds → confidence capped at 5.0, is_closed=False
      c) Content polish (ContentBarRaiserManager: customer names, discouraged words)
  → Apply Verdict:
      - Update action item state (Complete/New)
      - Write worklog, custom fields, timestamps
  → Fire downstream: llm_summary.delay() + triage_decision.delay()
```

## Event Flow
| Direction | Workflow | Event |
|-----------|----------|-------|
| Upstream → | `dqe_context_answerer` | `dqe_answers_ready` |
| Downstream → | `llm_summary` | `LLMWorkflowEvent` (SAURON dedup) |
| Downstream → | `triage_decision` | `LLMWorkflowEvent` (SAURON dedup) |

## Tenants (2/25)
`cloudsec`, `ord`

## Metrics (30d)
- **1,630,440** succeeded, **288** failed (0.018% failure rate)
- ~65,468 executions/day — **HIGHEST VOLUME** Clew workflow
- Namespace: `Transduction/CLEW`
- Emits: `JudgeDuration`, `JudgeExecution`, `QuestionsClosed`, `JudgeConfidence`, `JudgeSources`, `CLEWMinimalAnswerDuration`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Extended thinking (10k) | Complex multi-answer synthesis needs reasoning space |
| Structured output (Verdict) | Type-safe field extraction, no parsing ambiguity |
| Deterministic checks before LLM revision | Cheap pattern matching catches obvious hallucinations first |
| Same-agent revision (clear=False) | Preserves full conversation context for coherent self-correction |
| Max 2 advisor rounds then downgrade | Prevents infinite loops; graceful degradation over hard failure |
| Confidence cap 8.0 (AI-only) | Human confirmation required for highest confidence |
| Hallucination → cap 5.0 | Persistent hallucination degrades trust, doesn't hard-fail |
| WAIT_IF_FIRST concurrency lock | Serializes evaluations per action_item_id |
| Fires llm_summary + triage_decision | Verdict changes information landscape; downstream must re-evaluate |

## Key Files
```
dqe/judge/
├── workflow.py   — orchestration, apply_verdict, metrics, downstream dispatch
├── advisor.py    — pattern checks, advisor review loop, polish
├── agent.py      — create_judge_agent (Bedrock config, system prompt)
├── model.py      — Verdict pydantic model, field serialization
└── prompt.py     — build_verdict_prompt (question + answers formatting)
```
