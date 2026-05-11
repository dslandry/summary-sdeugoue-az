# DynamoDB Tables - Gruinard Prod Account Analysis

**Account:** 729044788820  
**Region:** us-west-2  
**Profile:** gruinard-prod-readonly  
**Date:** 2026-05-11  

## Summary

| Table | Billing Mode | Items | Size | GSIs | Streams | Throttled (7d) |
|-------|-------------|-------|------|------|---------|----------------|
| gruinard-metadata-prod | On-Demand | 372.7M | 168.6 GB | 1 | Yes | 0 |
| gruinard-audit-prod | On-Demand | 375.8M | 203.8 GB | 1 | Yes | 0 |
| gruinard-analysis-job-orchestration-prod | On-Demand | 383.5K | 130.9 MB | 2 | Yes | 0 |
| gruinard-analysis-result-prod | On-Demand | 158.9K | 46.0 MB | 2 | Yes | 0 |
| gruinard-sandbox-prod | On-Demand | 438 | 236.9 KB | 2 | Yes | 0 |
| CODETEST_TestRunData_DO-NOT-DELETE | On-Demand | 56.1K | 42.6 MB | 3 | No | 0 |
| CODETEST_TestCaseData_DO-NOT-DELETE | On-Demand | 0 | 0 B | 1 | No | 0 |

**All tables use PAY_PER_REQUEST (on-demand) billing. No throttling observed in the last 7 days.**

---

## Table Details

### 1. gruinard-metadata-prod

- **Created:** 2023-05-10
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 372,753,548
- **Size:** 181.1 GB
- **Encryption:** KMS (key: f9165544-d0e1-45fa-97db-458280bb3c4d)
- **Streams:** Enabled (NEW_AND_OLD_IMAGES)
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 11,347/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| ContentId | S | HASH |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| sha256Index | Sha256Hash (S) | — | ALL | 181.1 GB |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 1,283 | 1,531 |
| 2026-05-05 | 744 | 739 |
| 2026-05-06 | 678.5 | 691 |
| 2026-05-07 | 566.5 | 571 |
| 2026-05-08 | 490 | 470 |
| 2026-05-09 | 450 | 409 |
| 2026-05-10 | 198 | 122 |

---

### 2. gruinard-audit-prod

- **Created:** 2023-05-10
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 375,791,599
- **Size:** 218.8 GB
- **Encryption:** KMS (key: 99b66f70-607e-4bd3-bb73-cfb3d444901c)
- **Streams:** Enabled (NEW_AND_OLD_IMAGES)
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| ContentId | S | HASH |
| AuditId | S | RANGE |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| sha256Index | Sha256Hash (S) | — | ALL | 218.8 GB |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 1.0 | 499 |
| 2026-05-05 | 0 | 338 |
| 2026-05-06 | 0 | 301 |
| 2026-05-07 | 0 | 257 |
| 2026-05-08 | 0 | 208 |
| 2026-05-09 | 0 | 168 |
| 2026-05-10 | 0 | 48 |

---

### 3. gruinard-analysis-job-orchestration-prod

- **Created:** 2023-08-30
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 383,507
- **Size:** 137.3 MB
- **Encryption:** KMS (key: 83041bde-4e1a-407a-bb59-eed895163b9f)
- **Streams:** Enabled (NEW_AND_OLD_IMAGES)
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| ContentId | S | HASH |
| JobId | S | RANGE |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| JobIdIndex | JobId (S) | — | ALL | 137.3 MB |
| sha256Index | Sha256Hash (S) | — | ALL | 137.3 MB |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 0 | 1,000 |
| 2026-05-05 | 0 | 752 |
| 2026-05-06 | 0 | 715 |
| 2026-05-07 | 0 | 615 |
| 2026-05-08 | 0 | 516 |
| 2026-05-09 | 0 | 455 |
| 2026-05-10 | 0 | 202 |

---

### 4. gruinard-analysis-result-prod

- **Created:** 2023-05-10
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 158,965
- **Size:** 48.2 MB
- **Encryption:** KMS (key: 74ea1614-4c0b-4502-a91b-8348f5e125f6)
- **Streams:** Enabled (NEW_AND_OLD_IMAGES)
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| ContentId | S | HASH |
| AnalysisId | S | RANGE |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| analysisIdIndex | AnalysisId (S) | — | ALL | 48.2 MB |
| sha256Index | Sha256Hash (S) | — | ALL | 0 B (empty) |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 0 | 321 |
| 2026-05-05 | 0 | 308 |
| 2026-05-06 | 0 | 282 |
| 2026-05-07 | 0 | 247 |
| 2026-05-08 | 0 | 201 |
| 2026-05-09 | 0 | 152 |
| 2026-05-10 | 0 | 47 |

