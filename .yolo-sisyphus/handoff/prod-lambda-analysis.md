# Gruinard Prod Lambda Functions Analysis

**Account:** 729044788820 (gruinard-prod)  
**Region:** us-west-2  
**Date:** 2026-05-11T13:39:45Z  
**Total Functions:** 15+ (from list-functions output)

---

## Summary

| Function | Runtime | Memory | Timeout | 7-Day Invocations | 7-Day Errors | Avg Duration (ms) |
|----------|---------|--------|---------|-------------------|--------------|-------------------|
| getMetadata-prod | python3.10 | 512 MB | 30s | 36,650 | 0 | ~17-39 |
| generateUpload-prod | python3.10 | 512 MB | 30s | 24,544 | 1 | ~130-137 |
| analysis-dispatcher-prod | python3.10 | 512 MB | 30s | 2,590 | 0 | ~241-315 |
| gruinard-analysis-job-orchestration-indexing-lambda-prod | python3.10 | 512 MB | 300s | 2,323 | 0 | ~110-124 |
| gruinard-metadata-indexing-lambda-prod | python3.10 | 512 MB | 300s | 1,869 | 0 | ~135-177 |
| analyzer-bytebox-prod | python3.10 | 2048 MB | 900s | 1,857 | 1 | ~1706-2048 |
| gruinard-audit-indexing-lambda-prod | python3.10 | 512 MB | 300s | 1,694 | 0 | ~75-78 |
| s3UploadEvent-prod | python3.10 | 512 MB | 30s | 1,675 | 0 | ~788-1509 |
| analysis-sns-listener-prod | python3.10 | 512 MB | 30s | 1,602 | 0 | ~335-381 |
| gruinard-analysis-indexing-lambda-prod | python3.10 | 512 MB | 300s | 1,520 | 0 | ~72-79 |
| analyzer-virustotal-prod | python3.10 | 2048 MB | 900s | 731 | 0 | ~459-540 |
| getUpload-prod | python3.10 | 512 MB | 30s | 731 | 0 | ~405-442 |
| analyzer-vmray-prod | python3.10 | 2048 MB | 900s | 439 | 6 | ~1303-1343 |
| analyzer-unpacker-prod | python3.10 | 2048 MB | 900s | 405 | 0 | ~2571-13321 |
| sandbox-stream-processor-prod | python3.10 | 512 MB | 30s | 54 | 44 | ~111 |
| get-sandbox-prod | python3.10 | 512 MB | 30s | 9 | 0 | ~142 |
| gruinard-al4-check-prod | python3.10 | 512 MB | 30s | 6 | 0 | ~724-810 |
| sandbox-stack-post-creation-prod | python3.10 | 512 MB | 30s | 4 | 0 | ~382 |
| Gruinard-ops-lambda | python3.8 | 128 MB | 3s | 0 | 0 | N/A |
| gruinard-vt-download-prod | python3.10 | 2048 MB | 30s | 0 | 0 | N/A |
| getAnalysisResult-prod | python3.10 | 512 MB | 30s | 0 | 0 | N/A |
| AWS-Gruinard-Service-prod-esRequestsFnCD6C47E5-bfs1IAcu1e3F | nodejs18.x | 128 MB | 30s | 0 | 0 | N/A |
| AWS-Gruinard-Frontend-pro-FrontendCertificateCerti-3abwCTIpSQBP | nodejs18.x | 128 MB | 900s | N/A | N/A | N/A |
| AWS-Gruinard-Sandbox-prod-CustomCDKBucketDeploymen-fIOHg6wFl0NC | python3.9 | 128 MB | 900s | N/A | N/A | N/A |

---

## Detailed Function Configurations

