# Gruinard Architecture Analysis

## Overview
Gruinard is a **malware sample storage, analysis, and sandbox platform** built on AWS. It uses CDK (TypeScript) for infrastructure, Python Lambda handlers for backend logic, and a React/Cloudscape frontend.

## CDK Stacks (src/AWS_GruinardCDK/lib/stacks/)

| Stack | File | Purpose |
|-------|------|---------|
| **ServiceStack** | `serviceStack.ts` (58KB) | Core infra: VPC, DynamoDB tables, S3 buckets, OpenSearch, API Gateway, upload/download/metadata Lambdas |
| **AnalysisStack** | `analysisStack.ts` (29KB) | Analysis pipeline: dispatcher, VirusTotal, VMRay, ByteBox, Unpacker, AssemblyLine analyzers |
| **SandboxStack** | `sandboxStack.ts` (38KB) | Sandbox VM management: create/purge/list/extend sandboxes, EventBridge rules, cross-account CFN |
| **AuthStack** | `authStack.ts` (10KB) | Cognito User Pool, Identity Pool, Midway integration, IAM roles |
| **FrontendStack** | `frontendStack.ts` (8KB) | CloudFront distribution + S3 for React SPA |
| **MonitoringStack** | `monitoringStack.ts` (21KB) | CloudWatch dashboards, alarms, metrics |
| **DnsStack / SubDnsStack** | `dnsDelegation.ts`, `dnsSub.ts` | Route53 DNS delegation |
| **DataSourceStack** | `dataSourceStack.ts` (4KB) | ATM sync (currently commented out in app.ts) |
| **HydraStack** | `hydra.ts` (6KB) | Integration test approval workflow |

### Sandbox CDK (src/AWS_Gruinard_SandboxCDK/)
Separate CDK package for sandbox account infrastructure:
- `sandboxInfra.ts` — VPC/networking in sandbox account
- `ec2ImageBuilder.ts` — EC2 Image Builder pipelines for malware analysis VMs (FlareVM, Malnix, Windows tools)

## Deployment Pipeline
- **Tool**: Brazil Pipelines CDK (`@amzn/pipelines`)
- **Stages**: GlobalDNS → beta → gamma → prod
- **Accounts**: beta=109772645795, gamma=071635348, prod=729044788820 (all us-west-2)
- **Stack dependencies**: Analysis depends on Service; Sandbox depends on Analysis; Frontend depends on Auth

## Data Stores

| Resource | Type | Purpose |
|----------|------|---------|
| `gruinard-metadata-{stage}` | DynamoDB | Sample metadata (hash, source, tags) |
| `gruinard-analysis-result-{stage}` | DynamoDB | Analysis results per sample |
| `gruinard-audit-{stage}` | DynamoDB | Audit trail of user actions |
| `gruinard-analysis-job-orchestration-{stage}` | DynamoDB | Analysis job state machine |
| `gruinard-sandbox-{stage}` | DynamoDB (streams enabled) | Sandbox lifecycle tracking |
| `gruinard-storage-{stage}` | S3 (SecureBucket) | Malware sample storage |
| `gruinard-raw-{stage}` | S3 (SecureBucket) | Raw upload ingestion bucket |
| `gruinard-analysis-result-{stage}` | S3 (SecureBucket) | Analysis result artifacts |
| `gruinard-aws-internal-repo-storage-{stage}` | S3 | Internal tool repo for sandbox VMs |
| OpenSearch Domain | OpenSearch | Full-text search over metadata/analysis/audit |

## REST API (API Gateway — LambdaRestApi)

### Service Stack endpoints:
- `POST /getUpload` — Generate pre-signed upload URL
- `GET /getUpload/{filename}` — Get upload URL for filename
- `GET /getDownload/{key}` — Generate pre-signed download URL
- `GET /getMetadata/{metadata_id}` — Get sample metadata
- `POST /updateMetadata/{metadata_id}` — Update metadata
- `GET /audit/{content_id}` — Get audit trail

### Analysis Stack endpoints:
- `POST /analyze/{content_id}` — Submit sample for analysis
- `GET /analyze/task/{analysis_id}` — Get analysis task result
- `GET /analyze/job/{job_id}` — Get analysis job status
- `GET /virustotal/check/{sha256}` — Check VT for hash
- `POST /virustotal/request` — Request VT download
- `GET /assemblyline/check/{sha256}` — Check AL4 for hash
- `POST /assemblyline/request` — Request AL4 analysis

