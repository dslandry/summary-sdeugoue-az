# Kamerad Production Data Stores Inventory

**Account:** 800766368269 | **Region:** us-west-2 | **Date:** 2026-05-11

---

## 1. DynamoDB Tables (7 total)

All tables use **PAY_PER_REQUEST** billing and **KMS encryption** (SSE enabled).

| Table | Key Schema | GSIs | Items | Size |
|-------|-----------|------|-------|------|
| stack-tracking-prod | `stack_id` (HASH) | 3: by_requester, by_issue_id, by_status | 2,790 | 1.2 MB |
| stack-permissions-prod | `stack_id` (HASH) | 0 | 2,790 | 2.5 MB |
| stack-audit-prod | `identifier` (HASH) + `auditid` (RANGE) | 0 | 16,455 | 25.9 MB |
| stack-roles-prod | `role_id` (HASH) | 0 | 8 | 2.9 KB |
| metrics-customer-mapping-prod | `customer` (HASH) | 0 | 4 | 1.6 KB |
| CODETEST_TestRunData_DO-NOT-DELETE | `testRunId` (HASH) | 3: testVertical-startDate, collectionId-startDate, requester-startDate | 145,873 | 115.4 MB |
| CODETEST_TestCaseData_DO-NOT-DELETE | `testCaseId` (HASH) + `testRunId` (RANGE) | 1: testRunId-index | 0 | 0 B |

### GSI Details

**stack-tracking-prod:**
- `by_requester`: requester (HASH) + creation_time (RANGE) — Projection: ALL
- `by_issue_id`: issue_id (HASH) — Projection: ALL
- `by_status`: status (HASH) + creation_time (RANGE) — Projection: ALL

**CODETEST_TestRunData_DO-NOT-DELETE:**
- `testVertical-startDate-index`: testVertical (HASH) + startDate (RANGE) — Projection: ALL
- `collectionId-startDate-index`: collectionId (HASH) + startDate (RANGE) — Projection: ALL
- `requester-startDate-index`: requester (HASH) + startDate (RANGE) — Projection: ALL

**CODETEST_TestCaseData_DO-NOT-DELETE:**
- `testRunId-index`: testRunId (HASH) — Projection: INCLUDE (testCaseStatus)

### Streams Enabled
- stack-tracking-prod (NEW_AND_OLD_IMAGES)
- stack-permissions-prod (NEW_AND_OLD_IMAGES)
- stack-roles-prod (NEW_AND_OLD_IMAGES)

---

## 2. OpenSearch Domains (1 total)

| Domain | Version | Instance Type | Count | Storage | Encryption |
|--------|---------|--------------|-------|---------|------------|
| opensearchdomai-eksn8jj355eg | OpenSearch 1.3 | r6g.large.search | 1 | 64 GB gp3 (3000 IOPS) | At-rest + node-to-node |

- **HTTPS enforced**, TLS 1.2 minimum
- **AutoTune:** Enabled
- **Dedicated masters:** No
- **Multi-AZ:** No
- **Update available:** OpenSearch_1_3_R20260428 (optional)
- **Logging:** Slow search, slow index, and application logs → CloudWatch

---

## 3. RDS Instances

**None.**

---

## 4. ElastiCache Clusters

**None.**

---

## Summary

| Store Type | Count | Total Size |
|-----------|-------|-----------|
| DynamoDB Tables | 7 | ~145 MB |
| OpenSearch Domains | 1 | 64 GB allocated |
| RDS Instances | 0 | — |
| ElastiCache Clusters | 0 | — |