---

### 5. gruinard-sandbox-prod

- **Created:** 2024-03-12
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 438
- **Size:** 242.6 KB
- **Encryption:** KMS (key: 85f0514b-2584-445e-9642-24355d83becb)
- **Streams:** Enabled (NEW_AND_OLD_IMAGES)
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| Owner | S | HASH |
| SandboxId | S | RANGE |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| shortIdIndex | Owner (S) | ShortId (S) | ALL | 242.6 KB |
| sandboxIdIndex | SandboxId (S) | — | ALL | 242.6 KB |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 50.5 | 6 |
| 2026-05-05 | 62 | 6 |
| 2026-05-06 | 49.5 | 0 |
| 2026-05-07 | 50.5 | 2 |
| 2026-05-08 | 48.5 | 0 |
| 2026-05-09 | 48 | 0 |
| 2026-05-10 | 48 | 0 |

---

### 6. CODETEST_TestRunData_DO-NOT-DELETE

- **Created:** 2022-10-25
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 56,093
- **Size:** 44.6 MB
- **Encryption:** Default (AWS owned)
- **Streams:** Disabled
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| testRunId | S | HASH |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| testVertical-startDate-index | testVertical (S) | startDate (S) | ALL | 44.6 MB |
| collectionId-startDate-index | collectionId (S) | startDate (S) | ALL | 44.6 MB |
| requester-startDate-index | requester (S) | startDate (S) | ALL | 44.6 MB |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 | 0 | 0 |
| 2026-05-05 | 0 | 0 |
| 2026-05-06 | 0 | 0 |
| 2026-05-07 | 0 | 0 |
| 2026-05-08 | 0 | 0 |
| 2026-05-09 | 0 | 0 |
| 2026-05-10 | 0 | 0 |

---

### 7. CODETEST_TestCaseData_DO-NOT-DELETE

- **Created:** 2022-10-25
- **Billing:** PAY_PER_REQUEST (on-demand)
- **Items:** 0
- **Size:** 0 B
- **Encryption:** Default (AWS owned)
- **Streams:** Disabled
- **Deletion Protection:** Disabled
- **Warm Throughput:** Read 12,000/s, Write 4,000/s

**Key Schema:**
| Attribute | Type | Key |
|-----------|------|-----|
| testCaseId | S | HASH |
| testRunId | S | RANGE |

**GSIs:**
| Index Name | Hash Key | Range Key | Projection | Size |
|-----------|----------|-----------|------------|------|
| testRunId-index | testRunId (S) | — | INCLUDE (testCaseStatus) | 0 B |

**CloudWatch Metrics (7-day, daily sum):**
| Date | Read CU | Write CU |
|------|---------|----------|
| 2026-05-04 - 2026-05-10 | 0 | 0 |

---

## Key Observations

1. **Largest tables by storage:** gruinard-audit-prod (218.8 GB) and gruinard-metadata-prod (181.1 GB) dominate storage, together holding ~400 GB.
2. **No throttling:** Zero throttled requests across all tables in the past 7 days — on-demand billing is handling load well.
3. **Low read activity:** Most tables show near-zero read capacity consumption. Only gruinard-metadata-prod and gruinard-sandbox-prod have measurable reads.
4. **Write-heavy pattern:** The gruinard-* tables show consistent write activity (declining trend from May 4 to May 10), suggesting batch/pipeline ingestion patterns.
5. **Inactive CODETEST tables:** Both CODETEST tables show zero activity — CODETEST_TestCaseData is completely empty. Consider whether these are still needed.
6. **No deletion protection:** None of the tables have deletion protection enabled — this is a risk for the large production tables.
7. **All tables use KMS encryption** (gruinard-* tables) or AWS-owned keys (CODETEST tables).
8. **DynamoDB Streams** enabled on all gruinard-* tables (NEW_AND_OLD_IMAGES), suggesting downstream event processing.
9. **Common pattern:** Most gruinard tables use `ContentId` as partition key and have a `sha256Index` GSI, indicating content-addressable storage design.
