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
