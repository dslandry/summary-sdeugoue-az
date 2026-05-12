# cae_ioc_extraction — IOC Extraction via Claude

## Identity
| Field | Value |
|-------|-------|
| Workflow | `cae_ioc_extraction` |
| Role | Extract and validate Indicators of Compromise from CAE cases |
| Trigger | `sauron_created`, `sauron_oncall_activity_updated`, `sauron_custom_fields_updated`, `sauron_summary_updated` |
| Model | Claude Sonnet 4.5 (Bedrock) |
| Failure routing | CAE/CloudSec |

## Logic Flow
```
Event received (created/activity/fields/summary)
  │
  ├─ Validate AWS_CloudSec_CAE tag present → SKIP if missing
  │
  ├─ Extract 8 PushPin-compatible IOC types:
  │     IPv4, IPv6, domains, emails,
  │     MD5, SHA1, SHA256, SHA512 hashes
  │
  ├─ AI validation with ≥80% confidence threshold
  │
  ├─ First run: create IOC tracking ticket
  │   Subsequent: update existing ticket
  │
  ├─ Store IOC list in custom field cae_ioc_ticket_id
  │
  └─ Return WorkflowResult.Success
```

## IOC Types (PushPin-compatible)
| Type | Example |
|------|---------|
| IPv4 | `192.168.1.1` |
| IPv6 | `2001:db8::1` |
| Domain | `evil.example.com` |
| Email | `attacker@evil.com` |
| MD5/SHA1/SHA256/SHA512 | File hashes |

## Key Behavior
- Multi-trigger: re-extracts when case content changes
- Confidence threshold: ≥80% required for IOC validation
- Creates child ticket on first extraction, updates on subsequent runs

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.WAIT`
- Tracks state via `cae_ioc_ticket_id` custom field

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 414,926 |

## Tenants
- CAE/CloudSec (CTI: "Amazon Security / Cyber Threat Intelligence / FYSA")
