# Compliance & Governance Family — Overview

## Summary

Six workflows handling FedRAMP compliance assessment, EU NIS2 incident reporting, AppSec ticket generation, bug bounty management, and automated quality review. Spans `cloudsec` and `corpsec` tenants. Two workflows use LLM (fedramp_compliance_workflow with multi-agent, automated_quality_review with Bedrock structured output). The rest are deterministic quicklink generators or action-item creators.

## Workflow Architecture

```
        COMPLIANCE & GOVERNANCE

llm_trigger
    +---> fedramp_compliance_workflow
          (LLM assesses FedRAMP compliance from ticket activity)

sauron_tags_updated (NIS2/ROC_Escalation tag)
    +---> nis2_one_click
          (generate pre-populated quicklinks for NIS2 reporting)

sauron_created
    +---> appsec_one_click
          (generate quicklinks for AppSec outbound tickets)
    +---> bug_bounty_automation
          (manage bug bounty submissions)

sauron_source_updated
    +---> bug_bounty_automation
          (re-evaluate on source change)

sauron_tags_updated
    +---> automated_quality_review
          (quality gates on incident handling)
    +---> bug_bounty_tag_source_updater
          (tag management for bug bounty)
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Multi-agent LLM for FedRAMP | Assessment→writer→CAR pipeline with hallucination validation |
| Tag-based idempotency | All workflows check/set tags to prevent re-runs |
| Quicklink pattern (NIS2, AppSec) | Pre-fills ticket URLs for human review rather than auto-creating |
| Concurrency WAIT for Bug Bounty | Prevents duplicate Action Items on rapid source updates |
| Bedrock structured output for CQR | Ensures parseable assessment format for custom thread |

## Common Patterns

- **Concurrency:** `@lock_task(ConcurrencyMode.SKIP)` for FedRAMP, `ConcurrencyMode.WAIT` for Bug Bounty/Quality Review
- **Idempotency:** Tag-based check-before-act (all workflows)
- **Results:** All return `WorkflowResult` (Success or Skipped with reason)
- **Lib:** FedRAMP has dedicated `compliance/lib/` with processor, prompts, tools, models

## Metrics (30-day)

| Workflow | Tenant | Successes | Failures | Notes |
|----------|--------|-----------|----------|-------|
| appsec_one_click | cloudsec | 1,587 | 0 | Healthy, 100% success |
| fedramp_compliance_workflow | cloudsec | 8 | 29 | ⚠️ 78% failure rate |
| automated_quality_review | corpsec | 3 | 10 | ⚠️ Elevated failures |
| nis2_one_click | cloudsec | 37 | 0 | Healthy |
| bug_bounty_automation | — | — | — | Metrics gap (received only) |
| bug_bounty_tag_source_updater | — | — | — | Metrics gap (received only) |

**⚠️ Observations:**
- `fedramp_compliance_workflow` has 78% failure rate — needs investigation (likely LLM/hallucination errors).
- `automated_quality_review` has elevated failures on corpsec (10 failures vs 3 successes).
- Most tenants (ord, cirt) show high task-received but 0 task-succeeded — likely metrics instrumentation gap.

## Event Trigger Mapping

| Event | Workflows |
|-------|-----------|
| `llm_trigger` | fedramp_compliance_workflow |
| `sauron_created` | appsec_one_click, bug_bounty_automation |
| `sauron_source_updated` | bug_bounty_automation |
| `sauron_tags_updated` | nis2_one_click, automated_quality_review, bug_bounty_tag_source_updater |

## Workflows

| Workflow | Description |
|----------|-------------|
| [`fedramp_compliance_workflow`](./fedramp-compliance-workflow.md) | LLM multi-agent FedRAMP compliance assessment |
| [`nis2_one_click`](./nis2-one-click.md) | Generate NIS2/ROC incident reporting quicklinks |
| [`appsec_one_click`](./appsec-one-click.md) | Generate AppSec outbound ticket quicklinks |
| [`bug_bounty_automation`](./bug-bounty-automation.md) | Auto-create Action Items for Bug Bounty issues |
| [`automated_quality_review`](./automated-quality-review.md) | LLM-powered case handling quality assessment |
