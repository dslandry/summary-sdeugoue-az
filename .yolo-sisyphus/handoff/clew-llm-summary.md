# LLM Summary Workflow — Deep Dive

## Goal
Generate LLM-powered summaries for Sauron entities (security incidents/tickets). The orchestrator resolves which **personas** apply to a given Sauron, then fans out independent per-persona summary generation tasks.

## Trigger Chain

```
ticket/sauron ingestion
  → trigger_ticket_llm_workflow / trigger_sauron_llm_workflow  (task)
    → trigger_llm_workflow  (task, emits event)
      → event_emitter.emit(payload, "llm_trigger", ...)
        → events.yaml routes "llm_trigger" → [llm_summary, arima, llm_q_and_a, ...]
```

**Who emits `llm_trigger`?** — `trigger_llm_workflow` task in `workers/workflows/llm/trigger_llm_workflow.py`. It is called by `trigger_ticket_llm_workflow` (on ticket ingestion) and `trigger_sauron_llm_workflow` (on sauron-level events). Also invoked by `dqe/judge/workflow.py` which calls `llm_summary.delay()` directly.

## Core Logic (Orchestrator → Fan-out)

1. **Fetch Sauron** — retrieves entity details via `sauron_client.get_sauron(id)`.
2. **Template Rule Matching** — `TenantConfigLoader.get_config(team_id, LLMFeature.LLM_SUMMARY)` loads per-tenant prompt config; `prompt_config.find_matching_rule(sauron)` selects the applicable template rule based on sauron attributes.
3. **Persona Selection** — `template_rule.get_personas(sauron)` resolves the list of personas (e.g., executive, technical, compliance).
4. **Fan-out** — For each persona, dispatches `llm_summary_persona.delay(llm_event, persona_name)` as an independent Celery task.

### Per-Persona Task (`llm_summary_persona`)
- Checks **purge** / **disabled** custom fields → skips or purges existing comments.
- Builds persona context (`build_persona_context`).
- Optionally runs **smart merge** across team members.
- Calls `generate_persona_summary` (LLM generation with retries).
- Posts summary as a custom-thread comment on the Sauron entity.
- Optionally auto-updates the Sauron's native summary field.

## Tenants Enabled (CDK config)

| Tenant | Notes |
|--------|-------|
| aws-infrasec | |
| aws-sec-physops | |
| cirt | |
| cloudops-resp-eng | |
| cloudops-sec-sup | |
| cloudsec | |
| cloudsec-china | |
| corpsec | |
| epoxy | |
| epp-am | |
| ord | |
| pipeline-test | test tenant |
| sdo-ops | |
| secops-risk-aws | |
| secops-risk-corp | |
| secops-risk-private | |
| smgs-escalations | |
| us-adc-incident | |

## Design Choices

### `lock_task` (Concurrency Control)
- **Orchestrator**: `ConcurrencyMode.WAIT_IF_FIRST` keyed on `llm_event.deduplication_id` (= sauron_id). Prevents duplicate orchestrator runs for the same sauron.
- **Per-persona task**: `ConcurrencyMode.WAIT_IF_FIRST` keyed on `(sauron_id, persona_name)`. Prevents concurrent generation for the same persona on the same sauron.

### Deduplication
- `@workflow(deduplication_window_seconds=DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS)` — **300s in prod, 30s in non-prod**. Events arriving within this window for the same sauron are deduplicated (only one execution proceeds).

### Failure Routing
- Orchestrator: SEV-3 to OPRES builder team.
- Per-persona: SEV-2.5 (higher severity since it's the actual generation).

### Time Limits
- Per-persona task: `soft_time_limit=1500s` (25 min), `time_limit=1800s` (30 min) — accounts for LLM generation latency.

### Opt-out Mechanisms
- `llm_summary_disabled` custom field → marks existing comments as disabled, skips generation.
- `llm_summary_purge` custom field → deletes existing persona comments entirely.

### Prod Safety
- `TENANTS_SKIP_SUMMARY_UPDATE_IN_PROD` list (currently empty) allows metrics-only mode without posting.
