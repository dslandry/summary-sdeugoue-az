# Autoclose Sev3 Workflow

## Overview
- Duration: May – November 2025 (7 months)
- Role: Primary designer and implementer
- Scope: ~12 commits across Lambda and CDK packages

## Goal
Design and implement an automated workflow that identifies and closes Severity-3 security incidents (Saurons) that meet specific criteria, reducing manual toil for security analysts and ensuring consistent closure policies across teams.

## Problem Statement
Security teams were spending significant time manually reviewing and closing low-severity (Sev3) incidents that met clear closure criteria. This was:
- Time-consuming: analysts spent hours per week on routine closures
- Inconsistent: different analysts applied different closure criteria
- Delayed: incidents sat open longer than necessary, skewing metrics
- Scalable bottleneck: as incident volume grew, manual closure couldn't keep up

## What Was Done

### Phase 1: Core Implementation (May 2025)
- Designed the autoclose workflow as a Celery task triggered by Sauron events
- Implemented closure criteria evaluation logic
- Added Secrets Manager access for worker (CDK) to support Slack notifications
- Deployed to test tenant

### Phase 2: Bug Fixes & Hardening (Jul–Aug 2025)
- Fixed edge cases in closure criteria evaluation
- Fixed workflow execution issues
- Validated on beta environments

### Phase 3: Multi-Tenant Rollout (Aug–Nov 2025)
- Enabled on SMGS beta, then SMGS prod
- Added CloudWatch metrics for autoclose actions (closures, skips, errors)
- Fixed metrics emission bugs
- Progressive rollout to additional tenants via CDK configuration

## Technical Decisions
- **Event-driven trigger**: Workflow fires on sauron_created events, evaluates criteria immediately
- **Configurable criteria per tenant**: Each team can define their own closure rules
- **Slack notification on closure**: Analysts notified when incidents are auto-closed (transparency)
- **Metrics-first**: Built observability before broad rollout to catch issues early

## Impact/Results
- Eliminated hours of manual Sev3 closure work per week per team
- Consistent closure policy enforcement across all onboarded tenants
- Reduced mean-time-to-close for qualifying Sev3 incidents from days to minutes
- CloudWatch metrics provide visibility into autoclose effectiveness
- Freed analyst capacity for higher-severity incident response

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- Stakeholders: SMGS Escalations team (first production consumer)

---

## Technical Tradeoffs & Decisions

### 1. Event-Driven (Immediate) vs Scheduled (Batch) Closure
- **Chose:** Trigger on `ticket_status_updated` event for immediate evaluation
- **Over:** Scheduled batch job scanning all open Sev3 tickets periodically
- **Why:** Immediate closure reduces mean-time-to-close from hours (batch interval) to seconds. Analysts see closures in real-time.
- **Tradeoff:** Higher invocation volume (fires on every status update, most are no-ops). Mitigated by fast early-exit checks before expensive operations.

### 2. Configurable Criteria Per Tenant vs Global Rules
- **Chose:** Per-tenant closure criteria configuration
- **Over:** Single global set of autoclose rules
- **Why:** Different security teams have different risk tolerances. What's safe to auto-close for one team may require human review for another.
- **Tradeoff:** More complex configuration management. Each tenant onboarding requires defining their criteria. Mitigated by sensible defaults that teams can override.

### 3. Slack Notification on Closure vs Silent Closure
- **Chose:** Post Slack notification when auto-closing
- **Over:** Silent closure (just close the ticket)
- **Why:** Transparency builds trust. Analysts need to know the system is acting on their behalf and can override if the closure was wrong.
- **Tradeoff:** Notification fatigue if too many closures. Mitigated by batching notifications and only notifying the assigned analyst.

### 4. Metrics Before Broad Rollout
- **Chose:** Add CloudWatch metrics (closures, skips, errors) before enabling on additional tenants
- **Over:** Roll out first, add observability later
- **Why:** Without metrics, can't validate the workflow is working correctly or measure impact. Needed data to justify broader rollout to stakeholders.
- **Tradeoff:** Delayed rollout to additional tenants by ~3 months while metrics infrastructure was built and validated.

### 5. Secrets Manager for Slack Webhooks vs Environment Variables
- **Chose:** Slack webhooks stored in Secrets Manager (per-tenant)
- **Over:** Environment variables on ECS task definition
- **Why:** Webhooks are sensitive (anyone with the URL can post to the channel). Secrets Manager provides encryption, rotation, and audit logging.
- **Tradeoff:** Additional latency (~50ms) for Secrets Manager API call on each notification. Mitigated by caching the secret value in Redis with TTL.