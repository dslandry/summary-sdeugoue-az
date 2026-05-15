# Kamerad — Architecture

## System Purpose & Domain

On-demand managed Splunk instances for security investigations. Provides self-service provisioning, lifecycle management, and data ingestion for containerized Splunk environments used by AWS security investigators.

**Domain:** kameradv2-*.cse.security.aws.dev

**Languages:** Python (FastAPI), TypeScript (CDK), React

**Packages:** AWSSECKameradCDK, AWSSECKameradLambda, AWSSECKameradFrontend, AWSSEC_Kamerad, AWSSEC_IR_Verdun_Vaux, AWSSEC_IR_Verdun_Props, AWSSEC_Gericht, AWSSECKameradTests, AWSSECKameradAccountsCDK

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              KAMERAD PLATFORM                                     │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────────────┐   │
│  │  React       │───▶│  CloudFront  │───▶│  API Gateway                     │   │
│  │  Frontend    │    │  (CDN)       │    │  (REST)                          │   │
│  └──────────────┘    └──────────────┘    └───────────────┬──────────────────┘   │
│                                                          │                       │
│                                                          ▼                       │
│                                          ┌───────────────────────────────┐       │
│                                          │  Lambda (FastAPI + Midway)    │       │
│                                          │  Auth: Midway SSO + BRASS     │       │
│                                          └──────┬────────┬───────┬──────┘       │
│                                                 │        │       │               │
│                          ┌──────────────────────┘        │       └────────┐      │
│                          ▼                               ▼                ▼      │
│             ┌─────────────────────┐    ┌──────────────────┐  ┌────────────────┐ │
│             │  DynamoDB (7 tbl)   │    │  OpenSearch      │  │ CloudFormation │ │
│             │  Instance metadata  │    │  Search/Index    │  │ Stack CRUD     │ │
│             └─────────────────────┘    └──────────────────┘  └───────┬────────┘ │
│                                                                      │          │
│                                                                      ▼          │
│  ┌───────────────────────────────────────────────────────────────────────────┐  │
│  │              PER-INSTANCE STACK (×2,790 instances)                          │  │
│  │                                                                            │  │
│  │  ┌─────────────────────────────────────────────────────────────────────┐   │  │
│  │  │  ASG (desired=1)                                                     │   │  │
│  │  │  ┌─────────────────────────────────────────────────────────────┐     │   │  │
│  │  │  │  EC2 Instance (Private Subnet, No Public IP)                 │     │   │  │
│  │  │  │                                                              │     │   │  │
│  │  │  │  ┌──────────┐ ┌───────────┐ ┌───────────┐ ┌─────────────┐  │     │   │  │
│  │  │  │  │ Splunk   │ │  Nginx    │ │ CloudWatch│ │  Chronicle  │  │     │   │  │
│  │  │  │  │ 9.2.1    │ │  Reverse  │ │ Agent     │ │  Agent      │  │     │   │  │
│  │  │  │  │ (Docker) │ │  Proxy    │ │           │ │             │  │     │   │  │
│  │  │  │  └──────────┘ └───────────┘ └───────────┘ └─────────────┘  │     │   │  │
│  │  │  │                                                              │     │   │  │
│  │  │  │  S3 Sync Cron (every 1 min) ←→ S3 Bucket                    │     │   │  │
│  │  │  └──────────────────────────────────────────────────────────────┘     │   │  │
│  │  └─────────────────────────────────────────────────────────────────────┘   │  │
│  │                                                                            │  │
│  │  ALB (path-based routing: /{StackId}*)                                     │  │
│  └───────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
│  ┌───────────────────────────────────────────────────────────────────────────┐  │
│  │  EventBridge (20 rules) — Lifecycle management, scheduled tasks            │  │
│  └───────────────────────────────────────────────────────────────────────────┘  │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Component List & Responsibilities

