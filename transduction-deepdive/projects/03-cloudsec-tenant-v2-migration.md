# CloudSec Tenant V2 Migration

## Overview
- Duration: August – December 2025 (5 months)
- Role: Primary implementer
- Scope: ~20 commits across Lambda and CDK packages

## Goal
Migrate the CloudSec tenant — the largest and most critical tenant in the Transduction platform (38 ECS worker tasks, highest event volume) — from the V1 architecture (Step Functions + Lambda) to V2 (Celery workers on ECS Fargate) with zero downtime and zero data loss.

## Problem Statement
CloudSec was the last major tenant still running on V1 infrastructure. V1 used AWS Step Functions for workflow orchestration which was:
- Expensive at CloudSec's scale (thousands of state transitions/day)
- Difficult to debug (distributed across multiple Lambda functions)
- Limited in flexibility (rigid state machine definitions)
- Inconsistent with the 24 other tenants already on V2

The migration had to be zero-downtime because CloudSec handles the highest volume of security incidents and any gap would mean missed security events.

## What Was Done

### Phase 1: Infrastructure Setup (Aug 2025)
- Added trust policy to CloudSec tenant for cross-account role assumption
- Enabled LLM workflows on CloudSec beta environment
- Configured Slack managed channels for V2 notification delivery
- Fixed permissions on worker and oncall IAM roles
- Fixed access to Sauron channels role

### Phase 2: Validation Mode (Sep–Oct 2025)
- Deployed V2 workflows in "write-only metrics, no mutations" mode
- Validated that V2 produced identical results to V1 without affecting production
- Avoided writing summaries on CloudSec tenant in prod during validation
- Re-enabled LLM summary workflow on CloudSec beta after fixes

### Phase 3: Production Cutover (Nov–Dec 2025)
- Enabled LLM summary on CloudSec production
- Disabled deprecated workflows (FedRAMP) on V2
- Enabled round-robin Bedrock scheduling for CloudSec's high volume
- Enabled Q&A workflow with author-agnostic comment search
- Monitored for 2 weeks post-migration

## Technical Decisions
- **Validation mode first**: Run V2 in shadow mode to compare outputs before cutover
- **Progressive feature enablement**: Enable one workflow at a time, not all at once
- **Cross-account role assumption**: CloudSec's resources live in a separate AWS account
- **Zero-downtime**: V1 and V2 ran in parallel during transition, with V1 handling mutations until V2 was validated

## Impact/Results
- Zero-downtime migration of the largest tenant (38 ECS tasks, highest event volume)
- Reduced operational costs by eliminating Step Functions state transitions
- Unified all 25 tenants on V2 architecture (simplified operations)
- Enabled CloudSec to benefit from V2 features: LLM summaries, fair queues, round-robin scheduling
- Simplified debugging: single Celery task vs distributed Step Function execution
- Reduced time-to-deploy new workflows from days (CDK + Step Function definition) to hours (single Python file)

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- Stakeholders: CloudSec team (largest consumer)

---

## Technical Tradeoffs & Decisions

### 1. Shadow Mode Validation vs Direct Cutover
- **Chose:** Run V2 in "write-only metrics, no mutations" mode alongside V1
- **Over:** Direct cutover with rollback plan
- **Why:** CloudSec is the largest tenant (38 ECS tasks, highest event volume). Any bug in V2 would mean missed security events. Shadow mode proves correctness without risk.
- **Tradeoff:** Doubled infrastructure cost during validation period (both V1 and V2 processing same events). 2-month validation period before cutover. Acceptable given the blast radius of failure.

### 2. Per-Workflow Enablement vs All-at-Once
- **Chose:** Enable one workflow at a time on CloudSec
- **Over:** Enable all V2 workflows simultaneously
- **Why:** Each workflow has different failure modes and dependencies. Isolating rollout per workflow means a bug in one workflow doesn't block others.
- **Tradeoff:** 5-month migration timeline instead of potential 1-month. Each workflow required its own CDK change, CR, and deployment cycle.

### 3. Cross-Account Role Assumption vs Shared Account
- **Chose:** CloudSec resources in separate AWS account with cross-account IAM roles
- **Over:** All tenants in the same service account
- **Why:** Security isolation — CloudSec handles the most sensitive incidents. Blast radius containment if service account is compromised.
- **Tradeoff:** Added complexity: STS AssumeRole calls, trust policy management, credential refresh handling. Led to the ExpiredToken bug (fixed later).

### 4. Disable FedRAMP on V2 vs Migrate It
- **Chose:** Explicitly disable FedRAMP workflow on V2 for CloudSec
- **Over:** Migrating FedRAMP workflow to V2
- **Why:** FedRAMP workflow had V1-specific dependencies that would require significant refactoring. CloudSec didn't need it immediately.
- **Tradeoff:** Feature gap — CloudSec temporarily lost FedRAMP automation. Acceptable because it was low-volume and could be handled manually until V2 migration completed.

### 5. Zero-Downtime Parallel Operation vs Maintenance Window
- **Chose:** V1 and V2 running simultaneously, V1 handling mutations until V2 validated
- **Over:** Scheduled maintenance window to switch over
- **Why:** Security incidents don't pause for maintenance windows. Any gap in processing means potential security events are missed.
- **Tradeoff:** Complex coordination — had to ensure no duplicate processing (both V1 and V2 acting on same event). Solved with deduplication at the workflow level.