# Gruinard Prod Account — IAM & Operational Monitoring Report

**Account:** 729044788820  
**Region:** us-west-2  
**Generated:** 2026-05-11T13:39 UTC

---

## 1. IAM Roles Overview

### 1.1 Gruinard-Specific Roles (32 total)

| Category | Role Name | Trust Principal | Purpose |
|----------|-----------|-----------------|---------|
| **Auth/Cognito** | AWS-Gruinard-Auth-prod-cognitoauthenticatedrolepro-* | cognito-identity.amazonaws.com (federated) | Authenticated user access |
| **Auth/Cognito** | AWS-Gruinard-Auth-prod-opensearchadminroleprod* | cognito-identity.amazonaws.com (federated) | OpenSearch admin access |
| **Auth/Cognito** | AWS-Gruinard-Auth-prod-opensearchreadonlyroleprod* | cognito-identity.amazonaws.com (federated) | OpenSearch read-only access |
| **Analysis Lambda** | analysis-dispatcher-prod-role | lambda.amazonaws.com + self-assume | Dispatches analysis jobs |
| **Analysis Lambda** | analysis-sns-listener-prod-role | lambda.amazonaws.com + self-assume | Listens to SNS analysis events |
| **Analysis Lambda** | analyze-intake-prod-role | lambda.amazonaws.com + self-assume | Intake for analysis pipeline |
| **Analysis Lambda** | analyzer-bytebox-prod-role | lambda.amazonaws.com + self-assume | ByteBox analyzer |
| **Analysis Lambda** | analyzer-unpacker-prod-role | lambda.amazonaws.com + self-assume | File unpacker analyzer |
| **Analysis Lambda** | analyzer-virustotal-prod-role | lambda.amazonaws.com + self-assume | VirusTotal integration |
| **Analysis Lambda** | analyzer-vmray-prod-role | lambda.amazonaws.com + self-assume | VMRay sandbox integration |
| **CodeDeploy** | AWS-Gruinard-Analysis-pro-* (12 roles) | codedeploy.us-west-2.amazonaws.com | Lambda deployment orchestration |
| **Frontend** | AWS-Gruinard-Frontend-pro-CustomCDKBucketDeployment-* | lambda.amazonaws.com | S3 bucket deployment |
| **Frontend** | AWS-Gruinard-Frontend-pro-FrontendCertificateCertif-* | lambda.amazonaws.com | Certificate management |
| **Sandbox** | AWS-Gruinard-Sandbox-Code-ReadS3UsingLambdaRole | account root (729044788820) | Cross-service S3 read |
| **Sandbox** | AWS-Gruinard-Sandbox-prod-* | lambda.amazonaws.com | Sandbox infrastructure |

### 1.2 Infrastructure/Platform Roles

| Role Name | Trust Principal | Purpose |
|-----------|-----------------|---------|
| Admin | Isengard (727820809195) with ExternalId | Admin access via Isengard |
| AccessAnalyzerTrustedService | 121925031476 with ExternalId | IAM Access Analyzer |
| AlaraTrustedServiceRole | prod.alara.aws.internal | Alara security service |
| AlpoTrustedServiceRole | iad.prod.orchestrator.alpo.aws.internal | Alpo orchestrator |
| AVMContainersUserRole | 214732530209 with ExternalId | Inspector enablement |

### 1.3 Attached Policies for Key Lambda Roles

All core Lambda execution roles (analysis-dispatcher, analyzer-virustotal, analyzer-vmray, analyze-intake) share a consistent policy set:

- **AWSXrayWriteOnlyAccess** — distributed tracing
- **AWSLambdaVPCAccessExecutionRole** — VPC networking (ENI management)
- **AWSLambdaBasicExecutionRole** — CloudWatch Logs write
- **CloudWatchLambdaInsightsExecutionRolePolicy** — Lambda Insights metrics

**Security Observations:**
- ✅ All Lambda roles use least-privilege AWS managed policies
- ✅ Self-assume patterns use strict `aws:PrincipalArn` conditions
- ✅ Cognito roles scoped to specific identity pool ID
- ✅ External trust roles use ExternalId conditions (prevents confused deputy)
- ✅ No wildcard trust policies detected
- ⚠️ Cognito authenticated role has no attached managed policies (likely uses inline policies)

---

## 2. CloudWatch Dashboards

| Dashboard | Last Modified | Size |
|-----------|---------------|------|
| **AWSGruinard-Summary** | 2026-03-12 | 6,969 bytes |
| CODETEST_Dashboard_us-west-2_DO-NOT-DELETE | 2022-10-25 | 478 bytes |

**Note:** Only 1 operational dashboard (AWSGruinard-Summary) exists. The CODETEST dashboard is for integration testing infrastructure.

---

## 3. CloudWatch Log Groups (Gruinard-Related)

