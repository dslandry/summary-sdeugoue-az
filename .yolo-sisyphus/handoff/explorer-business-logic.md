# Gruinard Business Logic Overview

## Core Business Problem

Gruinard is a **malware sample management and analysis platform** for AWS Security engineers. It solves the problem of securely storing, sharing, and automatically analyzing malware samples across the AWS security organization.

**Key value proposition**: Security engineers can upload suspicious files and get automated multi-engine analysis results without manually submitting to each tool, while maintaining a searchable institutional knowledge base of all analyzed threats.

---

## Service Purpose & Customer Value

| Capability | Value to Security Engineers |
|---|---|
| Secure sample repository | Encrypted, deduplicated storage keyed by SHA-256; no accidental exposure |
| Automated analysis pipeline | Upload once → automatically analyzed by VirusTotal, VMRay, ByteBox, Unpacker |
| On-demand sandboxes | Isolated EC2 VMs (Linux + Windows) pre-loaded with samples for hands-on analysis |
| Knowledge accumulation | Searchable OpenSearch index of all samples, analysis results, and audit trails |
| Programmatic access | REST API + Python SDK for automation and integration with SOAR/orchestration tools |

---

## Key Workflows (End-to-End)

### 1. Sample Upload & Automated Analysis

```
User/Service → POST /getUpload → pre-signed S3 URL
    → PUT file to gruinard-raw bucket
    → S3 event → SQS → s3UploadEvent Lambda
        • Compute SHA-256, deduplicate
        • Copy to gruinard-storage (permanent)
        • Create Metadata + Audit records in DynamoDB
        • Publish SNS notification
    → SNS → SQS → analysis-sns-listener Lambda
        • Map filetype → analyzers (YAML config)
        • Merge with upload-time analyzer overrides
        • Send job to analysis-job-queue
    → analysis-dispatcher Lambda
        • Create AnalysisJob record (tracks sub-tasks)
        • Fan-out: send message to each analyzer's SQS queue
    → Individual analyzer Lambdas (parallel, up to 15 min each)
        • Download sample, submit to external engine, poll for results
        • Store raw JSON in S3, create AnalysisResult in DynamoDB
        • Update AnalysisJob completion status (atomic)
    → DynamoDB Streams → OpenSearch indexing Lambdas
```

**Default analyzers**: ByteBox + VMRay for all samples (except CleanSweep-sourced which skip VMRay). Additional analyzers by filetype (ZIP→Unpacker, PGP→VirusTotal) or explicit request.

### 2. Manual Analysis Trigger

```
POST /analyze/{content_id} with { analyzers: ["virustotal", "bytebox"] }
    → bindle_lock authorization check
    → Validate analyzers against SSM parameter (supported list)
    → Per-analyzer authorization check
    → Send job to analysis-job-queue
    → Same dispatcher + analyzer pipeline as above
```

### 3. Sandbox Creation & Lifecycle

```
POST /sandbox/create { ContentIds, AMIVersion, Duration, FastStart }
    → Authorization (BRASS/Bindle)
    → Resolve ContentIds → SHA-256 hashes → pre-signed download URLs
    → Read AMI IDs from SSM (cross-account ImageBuilder)
    → Assume CrossAccountCFNRole in Sandbox account
    → Create CloudFormation stack (EC2 Malnix + Windows VMs)
    → Save Sandbox record to DynamoDB

DynamoDB Stream → sandbox-stream-processor Lambda
    → Create EventBridge Scheduler rules:
        - "update" schedule: email owner with sandbox details
        - "warning" schedule: email N hours before expiry
        - "terminate" schedule: auto-purge at expiry

CloudFormation CREATE_COMPLETE → EventBridge cross-account event
    → sandbox-stack-post-creation Lambda → update DDB with IP addresses

At expiry: schedule-processor Lambda
    → Delete CFN stack (cross-account)
    → Send termination email
    → Clean up schedules
```

**Fast-Start (standby pool)**: Pre-warmed sandboxes (Owner="Standby") are maintained. FastStart=true requests reassign an existing standby instantly, then replenish the pool asynchronously.

### 4. CleanSweep Integration (Automated Ingestion)

