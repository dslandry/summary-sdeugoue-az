# Workflow: `llm_summary_persona`

## Purpose

Generate a single persona's LLM summary section for a security incident. Builds context, calls the LLM, parses the response, and posts it to a tagged custom thread on the Sauron entity.

## Trigger

**Not event-driven.** Called via `.delay()` from the `llm_summary` orchestrator — one invocation per resolved persona.

## Core Logic

1. **Opt-out check** — If `llm_summary_disabled` → mark existing comments disabled and exit. If `llm_summary_purge` → delete persona comments and exit.
2. **Smart merge** — If auto-update enabled, runs `execute_smart_merging_workflow()` to reconcile existing thread comments.
3. **Build persona context** — Gathers sauron data, tickets, ontology, slack messages per `ContextBuilderConfig` flags.
4. **Generate prompt** — `PersonaSections.get_prompt(sauron_data)` produces structured prompt from schema + sections.
5. **Call LLM** — Sends system prompt + context items to LLM with retries.
6. **Parse response** — `SummaryParser` extracts structured sections from LLM output.
7. **Post to custom thread** — Writes to `LLM_SUMMARY_THREAD_NAME` thread, tagged with persona/variant name via `CacheableCustomField.LLM_SUMMARY_PERSONA`.
8. **Post variants** — Each `SummaryVariantConfig` produces a filtered subset posted as a separate tagged comment.
9. **Auto-update** — If `AutoUpdateConfig.is_enabled()` and conditions pass, writes summary directly to Sauron's `summary` field.

## Two-Pass Generation

If full-context generation returns no output, falls back to **incremental** strategy:
- Uses `incremental_changes` context builder (includes previous LLM summary + recent updates only).
- Prevents empty summaries when full context is too large or stale.

## Personas (per-tenant enums)

| Enum | Personas |
|------|----------|
| DefaultPersonaEnum | EXECUTIVE, DEFAULT |
| CloudsecPersonaEnum | DEFAULT, WSM_SERVICE_TEAM, WSM_ENGINEER, SERVICE_TEAM, MITRA_TRIAGE |
| Other tenants | DEFAULT only |

## Context Builder Strategies

| Strategy | Use Case | Key Flags |
|----------|----------|-----------|
| `default` | First-time / full generation | `include_summary=False`, `exclude_arima_ctas=True` |
| `incremental_changes` | Fallback / updates | `include_llm_summary=True`, `exclude_arima_ctas=True` |

Available context flags: `include_summary`, `include_llm_summary`, `include_related_items`, `include_slack`, `include_tasks`, `include_dqe_questions`, `include_ontology`, `filter_robot_worklogs`, `include_generation_time`.

## Concurrency & Time Limits

| Mechanism | Config |
|-----------|--------|
| `lock_task` | `ConcurrencyMode.WAIT_IF_FIRST` keyed on `(sauron_id, persona_name)` |
| Soft time limit | 1500s (25 min) |
| Hard time limit | 1800s (30 min) |

## Metrics (30-day)

| Metric | Value |
|--------|-------|
| Succeeded | 2,491,108 |
| Failed | 47,191 (1.86% — **highest failure rate in family**) |
| Daily volume | ~43,491 |

High failure rate attributed to LLM generation timeouts, context size limits, and transient API errors.

## Failure Routing

- SEV-2.5 to OPRES team (higher severity than orchestrator since this is actual generation).

## Design Highlights

- **Dry-run support** — accepts pre-resolved params + custom thread name for testing without production side effects.
- **Variant system** — one persona config produces multiple output views (e.g., executive vs. detailed).
- **Content quality** — discouraged words filtering + content quality config applied at generation and posting.
- **Graceful degradation** — team config fetch failures default `team_members` to `[]`.
- **Metrics-rich** — emits generation duration, disabled/purged counts, variant lengths, per-persona dimensions.