### 1. generateUpload-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.url.generate_upload_url`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Ephemeral Storage:** 512 MB
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4 (subnets: subnet-038f00b423aad43a6, subnet-0adc7b051c862339c)
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** RAW_BUCKET_NAME, ACCEPTED_SAMPLE_SOURCES, BRASS_REGION, BINDLE_DOWNLOAD, BINDLE_UPLOAD, LAMBDA_ROLE_ARN, STAGE, BRASS_ENDPOINT, BINDLE_GET_METADATA, BINDLE_UPDATE_METADATA
- **Last Modified:** 2026-05-08T16:42:01Z
- **Trigger:** API Gateway (inferred - no event source mapping)

### 2. analyzer-vmray-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.analysis.vmray.vmray.analyze_vmray_handler`
- **Memory:** 2048 MB
- **Timeout:** 900s (15 min)
- **Ephemeral Storage:** 10240 MB (10 GB)
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** BRASS_REGION, BINDLE_ANALYZE, LAMBDA_ROLE_ARN, VMRAY_REST_ENDPOINT, STAGE, BRASS_ENDPOINT
- **Last Modified:** 2026-05-08T16:52:49Z
- **Trigger:** SQS queue `analyzer-vmray-prod-queue` (batch size: 1)

### 3. get-sandbox-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.sandbox.get_sandbox.get_sandbox_handler`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** BRASS_REGION, BINDLE_ANALYZE, LAMBDA_ROLE_ARN, STAGE, BRASS_ENDPOINT
- **Last Modified:** 2026-05-08T17:02:17Z
- **Trigger:** API Gateway (inferred)

### 4. AWS-Gruinard-Service-prod-esRequestsFnCD6C47E5-bfs1IAcu1e3F
- **Runtime:** nodejs18.x
- **Handler:** `index.handler`
- **Memory:** 128 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** None
- **Tracing:** PassThrough
- **Layers:** None
- **Environment Variables (keys only):** DOMAIN, REGION
- **Last Modified:** 2026-05-08T16:41:59Z
- **Trigger:** Custom Resource (CDK/CloudFormation)

### 5. gruinard-audit-indexing-lambda-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.indexing.audit_indexing_handler`
- **Memory:** 512 MB
- **Timeout:** 300s (5 min)
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** LAMBDA_ROLE_ARN, STAGE, ES_DOMAIN
- **Last Modified:** 2026-05-08T16:42:12Z
- **Trigger:** DynamoDB Stream from `gruinard-audit-prod` table (batch: 100, parallelization: 8, DLQ: gruinard-audit-indexing-dlq-prod)

### 6. getUpload-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.url.get_upload_url`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** RAW_BUCKET_NAME, BRASS_REGION, BINDLE_DOWNLOAD, BINDLE_UPLOAD, LAMBDA_ROLE_ARN, STAGE, BRASS_ENDPOINT, BINDLE_GET_METADATA, BINDLE_UPDATE_METADATA
- **Last Modified:** 2026-05-08T16:42:02Z
- **Trigger:** API Gateway (inferred)

### 7. gruinard-vt-download-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.analysis.virustotal.vt.download_handler`
- **Memory:** 2048 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** ALLOWED_ORIGINS, VT_API_KEY_SECRET_ARN, LAMBDA_ROLE_ARN, STAGE, VT_API_ENDPOINT
- **Last Modified:** 2026-05-08T16:52:49Z
- **Trigger:** API Gateway (inferred)

### 8. AWS-Gruinard-Frontend-pro-FrontendCertificateCerti-3abwCTIpSQBP
- **Runtime:** nodejs18.x
- **Handler:** `index.certificateRequestHandler`
- **Memory:** 128 MB
- **Timeout:** 900s
- **Architecture:** x86_64
- **VPC:** None
- **Tracing:** PassThrough
- **Environment Variables:** None
- **Last Modified:** 2026-05-08T16:52:31Z
- **Trigger:** CloudFormation Custom Resource (certificate provisioning)

