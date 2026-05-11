# Transduction — Project Goal & Architecture Overview

## Project Goal

**Transduction is a security automation platform for AWS Corporate Security (CorpSec).** It automates the triage, enrichment, classification, and response to security incidents managed in the Sauron ticketing system.

The platform's core mission:
- **Eliminate manual toil** in security incident response by automating repetitive workflows
- **Enrich security tickets** with contextual data from 20+ internal and external services
- **Leverage LLMs** (Amazon Bedrock/Claude) to extract structured attributes from unstructured security issue text
- **Enable multi-tenant operation** so multiple security teams can configure their own automation rules
- **Scale security operations** across AWS commercial, China, and EU sovereign partitions

---

## Production Scale (Account 140023396519, us-east-1)

| Resource | Count | Notes |
|----------|-------|-------|
| Lambda Functions | ~230 | Per-tenant pipeline + shared pipe lambdas + CDK infra |
| ECS Services | 73 | 1 cluster, all Fargate, corpsec scaled to 73 tasks |
| DynamoDB Tables | 103 | Per-tenant (debounce, executions, ingested-events, celery-results) + shared |
| SQS Queues | ~530+ | 13 broker types × 25 tenants + event + intake-launch + workflow DLQs |
| SNS Topics | 148 | 7 types × 21 tenants + cve |
| S3 Buckets | ~110+ | Celery results, SQS extended messages, CDK assets, access logs |
| VPCs | 29 | 3 core (/16) + 1 default + 25 tenant-specific (/24) |
| Cloud Map Namespaces | 25 | Private DNS per tenant (e.g., cloudsec.local) |
| Secrets | ~325 | Slack webhooks, API keys (Mirador, VirusTotal, DomainTools, Basin) |
| KMS Aliases | ~328 | Per-tenant encryption for queues, events, results |
| ElastiCache | 2 | 1 replication group (4× r5.4xlarge) + 1 serverless |
| Step Functions | 1 | Brass onboarding (infrastructure provisioning only) |
| API Gateway | 1 | REST API (prod-transduction-api) |
| EventBridge Rules | 156 | 7 event types × 22 tenants + 6 special rules |
| Tenants | 25 | Security teams with isolated infrastructure |

---

## Architecture Overview

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          EVENT SOURCES                                        │
│  Sauron Events │ Tickety Events │ Fraud Events │ CVE Feeds │ Bridges Events  │
│  Code Reviews  │ GenAI Abuse    │ XMOG Events  │ Maps      │ Ontology        │
└───────┬─────────────────┬──────────────────┬──────────────────┬─────────────┘
        │                 │                  │                  │
        ▼                 ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INGESTION LAYER                                           │
