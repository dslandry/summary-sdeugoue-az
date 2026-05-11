# Project: Monitoring & Alarming Baseline

## Overview

| Field | Value |
|-------|-------|
| Timeline | March 2026 (1 week) |
| Ticket | OpRes-EMEA-245 |
| Status | Shipped ✅ |
| CRs | CR-259737413, CR-260023063 |
| Packages Modified | AWS_GruinardCDK |

---

## Goal

Fix broken monitoring dashboards and upgrade alarm severity to establish a reliable operational baseline for Gruinard. The existing CloudWatch dashboard had query errors rendering widgets useless, and DLQ (Dead Letter Queue) alarms were set too low in severity to trigger appropriate on-call response.

---

## Situation (STAR)

When I took ownership of Gruinard's operational health, I discovered two problems:

1. **Broken dashboard widgets** — The AWSGruinard-Summary CloudWatch dashboard had widgets throwing `MalformedQueryException` errors. These were the "automation metadata" widgets that should show key operational metrics. Engineers couldn't see platform health at a glance.

2. **Under-severity alarms** — DLQ alarms (indicating messages that failed processing and landed in dead letter queues) were set at SEV3 (low priority). DLQ accumulation means data loss or processing failures — this should trigger faster response. The team's SLA for SEV3 was too relaxed for this failure mode.

---

## What I Did

### 1. Fixed Dashboard Query Errors (CR-259737413)

Diagnosed and fixed `MalformedQueryException` in the automation metadata CloudWatch Insights widgets. The queries were malformed due to incorrect field references after a schema change. Updated the widget definitions in the CDK stack to use correct query syntax.

### 2. Bumped DLQ Alarm Severity (CR-260023063)

Upgraded all DLQ alarms from SEV3 to SEV2.5 for the production stage:
- This means DLQ accumulation now pages the on-call engineer with higher urgency
- SEV2.5 has a tighter response SLA than SEV3
- Only applied to prod (beta/gamma remain SEV3 to avoid noise during development)

---

## Impact & Results

| Metric | Before | After |
|--------|--------|-------|
| Dashboard visibility | Broken (query errors) | Fully functional |
| DLQ response time | SEV3 SLA (~hours) | SEV2.5 SLA (~30 min) |
| Operational awareness | Blind to automation metrics | Real-time visibility |
| On-call effectiveness | DLQ issues discovered late | Immediate paging |

- Engineers can now monitor platform health from a single dashboard
- DLQ issues (data loss risk) get faster human response
- Established the operational baseline that enabled the ORDMetrics automation project

---

## Technical Details

### Dashboard Fix

The `MalformedQueryException` was caused by CloudWatch Logs Insights queries referencing fields that no longer existed after a metadata schema evolution. The fix involved:
- Identifying which widgets were broken (automation metadata category)
- Tracing the query to the CDK widget definition
- Updating field references to match the current log schema
- Validating queries in CloudWatch console before deploying

### Alarm Severity Model

| Severity | Response SLA | Use Case |
|----------|-------------|----------|
| SEV2 | 15 min | Service down, data loss active |
| SEV2.5 | 30 min | Degraded processing, potential data loss |
| SEV3 | 4 hours | Non-critical issues, monitoring |

DLQ accumulation represents "messages that failed all retries" — this means either:
- A downstream service is down (temporary, but needs investigation)
- A code bug is causing systematic failures (permanent until fixed)
- Data is being lost (samples not indexed, analysis not completed)

All three warrant faster response than SEV3's 4-hour SLA.

---

## Interview Talking Points

- **Operational ownership**: Proactively identified and fixed broken monitoring rather than waiting for someone to report it
- **Judgment on severity**: Made a deliberate decision to upgrade alarm severity based on understanding the blast radius of DLQ accumulation
- **Foundation work**: This unglamorous work enabled the ORDMetrics automation project — you can't automate metrics from a broken dashboard
- **Bias for action**: Small scope, shipped in days, immediate operational improvement
