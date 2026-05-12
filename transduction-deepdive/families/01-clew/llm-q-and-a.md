# LLM Q&A

## Goal
Extract structured attributes from Sauron security issues by asking LLM-powered questions against ticket/sauron context, then persist answers and trigger downstream actions (tags, custom fields, action items, ontology ingestion).

## Trigger
- `llm_trigger` event → `llm_q_and_a`
- `retrofit_trigger_q_and_a` → `retrofit_llm_q_and_a` (backfill with low priority via `message_group_id="llm_q_and_a_retrofit"`)

## Core Logic

```
Event received (sauron_id, ticket_id, scopes)
  → Step 1 — Validate: fetch Sauron, skip if not found
  → Step 2 — Ticket Fetching (Celery chord for parallelism):
      - Scopes all/all+cr: fetch ALL related tickets in parallel chord
      - Single ticket_id: fetch directly
      - Retrofit: pull IDs from sauron.relatedItems + primaryItem
  → Step 3 — Team Config: fetch oncall engineers + triage questions
  → Step 4 — Attribute Config (S3):
      - Load from s3://llm/tenants/{team_id}/questions
      - Each: attribute_name, type, prompt, scope, condition, actions, choices
      - Group by scope (all, all+cr, sauron, ticket)
  → Step 5 — Question Preparation:
      - Build context per scope, render questions with generic XML tags
      - Evaluate mongoquery conditions, skip non-matching
  → Step 6 — LLM Invocation & Persistence:
      - Call LLM with context + rendered questions per scope
      - Save answers to DynamoDB (standard + ontology types)
      - Push triage answers to Sauron service (cloudsec only)
  → Step 7 — Attribute Processing (async):
      - Group by action type → execute:
        custom_team_attribute | tags | create_task | flag_issue |
        create_custom_thread | invoke_lambda_async
```

## Tenants (7/25)
`cloudsec`, `ord`, `cirt`, `aws-infrasec`, `smgs-escalations`, `cloudsec-china`, `pipeline-test`

## Metrics (30d)
- **435,971** succeeded, **0** failed (0% failure rate)
- ~13,155 executions/day
- Namespace: `Transduction/CLEW`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Celery chord for tickets | Parallel fetch avoids sequential bottleneck |
| Scope-based question grouping | Controls what context the LLM sees per question set |
| Generic XML tags (question0, question1) | Prevents attribute names from influencing LLM output |
| mongoquery conditions | Teams define questions that fire only for specific issue states |
| Dedup window + SKIP lock | Prevents duplicate processing per sauron event |
| Permanent lock for create_task | Prevents action item re-creation on re-runs |
| Retrofit message_group_id | SQS FIFO ordering; backfill doesn't starve real-time |
| S3-based config | Teams self-serve question definitions without code deploys |

## Key Files
- `workers/workflows/llm/q_and_a/llm_q_and_a_workflow.py` — main orchestrator
- `workers/workflows/llm/q_and_a/process_attributes_llm_workflow.py` — post-Q&A actions
- `workers/workflows/llm/q_and_a/retrofit_llm_q_and_a_workflow.py` — backfill entry
- `SauronLlmAttributesConfiguration/src/.../models.py` — AttributeConfiguration schema
- `configuration/events.yaml` — event routing
- `TransductionWorkflowsCDK/lib/config/tenants.ts` — tenant enablement
