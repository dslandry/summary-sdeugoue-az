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
