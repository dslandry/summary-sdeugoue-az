# Clew Family Overview

## Family Summary

The Clew family is Transduction's **LLM-powered investigation and triage pipeline**. It receives
security findings (Saurons), generates investigative questions, answers them via multiple AI agents,
judges answer quality, produces per-persona summaries, and recommends triage actions
(KEEP/DROP/DOWNGRADE/REDIRECT). A secondary path handles action-item-driven investigation planning.

**Business value:** Automates analyst triage at scale — 3.6M workflow executions/month across 13+
tenants (cloudsec ~68%, ord, aws-infrasec, cirt, corpsec, smgs-escalations, +7 more).

---

## Architecture Diagram

```
 TRIGGERS                          MAIN PIPELINE
 ════════                          ═════════════
                                                          ┌─────────────────────┐
 sauron_created ──┐                                       │ llm_summary_persona │
 sauron_updated ──┤                                       │  (fan-out/persona)  │
                  ▼                                       └──────────▲──────────┘
 ┌──────────────────────────────┐                                   │
 │ start_sauron_llm_workflow    │──── llm_trigger ─────┐            │
 │         (router)             │                      │   ┌────────┴────────┐
 └──────────────────────────────┘                      ├──▶│   llm_summary   │
                                                       │   │  (orchestrator) │
                                                       │   └─────────────────┘
                                                       │
                                                       │   ┌─────────────────┐
                                                       ├──▶│   llm_q_and_a   │ (parallel)
                                                       │   └─────────────────┘
                                                       │
                                                       ▼
                                          ┌────────────────────────┐
                                          │ dqe_question_generator │
                                          └───────────┬────────────┘
                                                      │ dqe_unanswered_questions
                                          ┌───────────┼───────────────┐
                                          ▼                           ▼
                                ┌───────────────────┐   ┌─────────────────────────┐
                                │dqe_context_answerer│   │ mitra_triage_question   │
                                │  (batch, no tools) │   │    (Mitra + tools)      │
                                └─────────┬─────────┘   └────────────┬────────────┘
                                          │                          │
                                          └──────────┬───────────────┘
                                                     │ dqe_answers_ready
                                                     ▼
                                            ┌─────────────────┐
                                            │    dqe_judge    │
                                            └────────┬────────┘
                                          ┌──────────┼──────────────┐
                                          ▼                         ▼
                                ┌─────────────────┐    ┌────────────────────────┐
                                │   llm_summary   │    │  dqe_triage_decision   │
                                │ (orchestrator)  │    │ KEEP/DROP/DOWNGRADE/   │
                                └────────┬────────┘    │      REDIRECT          │
                                         │             └────────────────────────┘
                                         ▼
                                ┌─────────────────────┐
                                │ llm_summary_persona │
                                │  (fan-out/persona)  │
                                └─────────────────────┘

 SIDE PATHS
 ══════════
                  ┌─────────────────┐
 sauron_created ─▶│mitra_triage     │  (standalone Mitra, tools)
                  └─────────────────┘

                  ┌──────────────────────────┐     ┌─────────────────────────────┐
 actionitem     ─▶│ clew_investigation_plan  │────▶│ clew_task_agent_orchestrator│
 _created         │ (questions ↔ tasks)      │     │    (dispatches agents)      │
                  └──────────────────────────┘     └─────────────────────────────┘

                  ┌────────────────────────┐
 sauron_created ─▶│ clew_staleness_checker │  (self-schedules every 30 min)
                  └────────────────────────┘
```

---

## 30-Day Metrics

| Workflow | 30d Volume | Failure Rate | Notes |
|----------|-----------|-------------|-------|
| start_sauron_llm_workflow | 3,592,368 | — | Router, entry point |
| llm_summary_persona | 2,491,108 | 1.86% | ⚠️ Highest failure rate |
| llm_summary | 2,203,436 | 0.028% | Orchestrator |
| dqe_judge | 1,630,440 | 0.018% | |
| dqe_triage_decision | 1,258,953 | 0.004% | Near-zero failures |
| llm_q_and_a | 435,971 | 0.0% | |
| dqe_question_generator | 293,912 | 0.40% | |
| mitra_triage_question | 210,143 | 0.18% | |
| dqe_context_answerer | 186,329 | 0.74% | |
| mitra_triage | 181,982 | 0.52% | |
| clew_investigation_plan | 2,951 | 0.0% | Action-item path |
| clew_task_agent_orchestrator | 2,541 | — | |
| clew_staleness_checker | 1,877 | 0.0% | Self-scheduling |

**Total family volume:** ~14.7M executions / 30 days

---

## Cross-Workflow Connections

| Event / Signal | Producer | Consumer(s) |
|----------------|----------|-------------|
| `llm_trigger` | start_sauron_llm_workflow | dqe_question_generator, llm_q_and_a, llm_summary |
| `dqe_unanswered_questions` | dqe_question_generator | dqe_context_answerer, mitra_triage_question |
| `dqe_answers_ready` | dqe_context_answerer + mitra_triage_question | dqe_judge |
| judge verdict | dqe_judge | llm_summary, dqe_triage_decision |
| persona fan-out | llm_summary | llm_summary_persona (N instances) |
| `actionitem_created` | external | clew_investigation_plan, clew_task_agent_orchestrator |
| self-schedule (30 min) | clew_staleness_checker | clew_staleness_checker |

---

## Key Observations

- **llm_summary_persona** has the highest failure rate (1.86%) — likely LLM timeout/throttling
- The DQE sub-pipeline uses a **dual-answerer pattern**: batch (no tools) + Mitra (with tools)
- **Fan-out multiplier**: llm_summary → llm_summary_persona explains the 2.2M → 2.5M volume jump
- Investigation path (clew_investigation_plan) is low-volume (~3K/month), action-item-driven only
- Router sees 3.6M but downstream totals exceed this due to fan-out and parallel paths