| Component | Responsibility |
|-----------|---------------|
| React Frontend | User interface for instance management |
| CloudFront | CDN and edge caching for frontend |
| API Gateway | REST API entry point |
| Lambda (FastAPI + Midway) | Business logic, auth, orchestration |
| DynamoDB (7 tables, 168K items) | Instance metadata, user data, configuration |
| OpenSearch | Full-text search across instances and logs |
| CloudFormation | Provision/destroy per-instance infrastructure stacks |
| ASG (desired=1) | Self-healing single-instance auto-scaling group |
| Splunk 9.2.1 (Docker) | Log analysis and investigation engine |
| Nginx Reverse Proxy | TLS termination, path routing to Splunk |
| CloudWatch Agent | Metrics and log collection |
| Chronicle Agent | Security telemetry forwarding |
| S3 Sync Cron | Persistent data sync every 1 minute |
| ALB | Path-based routing to individual instances |
| EventBridge (20 rules) | Lifecycle automation, scheduled operations |

**CDK Stacks:** InfrastructureStack, ServiceStack, FrontendStack, EmailTemplateStack, HydraStack, MonitoringStack, UpdaterStack, PcapStack, GovCloudStack

---

## Data Flow

1. User authenticates via Midway SSO, authorized by BRASS/Bindle (3-tier: user < power < admin)
2. React frontend requests go through CloudFront → API Gateway → Lambda
3. Lambda creates/manages CloudFormation stacks for Splunk instances
4. Each instance runs in a private subnet with ALB path-based routing (`/{StackId}*`)
5. Splunk containers sync data to/from S3 every minute via cron
6. EventBridge rules manage instance lifecycle (auto-stop, cleanup, notifications)
7. CloudWatch and Chronicle agents forward telemetry from each instance

---

## Deployment Pipeline

| Stage | Details |
|-------|---------|
| Pipeline | AWSSECKamerad |
| Accounts Pipeline | AWSSECKameradAccounts (ID 4457276) |
| Version Set | AWSSECKamerad/live (AL2_X86_64) |
| Stage 1 | beta-all (parallel deployment) |
| Stage 2 | prod (commercial) |
| Stage 3 | prod-china |
| Stage 4 | prod-govcloud |
| Stage 5 | beta-eusc |
| Stage 6 | prod-eusc |
| Bake Time | 10 min CloudWatch alarm check per stage |

---

## Key Accounts, Regions, Partitions

| Partition | Account ID | Region |
|-----------|-----------|--------|
| Commercial (Prod) | 800766368269 | us-west-2 |
| Pipeline Account | 344599881584 | us-west-2 |
| Accounts Pipeline Account | 677899312053 | us-west-2 |
| China | 212320267879 | cn-northwest-1 |
| GovCloud | (dedicated account) | us-gov-west-1 |
| ESC | (dedicated account) | eusc-de-east-1 |

**ESC Differences:**
- No CloudFront — uses API Gateway + Lambda architecture directly
- Admin user credentials instead of Federate (Midway)

---

## Scale Metrics

| Resource | Count |
|----------|-------|
| S3 Storage | ~1.6 PB |
| S3 Objects | 617M |
| S3 Buckets | 85 |
| Managed Instances | 2,790 |
| Lambda Functions | 39 |
| EventBridge Rules | 20 |
| DynamoDB Tables | 7 (168K items) |
| CloudWatch Alarms | 33 |
| Log Groups | 150+ (~110 GB) |

---

## Dependencies on Other Systems

| System | Relationship |
|--------|-------------|
| Midway | SSO authentication |
| BRASS/Bindle | Authorization (3-tier: user < power < admin) |
| Splunk (Docker image) | Core investigation engine (v9.2.1) |
| Chronicle | Security telemetry forwarding |
| CloudFormation | Infrastructure provisioning per instance |
| Verdun (AWSSEC_IR_Verdun_Vaux/Props) | Incident response integration |
| Gericht (AWSSEC_Gericht) | Related security tooling |
| Hydra | Testing framework (HydraStack) |