### 3.1 High-Volume Log Groups (by stored bytes)

| Log Group | Stored Bytes | Retention |
|-----------|-------------|-----------|
| Gruinard-VpcFlowLogs-prod-us-west-2 | ~365 GB | 10 years |
| /aws/lambda/datasource-atm-sync-prod | ~151 GB | No expiry |
| /aws/lambda/s3UploadEvent-prod | ~163 GB | No expiry |
| /aws/lambda/analysis-sns-listener-prod | ~128 GB | No expiry |
| aws-cloudtrail-logs-729044788820-* | ~18.3 TB | No expiry |
| /aws/lambda/gruinard-audit-indexing-lambda-prod | ~5.7 GB | No expiry |
| /aws/lambda/gruinard-metadata-indexing-lambda-prod | ~5.9 GB | No expiry |
| /aws/apigateway/gruinard/access-logs-prod | ~4.9 GB | 10 years |

### 3.2 Log Group Categories (55 total)

- **API Gateway:** 2 groups (access logs + execution logs)
- **Lambda Functions:** ~40 groups (analysis, sandbox, metadata, upload, download)
- **OpenSearch:** 4 groups (app logs, audit logs, slow index, slow search) — 30-day retention
- **VPC Flow Logs:** 1 group — 10-year retention
- **CloudTrail:** 1 group — no expiry set
- **RUM (Real User Monitoring):** 1 group — 30-day retention
- **Lambda Insights:** 1 group (shared)
- **CodeTest/Hydra:** 4 groups (integration testing)

### 3.3 Retention Concerns

- ⚠️ **Most Lambda log groups have NO retention policy** — logs accumulate indefinitely
- ✅ OpenSearch domain logs have 30-day retention
- ✅ VPC Flow Logs and API Gateway access logs have 10-year retention (compliance)
- ⚠️ CloudTrail logs (~18 TB) have no retention — consider lifecycle policy

---

## 4. Alarm History (Recent State Changes)

### 4.1 Current Status (as of 2026-05-11)

All alarms are currently in **OK** state.

### 4.2 Recent Alarm Events (Last 30 Days)

| Alarm | Event | Timestamp | Duration |
|-------|-------|-----------|----------|
| **[Gruinard][prod]API 5XX ErrorCount** | OK→ALARM→OK | 2026-05-07 23:06–23:11 | ~5 min |
| **analyzer-vmray-prod-queue-dlq-NumberOfMessagesVisible** | OK→ALARM→OK | 2026-05-05 18:06 – 2026-05-06 08:00 | ~14 hrs |
| **analyzer-vmray-prod-queue-dlq-NumberOfMessagesVisible** | OK→ALARM→OK | 2026-04-23 16:09 – 2026-04-24 11:55 | ~20 hrs |
| **analyzer-vmray-prod-queue-dlq-NumberOfMessagesVisible** | OK→ALARM→OK | 2026-04-17 07:27 – 2026-04-17 11:11 | ~4 hrs |
| **analyzer-vmray-prod-queue-dlq-NumberOfMessagesVisible** | OK→ALARM→OK | 2026-04-16 11:25 – 2026-04-17 07:24 | ~20 hrs |
| **gruinard-al4-check/download (4 alarms)** | INSUFFICIENT_DATA→OK | 2026-04-20 17:05–17:07 | Initial creation |

### 4.3 Operational Health Assessment

- **API 5XX Alarm:** Brief spike on May 7 (1 error in 5-min window), self-resolved in 5 minutes. Low severity.
- **VMRay DLQ Alarm:** Recurring pattern — messages landing in DLQ approximately weekly since mid-April. Each incident self-resolves within 4–20 hours. **This is the primary operational concern.**
- **AL4 Alarms:** Newly created (Apr 20), transitioned from INSUFFICIENT_DATA to OK. No issues.

---

## 5. Summary & Recommendations

### Security Posture: ✅ GOOD
- IAM roles follow least-privilege with proper trust conditions
- No overly permissive trust policies
- ExternalId used for cross-account access
- Cognito roles scoped to specific identity pool

### Operational Health: ⚠️ ATTENTION NEEDED
1. **VMRay DLQ recurring alarms** — Investigate why messages are repeatedly landing in the dead-letter queue. Pattern suggests intermittent VMRay API failures or timeout issues.
2. **Log retention gaps** — Most Lambda log groups lack retention policies, leading to unbounded storage growth (~18 TB in CloudTrail alone).
3. **Single operational dashboard** — Consider adding per-service dashboards for deeper observability.

### Action Items
- [ ] Investigate VMRay DLQ pattern (weekly recurrence since April)
- [ ] Set retention policies on high-volume Lambda log groups
- [ ] Consider CloudTrail log lifecycle/archival policy
- [ ] Validate Cognito authenticated role inline policies for least-privilege
