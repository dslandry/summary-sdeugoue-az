# phishybot_v2 — LLM Email Classification

## Identity
| Field | Value |
|-------|-------|
| Workflow | `phishybot_v2` |
| Role | Classify reported emails as PHISHING, SPAM, or LEGITIMATE |
| Trigger | `sauron_created` |
| Model | Bedrock Claude |
| Failure routing | `BuilderTeam.CORPSEC`, `SEV_5` |

## Logic Flow
```
sauron_created event
  │
  ├─ Check if already tagged → SKIP if processed
  │
  ├─ Fetch email fields from SOAR via SIM ticket ID
  │
  ├─ Build classification prompt from email content
  │
  ├─ Invoke Bedrock (Claude) → parse classification
  │
  ├─ Tag Sauron with result: phishybot_v2_<PHISHING|SPAM|LEGIT>
  │
  └─ Return WorkflowResult.Success
```

## Classification Output
- `PHISHING` — malicious intent, credential harvesting, impersonation
- `SPAM` — unsolicited but non-malicious
- `LEGITIMATE` — valid email, false report

## Concurrency & Idempotency
- Tag-based deduplication: skips if `phishybot_v2_*` tag already exists
- `@lock_task` with `ConcurrencyMode.SKIP`

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded | 0 |

**⚠️ Note:** Zero successes in 30 days. Workflow may be inactive or migrated to a different pipeline.

## Tenants
- CorpSec
