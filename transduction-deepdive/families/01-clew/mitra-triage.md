# mitra_triage — Fan-out Orchestrator

## Identity
| Field | Value |
|-------|-------|
| Workflow | `MITRA_TRIAGE` |
| Role | Fan-out orchestrator — dispatches per-question investigation tasks |
| Trigger | `llm_workflow_event` (`LLMWorkflowEvent`) |
| Failure routing | `BuilderTeam.OPRES`, `SEV_2_5` |

## Trigger Payload
- `sauron_id` — the security incident identifier
- `sauron_alias` — human-readable alias

## Logic Flow
```
LLMWorkflowEvent received
  │
  ├─ lock_task(sauron_id, WAIT_IF_FIRST)
  │
  ├─ fetch_triage_context(sauron_id)
  │     └─ loads Sauron data → extracts unanswered questions
  │
  ├─ Fan-out: for each unanswered question
  │     └─ mitra_triage_question.delay(DQEUnansweredQuestionEvent)
  │
  └─ Emit metrics
        ├─ MitraFanoutExecution
        ├─ MitraQuestionsDispatched (count)
        └─ MitraFanoutDuration
```

## Concurrency
- `@lock_task` keyed on `sauron_id` with `WAIT_IF_FIRST` strategy
- `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` prevents duplicate triggers

## Fan-out Design
Each unanswered question becomes an independent async task via `.delay()`. This gives:
- **Parallel processing** — questions investigated concurrently
- **Independent retries** — one failure doesn't block others
- **Per-question locking** — downstream uses `action_item_id` as lock key

## Metrics (30d)
| Metric | Value |
|--------|-------|
| Succeeded | 181,982 |
| Failed | 955 (0.52%) |
| Throughput | ~7,840/day |

## Key Files
```
mitra/
├── mitra_triage.py   # Workflow entry point
└── context.py        # fetch_triage_context()
```

## Downstream
Each dispatched question triggers → [`mitra_triage_question`](./mitra-triage-question.md)
