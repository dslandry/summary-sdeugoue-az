# Workflow: `llm_summary` (Orchestrator)

## Purpose

Orchestrate multi-persona LLM summary generation for security incidents. Resolves which personas apply to a Sauron entity, then fans out independent per-persona generation tasks.

## Trigger

**Event:** `llm_trigger` (routed via events.yaml)

Emitted by the trigger chain:
```
sauron/ticket/comment/actionitem events
  → start_*_llm_workflow (router)
    → trigger_llm_workflow (emits "llm_trigger")
      → llm_summary (this workflow)
```

Also invoked directly by `dqe/judge/workflow.py` via `llm_summary.delay()`.

## Core Logic

1. **Fetch Sauron** — `sauron_client.get_sauron(id)` retrieves entity details.
2. **Opt-out check** — If `llm_summary_disabled` or `llm_summary_purge` custom fields are set, skip or purge existing comments and exit.
3. **Tenant config** — `TenantConfigLoader.get_config(team_id, LLMFeature.LLM_SUMMARY)` loads per-tenant prompt configuration.
4. **Template rule matching** — `prompt_config.find_matching_rule(sauron)` selects the applicable rule based on sauron attributes.
5. **Persona resolution** — `template_rule.get_personas(sauron)` evaluates `exclude_if` conditions and yields applicable `PersonaSections`.
6. **Fan-out** — For each persona: `llm_summary_persona.delay(llm_event, persona_name)`.

## Concurrency & Deduplication

| Mechanism | Config |
|-----------|--------|
| `lock_task` | `ConcurrencyMode.WAIT_IF_FIRST` keyed on `sauron_id` |
| Dedup window | 300s (prod), 30s (non-prod) |
| Effect | Events for the same sauron within the window execute only once |

## Enabled Tenants (18)

corpsec, ord, cirt, cloudsec, epoxy, epp-am, aws-infrasec, cloudops-resp-eng, cloudops-sec-sup, secops-risk-aws, secops-risk-corp, secops-risk-private, smgs-escalations, sdo-ops, us-adc-incident, assets-opres, leip, cloudsec-china

## Metrics (30-day)

| Metric | Value |
|--------|-------|
| Succeeded | 2,203,436 |
| Failed | 621 (0.028%) |
| Daily volume | ~75,037 |

## Failure Routing

- SEV-3 to OPRES builder team.

## Opt-out Mechanisms

- `llm_summary_disabled` custom field → marks existing comments as disabled, skips generation.
- `llm_summary_purge` custom field → deletes existing persona comments entirely.
- `TENANTS_SKIP_SUMMARY_UPDATE_IN_PROD` list allows metrics-only mode without posting.

## Key Dependencies

- `sauron_client` — entity fetch
- `TenantConfigLoader` — per-tenant prompt config resolution
- `event_emitter` — upstream event emission
- `llm_summary_persona` — downstream per-persona generation task
