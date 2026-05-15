# Transduction — Architecture

## System Purpose & Domain

Security automation platform for AWS CorpSec. Automates triage, enrichment, classification, and response to security incidents in Sauron. Multi-tenant event-driven platform serving 25 tenants with 95+ workflows.

**Languages:** Python 3.10/3.11, TypeScript (CDK), Java 17 + Node.js 20/22 (Brass)

**Packages:** TransductionLambda, TransductionWorkflowsCDK, TransductionTests, SauronLlmAttributesConfiguration

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           TRANSDUCTION PLATFORM                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────┐                                                                │
│  │ External     │    ┌──────────────────┐    ┌─────────────────────────────┐     │
│  │ Security     │───▶│  SNS Topics (148)│───▶│  EventBridge IngestionBus   │     │
│  │ Sources      │    └──────────────────┘    │  (156 rules)                │     │
│  └──────────────┘                            └──────────────┬──────────────┘     │
│                                                             │                    │
│                              ┌───────────────────────────────┘                   │
│                              ▼                                                   │
│  ┌───────────────────────────────────────────────────────────────────────┐       │
│  │            PER-TENANT LAMBDA PIPELINE (×25 tenants)                    │       │
│  │                                                                        │       │
│  │  event-router → workflow-launcher → execution-stream-dispatcher        │       │
│  │       → result-handler → scan-queue-docker → replay-docker             │       │
│  │                                                                        │       │
│  └────────────────────────────────┬──────────────────────────────────────┘       │
│                                   │                                              │
│                                   ▼                                              │
│  ┌────────────────────────────────────────────────────────────────┐              │
│  │              SQS BROKER QUEUES (530+)                           │              │
│  │  Pattern: prod-{tenant}-workflow-{workflow_name}-dlq            │              │
│  └────────────────────────────────┬───────────────────────────────┘              │
│                                   │                                              │
│                                   ▼                                              │
│  ┌────────────────────────────────────────────────────────────────┐              │
│  │         ECS FARGATE CLUSTER (73 services)                       │              │
│  │         Celery Workers consuming from SQS fair queues           │              │
│  └──────────┬─────────────────────────────────────┬───────────────┘              │
│             │                                     │                              │
│             ▼                                     ▼                              │
│  ┌─────────────────────┐            ┌──────────────────────────┐                 │
│  │  DynamoDB (103 tbl) │            │  Redis/ElastiCache       │                 │
│  │  State & Results    │            │  4× r5.4xlarge           │                 │
│  └─────────────────────┘            │  + 1 serverless          │                 │
│                                     └──────────────────────────┘                 │
│                                                                                  │
│  ┌───────────────────────────────────────────────────────────────┐               │
│  │                        API LAYER                               │               │
│  │  API Gateway REST → FastAPI + Mangum (Lambda)                  │               │
│  │       → ElastiCache / DynamoDB                                 │               │
│  └───────────────────────────────────────────────────────────────┘               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Component List & Responsibilities

| Component | Responsibility |
|-----------|---------------|
| SNS Topics (148) | Ingest security events from external sources |
| EventBridge IngestionBus (156 rules) | Route events to correct tenant pipelines |
| Per-Tenant Lambda Pipeline (6 Lambdas × 25 tenants) | Orchestrate workflow execution per tenant |
| event-router | Route incoming events to appropriate workflows |
| workflow-launcher | Start workflow execution for matched events |
| execution-stream-dispatcher | Fan out execution steps |
| result-handler | Collect and persist workflow results |
| scan-queue-docker | Container-based scanning tasks |
| replay-docker | Replay failed/missed events |
| SQS Broker Queues (530+) | Decouple Lambda pipeline from Celery workers |
| ECS Fargate Cluster (73 services) | Run Celery workers for workflow processing |
| DynamoDB (103 tables) | Persist state, results, configurations |
| Redis/ElastiCache | Caching, Celery broker/result backend |
| API Gateway + FastAPI Lambda | REST API for management and queries |
| S3 Buckets (~110) | Artifact storage, logs, configurations |

---

## Data Flow

1. Security events arrive from external sources (Sauron, other AWS security tools) via SNS Topics
2. EventBridge IngestionBus applies 156 rules to route events to the correct tenant
3. Per-tenant Lambda pipeline (6 functions) orchestrates: routing → launching → dispatching → handling results
4. Events are placed on SQS broker queues (fair queuing across tenants)
5. Celery workers on ECS Fargate consume from SQS queues and execute workflow logic
6. Workers read/write state to DynamoDB and cache to Redis/ElastiCache
7. Results flow back through result-handler Lambda to persist final state
8. Dead letters land in DLQ: `prod-{tenant}-workflow-{workflow_name}-dlq`

---

## Deployment Pipeline

| Stage | Details |
|-------|---------|
| Pipeline | TransductionWorkflows (ID 7445655) |
| Source | Brazil packages (TransductionLambda, TransductionWorkflowsCDK) |
| Build | CDK Synth + Python packaging |
| Deploy | CDK deploy to prod account |

**V1 → V2 Evolution:** Migrated from Step Functions + Lambda to Celery workers on ECS Fargate for better scalability and workflow complexity.

---

## Key Accounts, Regions, Partitions

| Environment | Account ID | Region |
|-------------|-----------|--------|
| Production | 140023396519 | us-east-1 |

---

## Scale Metrics

| Resource | Count |
|----------|-------|
| Lambda Functions | ~230 |
| ECS Services | 73 |
| DynamoDB Tables | 103 |
| SQS Queues | ~530 |
| SNS Topics | 148 |
| S3 Buckets | ~110 |
| VPCs | 29 |
| Secrets Manager Secrets | ~325 |
| KMS Aliases | ~328 |
| EventBridge Rules | 156 |
| Tenants | 25 |
| Workflows | 95+ |

---

## Dependencies on Other Systems

| System | Relationship |
|--------|-------------|
| Sauron | Primary event source — security incidents |
| AWS CorpSec tooling | Upstream event producers via SNS |
| SauronLlmAttributesConfiguration | LLM-based classification attributes |
| BRASS | Authentication and authorization |
| KMS | Encryption for all data at rest |
| Secrets Manager | Credential storage for integrations |
