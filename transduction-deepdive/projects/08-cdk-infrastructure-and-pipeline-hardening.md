# CDK Infrastructure & Pipeline Hardening

## Overview
- Duration: January – March 2026 (3 months)
- Role: Primary implementer
- Scope: ~15 commits in TransductionWorkflowsCDK

## Goal
Harden the Transduction deployment pipeline and CDK infrastructure to prevent unsafe deployments to production, manage ECS capacity efficiently, and resolve cross-stack reference issues during stack migrations.

## Problem Statement
With 25 tenants, 73 ECS services, and 530+ SQS queues in production, deployment failures had high blast radius. Issues included:
- No automated gates preventing deployment when alarms were firing
- ECS max capacity set too high (65), causing cost overruns during autoscaling events
- Cross-stack CloudFormation references breaking during stack migrations (especially ESC partition)
- EventBridge rule name conflicts during stack reorganization
- Inline IAM policies hitting size limits

## What Was Done

### Pipeline Safety (Feb 2026)
- Added pipeline alarm blockers to gate prod promotion (initial approach)
- Replaced alarm blockers with approval steps (more flexible, allows override with justification)
- Ensured pipeline blocks when composite alarms are in ALARM state

### ECS Capacity Management (Mar 2026)
- Reduced ECS max capacity from 65 to 30 tasks per service
- Analyzed actual usage patterns to right-size autoscaling
- Prevented cost overruns from runaway autoscaling

### Stack Migration Fixes (Jan 2026)
- Fixed CloudFormation cross-stack reference removal for ESC partition
- Added suffix to EventBridge rule names to resolve stack migration conflicts
- Split OnCall role inline policy into managed policies (avoiding 10KB inline limit)
- Reverted failed Lambda-to-Docker container image conversion

## Technical Decisions
- **Approval steps over alarm blockers**: Alarm blockers are binary (block/allow); approval steps allow human override with documented justification for urgent fixes
- **Managed policies over inline**: Inline policies have 10KB limit; managed policies scale to 6KB each but you can attach multiple
- **Conservative max capacity**: 30 tasks sufficient for peak load while preventing cost explosion

## Impact/Results
- Zero unsafe deployments to production since pipeline gates added
- ~50% reduction in ECS cost from right-sizing max capacity (65→30)
- Successful ESC partition stack migration without rollback
- Eliminated EventBridge rule name conflicts during deployments
- IAM policy size limits no longer a deployment blocker

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)

---

## Technical Tradeoffs & Decisions

### 1. Approval Steps vs Alarm Blockers
- **Chose:** Pipeline approval steps (human override with justification)
- **Over:** Automatic alarm blockers (hard block when alarms fire)
- **Why:** Alarm blockers are binary — they block ALL deployments when ANY alarm fires, including the deployment that would fix the alarm. Approval steps allow engineers to deploy fixes with documented justification.
- **Tradeoff:** Human in the loop adds latency to deployments (~minutes for approval). Risk of rubber-stamping approvals. Mitigated by requiring written justification that's auditable.

### 2. Reducing ECS Max Capacity (65 → 30)
- **Chose:** Hard cap at 30 tasks per service
- **Over:** Keeping 65 (original) or removing the cap entirely
- **Why:** Analyzed actual peak usage — no service ever exceeded 25 tasks. The 65 cap was set speculatively during initial deployment. Runaway autoscaling events were causing unexpected cost spikes.
- **Tradeoff:** If a genuine traffic spike exceeds 30 tasks, processing will queue up. Mitigated by SQS buffering (tasks wait in queue, not lost) and monitoring to alert if queue depth grows.

### 3. Managed Policies vs Inline Policies
- **Chose:** Split OnCall role into multiple managed policies
- **Over:** Single inline policy (hitting 10KB limit)
- **Why:** CloudFormation inline policies have a hard 10KB limit. As we added more permissions for new workflows, we hit the limit and deployments failed.
- **Tradeoff:** Multiple managed policies are harder to reason about ("which policy grants this permission?"). Mitigated by naming policies descriptively (e.g., `OnCallBedrockPolicy`, `OnCallSauronPolicy`).

### 4. EventBridge Rule Name Suffixes vs Logical ID Changes
- **Chose:** Add suffix to EventBridge rule names during stack migration
- **Over:** Changing CDK logical IDs (which triggers resource replacement)
- **Why:** Changing logical IDs causes CloudFormation to delete the old rule and create a new one. During the gap, events are lost. Suffixes allow the new rule to be created before the old one is deleted.
- **Tradeoff:** Permanent suffix in rule names (cosmetic ugliness). Acceptable vs event loss during migration.

### 5. Revert Lambda-to-Docker Conversion
- **Chose:** Reverted the conversion of all Lambda functions to Docker container images
- **Over:** Continuing with the Docker migration
- **Why:** Docker Lambda cold starts were 5-10x slower than zip-based Lambdas. For event-driven ingestion Lambdas that fire frequently, this degraded P99 latency significantly.
- **Tradeoff:** Zip-based Lambdas have 250MB deployment package limit (Docker has 10GB). Acceptable because ingestion Lambdas are lightweight. Kept Docker for heavy workflows (scan-queue, replay) that benefit from larger packages.