```
CleanSweep endpoint protection → direct S3 PutObject to gruinard-raw
    (allowlisted service principal)
    → Same ingestion pipeline as upload
    → Gruinard publishes to cleansweep-sns-topic (confirmation)
```

### 5. VirusTotal Sample Pull

```
GET /virustotal/check/{sha256} → query VT API by hash
POST /virustotal/request { sha256 } → download binary from VT → upload to raw bucket
    → Normal ingestion + analysis pipeline
```

---

## State Machines & Orchestration Patterns

### Analysis Job Orchestration (Custom State Tracking)

Not a formal Step Functions state machine, but a **custom fan-out/fan-in pattern** using DynamoDB:

- **AnalysisJob record** tracks all sub-tasks: `Results: [{AnalysisId, Analyzer, IsComplete}]`
- Each analyzer Lambda atomically updates its `IsComplete` flag
- When all tasks complete → `AllTasksCompleted=True`, `FinishTime` set
- Method: `AnalysisJob.update_analysis_completion()` with atomic DynamoDB updates

### Sandbox Lifecycle (EventBridge Scheduler)

States: `Creating → Running → Warning → Terminating → Terminated`

- DynamoDB Stream triggers schedule creation on INSERT
- EventBridge Scheduler fires at predetermined times for notifications and termination
- Cross-account CloudFormation events signal completion/deletion

---

## Error Handling & Retry Patterns

### SQS Dead Letter Queues (DLQ)

| Queue | Max Receives | DLQ |
|---|---|---|
| gruinard-raw-bucket-event-queue | 2 | Yes |
| gruinard-notify-queue | 3 | Yes |
| gruinard-analysis-job-queue | 3 | Yes |
| analyzer-{name}-queue | Per-analyzer | Yes |

### Retry with Backoff (Code-Level)

```python
# sns_listener.py - query_metadata_with_retry
@retry(
    exceptions=(EmptyResponseError),
    tries=5,
    delay=3,
    max_delay=1.5,
    backoff=10,
    jitter=(0, 2),
)
def query_metadata_with_retry(id: str):
    """Avoids race condition where metadata hasn't been written yet"""
```

### DynamoDB Stream Indexing Retries

- Batch size: 100, batching window: 30s
- Parallelization factor: 8
- Max retries: 10
- On exhaustion: messages go to SQS DLQ

### Sandbox Schedule DLQ Processing

The schedule_processor Lambda handles both direct EventBridge invocations AND DLQ replay:
```python
if "Records" in event and event["Records"][0].get("eventSource") == "aws:sqs":
    # Process DLQ message (retry failed schedule)
else:
    # Direct invocation from EventBridge Scheduler
```

### Empty File Guard

The s3UploadEvent handler skips processing for empty files (size=0 or SHA-256 matches empty hash), deletes them from raw bucket, and continues.

### Duplicate Detection

Before storing: `s3_client.head_object(Bucket=storage_bucket, Key=sha256_hash)` — if object exists, updates metadata only (no re-copy).

---

## Authorization Model

Every API endpoint uses the `@bindle_lock(action="ACTION")` decorator:
1. Extract caller identity (Cognito user alias or AWS account ID)
2. Call BRASS API to check Bindle membership
3. Return 401 if unauthorized

Per-analyzer authorization is also checked for manual analysis triggers.

---

## Key Operational Patterns

1. **Event-driven architecture**: S3 events → SQS → Lambda chains (no synchronous orchestration)
2. **Fan-out/fan-in**: Single job dispatched to N analyzer queues, completion tracked atomically in DDB
3. **Cross-account isolation**: Sandboxes in separate AWS accounts; service assumes roles for provisioning
4. **Pre-signed URL pattern**: Clients upload/download directly to/from S3 without passing through Lambda
5. **Deduplication by content hash**: SHA-256 as the canonical key; re-uploads update metadata only
6. **Standby pool**: Pre-warmed resources for fast provisioning (sandbox VMs)
7. **Scheduled lifecycle**: EventBridge Scheduler for time-based actions (notifications, auto-termination)
8. **DynamoDB Streams → OpenSearch**: Near-real-time search indexing of all data changes
