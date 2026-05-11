# Gruinard Prod Infrastructure Analysis

**Account:** 729044788820  
**Region:** us-west-2  
**Date:** 2026-05-11

---

## SQS Queues (20 total)

### Analyzer Queues (with DLQs)
| Queue | Visibility Timeout | Retention | Max Receive (DLQ) | Encryption |
|-------|-------------------|-----------|-------------------|------------|
| analyzer-bytebox-prod-queue | 900s | 4 days | 3 | KMS |
| analyzer-bytebox-prod-queue-dlq | — | — | — | KMS |
| analyzer-unpacker-prod-queue | — | — | — | KMS |
| analyzer-unpacker-prod-queue-dlq | — | — | — | KMS |
| analyzer-virustotal-prod-queue | — | — | — | KMS |
| analyzer-virustotal-prod-queue-dlq | — | — | — | KMS |
| analyzer-vmray-prod-queue | — | — | — | KMS |
| analyzer-vmray-prod-queue-dlq | — | — | — | KMS |

### Core Gruinard Queues (with DLQs)
| Queue | Visibility Timeout | Retention | Max Receive (DLQ) | Encryption |
|-------|-------------------|-----------|-------------------|------------|
| gruinard-analysis-job-queue-prod | 900s | 4 days | 3 | KMS |
| gruinard-analysis-job-queue-prod-dlq | — | — | — | KMS |
| gruinard-raw-bucket-event-queue-prod | 300s | 4 days | 2 | KMS |
| gruinard-raw-bucket-event-queue-prod-dlq | — | — | — | KMS |
| gruinard-notify-queue-prod | 900s | 4 days | 3 | KMS |
| gruinard-notify-queue-prod-dlq | — | — | — | KMS |

### Indexing & Scheduler DLQs (no primary queue visible)
- gruinard-analysis-indexing-dlq-prod
- gruinard-analysis-job-orchestration-indexing-dlq-prod
- gruinard-audit-indexing-dlq-prod
- gruinard-metadata-indexing-dlq-prod
- gruinard-sandbox-scheduler-dlq-prod
- gruinard-sandbox-stream-processor-dlq-prod

### Key Configuration Details
- **All queues use KMS encryption** (CMK, not SQS-managed SSE)
- **Standard redrive policies:** maxReceiveCount 2-3 before DLQ
- **gruinard-raw-bucket-event-queue-prod** receives S3 events from `gruinard-raw-prod` bucket
- **gruinard-notify-queue-prod** subscribes to SNS topic `gruinard-notify-prod`
- **All queues currently empty** (0 messages in flight)

---

## SNS Topics (2 total)

| Topic | Subscriptions | KMS Encrypted | Purpose |
|-------|--------------|---------------|---------|
| cleansweep-sns-topic-prod | 4 confirmed | Yes (CMK) | Cross-account notifications to CleanSweep (account 992382751496) |
| gruinard-notify-prod | 1 confirmed | Yes (CMK) | S3 event notifications from `gruinard-storage-prod` bucket |

### Key Details
- **cleansweep-sns-topic-prod:** Allows publish from local account + subscribe from account 992382751496
- **gruinard-notify-prod:** Triggered by S3 events from `gruinard-storage-prod`, feeds into `gruinard-notify-queue-prod`

---

## S3 Buckets (26 total, all in us-west-2)

### Application Buckets
| Bucket | Created | Purpose |
|--------|---------|---------|
| gruinard-raw-prod | 2026-04-28 | Raw sample ingestion |
| gruinard-raw-prod-access-logs | 2026-04-24 | Access logs for raw bucket |
| gruinard-storage-prod | 2026-04-28 | Primary storage |
| gruinard-storage-prod-access-logs | 2026-04-28 | Access logs for storage bucket |
| gruinard-analysis-result-prod | 2026-04-27 | Analysis results |
| gruinard-analysis-result-prod-access-logs | 2026-04-28 | Access logs for results bucket |
| gruinard-aws-internal-repo-storage-prod | 2026-04-27 | Internal repo storage |
| gruinard-aws-internal-repo-storage-prod-access-logs | 2026-04-27 | Access logs for repo storage |
| gruinard-athena-prod | 2026-04-28 | Athena query results |
| gruinard-athena-prod-access-log | 2026-04-24 | Access logs for Athena bucket |

### Frontend Buckets
| Bucket | Created | Purpose |
|--------|---------|---------|
| aws-gruinard-frontend-prod-frontendbucketefe2e19c-iaorrbkg79rx | 2026-04-26 | Frontend static assets |
| aws-gruinard-frontend-pro-cloudfrontloggingbucketf-sdagt64zagdi | 2026-04-25 | CloudFront access logs |
| aws-gruinard-frontend-pro-frontendbucketlogging0e7-fynldogwrd8d | 2026-04-27 | Frontend bucket logging |

