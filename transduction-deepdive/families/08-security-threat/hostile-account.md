# hostile_account — Hostile AWS Account Enrichment

## Identity
| Field | Value |
|-------|-------|
| Workflow | `hostile_account` |
| Role | Gather AWS resource inventory for compromised/hostile accounts |
| Trigger | `sauron_oncall_categories_updated` |
| Model | None (API-driven) |
| Failure routing | `PLATFORM_SDE`, `SEV_2.5` |

## Logic Flow
```
sauron_oncall_categories_updated event
  │
  ├─ Validate "hostile account takeover" category in change
  │
  ├─ Extract AWS account ID from ticket description
  │
  ├─ Fan-out parallel tasks (Celery chord):
  │     ├─ gather_ec2_instances
  │     ├─ gather_rds_instances
  │     └─ gather_s3_buckets
  │
  ├─ Format resource inventory as worklog entry
  │
  ├─ Post to ticket WORKLOG + CORRESPONDENCE threads
  │
  ├─ Send Slack notification
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Only triggers when "hostile account takeover" category is added
- Parallel resource gathering via Celery chord for EC2, RDS, S3
- Posts formatted inventory to both worklog and correspondence

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Category-change validation prevents re-processing

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 1,704 |

## Tenants
- Platform SDE team (cloudsec)
