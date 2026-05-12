# automated_quality_review — LLM Case Quality Assessment

## Identity
| Field | Value |
|-------|-------|
| Workflow | `automated_quality_review` |
| Role | LLM-powered quality review of Sauron case handling against runbook procedures |
| Trigger | `sauron_tags_updated` (activated by `CQR_TRIGGER_TAG`) |
| Model | Bedrock (structured output → `CQRAssessment` model) |
| Failure routing | BuilderTeam.CORPSEC (SEV-3) |

## Logic Flow
```
sauron_tags_updated (CQR_TRIGGER_TAG)
  │
  ├─ Fetch Sauron case data, worklogs (human-authored only), custom fields
  │
  ├─ Search & cache team runbooks (TTL-based cache, max chars limit)
  │
  ├─ Build prompt: CQR_SYSTEM_PROMPT + CQR_USER_PROMPT_TEMPLATE
  │     └─ Includes case context, worklogs, runbook content
  │
  ├─ Call Bedrock (structured output) → CQRAssessment model
  │
  ├─ Write assessment to Sauron custom thread (CQR_CUSTOM_THREAD_NAME)
  │
  ├─ Update custom fields (reviewed_by, site_reviewed, review_source)
  │
  ├─ Tag case with CQR_WORKFLOW_TAG
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Assesses case handling quality against cached runbooks
- Uses Bedrock structured output for parseable assessment format
- Writes to dedicated custom thread (not main worklog)
- Only processes human-authored worklogs (filters out bot entries)
- CorpSec team ownership (`CORPSEC_TEAM_ID`)

## Concurrency & Idempotency
- `@lock_task(ConcurrencyMode.WAIT)` — waits if already running for same case
- Tag-based: checks for `CQR_WORKFLOW_TAG` before processing

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (corpsec) | 3 |
| task-failed (corpsec) | 10 |
| Failure rate | 77% ⚠️ |

**Investigation needed:** Elevated failure rate — likely runbook cache issues or Bedrock structured output parsing failures.

## Tenants
- CorpSec (primary)