### 9. getMetadata-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.metadata.get_metadata`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** BRASS_REGION, BINDLE_DOWNLOAD, BINDLE_UPLOAD, LAMBDA_ROLE_ARN, STAGE, BRASS_ENDPOINT, BINDLE_GET_METADATA, BINDLE_UPDATE_METADATA
- **Last Modified:** 2026-05-08T16:42:02Z
- **Trigger:** API Gateway (inferred - highest traffic function)

### 10. sandbox-stack-post-creation-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.sandbox.sandbox_cfn_handler.stack_post_creation_handler`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** BRASS_REGION, LAMBDA_ROLE_ARN, STAGE, SANDBOX_ACCOUNT_ID, BRASS_ENDPOINT
- **Last Modified:** 2026-05-08T17:02:17Z
- **Trigger:** CloudFormation event (inferred)

### 11. gruinard-metadata-indexing-lambda-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.indexing.metadata_indexing_handler`
- **Memory:** 512 MB
- **Timeout:** 300s (5 min)
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** LAMBDA_ROLE_ARN, STAGE, ES_DOMAIN
- **Last Modified:** 2026-05-08T16:42:25Z
- **Trigger:** DynamoDB Stream from `gruinard-metadata-prod` table (batch: 100, parallelization: 8, DLQ: gruinard-metadata-indexing-dlq-prod)

### 12. Gruinard-ops-lambda
- **Runtime:** python3.8 ⚠️ (DEPRECATED RUNTIME)
- **Handler:** `lambda_function.lambda_handler`
- **Memory:** 128 MB
- **Timeout:** 3s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** PassThrough
- **Layers:** None
- **Environment Variables:** None
- **Last Modified:** 2024-04-15T01:53:05Z (over 1 year old)
- **Trigger:** Unknown (no invocations in 7 days - possibly unused)

### 13. gruinard-al4-check-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.analysis.bytebox.al4.check_handler`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** ALLOWED_ORIGINS, BYTEBOX_ROLE_ARN, LAMBDA_ROLE_ARN, STAGE, BYTEBOX_ENDPOINT
- **Last Modified:** 2026-05-08T16:52:49Z
- **Trigger:** API Gateway (inferred)

### 14. getAnalysisResult-prod
- **Runtime:** python3.10
- **Handler:** `aws_gruinard.handler.analysis.get_analysis_result.handler`
- **Memory:** 512 MB
- **Timeout:** 30s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4
- **Tracing:** Active (X-Ray)
- **Layers:** LambdaInsightsExtension:38
- **Environment Variables (keys only):** BRASS_REGION, BINDLE_ANALYZE, LAMBDA_ROLE_ARN, STAGE, ANALYSIS_RESULTS_DDB_TABLE, BRASS_ENDPOINT
- **Last Modified:** 2026-05-08T16:52:49Z
- **Trigger:** API Gateway (inferred - no invocations in 7 days)

### 15. AWS-Gruinard-Sandbox-prod-CustomCDKBucketDeploymen-fIOHg6wFl0NC
- **Runtime:** python3.9
- **Handler:** `index.handler`
- **Memory:** 128 MB
- **Timeout:** 900s
- **Architecture:** x86_64
- **VPC:** vpc-09c83b4b757c4eec4 (different SG: sg-0c2e7614d78eab0c1)
- **Tracing:** PassThrough
- **Environment Variables (keys only):** AWS_CA_BUNDLE
- **Last Modified:** 2026-05-08T17:02:20Z
- **Trigger:** CDK Custom Resource (bucket deployment)

---

## Event Source Mappings

