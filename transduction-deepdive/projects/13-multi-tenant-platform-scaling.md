# Multi-Tenant Platform Scaling — From 11 to 25 Tenants

## Overview
- Duration: Throughout tenure (Feb 2025 – May 2026)
- Role: Key contributor to tenant onboarding and platform scaling
- Scope: Spans multiple projects (CDK, Lambda, Tests)

## Goal
Scale the Transduction platform from ~11 tenants to 25 active tenants, each with fully isolated infrastructure, while maintaining performance, reliability, and cost efficiency.

## Problem Statement
Each new tenant requires:
- Dedicated VPC (/24) with Cloud Map namespace
- 4 DynamoDB tables
- 6 Lambda functions
- 13 SQS broker queues + DLQs
- 3 ECS services (worker, beat, metrics)
- 7 SNS topics
- 13+ Secrets Manager secrets
- 8 KMS encryption keys
- IAM roles and cross-account trust policies

At 25 tenants, this means managing 530+ SQS queues, 103 DynamoDB tables, 230 Lambda functions, and 73 ECS services. The platform needed to scale without proportional increase in operational burden.

## What Was Done (Cross-cutting contributions)

### Tenant Onboarding Automation
- CloudSec V2 migration (largest tenant, dedicated project)
- SMGS Escalations onboarding (autoclose workflow)
- Enabled workflows per-tenant via CDK configuration
- Brass onboarding Step Function for automated provisioning

### Platform Primitives That Enable Scale
- Rate limiting: prevents any tenant from exhausting shared quotas
- Fair queues: ensures equitable processing across tenants
- Deduplication: prevents duplicate processing regardless of tenant volume
- Caching with isolation: per-client cache prevents cross-tenant data leaks
- Round-robin scheduling: distributes Bedrock load across accounts

### Infrastructure That Scales
- Per-tenant CDK nested stacks (add tenant = add config, deploy)
- EventBridge rules auto-generated per tenant (156 rules for 22 tenants × 7 event types)
- Secrets Manager per-tenant (Slack webhooks, API keys)
- KMS per-tenant encryption (328 keys)

## Technical Decisions
- **Nested stacks per tenant**: Isolates blast radius of CDK changes
- **Configuration-driven onboarding**: New tenant = new config entry, not new code
- **Shared compute, isolated data**: ECS cluster shared, but DynamoDB/SQS/S3 isolated per tenant
- **Progressive feature rollout**: New features enabled per-tenant, not globally

## Impact/Results
- Platform scaled from ~11 to 25 tenants (127% growth)
- Zero cross-tenant data leaks or interference
- Operational burden did not scale linearly with tenant count (automation)
- Each tenant gets full isolation: own VPC, own tables, own queues, own encryption
- New tenant onboarding time: days (automated) vs weeks (manual)
- Platform handles 530+ queues, 103 tables, 230 Lambdas reliably

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- Brass onboarding: automated provisioning system
- 25 security teams as consumers