│  SNS Topics (148) → EventBridge IngestionBus (156 rules)                     │
│       ↓                                                                      │
│  Per-Tenant Lambda Pipeline:                                                 │
│    event-router → workflow-launcher → execution-stream-dispatcher             │
│       ↓                                                                      │
│  SQS Broker Queues (13 types × 25 tenants = 325 queues)                     │
│  Types: celery, sauron, ontology, ticket, outbound_ticket, maps, retrofit,   │
│         bridges, fraud, xmog, cve, code_review, genai_abuse                  │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     PROCESSING LAYER                                          │
│  ECS Fargate Cluster (73 services, all Fargate)                              │
│  Per-tenant services: worker + beat (scheduler) + metrics                    │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  95+ Celery Workflow Tasks                                            │    │
│  │  • Security Automation (phishybot, hostile_account, embargo, ...)    │    │
│  │  • Ticket Processing (triage, enrichment, autoclose, sortify, ...)  │    │
│  │  • LLM/AI (attribute extraction, summarization, oracle_bot, ...)    │    │
│  │  • Compliance (NIS2, FedRAMP, VAPT, fix_validation, ...)            │    │
│  │  • Notifications (Slack, daily announcements, oncall, ...)          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│  Top workers by scale: corpsec (73 tasks), ord (55), cloudsec (38),          │
│                         cloudops-resp-eng (29), cloudops-sec-sup (4)          │
│                                                                              │
│  Redis (ElastiCache) — Celery broker + caching + distributed locks           │
│    • Replication group: 4× r5.4xlarge nodes (prod-broker-queue)              │
│    • Serverless cache: tenants-cache                                         │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     STATE & STORAGE LAYER                                     │
│  DynamoDB (103 tables):                                                      │
│  Per-tenant (4 types × 25 tenants):                                          │
│    • debounce-windows-{team}     — Rate limiting/deduplication               │
│    • executions-{team}           — Workflow execution tracking                │
│    • ingested-events-{team}      — Event ingestion records                   │
│    • prod-{team}-celery-results  — Async task results                        │
│  Shared:                                                                     │
│    • cve-registry                — CVE tracking                              │
│    • workflow-registry           — Workflow definitions                       │
│    • manual-andon-cord           — Emergency stop                            │
│    • prod-xmog-campaign-tracking — Cross-team repair tracking                │
│                                                                              │
│  S3 (~110+ buckets):                                                         │
│    • Celery results (per-tenant)                                             │
│    • SQS extended messages (per-tenant)                                      │
│    • Tenants config (shared)                                                 │
│    • CDK assets, access logs                                                 │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     EXTERNAL INTEGRATIONS                                     │
│  AWS Internal:                    │  External:                                │
│  • Sauron (security tickets)      │  • CrowdStrike Falcon (EDR)             │
│  • Polymer (service metadata)     │  • VirusTotal (threat intel)            │
│  • Epoxy/Tickety (ticketing)      │  • DomainTools (domain intel)           │
│  • CloudHound (cloud resources)   │  • Slack (notifications)                │
│  • Quarry (SecOps API)            │                                          │
│  • MAPS (prioritization)          │  AWS Services:                           │
│  • Basin (data lake/Splunk)       │  • Bedrock (LLM inference)              │
│  • Mirador (monitoring)           │  • SageMaker (ML models)                │
│  • ADMS/SDMS (account data)       │  • Glue (data catalog)                  │
│  • Brass (onboarding)             │  • Secrets Manager (325 secrets)        │
│  • Apollo (configuration)         │  • KMS (328 encryption keys)            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Per-Tenant Lambda Pipeline (Not in CDK source docs)

Each of the 25 tenants has a dedicated Lambda pipeline for event processing:

```
SNS Topic → event-router Lambda → workflow-launcher Lambda
                                        ↓
                              execution-stream-dispatcher Lambda
                                        ↓
                              result-handler Lambda
                                        ↓
                              scan-queue-docker Lambda (containerized)
                              replay-docker Lambda (containerized)
```

This gives **6 Lambda functions per tenant** (110 tenant Lambdas + 44 containerized = 154 per-tenant functions).

### Shared Pipeline Lambdas (13 containerized)

```
prod-workflows-event-ingestion-docker-lambda
prod-workflows-sauron-pipe-docker-lambda
prod-workflows-maps-pipe-docker-lambda
prod-workflows-retrofit-pipe-docker-lambda
prod-workflows-fraud-pipe-docker-lambda
prod-workflows-code_review-pipe-docker-lambda
prod-workflows-cve-pipe-docker-lambda
prod-workflows-xmog-pipe-docker-lambda
prod-workflows-ontology-pipe-docker-lambda
prod-workflows-outbound_ticket-pipe-docker-lambda
prod-workflows-genai_abuse-pipe-docker-lambda
prod-workflows-bridges-forward-docker-lambda
prod-api-docker-lambda
```

### API Layer

```
API Gateway (REST: prod-transduction-api) → prod-api-docker-lambda (FastAPI + Mangum)
  → ElastiCache (tenants-cache) / DynamoDB
  Routes: execute_workflow, list_workflows, get_oracle_bot_results,
          get_reprobot_results, ontology, configs, list_teams
```

---

## Package Structure

| Package | Language | Purpose |
|---------|----------|---------|
| **TransductionLambda** | Python 3.10/3.11 | Core business logic — 95+ workflows, handlers, API, Celery workers |
| **TransductionWorkflowsCDK** | TypeScript | Infrastructure-as-code — 15+ CDK stacks, all AWS resources |
| **TransductionTests** | Python | Integration & E2E tests — 50+ test suites via Hydra |
| **SauronLlmAttributesConfiguration** | Python | LLM prompt configuration per tenant — defines what questions to ask |

### Build Packages (generated/deployed)
- **TransductionCDK** — CDK deployment artifacts
- **TransductionGeneratedWorkflows** — Auto-generated workflow CDK constructs
- **TransductionWorkflowsLambdaImageBuild** — Docker image builds for Lambda/ECS

---

## Core Concepts

### Multi-Tenancy (25 Tenants in Prod)

