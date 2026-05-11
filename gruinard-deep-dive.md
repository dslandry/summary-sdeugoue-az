# Gruinard Deep Dive

## Executive Summary

**Gruinard** is a malware sample storage, automated analysis, and sandbox platform built for AWS Security engineers. It provides secure ingestion, multi-engine analysis (VirusTotal, VMRay, AssemblyLine4, Unpacker), searchable metadata via OpenSearch, and on-demand isolated sandbox VMs for manual malware investigation.

| Attribute | Value |
|-----------|-------|
| Team | AWS IT Security - OpRes (aws-opres-cdg) |
| Region | us-west-2 |
| Domain | gruinard.security.aws.dev (UI), api.gruinard.security.aws.dev (API) |
| Pipeline | AWS-Gruinard (ID 4872758) |
| Version Set | AWS-Gruinard/development |
| Languages | Python, TypeScript, YARA |
| Account (Prod) | 729044788820 |

---

## 1. Project Structure

### 1.1 Packages (8 total)

| Package | Language | Purpose |
|---------|----------|---------|
| AWS_Gruinard | Python | Core backend — 40 Lambda handlers for upload, download, metadata, analysis, sandbox |
| AWS_GruinardCDK | TypeScript | Infrastructure-as-code — 9 CDK stacks defining all AWS resources |
| AWS_Gruinard_Frontend | TypeScript/React | Web UI (Vite + CloudScape/Polaris) served via CloudFront |
| AWS_Gruinard_Client | Python | SDK client library (SigV4 + presigned URL variants) |
| AWS_GruinardTests | Python | Integration/canary tests via Hydra Test Platform |
| AWS_Gruinard_SandboxCDK | TypeScript | Cross-account CDK for sandbox VM infrastructure |
| CorpSec-Yara | YARA | Malware detection rules |
| SdeugoueGruinardKnowledge | Docs | Architecture documentation |

### 1.2 Build System

- **Brazil** build system with `brazilpython` (Python) and `cdk-build` (TypeScript)
- Self-mutating CDK Pipeline
- Version set: `AWS-Gruinard/development`

---

## 2. Architecture

### 2.1 CDK Stacks (9)

| Stack | Responsibility |
|-------|---------------|
| AuthStack | Cognito User Pool, Identity Pool, Midway integration |
| ServiceStack | Core API (upload/download/metadata/audit), S3 buckets, DynamoDB tables, OpenSearch |
| AnalysisStack | Multi-engine analysis pipeline (VT, VMRay, AL4, Unpacker, ByteBox) |
| SandboxStack | On-demand sandbox VM lifecycle management |
| DataSourceStack | ATM (Automated Threat Metrics) sync integration |
| FrontendStack | CloudFront distribution, S3 static hosting, Route53 |
| CrossAccountStack | Cross-account IAM roles for sandbox account |
| GlobalDNSStack | Route53 hosted zone and DNS records |
| PipelineStack | CDK Pipeline definition, stages, approval gates |

