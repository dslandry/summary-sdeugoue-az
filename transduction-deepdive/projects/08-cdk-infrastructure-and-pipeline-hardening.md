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
