# Gruinard — Architecture

## System Purpose & Domain

Malware sample storage, automated analysis, and sandbox platform. Provides upload, multi-engine analysis, searchable indexing, and isolated sandbox execution for malware samples used by AWS security teams.

**Domain:** gruinard.security.aws.dev (UI), api.gruinard.security.aws.dev (API)

**Languages:** Python, TypeScript, YARA

**Packages:** AWS_Gruinard, AWS_GruinardCDK, AWS_Gruinard_Frontend, AWS_Gruinard_Client, AWS_GruinardTests, AWS_Gruinard_SandboxCDK, CorpSec-Yara, SdeugoueGruinardKnowledge

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                             GRUINARD PLATFORM                                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────────────┐   │
│  │  React App   │───▶│  CloudFront  │───▶│  S3 (Static Hosting)             │   │
│  │  Vite +      │    │  (CDN)       │    │  CloudScape/Polaris UI           │   │
│  │  CloudScape  │    └──────────────┘    └──────────────────────────────────┘   │
│  └──────┬───────┘                                                                │
│         │ API calls (SigV4 + Cognito JWT)                                        │
│         ▼                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  API Gateway (18 endpoints) — Auth: IAM SigV4 + Cognito + Midway + BRASS │   │
│  └──────────────────────────────────┬───────────────────────────────────────┘   │
│                                     │                                            │
│                                     ▼                                            │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │                        INGEST PIPELINE                                    │   │
│  │                                                                           │   │
│  │  S3 Upload ──▶ SNS ──▶ SQS ──▶ Lambda (Ingest)                           │   │
│  │                                     │                                     │   │
│  │                                     ▼                                     │   │
│  │                          ┌─────────────────────┐                          │   │
│  │                          │  DynamoDB (5 tbl)   │                          │   │
│  │                          │  ~400 GB            │                          │   │
│  │                          └─────────┬───────────┘                          │   │
│  │                                    │ DynamoDB Streams                      │   │
│  │                                    ▼                                       │   │
│  │                          ┌─────────────────────┐                          │   │
│  │                          │  4 Indexing Lambdas  │                          │   │
│  │                          └─────────┬───────────┘                          │   │
│  │                                    ▼                                       │   │
│  │                          ┌─────────────────────┐                          │   │
│  │                          │  OpenSearch          │                          │   │
│  │                          │  (Full-text search)  │                          │   │
│  │                          └─────────────────────┘                          │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │                     ANALYSIS ENGINE (Fan-Out)                              │   │
│  │                                                                           │   │
│  │  Ingest Lambda ──▶ Per-Analyzer SQS Queues ──▶ Analysis Lambdas           │   │
│  │                                                                           │   │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────┐ ┌────────┐ ┌─────────┐  │   │
│  │  │ VirusTotal │ │   VMRay    │ │ AssemblyLine4│ │Unpacker│ │ ByteBox │  │   │
│  │  └────────────┘ └────────────┘ └──────────────┘ └────────┘ └─────────┘  │   │
│  │                                                                           │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │                     SANDBOX (Cross-Account)                                │   │
│  │                                                                           │   │
│  │  Prod Account (729044788820)        Sandbox Account (654654490371)        │   │
│  │  ┌─────────────────────┐            ┌─────────────────────────────┐       │   │
│  │  │ EventBridge         │───────────▶│ CloudFormation Stacks       │       │   │
│  │  │ Lifecycle Mgmt      │            │ Isolated Execution Envs     │       │   │
│  │  └─────────────────────┘            └─────────────────────────────┘       │   │
│  │                                                                           │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Component List & Responsibilities