### 2.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         gruinard.security.aws.dev                         │
│                    (CloudFront → S3 React Frontend)                       │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │ API calls
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│              api.gruinard.security.aws.dev (API Gateway REST)             │
│         Cognito + Midway Auth → BRASS/Bindle Authorization                │
├─────────────────────────────────────────────────────────────────────────┤
│  /getUpload  /getDownload  /getMetadata  /updateMetadata  /audit         │
│  /analyze/*  /virustotal/*  /sandbox/*  /assemblyline/*                   │
└───────┬──────────┬──────────────┬──────────────┬────────────────────────┘
        │          │              │              │
        ▼          ▼              ▼              ▼
┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────────┐
│ S3 Raw   │ │ S3 Store │ │ DynamoDB  │ │ Analysis Pipeline│
│ (upload) │ │ (sha256) │ │ (5 tables)│ │ (SQS fan-out)    │
└────┬─────┘ └──────────┘ └─────┬─────┘ └────────┬─────────┘
     │                           │                 │
     │  S3 Event                 │ DDB Streams     ▼
     ▼                           ▼          ┌──────────────┐
┌──────────┐              ┌──────────┐      │  Analyzers   │
│ Ingest   │              │OpenSearch│      │ VT│VMRay│AL4 │
│ Lambda   │              │ Indexing │      │ Unpacker│Byte│
└──────────┘              └──────────┘      └──────────────┘
                                                    │
                                                    ▼
                                            ┌──────────────┐
                                            │ Sandbox VMs  │
                                            │(Cross-Account)│
                                            └──────────────┘
```

### 2.3 Event-Driven Patterns

| Pattern | Implementation |
|---------|---------------|
| S3 upload notification | S3 → SNS → SQS → Ingest Lambda |
| Analysis fan-out | API → Orchestration DDB → per-analyzer SQS queues |
| DDB → OpenSearch sync | DynamoDB Streams → 4 indexing Lambdas |
| Sandbox lifecycle | EventBridge (CFN status) → Stream Processor Lambda |
| Auto-purge | EventBridge Scheduler → Purge Lambda |
| Cross-account events | EventBridge cross-account rules |

---

## 3. API Endpoints (18 total)

### 3.1 Core Service

| Method | Path | Purpose |
|--------|------|---------|
| POST | /getUpload | Generate presigned upload URL |
| GET | /getDownload/{key} | Generate presigned download URL |
| GET | /getMetadata/{id} | Get sample metadata |
| POST | /updateMetadata/{id} | Update sample metadata |
| GET | /audit/{content_id} | Get audit trail |

### 3.2 Analysis

| Method | Path | Purpose |
|--------|------|---------|
| POST | /analyze/{content_id} | Trigger multi-engine analysis |
| GET | /analyze/task/{id} | Get analysis task status |
| GET | /analyze/job/{id} | Get analysis job status |
| GET | /virustotal/check/{sha256} | Check VT for existing results |
| POST | /virustotal/request | Request VT analysis |
| GET | /assemblyline/check/{sha256} | Check AL4 results |
| GET | /assemblyline/download/{sha256} | Download AL4 report |

### 3.3 Sandbox

| Method | Path | Purpose |
|--------|------|---------|
| POST | /sandbox/create | Create isolated sandbox VM |
| POST | /sandbox/purge | Destroy sandbox |
| GET | /sandbox/list | List user's sandboxes |
| GET | /sandbox/get/{id} | Get sandbox details |
| POST | /sandbox/extend | Extend sandbox TTL |
| POST | /sandbox/createAmi | Create custom AMI |
| GET | /sandbox/getAmi | Get AMI status |

### 3.4 Authentication & Authorization

- **Layer 1**: IAM SigV4 (service-to-service) or Cognito JWT (user)
- **Layer 2**: Midway (Amazon corporate identity)
- **Layer 3**: BRASS/Bindle (per-action authorization — e.g., `gruinard:DownloadSample`)
- **Client libraries**: `GruinardCorpClient` (SigV4), `GruinardAnywhereClient` (presigned URLs)

### 3.5 API Throttling (Prod)

| Endpoint Group | Rate/Burst |
|----------------|-----------|
| Default | 1000/1000 |
| Sandbox create/purge | 1/1 |
| Sandbox read ops | 20/20 |

### 3.6 API Resource Policy

Access restricted to:
- Account 729044788820 (self)
- Account 654654490371 (sandbox account)
- Internal services: Agamotto, CleanSweep, Phantom

---

## 4. Data Layer

### 4.1 DynamoDB Tables (5)

| Table | PK | SK | GSIs | Purpose | Prod Size |
|-------|----|----|------|---------|-----------|
| gruinard-metadata-{stage} | ContentId | — | sha256Index | Sample metadata (hashes, filetype, relationships) | 181 GB |
| gruinard-analysis-result-{stage} | ContentId | AnalysisId | analysisIdIndex, sha256Index | Analysis outputs per engine | — |
| gruinard-audit-{stage} | ContentId | AuditId | sha256Index | Upload/download/edit audit trail | 219 GB |
| gruinard-analysis-job-orchestration-{stage} | ContentId | JobId | JobIdIndex, sha256Index | Multi-analyzer job tracking | — |
| gruinard-sandbox-{stage} | Owner | SandboxId | sandboxIdIndex, shortIdIndex | Sandbox VM state | — |

- All tables: **on-demand billing**, DynamoDB Streams (NEW_AND_OLD_IMAGES), **no deletion protection**
- Total prod storage: ~400 GB
- Zero throttled requests in last 7 days
- Content-addressable design pattern (ContentId + sha256 GSI)

### 4.2 S3 Buckets (Prod: 26 total)

Key buckets:
| Bucket | Purpose |
|--------|---------|
| gruinard-raw-{stage} | Temporary upload landing zone |
| gruinard-storage-{stage} | Permanent sample storage (keyed by sha256) |
| gruinard-analysis-result-{stage} | Raw analyzer JSON output |
| gruinard-aws-internal-repo-storage-{stage} | Sandbox tools/repos |
| Frontend bucket | CloudFront-served React app |

### 4.3 OpenSearch

- Domain: `gruinard-metadata-{stage}` (OpenSearch 1.3)
- 4 indexes: metadata, audit, analysis, analysis-job
- Populated via DynamoDB Streams → 4 dedicated indexing Lambdas
- Node-to-node + at-rest encryption enabled

---

## 5. Lambda Functions (40 handlers)

### 5.1 By Category

| Category | Count | Key Functions |
|----------|-------|---------------|
| Service Stack | 12 | S3 ingest, 4 DDB→OS indexers, URL handlers, metadata, audit |
| Analysis Stack | 13 | Dispatcher, SNS listener, 5 analyzer workers (VT, VMRay, AL4, Unpacker, ByteBox) |
| Sandbox Stack | 12 | Create/list/get/purge/extend, AMI management, stream processor, scheduler |
| DataSource Stack | 1 | ATM sync |
| CDK Utilities | 2 | Image Builder SSM, API GW stage modifier |

### 5.2 Triggers

| Trigger Type | Count |
|--------------|-------|
| API Gateway | 18 |
| SQS | 8 |
| DynamoDB Streams | 5 |
| EventBridge Rules | 2 |
| EventBridge Scheduler | 1 |
| SNS | 1 |
| CloudFormation Custom Resource | 2 |

### 5.3 Prod Lambda Metrics (7-day)

| Function | Invocations | Errors | Error Rate |
|----------|-------------|--------|------------|
| getMetadata-prod | 36,650 | 0 | 0% |
| generateUpload-prod | 24,544 | 0 | 0% |
| sandbox-stream-processor-prod | 54 | 44 | **81.5%** ⚠️ |
| analyzer-vmray-prod | 428 | 6 | 1.4% |
| Gruinard-ops-lambda | 0 | 0 | — (deprecated, python3.8) |

---

## 6. Messaging & Orchestration (Prod)

### 6.1 SQS Queues (20)

- 4 analyzer queue pairs (main + DLQ): VT, VMRay, AL4, Unpacker
- Core orchestration queues: ingest, analysis-dispatch, notify
- 6 standalone DLQs for stream processors
- All queues encrypted with KMS

### 6.2 SNS Topics (2)

| Topic | Purpose |
|-------|---------|
| cleansweep | External malware feed ingestion |
| gruinard-notify | Internal notifications |

### 6.3 Step Functions

None — orchestration uses custom DynamoDB-based fan-out/fan-in pattern with atomic counter updates.

---

## 7. Security Posture

### 7.1 Encryption

| Layer | Implementation |
|-------|---------------|
| At rest (DDB) | Customer-managed KMS with rotation |
| At rest (S3) | Customer-managed KMS with rotation |
| At rest (SQS/SNS) | Customer-managed KMS |
| At rest (OpenSearch) | Enabled |
| In transit | TLS 1.2 enforced everywhere |
| Node-to-node (OS) | Enabled |

### 7.2 Network Security

- Dedicated VPC with S3/DynamoDB gateway endpoints
- Security group: only port 443 egress
- VPC flow logs enabled
- S3 bucket policies restrict to VPC endpoints
- CloudFront with signed URLs (DistributionSigner)

### 7.3 Secrets Management

| Secret | Store |
|--------|-------|
| Federate client secret | Secrets Manager |
| VirusTotal API key | Secrets Manager |
| VMRay API key | Secrets Manager |
| Cognito pool IDs | SSM Parameter Store |
| Cross-account AMI config | SSM Parameter Store |

### 7.4 IAM (Prod)

- 32 Gruinard-related roles
- Least-privilege with managed policies (XRay, VPC, BasicExecution, LambdaInsights)
- Trust policies use ExternalId conditions and scoped Cognito identity pools
- No wildcard trusts detected
- CrossAccountCFNRole has broad permissions (potential improvement area)

### 7.5 Frontend Security Headers

- Strict CSP
- HSTS
- X-Frame-Options: DENY
- CloudFront signed URLs for content access

---

## 8. Deployment & Operations

### 8.1 Pipeline

```
Source → Synth → SelfMutate → GlobalDNS → Beta → [Hydra Tests] → Gamma → [Hydra Tests] → Prod
```

- **Strategy**: Canary 10% / 5 min (CodeDeploy Lambda)
- **Rollback**: Auto if new version success < 95% or overall < 99% (prod)
- **Approval gates**: Hydra integration tests between stages

### 8.2 Stages

| Stage | Purpose |
|-------|---------|
| Beta | Development testing |
| Gamma | Pre-production validation |
| Prod | Production (us-west-2) |

### 8.3 Monitoring & Alarms (Prod)

| Alarm | Severity | Status |
|-------|----------|--------|
| API 5XX rate | SEV2.5 | OK (1 brief spike May 7) |
| VMRay DLQ | SEV3 | OK (fired 4x in Apr/May — recurring weekly) |
| Hydra canary failures | SEV3 | OK |
| Per-Lambda success rate | — | OK |

- **Dashboard**: AWSGruinard-Summary
- **Cross-account observability**: OAM links to ORDMetrics
- **Canary**: Hydra tests every 15 min (beta + prod)
- **Ticketing**: SIM via CTI AWS/IT Security - OpRes/Gruinard

### 8.4 Log Groups (Prod)

- 55 log groups
- ~18 TB in CloudTrail
- **⚠️ Most Lambda log groups have NO retention policy set**

---

## 9. Testing Strategy

### 9.1 Test Types

| Type | Framework | Coverage |
|------|-----------|----------|
| Unit tests | pytest | 12 files, ~73 tests (backend handlers, auth, BRASS) |
| Integration/Canary | pytest + Hydra | 17 tests hitting live API with SigV4 auth |
| Frontend tests | Jest (configured) | **0 tests** ⚠️ |
| CDK tests | — | **None** ⚠️ |

### 9.2 Quality Gates

- pytest-cov (branch coverage, threshold not enforced)
- mypy (type checking)
- flake8 (linting)
- black + isort (formatting)

### 9.3 Gaps

- Frontend: zero test coverage
- Client SDK: placeholder only
- CDK packages: no snapshot or assertion tests
- No end-to-end browser tests

---

## 10. Key Workflows

### 10.1 Upload & Auto-Analyze

1. User requests presigned URL via `POST /getUpload`
2. User uploads file to S3 raw bucket
3. S3 event → SNS → SQS → Ingest Lambda
4. Ingest Lambda: computes sha256, deduplicates, moves to storage bucket, creates metadata in DDB
5. Auto-triggers analysis job (fan-out to all configured analyzers)

### 10.2 Multi-Engine Analysis

1. `POST /analyze/{content_id}` creates orchestration job in DDB
2. Dispatcher sends messages to per-analyzer SQS queues
3. Each analyzer Lambda processes independently:
   - **VirusTotal**: API lookup by sha256
   - **VMRay**: Submit for dynamic analysis
   - **AssemblyLine4**: Submit for static analysis
   - **Unpacker**: Extract embedded files
   - **ByteBox**: Secure storage analysis
4. Results written to analysis-result DDB table + S3
5. Orchestration job tracks completion atomically (counter decrement)

### 10.3 Sandbox Lifecycle

1. `POST /sandbox/create` → Lambda creates CloudFormation stack in sandbox account (cross-account STS)
2. EventBridge captures CFN status changes → stream-processor Lambda updates DDB
3. EventBridge Scheduler sets auto-purge timer
4. `POST /sandbox/extend` resets the scheduler
5. `POST /sandbox/purge` deletes CFN stack → cleanup via EventBridge

### 10.4 CleanSweep Ingestion

- External malware feed publishes to SNS topic
- SQS → Ingest Lambda → same pipeline as manual upload

### 10.5 Search & Discovery

- All DDB tables stream to OpenSearch via dedicated indexing Lambdas
- Frontend queries OpenSearch for full-text search across samples, analysis results, and audit logs

---

## 11. Production Issues & Recommendations

### 11.1 Critical Issues

| Issue | Impact | Recommendation |
|-------|--------|----------------|
| sandbox-stream-processor 81.5% error rate | Sandbox state not updating reliably | Investigate error logs, likely EventBridge event format mismatch or cross-account permission issue |
| VMRay DLQ recurring weekly alarms | Analysis results incomplete for some samples | Check VMRay API rate limits, credential rotation, or service availability patterns |
| No log retention policies | Unbounded CloudWatch costs (~18 TB) | Set 30-day retention on Lambda logs, archive CloudTrail to S3/Glacier |
| No DDB deletion protection | Risk of accidental table deletion | Enable deletion protection on all prod tables |

### 11.2 Operational Improvements

| Area | Recommendation |
|------|----------------|
| Deprecated Lambda | Remove Gruinard-ops-lambda (python3.8, zero invocations) |
| Zero-traffic functions | Audit gruinard-vt-download-prod, getAnalysisResult-prod, esRequests — remove or fix |
| Frontend testing | Add component tests and E2E tests |
| CDK testing | Add snapshot tests for infrastructure drift detection |
| CrossAccountCFNRole | Scope down broad permissions |
| OpenSearch version | Upgrade from 1.3 to latest (security patches) |
| Monolithic deployment | 49.9 MB shared package — consider splitting for faster cold starts |

### 11.3 Cost Optimization

- Set log retention policies (potential savings on 18 TB CloudTrail)
- Review 26 S3 buckets for lifecycle policies
- Audit unused resources (deprecated Lambda, zero-traffic functions)
- Consider reserved capacity for high-traffic Lambdas (getMetadata: 36K/week)

---

## 12. Integration Map

### 12.1 Internal Amazon Dependencies

| System | Integration |
|--------|-------------|
| BRASS/Bindle | Per-action authorization |
| Midway | Corporate authentication |
| Cognito | User pool + identity federation |
| Hydra | Integration/canary testing platform |
| SIM | Ticketing and alarming |
| ByteBox | Secure file storage |
| CorpSec-Yara | Malware detection rules |
| Polaris/CloudScape | UI component library |
| OAM/ORDMetrics | Cross-account observability |
| ATM | Automated Threat Metrics sync |
| CleanSweep | External malware feed |
| Agamotto, Phantom | Authorized API consumers |

### 12.2 External Dependencies

| System | Integration |
|--------|-------------|
| VirusTotal | Malware hash lookup + analysis |
| VMRay | Dynamic malware analysis (sandboxing) |

---

## 13. Key Metrics Summary (Prod, Last 7 Days)

| Metric | Value |
|--------|-------|
| Total Lambda invocations | ~62,000+ |
| API requests (getMetadata) | 36,650 |
| API requests (upload) | 24,544 |
| DynamoDB storage | ~400 GB |
| S3 buckets | 26 |
| SQS queues | 20 |
| Lambda functions | 15+ |
| CloudWatch alarms | 10+ |
| Error rate (overall) | <1% (excluding sandbox-stream-processor) |
| Throttled DDB requests | 0 |

---

*Generated: 2026-05-11 | Source: Code analysis + AWS prod account (gruinard-prod-readonly, us-west-2)*