Each security team gets fully isolated infrastructure:
- Dedicated VPC (/24 CIDR) with Cloud Map namespace ({team}.local)
- 4 DynamoDB tables (debounce-windows, executions, ingested-events, celery-results)
- 6 Lambda functions (event-router, workflow-launcher, execution-stream-dispatcher, result-handler, scan-queue, replay)
- 13 SQS broker queues + DLQs
- 3 ECS services (worker, beat, metrics)
- 7 SNS topics (sauron, fraud, maps, ontology, outbound_ticket, retrofit, code_review)
- 13 Secrets Manager secrets (Slack webhooks, API keys)
- 8 KMS encryption keys

**Active tenants (25):** appsec-vof, assets-opres, aws-infrasec, aws-security-embargo, cirt, cloudops-resp-eng, cloudops-sec-sup, cloudsec, cloudsec-china, cloudsec-genai-abuse, corpsec, corpsec-detection-ops, epoxy, err, leip, ord, outreach, sdo-ops, secops-risk-aws, secops-risk-corp, secops-risk-private, security-messaging, smgs-escalations, us-adc-incident, vapt

### Event-Driven Workflow Engine

- **events.yaml** declaratively maps Sauron/ticket events → workflow task names
- Events like `sauron_created` trigger ~30 workflows simultaneously
- **EventBridge IngestionBus** with 156 rules routes events to per-tenant pipelines
- Celery workers consume from SQS fair queues with deduplication
- Each workflow is a Python function decorated with `@workflow` or `@scheduled_workflow`

### LLM Integration

- Amazon Bedrock (Claude models) for attribute extraction
- Configurable per-tenant prompts with typed outputs (bool, string, list, date, choices)
- Actions triggered by LLM results (write to Sauron, create tasks, flag issues)
- Use cases: FedRAMP compliance, NIS2 regulation, ontology classification, summarization

### Workflow Categories (95+ total)
1. **Security Automation** (~15): phishybot, hostile_account, embargo, IOC extraction, bug_bounty
2. **Ticket Processing** (~15): triage, enrichment, wrong_team_redirection, autoclose, sortify
3. **LLM/AI** (~15): attribute extraction, oracle_bot, reprobot, summarization, Q&A
4. **Compliance** (~8): NIS2, FedRAMP, VAPT, fix_validation, appsec_one_click
5. **Vulnerability Management** (~10): CVE enrichment, STAR classification, sev2_downgrade
6. **Notifications** (~8): Slack, daily announcements, oncall activity, paragram
7. **Infrastructure/Sync** (~10): maps, pipeline_cr_tracker, bridges, config_store

---

## Infrastructure (CDK Stacks)

### Service-Level Stacks
| Stack | Purpose |
|-------|---------|
| ServiceStack | Shared ECS cluster, EventBridge bus, ingestion Lambda, ElastiCache, S3 config |
| ApiStack | API Gateway + Lambda + DNS + monitoring |
| CompositeAlarmsStack | Aggregated alerting |
| CruxSnsStack | Code review event SNS topic |
| BrassOnboardingStack | Automated tenant provisioning (Step Function) |
| MidwayPivotAccountStack | Authentication (Midway OIDC) |

### Per-Tenant Nested Stacks
| Stack | Purpose |
|-------|---------|
| TenantInfrastructureStack | VPC (/24), subnets, security groups, Cloud Map namespace |
| TenantServiceStack | Fargate services (worker/beat/metrics), SQS broker queues, SNS topics, autoscaling |
| TenantWorkflowStack | Workflow DLQs (~45 per tenant), S3 buckets, composite alarms |
| TenantBridgesStack | Cross-account S3 sender/receiver |
| TenantDeploymentStack | Monitoring Lambda, scan queue Lambda |
| TenantQuotaStack | Service quotas + Bedrock entitlements |

### Deployment
- **Pipeline**: TransductionWorkflows (ID 7445655)
- **Stages**: BETA → PROD (with SafeProgressionRule)
- **Partitions**: AWS (commercial), AWS_CN (China), AWS_EUSC (EU sovereign)
- **Verification**: Gordian Knot security scan, Hydra E2E tests

---

## V1 → V2 Evolution

