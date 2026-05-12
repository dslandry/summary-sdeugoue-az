# LLM Trigger/Router Workflows — Deep Dive

## Overview

Four "starter" workflows act as **routers** that filter incoming Sauron/ticket events and dispatch them to the unified `trigger_llm_workflow` task, which emits an `llm_trigger` event (via `EventSource.LLM_SAURON`). All share `forced_workflow_name = START_LLM_WORKFLOW_NAME`.

---

## 1. `start_sauron_llm_workflow`

| Aspect | Detail |
|--------|--------|
| **Triggering events** | `sauron_created`, `sauron_updated` |
| **Filtering** | `target_type == "saurons"` (ignores non-issue updates); calls `should_send_sauron_update()` which checks monitored fields (base + tenant-specific via `LLM_TRIGGER_CONFIGS`) and excludes changes by certain authors |
| **Dispatch** | `trigger_sauron_llm_workflow` → `trigger_llm_workflow` (event_type=`SAURON`) |
| **Failure routing** | PLATFORM_SDE team, SEV 2.5 |

---

## 2. `start_sauron_actionitems_llm_workflow`

| Aspect | Detail |
|--------|--------|
| **Triggering events** | `actionitem_created`, `actionitem_updated` |
| **Filtering** | `lastUpdatedBy.userType == "employee"` — skips bot/system updates |
| **Dispatch** | `trigger_sauron_llm_workflow` → `trigger_llm_workflow` (event_type=`SAURON`) |
| **Metrics** | Emits `SauronLLMWorkflowActionItemProcessed` |
| **Failure routing** | OPRES team, SEV 2.5 |

---

## 3. `start_sauron_comments_llm_workflow`

| Aspect | Detail |
|--------|--------|
| **Triggering events** | `comment_created`, `comment_updated` |
| **Filtering** | Accepts if: (a) `threadName == "llm-summary"` AND author is employee, OR (b) thread is in tenant's `comment_trigger_thread_names` AND author is NOT `transduction-workflows` |
| **Dispatch** | Fetches full sauron via `sauron_client.get_sauron(id)`, then `trigger_sauron_llm_workflow` → `trigger_llm_workflow` (event_type=`SAURON`) |
| **Metrics** | Emits `SauronLLMWorkflowCommentProcessed` |
| **Failure routing** | OPRES team, SEV 2.5 |

---

## 4. `start_outbound_ticket_llm_workflow`

| Aspect | Detail |
|--------|--------|
| **Triggering events** | `outbound_ticket_modified` |
| **Filtering** | (1) Ticket must have `related_items` in DB (tracked); (2) `ignore_ticket_update()` checks updated fields against ignore list; (3) Ticket must still exist (via Tickety/Maxis lookup — if not found, marks all related items as `unauthorized` and skips) |
| **Dispatch** | For **each** related item: calls both `trigger_ticket_llm_workflow` (event_type=`PRIMARY_ITEM` or `RELATED_ITEM`) AND `trigger_sauron_llm_workflow` (event_type=`SAURON`) |
| **Side effects** | Resets `unauthorized=False` on related items when ticket is accessible |

---

## Downstream: `trigger_llm_workflow` (the common sink)

All routers converge on `trigger_llm_workflow` (a Celery `@task` with `ignore_result=True`):

```python
self.event_emitter.emit(payload, "llm_trigger", event_source=EventSource.LLM_SAURON, ...)
```

This emits an **`llm_trigger`** event carrying an `LLMWorkflowEvent` payload with:
- `deduplication_id` / `deduplication_type` (always `SAURON`)
- `event_type`: one of `SAURON`, `PRIMARY_ITEM`, `RELATED_ITEM`
- `sauron_id`, `sauron_alias`, optional `ticket_id`
- Timestamps: `event_timestamp_ms`, `source_timestamp_s`, `ingestion_timestamp_s`

The `llm_trigger` event is then consumed by downstream LLM processing workflows (configured elsewhere in events.yaml under the `llm_trigger` key).

---

## Tenant Configuration (`LLM_TRIGGER_CONFIGS`)

Per-tenant config controls:
- `additional_sauron_monitored_fields` — extra fields that qualify a sauron update for LLM processing
- `comment_trigger_thread_names` — which comment threads trigger LLM re-evaluation

---

## Architecture Diagram (Logical)

```
sauron_created/updated ──► start_sauron_llm_workflow ──────────────────┐
actionitem_created/updated ──► start_sauron_actionitems_llm_workflow ──┤
comment_created/updated ──► start_sauron_comments_llm_workflow ────────┤
outbound_ticket_modified ──► start_outbound_ticket_llm_workflow ───────┤
                                                                       ▼
                                              trigger_sauron_llm_workflow / trigger_ticket_llm_workflow
                                                                       │
                                                                       ▼
                                                          trigger_llm_workflow
                                                                       │
                                                          emit("llm_trigger")
                                                                       │
                                                                       ▼
                                                    [downstream LLM processing workflows]
```
