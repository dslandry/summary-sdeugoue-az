# Tournesol & Fix Validation Family — Overview

## Summary

Automated vulnerability remediation pipeline that identifies code packages from Sauron security issues, submits them to SecureTrace for root-cause analysis, generates LLM repair instructions, and submits fixes to XMOG (code change engine). Fix Validation workflows independently assess whether CRs (human or auto-generated) actually resolve the security issue.

**Tenants:** `pipeline-test`, `ord` (via xmogConfig). `cr_validation` available to all tenants.

## Pipeline Architecture

```
                    TOURNESOL PIPELINE

ontology_mapping_sauron_updated
    |
    v
tournesol_issue_introduction
    | (extract packages, submit to SecureTrace)
    v
[SecureTrace API] ---> [SQS Results Queue]
    |
    v
tournesol_fix_creation (scheduled poller)
    | (LLM repair instructions, submit to XMOG)
    v
[XMOG Code Change Engine]
    |
    +--- xmog_cr_produced ---> tournesol_fix_tracking
    |                              | (link CR to Sauron, create review task)
    |                              v
    |                          [triggers cr_validation automatically]
    |
    +--- xmog_cr_merged ----> tournesol_fix_tracking_cr_merged
    |                              | (update tracking, deprecate workspace)
    |
    +--- xmog_failure ------> tournesol_fix_tracking_xmog_failure
                                   | (post failure, deprecate workspace)

            FIX VALIDATION (separate triggers)

sauron_related_items_updated ---> cr_validation
    | (CR added to Sauron via audit trail)
    v
    LLM (Claude Sonnet 4.5) evaluates if CR fixes the issue

outbound_ticket_modified -------> cr_in_ticket_validation
    | (CR mentioned in ticket comments)
    v
    Multi-CR holistic security analysis + confidence scores
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| SecureTrace fan-out | Each package gets its own task_id for independent analysis |
| Scheduled poller (not event-driven) | Decouples from SecureTrace response timing |
| Workspace deprecation on terminal states | Cleans up XMOG resources on merge/failure |
| CR → Sauron related item triggers cr_validation | Auto-validates Tournesol-generated CRs |
| Claude Sonnet 4.5 with thinking for cr_validation | Highest-quality assessment for security fixes |
| Lock-based concurrency for cr_in_ticket_validation | Prevents race conditions on same ticket |
| Holistic multi-CR analysis | Single LLM call for all CRs gives better context |

## Metrics (30-day, us-east-1)

| Workflow | Succeeded | Notes |
|----------|-----------|-------|
| tournesol_issue_introduction | ~106K | 47K cloudsec + 59K ord |
| ingest_xmog | ~11K | 1.6K cloudsec + 9.4K ord |
| tournesol_fix_creation | 390 | cloudsec only |
| cr_validation | 685 | ord only |
| fix_validation_pipeline_tracker | ~400 | both tenants |
| tournesol_fix_tracking | ~354 | 209 cloudsec + 145 ord |
| tournesol_fix_tracking_xmog_failure | 64 | cloudsec only |

## Workflows

| Workflow | Description |
|----------|-------------|
| [`tournesol_issue_introduction`](./tournesol-issue-introduction.md) | Extract packages from ontology, submit to SecureTrace |
| [`tournesol_fix_creation`](./tournesol-fix-creation.md) | Poll SecureTrace results, generate repair instructions, submit to XMOG |
| [`tournesol_fix_tracking`](./tournesol-fix-tracking.md) | Handle xmog_cr_produced: link CR to Sauron |
| [`tournesol_fix_tracking_cr_merged`](./tournesol-fix-tracking-cr-merged.md) | Handle xmog_cr_merged: update tracking, deprecate workspace |
| [`tournesol_fix_tracking_xmog_failure`](./tournesol-fix-tracking-xmog-failure.md) | Handle xmog_failure: post failure, deprecate workspace |
| [`cr_validation`](./cr-validation.md) | LLM validates if CR fixes the Sauron issue |
| [`cr_in_ticket_validation`](./cr-in-ticket-validation.md) | Multi-CR validation from ticket comments |