| Source | Target Function | Type | Batch Size | Parallelization | State | DLQ |
|--------|----------------|------|-----------|-----------------|-------|-----|
| DynamoDB: gruinard-analysis-job-orchestration-prod/stream | gruinard-analysis-job-orchestration-indexing-lambda-prod | DynamoDB Stream | 100 | 8 | Enabled | gruinard-analysis-job-orchestration-indexing-dlq-prod |
| DynamoDB: gruinard-analysis-result-prod/stream | gruinard-analysis-indexing-lambda-prod | DynamoDB Stream | 100 | 8 | Enabled | gruinard-analysis-indexing-dlq-prod |
| DynamoDB: gruinard-sandbox-prod/stream | sandbox-stream-processor-prod | DynamoDB Stream | 1 | 1 | Enabled | gruinard-sandbox-stream-processor-dlq-prod |
| DynamoDB: gruinard-audit-prod/stream | gruinard-audit-indexing-lambda-prod | DynamoDB Stream | 100 | 8 | Enabled | gruinard-audit-indexing-dlq-prod |
| DynamoDB: gruinard-metadata-prod/stream | gruinard-metadata-indexing-lambda-prod | DynamoDB Stream | 100 | 8 | Enabled | gruinard-metadata-indexing-dlq-prod |
| SQS: gruinard-notify-queue-prod | analysis-sns-listener-prod | SQS | 1 | N/A | Enabled | None |
| SQS: gruinard-analysis-job-queue-prod | analysis-dispatcher-prod | SQS | 1 | N/A | Enabled | None |
| SQS: analyzer-bytebox-prod-queue | analyzer-bytebox-prod | SQS | 1 | N/A | Enabled | None |
| SQS: analyzer-unpacker-prod-queue | analyzer-unpacker-prod | SQS | 1 | N/A | Enabled | None |
| SQS: gruinard-raw-bucket-event-queue-prod | s3UploadEvent-prod | SQS | 10 | N/A | Enabled | None |
| SQS: analyzer-vmray-prod-queue | analyzer-vmray-prod | SQS | 1 | N/A | Enabled | None |
| SQS: analyzer-virustotal-prod-queue | analyzer-virustotal-prod | SQS | 1 | N/A | Enabled | None |

All DynamoDB stream mappings have:
- BisectBatchOnFunctionError: true
- MaximumRetryAttempts: 10
- MaximumBatchingWindowInSeconds: 30 (for batch 100) or 0 (for batch 1)

---

## Key Observations & Concerns

### ⚠️ Issues Requiring Attention

1. **sandbox-stream-processor-prod: 81.5% error rate** — 44 errors out of 54 invocations in the last 7 days. Needs immediate investigation.

2. **analyzer-vmray-prod: 6 errors** — 1.4% error rate (6/439 invocations). Low but worth monitoring.

3. **Gruinard-ops-lambda: Deprecated runtime (python3.8)** — Last modified April 2024, zero invocations in 7 days. Candidate for removal or upgrade.

4. **s3UploadEvent-prod: Potential timeout risk** — Average duration ~1509ms with a 30s timeout. The high variance suggests some invocations may be approaching the limit.

5. **analyzer-unpacker-prod: Very high average duration** — ~13.3s average (up to 13,321ms), with 900s timeout. This is the most resource-intensive function.

### Runtime Distribution
- **python3.10:** 12 functions (core application)
- **nodejs18.x:** 2 functions (infrastructure/CDK)
- **python3.9:** 1 function (CDK bucket deployment)
- **python3.8:** 1 function ⚠️ (deprecated)

### Architecture
- All functions use **x86_64** architecture
- Most application functions share the same VPC (vpc-09c83b4b757c4eec4) and security group (sg-0e042e693935e41df)
- Most application functions share the same code package (CodeSha256: bsE8dclKrpRAkzuOdfP8QAVgs656ZK92fJI2IGzKNgE=, ~49.9 MB) — monolithic deployment pattern

### Monitoring
- All core application functions have **X-Ray Active tracing** enabled
- All core functions use **LambdaInsightsExtension:38** layer
- Infrastructure functions (CDK, certificate) use PassThrough tracing

### Traffic Patterns (7-day totals)
- **Highest traffic:** getMetadata-prod (36,650 invocations)
- **Second highest:** generateUpload-prod (24,544 invocations)
- **Zero traffic (potentially unused):** Gruinard-ops-lambda, gruinard-vt-download-prod, getAnalysisResult-prod, esRequests function