| Component | Responsibility |
|-----------|---------------|
| React Frontend (Vite + CloudScape/Polaris) | User interface for sample upload, search, results |
| CloudFront | CDN for static frontend assets |
| API Gateway (18 endpoints) | REST API with 4-layer auth |
| Cognito | JWT token issuance and validation |
| Ingest Lambda | Process uploaded samples, store metadata |
| S3 Buckets (26) | Sample storage, analysis artifacts, frontend hosting |
| SNS | Event notification on sample upload |
| SQS Queues (20) | Decouple ingest from analysis, per-analyzer queues |
| DynamoDB (5 tables, ~400 GB) | Sample metadata, analysis results, user data |
| DynamoDB Streams | Change data capture for search indexing |
| 4 Indexing Lambdas | Transform DDB records into OpenSearch documents |
| OpenSearch | Full-text search across samples and results |
| VirusTotal Analyzer | External AV engine integration |
| VMRay Analyzer | Dynamic analysis sandbox |
| AssemblyLine4 Analyzer | Multi-stage analysis pipeline |
| Unpacker Analyzer | Binary unpacking and extraction |
| ByteBox Analyzer | Custom byte-level analysis |
| Sandbox (Cross-Account) | Isolated malware execution environment |
| EventBridge | Sandbox lifecycle management |
| CorpSec-Yara | YARA rule matching for malware classification |
| GlobalDNS Stack | DNS management for gruinard.security.aws.dev |

**CDK Stacks (9):** AuthStack, ServiceStack, AnalysisStack, SandboxStack, DataSourceStack, FrontendStack, CrossAccountStack, GlobalDNSStack, PipelineStack

---

## Data Flow

1. User uploads malware sample via React UI (authenticated with Cognito JWT + Midway + BRASS/Bindle)
2. Sample stored in S3, triggers SNS notification
3. SNS fans out to SQS ingest queue → Ingest Lambda processes and stores metadata in DynamoDB
4. Ingest Lambda fans out to per-analyzer SQS queues (VirusTotal, VMRay, AssemblyLine4, Unpacker, ByteBox)
5. Each analyzer Lambda processes the sample independently, writes results to DynamoDB
6. DynamoDB Streams trigger 4 indexing Lambdas → documents indexed in OpenSearch
7. Users search samples/results via API → OpenSearch queries
8. Sandbox requests create cross-account CloudFormation stacks in isolated account (654654490371)
9. EventBridge manages sandbox lifecycle (creation, timeout, teardown)

---

## Deployment Pipeline

| Stage | Details |
|-------|---------|
| Pipeline | AWS-Gruinard (ID 4872758) |
| Version Set | AWS-Gruinard/development |
| Type | Self-mutating CDK Pipeline |
| Stage 1 | Source (code checkout) |
| Stage 2 | Synth (CDK synthesis) |
| Stage 3 | SelfMutate (pipeline updates itself) |
| Stage 4 | GlobalDNS (DNS propagation) |
| Stage 5 | Beta |
| Stage 6 | Gamma |
| Stage 7 | Prod |
| Deploy Strategy | Canary 10%/5min (CodeDeploy Lambda) |
| Rollback | Auto-rollback if <95% success rate |

**Dashboard:** AWSGruinard-Summary

---

## Key Accounts, Regions, Partitions

| Environment | Account ID | Region |
|-------------|-----------|--------|
| Production | 729044788820 | us-west-2 |
| Sandbox | 654654490371 | us-west-2 |

---

## Scale Metrics

| Resource | Count |
|----------|-------|
| Lambda Handlers | 40 |
| DynamoDB Tables | 5 (~400 GB) |
| S3 Buckets | 26 |
| SQS Queues | 20 |
| API Endpoints | 18 |
| Weekly Invocations | ~62K |

---

## Dependencies on Other Systems

| System | Relationship |
|--------|-------------|
| VirusTotal | External malware scanning engine |
| VMRay | Dynamic analysis sandbox (external) |
| AssemblyLine4 | Multi-stage analysis pipeline |
| Cognito | JWT authentication |
| Midway | SSO authentication |
| BRASS/Bindle | Authorization (4-layer: IAM SigV4 + Cognito JWT + Midway + BRASS/Bindle) |
| CorpSec-Yara | YARA rules for malware classification |
| CodeDeploy | Canary deployment strategy for Lambdas |
| OpenSearch | Full-text search indexing |
| CloudFormation | Cross-account sandbox provisioning |
