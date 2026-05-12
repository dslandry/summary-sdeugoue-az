# cr_validation — LLM Fix Validation for CRs on Sauron

## Identity
| Field | Value |
|-------|-------|
| Workflow | `cr_validation` |
| Role | When a CR is added to Sauron, use LLM to assess whether it fixes the security issue |
| Trigger | `sauron_related_items_updated` event |
| Model | Claude Sonnet 4.5 with thinking tokens (8148 thinking, 16296 max) |
| Failure routing | Default |

## Trigger Payload
- Sauron audit trail change containing CR IDs added as related items

## Logic Flow
```
sauron_related_items_updated received
  │
  ├─ extract_cr_ids([sauron_change]) — from audit trail
  │
  ├─ For each CR:
  │     ├─ _get_cr_data() — fetch CR status + diffs via Polymer
  │     │
  │     ├─ generate_fix_validation_results():
  │     │     ├─ check_ai_exists_for_cr() — dedup (skip if already analyzed)
  │     │     ├─ get_fix_validation_results():
  │     │     │     ├─ Build prompt (sauron context + ticket updates + CR diffs)
  │     │     │     ├─ LLM call → parse <analysis> and <analysis_result> tags
  │     │     │     └─ Return (analysis_text, fixes_issue: bool)
  │     │     └─ get_cr_status_table() — markdown with merge/validation/approval status
  │     │
  │     ├─ create_task() — Sauron action item with LLM analysis + status table
  │     │     └─ teamInternal=True (not visible to service teams)
  │     │
  │     └─ sauron_update() — add workflow tags + worklog entry
  │
  └─ Error handling:
        ├─ PromptInputTooLong → log to worklog, skip
        ├─ CRDetailsForbiddenAccessError → log access denied
        └─ CRDetailsNotFound → log not found
```

## Key Design Choices
- Uses Claude Sonnet 4.5 with extended thinking (most powerful model in codebase)
- Deduplication: won't re-analyze a CR if action item already exists
- Tags: `ORD_CloudResponse_cr_validation_workflow`
- Handles private packages gracefully (access denied → worklog note)
- Available to all tenants (no forced_workflow_name)

## Metrics (30d)
| Metric | Value |
|--------|-------|
| ord succeeded | 685 |
| cloudsec | 0 (metric exists, no datapoints) |

## Key Files
```
workflows/fix_validation/cr_validation.py
```
