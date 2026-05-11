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

---

## Technical Tradeoffs & Decisions

### 1. Shared Compute, Isolated Data vs Full Isolation
- **Chose:** Shared ECS cluster (1 cluster, 73 services) with isolated DynamoDB/SQS/S3 per tenant
- **Over:** Fully isolated infrastructure per tenant (separate ECS clusters, separate accounts for everything)
- **Why:** Full isolation would mean 25× the infrastructure cost and operational burden. Compute is stateless and safe to share. Data stores are where isolation matters (preventing cross-tenant data access).
- **Tradeoff:** Noisy neighbor at compute level (one tenant's burst can affect others' worker availability). Mitigated by per-tenant ECS services with independent autoscaling + SQS fair queues.

### 2. Nested CDK Stacks per Tenant vs Flat Stack
- **Chose:** Nested stacks (TenantInfrastructureStack, TenantServiceStack, TenantWorkflowStack, etc.)
- **Over:** Single flat stack with all tenant resources
- **Why:** CloudFormation has a 500-resource limit per stack. With 25 tenants × 50+ resources each, a flat stack would exceed limits. Nested stacks also isolate blast radius (failed tenant stack update doesn't block other tenants).
- **Tradeoff:** Nested stacks are harder to debug (CloudFormation error messages reference nested stack IDs, not resource names). Cross-stack references are fragile during migrations.

### 3. Configuration-Driven Onboarding vs Code-Per-Tenant
- **Chose:** New tenant = new config entry in `tenants.ts` + CDK deploy
- **Over:** Custom code/stack per tenant
- **Why:** Standardization — all tenants get identical infrastructure. Reduces onboarding from weeks (custom development) to days (config + deploy). Brass onboarding Step Function automates the process.
- **Tradeoff:** Less flexibility for tenants with unique requirements. Mitigated by per-tenant workflow enablement (tenants can opt in/out of specific workflows via config).

### 4. Per-Tenant VPC (/24) vs Shared VPC with Security Groups
- **Chose:** Dedicated /24 VPC per tenant with Cloud Map namespace
- **Over:** Shared VPC with security group isolation
- **Why:** Network-level isolation is the strongest boundary. Even if a security group is misconfigured, cross-tenant traffic is impossible across VPCs. Cloud Map provides private DNS per tenant.
- **Tradeoff:** 25 VPCs consume IP space and add VPC peering/transit gateway complexity. /24 gives only 256 IPs per tenant (sufficient for current scale but limits future growth).

### 5. Per-Tenant KMS Keys vs Shared Encryption
- **Chose:** Dedicated KMS key per tenant per queue type (328 keys total)
- **Over:** Shared KMS key across all tenants
- **Why:** Key-level isolation means revoking one tenant's access doesn't affect others. Audit trail per key shows exactly which tenant's data was accessed. Compliance requirement for some tenants.
- **Tradeoff:** 328 KMS keys × $1/month = $328/month in key costs. Key management complexity. Acceptable for security posture of a security platform.

### 6. Progressive Feature Rollout vs Global Feature Flags
- **Chose:** Per-tenant workflow enablement in CDK config (deploy to enable)
- **Over:** Runtime feature flags (AppConfig/LaunchDarkly) for instant enable/disable
- **Why:** CDK-based enablement means the infrastructure (DLQs, alarms, permissions) is provisioned alongside the feature. Runtime flags can enable a workflow before its infrastructure exists.
- **Tradeoff:** Enabling a workflow for a new tenant requires a pipeline deployment (~30 min). Can't instantly disable a misbehaving workflow without deployment. Mitigated by manual-andon-cord DynamoDB table for emergency stops.