### Infrastructure/System Buckets
| Bucket | Created | Purpose |
|--------|---------|---------|
| cdk-hnb659fds-assets-729044788820-us-west-2 | 2026-04-24 | CDK assets |
| cf-templates-a6crdu39f539-us-west-2 | 2026-04-27 | CloudFormation templates |
| aws-cloudtrail-logs-729044788820-70b45f48 | 2026-04-26 | CloudTrail logs |
| cloudtrail-awslogs-729044788820-dz6ob3yj-isengard-do-not-delete | 2026-04-30 | Isengard CloudTrail (DO NOT DELETE) |
| codetest-us-west-2-729044788820-do-not-delete | 2026-04-26 | CodeTest (DO NOT DELETE) |
| config-bucket-trustedservice-do-not-delete-729044788820 | 2026-04-29 | AWS Config (DO NOT DELETE) |
| do-not-delete-gatedgarden-audit-729044788820 | 2026-04-28 | GatedGarden audit (DO NOT DELETE) |
| deploymentbucket-051e165d67b9eb4bf8792fb1335f413c46874770 | 2026-04-26 | Deployment artifacts |
| deploymentbucket-1f567773d394c660e76d739939c3b59e870c53fd | 2026-04-29 | Deployment artifacts |
| deploymentbucket-464be052fb7d1ca19cec7627563e9278a4b6e05b | 2026-04-28 | Deployment artifacts |
| deploymentloggingbucke-8df9bf100916d5b94aeb08b6fd96955bfa08064b | 2026-04-25 | Deployment logging |
| deploymentloggingbucke-9cea0f00631a76963ef7424e9d0c4b0b5a183c70 | 2026-04-28 | Deployment logging |
| deploymentloggingbucke-fed9d8d563219a0b57c5c2782c548aa5be8cab28 | 2026-05-01 | Deployment logging |

---

## Step Functions State Machines

**None found** in us-west-2.

---

## CloudWatch Alarms (10+ metric alarms)

All alarms monitor **Lambda function success rates** using the expression: `100 - 100*error/invocations`

| Alarm (shortened) | Lambda Function | Threshold | State | Last Updated |
|-------------------|----------------|-----------|-------|--------------|
| bytebox-prod NewFunction SuccessRate | analyzer-bytebox-prod | 95% | OK | 2025-02-19 |
| bytebox-prod Overall SuccessRate | analyzer-bytebox-prod | 99% | OK | 2025-02-19 |
| unpacker-prod NewFunction SuccessRate | analyzer-unpacker-prod | 95% | OK | 2023-08-30 |
| unpacker-prod Overall SuccessRate | analyzer-unpacker-prod | 99% | OK | 2023-08-30 |
| virustotal-prod NewFunction SuccessRate | analyzer-virustotal-prod | 95% | OK | 2023-08-17 |
| virustotal-prod Overall SuccessRate | analyzer-virustotal-prod | 99% | OK | 2023-08-17 |
| vmray-prod NewFunction SuccessRate | analyzer-vmray-prod | 95% | OK | 2025-06-24 |
| vmray-prod Overall SuccessRate | analyzer-vmray-prod | 99% | OK | 2025-06-24 |
| al4-check-prod NewFunction SuccessRate | gruinard-al4-check-prod | 95% | OK | 2026-04-20 |
| al4-check-prod Overall SuccessRate | gruinard-al4-check-prod | 99% | OK | 2026-04-20 |

### Alarm Configuration Pattern
- **Evaluation:** 3 periods of 60s, 2 datapoints to alarm
- **Missing data:** Treated as NotBreaching
- **Two tiers per function:** "New" (95% threshold) and "Overall" (99% threshold)
- **Actions:** None configured (no SNS notifications on alarm)
- **All alarms currently OK** — most due to no datapoints (functions not actively invoked)

---

## Summary & Observations

1. **Architecture Pattern:** Event-driven pipeline — S3 uploads → SQS → Lambda analyzers → results stored in S3
2. **Analyzers:** 4 active analyzers (bytebox, unpacker, virustotal, vmray) + al4-check
3. **All messaging encrypted** with customer-managed KMS keys
4. **DLQ coverage is comprehensive** — every processing queue has a DLQ
5. **No Step Functions** — orchestration appears to be handled via SQS fan-out
6. **Alarm gap:** CloudWatch alarms have no actions configured (no SNS/PagerDuty notifications)
7. **Standalone DLQs** (indexing, sandbox) suggest DynamoDB Streams or other event sources feeding Lambda processors
8. **Cross-account integration** with CleanSweep (account 992382751496) via SNS