| Aspect | V1 | V2 (Current) |
|--------|----|----|
| Orchestration | AWS Step Functions + Lambda | Celery workers on ECS Fargate |
| Configuration | CloudFormation outputs | Python constants + events.yaml |
| Workflow definition | Separate handler/workflow/CDK files | Single `@workflow` decorated function |
| Testing | Complex mocking | BaseTaskTestCase with isolation |
| Event routing | EventBridge rules in CDK | Declarative events.yaml + per-tenant Lambda pipeline |
| Scalability | Lambda concurrency limits | ECS autoscaling + SQS fair queues |
| Step Functions | Core workflow orchestration | Only Brass onboarding (1 state machine remains) |
| EventBridge Pipes | Used in V1 | Removed in prod (0 pipes exist) |

---

## Networking & Security

### VPC Architecture (29 VPCs)
- **prod-aws-service/ECSCluster/Vpc** (10.0.0.0/16) — Main ECS cluster
- **prod-aws-service/common-infra-vpc** (10.1.0.0/16) — Shared infrastructure
- **prod-aws-service/BastionVPC** (10.2.0.0/16) — Bastion/jump host access
- **25 tenant VPCs** (/24 each) — Isolated per-team networking

### Encryption
- **328 KMS keys** — Per-tenant encryption for all queue types (broker, event, intake-launch, result, result-dlq, retry-launch) + per-datasource keys
- All SQS queues encrypted at rest with dedicated KMS keys
- All SNS topics encrypted

### Secrets (325 total, per-tenant)
- Slack webhooks: embargo, autoclose, gatekeeper, paragram, sauron notifications, add-permissions
- API keys: Mirador (CMH + PDX regions), VirusTotal, DomainTools
- Identity: Basin/Splunk

---

## Key Data Entities

| Entity | Storage | Purpose |
|--------|---------|---------|
| Sauron Issue | External (Sauron API) | Central security incident record |
| RelatedItem | DynamoDB | Links between issues, CRs, CVEs, tickets |
| SauronAttribute | DynamoDB | LLM-extracted structured metadata |
| Tenant | Config (S3/DynamoDB) | Team configuration and access control |
| WorkflowResult | Redis/DynamoDB | Execution outcomes (Ok/Err/Skipped) |
| Execution | DynamoDB (per-tenant) | Workflow execution tracking |
| Debounce Window | DynamoDB (per-tenant) | Rate limiting/deduplication |
| Ingested Event | DynamoDB (per-tenant) | Event ingestion audit trail |
| QuantumStates | DynamoDB | Issue state machine tracking |
| Ontology | DynamoDB | Security taxonomy classification |
| CveRegistry | DynamoDB | CVE tracking and enrichment |
| WorkflowRegistry | DynamoDB | Workflow definitions catalog |
| Manual Andon Cord | DynamoDB | Emergency stop mechanism |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language (business logic) | Python 3.11 (Lambdas), Python 3.10 (Celery workers) |
| Language (infrastructure) | TypeScript (CDK), Java 17 + Node.js 20/22 (Brass) |
| Task queue | Celery + Redis broker (4× r5.4xlarge) |
| API framework | FastAPI + Mangum (containerized Lambda) |
| Compute | ECS Fargate (73 services) + Lambda (~230 functions) |
| Database | DynamoDB (103 tables) |
| Cache | ElastiCache Redis (provisioned + serverless) |
| Messaging | SQS (~530 queues), SNS (148 topics), EventBridge (156 rules) |
| AI/ML | Amazon Bedrock (Claude), SageMaker |
| IaC | AWS CDK v2 |
| Build system | Brazil (BrazilPython 3.0) |
| Testing | pytest, Hydra (E2E), moto, hypothesis |
| Monitoring | CloudWatch, SIM ticket alarms |
| Encryption | KMS (328 keys), Secrets Manager (325 secrets) |
| Networking | 29 VPCs, 25 Cloud Map namespaces |

---

## Summary

Transduction is a **large-scale, production security automation platform** that:
- Processes security events from Sauron across **25 tenant teams** (with fully isolated infrastructure per team)
- Executes **95+ automated workflows** covering triage, enrichment, compliance, and response
- Leverages **LLMs (Bedrock/Claude)** for intelligent attribute extraction and classification
- Deploys across **3 AWS partitions** (commercial, China, EU sovereign)
- Integrates with **20+ internal Amazon services** and **3+ external threat intelligence providers**
- Runs on a **Celery-based distributed task system** with ECS Fargate (73 services, up to 73 tasks per team)
- Manages **~230 Lambda functions**, **103 DynamoDB tables**, **530+ SQS queues**, and **148 SNS topics**
- Is fully infrastructure-as-code with **15+ CDK stacks** and automated deployment pipelines
- Secures all data with **328 KMS keys** and **325 Secrets Manager secrets**