### Sandbox Stack endpoints:
- `POST /sandbox/create` — Create sandbox VM
- `POST /sandbox/purge` — Purge sandbox
- `GET /sandbox/list` — List sandboxes
- `GET /sandbox/get/{sandbox_id}` — Get sandbox details
- `POST /sandbox/extend/{sandbox_id}` — Extend sandbox duration
- `POST /sandbox/createAmi` — Create custom AMI
- `GET /sandbox/getAmi` — List available AMIs

## Event-Driven Patterns

### SNS Topics:
- `gruinard-notify-{stage}` — S3 storage bucket notifications (new sample uploaded)

### SQS Queues:
- `gruinard-notify-queue-{stage}` — Subscribed to notify topic → feeds indexing
- `gruinard-raw-bucket-event-queue-{stage}` — Raw bucket S3 events → triggers upload handler
- `gruinard-analysis-job-queue-{stage}` — Analysis job dispatch queue (batchSize=1)
- `gruinard-notify-queue` (in AnalysisStack) — SNS listener for analysis results
- Per-analyzer queues (via `AnalyzerLambda` construct) — VT, VMRay, ByteBox, Unpacker each get dedicated SQS
- `gruinard-atm-sync-function-queue-{stage}` — ATM data source sync (disabled)
- `gruinard-sandbox-scheduler-dlq-{stage}` — DLQ for EventBridge Scheduler
- `gruinard-sandbox-stream-processor-dlq-{stage}` — DLQ for DynamoDB stream failures

### EventBridge:
- **Custom Event Bus** for sandbox cross-account events
- **CloudFormation Stack Status Change** rules:
  - `CREATE_COMPLETE` → triggers post-creation Lambda (configure sandbox VM)
  - `DELETE_COMPLETE` → triggers post-deletion Lambda (cleanup)
- **EventBridge Scheduler** — schedules sandbox auto-purge after TTL

### DynamoDB Streams:
- `gruinard-sandbox-{stage}` table stream → `streamProcessorLambda` (TRIM_HORIZON, batchSize=1)

## Data Flow

```
User Upload → API GW → getUpload Lambda → pre-signed URL → S3 raw bucket
                                                                  ↓
S3 Event → SQS (raw-bucket-event-queue) → s3UploadEventFunction
                                                  ↓
                                    Writes metadata to DynamoDB + moves to storage bucket
                                                  ↓
Storage bucket notification → SNS (notify) → SQS → indexing Lambdas (metadata/audit/analysis → OpenSearch)
                                                  ↓
                                    Analysis: SNS → SQS (analysis-job-queue) → Dispatcher
                                                  ↓
                              Dispatcher fans out to per-analyzer SQS queues
                              (VT, VMRay, ByteBox, Unpacker, AL4)
                                                  ↓
                              Results written to analysis-result DDB + S3

Sandbox Flow:
  API GW → createSandbox Lambda → writes to sandbox DDB table
                                        ↓ (DynamoDB Stream)
                              streamProcessor → EventBridge Scheduler (auto-purge)
                              + cross-account CFN stack creation in sandbox account
                                        ↓ (EventBridge rule on CREATE_COMPLETE)
                              postCreation Lambda → configures VM
```

## Reusable CDK Constructs (lib/constructs/)
- **DeploymentLambda** — Standard Lambda with VPC, logging, X-Ray, alarms
- **AnalyzerLambda** — Extends DeploymentLambda with dedicated SQS queue
- **SecureBucket** — S3 with encryption, versioning, access logging
- **SecureQueue** — SQS with KMS encryption + DLQ
- **SecureTopic** — SNS with KMS encryption
- **SecureKey** — KMS key with rotation

## Authentication & Authorization
- **Cognito** (User Pool + Identity Pool) with Midway federation
- **BRASS/Bindle** — Fine-grained authorization per action (upload, download, analyze, metadata)
- **IAM Auth** on API Gateway for service-to-service calls
- **Cross-account IAM roles** for sandbox account operations

## Technology Stack
- **Backend**: Python (Lambda handlers), Brazil build system
- **CDK**: TypeScript, aws-cdk-lib, @amzn/pipelines
- **Frontend**: React + Cloudscape (Vite build), served via CloudFront
- **Client SDK**: Python (`AWS_Gruinard_Client` package)
- **Tests**: Hydra integration tests (`AWS_GruinardTests`)
