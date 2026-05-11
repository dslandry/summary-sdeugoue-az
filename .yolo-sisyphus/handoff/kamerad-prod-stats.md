# Kamerad Production Statistics

*Gathered: 2026-05-06 | Region: us-west-2 | Account: 800766368269*

---

## Summary at a Glance

| Metric | Value |
|--------|-------|
| **Total S3 Storage** | ~967 TB (per-instance buckets) + ~700 TB (app archive) = **~1.6 PB** |
| **Total S3 Objects** | **~617 million** (508M archive + 108M per-instance) |
| **Managed Instances (Stacks)** | **2,787** |
| **Lambda Invocations (30 days)** | **210,739** |
| **DynamoDB Items** | **22,026** |
| **CloudWatch Alarms** | **33** |
| **S3 Buckets** | **72** kamerad-specific + infrastructure buckets |
| **Service Age** | Running since **June 2022** (~4 years) |

---

## S3 Storage (The Big Numbers)

### Per-Instance Buckets (56 active)
Each managed Kamerad instance gets its own S3 bucket for data storage:
- **56 buckets** with active data
- **108.5 million objects** across all instance buckets
- **~967 TB** total storage (average ~17 TB per active bucket)

### App Archive Bucket
- **508 million objects**
- **~700 TB** of archived application data
- This is the long-term archive of all managed application artifacts

### Other Notable Buckets
| Bucket | Size | Objects |
|--------|------|---------|
| Frontend (CloudFront) | 1.65 GB | 6,601 |
| User Search Query Logger | 72 MB | 3,888 |
| Lookups Cache | 21 MB | 8 |
| Output Bucket (342a...) | 275 GB | 124 |

---

## Lambda Functions

**45 total Lambda functions** in the account, including:

### Core Service Functions (30-day invocations)
| Function | Invocations | Purpose |
|----------|-------------|---------|
| PermissionSync | 8,640 | Syncs permissions across stacks |
| CloudFormationWatcher | 2,796 | Monitors CF stack changes |
| SplunkLicenseCheck | 2,880 | License compliance monitoring |
| ResourceLookup | 840 | Resource discovery |
| DDBToOpenSearch | 292 | Search index sync |
| CustomerGroupMapper | 120 | Customer group management |
| Mailer | 113 | Notification emails |
| ReaperWorkflow | 56 | Stack lifecycle cleanup |
| Launcher | 25 | New instance provisioning |
| InstanceUpdater | 30 | Instance updates |
| MidwayAPI | 12 | API requests |

**Total: ~210,739 invocations/month** across all functions

---

## DynamoDB Tables

| Table | Items | Size | Created |
|-------|-------|------|---------|
| stack-audit-prod | 16,440 | 24.7 MB | Jun 2023 |
| stack-permissions-prod | 2,787 | 2.4 MB | Jun 2022 |
| stack-tracking-prod | 2,787 | 1.2 MB | Jun 2022 |
| stack-roles-prod | 8 | 2.9 KB | Jun 2022 |
| metrics-customer-mapping-prod | 4 | 1.6 KB | Mar 2023 |

**Total: 22,026 items | 28.3 MB**

### DynamoDB Activity (30 days)
- stack-permissions-prod: **523,101 read capacity units** consumed (heavily queried)
- stack-audit-prod: **483 write capacity units** (active audit logging)

---

## API Gateway

- **1 REST API**: `MidwayAPI` (Edge-optimized, Midway + IAM auth)
- Created: June 2022
- **12 API calls** in last 30 days (admin-facing, not high-traffic consumer API)

---

## SQS Queues (4)

| Queue | Purpose |
|-------|---------|
| AppRestoreQueue | Application restoration workflows |
| PcapSQSQueue (prod) | Packet capture processing |
| PcapSQSQueue (DLQ) | Dead letter queue for PCAP |
| CloudFormationWatcher (DLQ) | Dead letter for CF events |

All queues currently at 0 messages (healthy — no backlog).

---

## Step Functions (2 State Machines)

| State Machine | Executions (30d) | Created |
|---------------|-----------------|---------|
| StackCleanupStateMachine | 31 | Jun 2022 |
| StackCleanupWorkflowStateMachine | — | Aug 2025 |

---

## SNS Topics (1)

- **CloudFormationMonitorTopic** — monitors CF stack events

---

## Infrastructure Summary

- **1 API Gateway** (REST, Edge-optimized)
- **45 Lambda functions** (core service + per-bucket notification handlers)
- **5 DynamoDB tables** (+ 2 CodeTest tables)
- **4 SQS queues** (including DLQs)
- **1 SNS topic**
- **2 Step Functions state machines**
- **33 CloudWatch alarms**
- **72+ S3 buckets**
- **1 CloudFront distribution** (frontend)
- **OpenSearch** integration (via DDBToOpenSearch Lambda)

---

## Key Takeaways

1. **Petabyte-scale storage**: Kamerad manages ~1.6 PB of data across 617 million objects — this is a serious data management platform.

2. **2,787 managed instances**: Each with its own isolated S3 bucket, permissions, and lifecycle management.

3. **Fully serverless architecture**: Lambda + DynamoDB + Step Functions + SQS — no EC2 instances to manage for the service itself.

4. **4 years in production**: Running continuously since June 2022 with active development (new state machine added Aug 2025).

5. **Automated lifecycle management**: Reaper, Launcher, StackCleanup, and Updater functions handle the full instance lifecycle automatically.

6. **Multi-layer observability**: 33 CloudWatch alarms, Splunk integration, OpenSearch for search, and audit logging.
