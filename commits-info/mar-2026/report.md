# Monthly Commit Report — March 2026
## Author: sdeugoue (Serge Deugoue)
## Period: 2026-03-01 to 2026-03-31

---

## Summary

- **Total Commits**: 50
- **Total Code Reviews (Shipped)**: 22
- **Repositories**: TransductionLambda, TransductionWorkflowsCDK, AWS_Gruinard, AWS_GruinardCDK, ORDMetricsCDK, TransductionTests
- **Key Linked Ticket**: OpRes-EMEA-175 (Automate Gruinard metrics)

---

## Linked Tickets

### OpRes-EMEA-175 — [Gruinard][ticket-type-other]: Automate Gruinard metrics

| Field | Value |
|-------|-------|
| **ID** | OpRes-EMEA-175 |
| **URL** | https://taskei.amazon.dev/tasks/OpRes-EMEA-175 |
| **Status** | Closed |
| **Assignee** | sdeugoue (Serge Deugoue) |
| **Created By** | hbevans (Hannah Evans) |
| **Need By** | 2026-03-26 |
| **Resolved** | 2026-03-25 |
| **Effort** | 6 hours spent / 2 estimate |
| **Room** | Gruinard (under Operational Research and Development) |
| **Labels** | WBR |
| **Tags** | Gruinard, ord-portal-river, requester-ORD, River-Helpfinder, ticket-type-other |

**Description**: Gruinard metrics currently require a manual run of a metrics AR each month to send metrics to ORD Metrics Central. This consumes developer time and can be automated. Acceptance criteria: Engineer action no longer required to update the Gruinard metrics.

---

### V2146072509 — ECS Deployment Failures (IP Exhaustion)

| Field | Value |
|-------|-------|
| **ID** | V2146072509 |
| **URL** | https://t.corp.amazon.com/V2146072509 |
| **Referenced in** | CR-261597289 |

---

## Code Reviews (Shipped in March 2026)

### CR-257504614 — [TransductionLambda] Disable rate limiting for polymer_client

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-257504614 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-02 |
| **Approved by** | dpradier |
| **Package** | TransductionLambda |
| **Commits** | `950714e3c78b1a6f84a3ad3c4de5f3da029a0088` (Disable rate limiting for polymer_client, 4 changes) |

---

### CR-257529480 — [TransductionLambda] Enable SQS Fair Queues for workflow task distribution

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-257529480 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-03 |
| **Approved by** | dpradier |
| **Revisions** | 4 |
| **Package** | TransductionLambda |
| **Commits** | `68922a0805bf9e2946d6845e97f5d93bbc54ecba` (Enable SQS Fair Queues for workflow task distribution, 210 changes), `ec4a7b80e77c3efb5d69d77586aac9fc32e6a4ce` (Use workflow_name for MessageGroupId instead of forced_workflow_name, 44 changes), `da0506c0af56f45ff61bece785747b366d3eb4c5` (Simplify: use self.workflow_name directly for MessageGroupId, 14 changes), `6b09714d3045d840ffe33f182f069469b7f1625c` (fix test, 9 changes), `b29215b7f4993d6034925360d86d78fba17d045e` (message group id truncation, 30 changes), `4df3049731f5140e5bf70c30b3aeece2c15e4d8b` (Add tests for polymer client rate limiting disabled, 32 changes) |

---

### CR-258215421 — [TransductionLambda] Revert CTA deletion mechanism when value doesn't match allowed options

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-258215421 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-05 |
| **Approved by** | axp, qri |
| **Package** | TransductionLambda |
| **Commits** | `d4de3a81de76b8f884bf5c7ec5f0f0b24bc693c1` (Revert CTA deletion mechanism when value doesn't match allowed options, 4 changes) |

---

### CR-257708051 — [TransductionLambda] Cache get team configuration on sauron client

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-257708051 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-06 |
| **Approved by** | dpradier |
| **Revisions** | 4 |
| **Package** | TransductionLambda |
| **Commits** | `2e53c609f887447f9cf0c1c882c9d0a7d4cd2402` (cache get_sauron_team_configuration, 133 changes), `3f804a4b235c69d02e8790e8a99fa36cfc830996` (Isolate caches across multiple clients, 52 changes), `1c97818bdc491487f29ec5d3b6774fc1756fe262` (format, 1 change), `e1a35da0261e92956aa91e0c25a92a2138bbd8af` (handle comments, 18 changes), `859d4398917b3f2179ba215f703d84b733141b74` (CR comment, 2 changes), `89ba2b6ff352a6d1c8b8748b7f15312959758807` (format, 2 changes), `6ba3ec88394c6bd3798595cde12bb1e6d865b86e` (add tests, 47 changes), `af1d59d242934b944e36d26961065bf591668fb4` (fix dict key value fetch, 2 changes), `aa84fc4c4d432b2d0400e55bc0892c3a135c1bbd` (remove test, 47 changes), `9609369e465b3b73fbf04f852805418b8e0afe78` (fix base task tests, 9 changes), `1880779748ace87678670dcb2d211d2623a2d31b` (remove test, 7 changes), `64cdf4068b3e85cfeaabd6c087817d9a265b680e` (generalize boto3 client method, 286 changes), `8760de1bfb2395373633fe3ef4d809f1b18411b8` (add docstring, 5 changes), `f4e45693c1e6681a9a5c8ff340a6b889f36c1edb` (fix cache mechanism, 100 changes) |

---

### CR-259061217 — [TransductionWorkflowsCDK] Update personal stacks broker

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-259061217 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-09 |
| **Approved by** | dpradier |
| **Package** | TransductionWorkflowsCDK |
| **Commits** | `41971bf8581e4aeb5e5cf2940d44650c97246d1d` (Fix personal stack, 3 changes), `690d5034ef8d4ffd6547a340809509469a3cd33c` (format, 2 changes) |

---

### CR-259075773 — [TransductionLambda] Fix Fair Queue Mechanism

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-259075773 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-10 |
| **Approved by** | dpradier |
| **Package** | TransductionLambda |
| **Commits** | `93f9e475efb837ce38e25d6b0bd08971751734d4` (monkey patch sqs put sqs method, 150 changes) |

---

### CR-259308735 — [TransductionWorkflowsCDK] Add latency widgets to tenant dashboard

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-259308735 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-10 |
| **Approved by** | axp |
| **Package** | TransductionWorkflowsCDK |
| **Commits** | `1b804d501235c38f11092ba6baaa74ec07317356` (Add latency widgets to dashboard, 55 changes), `5ab5c9930fffa5f7c8340e64dab7f144a87bca93` (use proper aggregation, 6 changes) |

---

### CR-259737413 — [AWS_GruinardCDK] fix(monitoring): fix MalformedQueryException in automation metadata dashboard widgets

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-259737413 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-12 |
| **Approved by** | qri |
| **Package** | AWS_GruinardCDK |
| **Commits** | `b32ee8e42aeac9533ff249415f5c5be636318460` (fix(monitoring): fix MalformedQueryException in automation metadata widgets, 9 changes) |

---

### CR-259334482 — Add QAndADDBReadOnlyRole trusting account 503561439817 for cloudsec prod

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-259334482 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-16 |
| **Approved by** | jeanschn |
| **Revisions** | 7 |
| **Package** | TransductionWorkflowsCDK |
| **Commits** | `d80ab425b55fff3386c0a5ff954b21fee361c37a` (Add QAndADDBReadOnlyRole for cloudsec prod Q&A DDB read access, 97 changes), `a3734ffaa8c63b2927174f319e968137c23c97a1` (Fix QAndADDBReadOnlyRole trust policy to survive role recreation, 15 changes), `cb431bcf6d6fa3199077eeeeda6a63959bc66675` (Restrict QAndADDBReadOnlyRole to AWS partition and fix trust policy, 49 changes), `0f7aa95fdfb74bb0fba83c6f3fa3aa68ecd43b60` (Fix test tenant-stack name for non-AWS partition test case, 4 changes), `fd7e0d0342c8bd1a6b4f557b32785405fd1f45d9` (Trust entire account 831926624570 in QAndADDBReadOnlyRole, 21 changes), `88c6f89eb78e87ea7319ed53df456f4618057b54` (update role name, 4 changes), `1856248d2bf537d112a98a567bb14b6958d23802` (update role name, 4 changes), `ef34c9d713b7f82244a2a5005bf6e0f894111a3f` (update account, 4 changes), `ebdfaf7c041863ac6b8f799bc5061a0d61b15463` (update comments, 6 changes), `b1ace728155571608b76aa488ec8e8c0ae75a292` (update account name, 4 changes) |

---

### CR-260023063 — Bump DLQ alarm severity to SEV2.5 for prod stage

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260023063 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-13 |
| **Approved by** | qri |
| **Package** | AWS_GruinardCDK |
| **Commits** | `03de6fc2f35c9a516c713bf5e366081112ccfc5f` (Bump DLQ alarm severity to SEV2.5 for prod stage, 2 changes) |

---

### CR-260599560 — [TransductionLambda] fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260599560 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-16 |
| **Approved by** | axp |
| **Revisions** | 2 |
| **Package** | TransductionLambda, TransductionTests |
| **Commits** | `7b07df776aac92767417412dab0f294525deceb6` (add test for llm summary with slack channel, 111 changes in TransductionTests) |

---

### CR-260646117 — [TransductionLambda] fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260646117 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-16 |
| **Approved by** | axp |
| **Package** | TransductionLambda |
| **Commits** | `1500cc6fd7594e1ba119b6f2a399907baead503e` (fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop, 27 changes) |

---

### CR-260600480 — [TransductionLambda] fix(retry_registry): Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260600480 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-16 |
| **Approved by** | qbs |
| **Package** | TransductionLambda |
| **Commits** | `df6181888629a1e125ee862848a9d0397a29a779` (fix(retry_registry): Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits, 9 changes), `ce6263eeb139ecd4ffaf708c16eb6b293f07519a` (remove unecessary comments, 21 changes), `d929a16015d661d8c7c1ba718413d3c55f8b3f48` (format, 8 changes) |

---

### CR-260878889 — [TransductionLambda] fix(utils): use RIPHelperLocal in region_to_partition to handle unknown partitions

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260878889 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-17 |
| **Approved by** | qbs |
| **Package** | TransductionLambda |
| **Commits** | `26908fe067c881ca829b1027288098642af1fe0b` (fix(utils): use RIPHelperLocal in region_to_partition to handle unknown partitions, 46 changes) |

---

### CR-261132274 — [TransductionLambda] remove caching on sts client

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-261132274 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-19 |
| **Approved by** | qbs |
| **Revisions** | 2 |
| **Package** | TransductionLambda |
| **Commits** | `9b5238c02175696d9753eb03c813baea2578ee52` (remove caching on sts client, 1 change) |

---

### CR-260897920 — [TransductionLambda] fix(retry_registry): Add MAPS throttling retry support

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-260897920 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-20 |
| **Approved by** | qbs |
| **Revisions** | 3 |
| **Package** | TransductionLambda |
| **Commits** | `5afa1fddf0a408448c1236dced05b169bf8aa75d` (fix(retry_registry): Add MAPS throttling retry support, 42 changes), `b096a5b24bc125e523e7e1f3309b25c08b8d65a0` (fix mypy, 2 changes), `a6faba8196ff9aae770f5f9226dedf82752fce20` (improve variable naming and type ignore, 8 changes), `4f47da66699ab27f11cf67ec89220b7844d19392` (address CR comments: use defaultdict and | None syntax, 21 changes) |

---

### CR-261592592 — [TransductionWorkflowsCDK] Remove aws-it-security tenant to unblock prod deployments

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-261592592 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-20 |
| **Approved by** | cfland, yce |
| **Revisions** | 2 |
| **Package** | TransductionWorkflowsCDK |
| **Commits** | `c6024d175be715befb396d1335ae46f7d9cd5166` (Remove aws-it-security tenant to unblock deployments, 10 changes), `5a424d5ded517c2f128ec6bc0a06dbf14fc42584` (Rename aws-it-security tenant to aws-it-security-2, 4 changes), `23de253dd57ad30de582f03ae3492f5e77a53064` (Remove aws-it-security tenant to unblock deployments, 10 changes, branch: rename-aws-it-security-tenant), `e87eb4b1864b07dfac2581e65da4f96b78aeda09` (Rename aws-it-security tenant to aws-it-security-2, 4 changes, branch: rename-aws-it-security-tenant) |

---

### CR-261597289 — Reduce ECS PROD max capacity to 30 to prevent deployment failures from IP exhaustion

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-261597289 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-20 |
| **Approved by** | qbs, yce |
| **Category** | infra |
| **Package** | TransductionWorkflowsCDK |
| **Linked Issue** | https://t.corp.amazon.com/V2146072509 |
| **Commits** | `3491ad29389eb939a8c08d94d73d671d03a9dff9` (Reduce ECS max capacity from 65 to 30 to prevent deployment failures due to unavailable IPs on tenant subnets, 2 changes) |

**Description**: Reduced PROD ECS_TASK_MAX_CAPACITY from 65 to 30 to mitigate deployment failures caused by unavailable IPs on tenant subnets during high traffic. Temporary measure until subnet capacity action item is resolved.

**File Changed**: `lib/stacks/tenant-service-stack.ts` — Changed `ECS_TASK_MAX_CAPACITY` for PROD from 65 to 30.

---

### CR-262434701 — [AWS_Gruinard + AWS_GruinardCDK] feat: Automate Gruinard time_saved metrics via ORDMetrics

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-262434701 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-24 |
| **Approved by** | qri |
| **Category** | feature |
| **Packages** | AWS_Gruinard, AWS_GruinardCDK |
| **Linked Issue** | https://taskei.amazon.dev/tasks/OpRes-EMEA-175 |
| **Commits** | `b8f9119658fdcc9e389cfce4295d1b9914ee5929` (feat(metrics): Add UnzipCount and CleanSweepSampleCount EMF metrics, 8 changes in AWS_Gruinard), `940e3f1ef555da991a073ab26de9c7abc36a6b9c` (feat(monitoring): Add ORDMetrics OAM Link for CloudWatch metric streaming, 18 changes in AWS_GruinardCDK) |

**Description**: Onboard Gruinard to ORDMetrics to automate the publishing of time_saved metrics to ORD Metrics Central. This replaces the manual monthly metrics_notebook.py workflow.

**Changes**:
- AWS_Gruinard: Emit `UnzipCount` EMF metric in unpacker Lambda (~12 mins saved per extraction); Emit `CleanSweepSampleCount` EMF metric in s3 upload handler (~6 mins saved per sample)
- AWS_GruinardCDK: Add CloudWatch OAM Link (CfnLink) in MonitoringStack for all stages to stream metrics to ORDMetrics sink in us-west-2

**Files Changed**:
- `src/aws_gruinard/handler/analysis/unpacker/unpacker.py` — Added `add_metrics("aws", "gruinard", "UnzipCount")` call
- `src/aws_gruinard/handler/s3event/__init__.py` — Added `add_metrics("aws", "gruinard", "CleanSweepSampleCount")` call
- `lib/stacks/monitoringStack.ts` — Added `createOrdMetricsOamLink()` method with OAM CfnLink

**Reviewer Comments**: qri requested removal of useless comments regarding time saved (to be put in CSV file in ORDMETRICS central).

---

### CR-262435172 — [ORDMetricsCDK] feat(tenants): Onboard Gruinard to ORDMetrics for automated time_saved metrics

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-262435172 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-24 |
| **Approved by** | qri |
| **Category** | infra |
| **Package** | ORDMetricsCDK |
| **Linked Issue** | https://taskei.amazon.dev/tasks/OpRes-EMEA-175 |
| **Commits** | `9eaa74902f2305dc6690a80bd3e33a70e06d28ca` (feat(tenants): Add Gruinard tenant for ORDMetrics integration, 148 changes) |

**Description**: Onboard Gruinard as a new ORDMetrics tenant to automate the daily publishing of time_saved metrics to ORD Metrics Central. Replaces the manual monthly metrics_notebook.py workflow.

**Changes**:
- New `GruinardTableStack` with Athena view computing hours_saved from UnzipCount and CleanSweepSampleCount CloudWatch metrics
- Static lookup table mapping each metric to minutes saved per occurrence (UnzipCount: 12 mins, CleanSweepSampleCount: 6 mins)
- TimeSavedPublisherLambda enabled to publish daily to ORD Metrics Central (Redshift)
- Tenant config added for beta (109772645795) and prod (729044788820) in us-west-2

**Files Changed**:
- `lib/tenantConfig.ts` — Added gruinard tenant config for beta and prod
- `lib/tenantResources/gruinard/gruinardTableStack.ts` — New file (92 lines): GruinardTableStack class
- `lib/tenantResources/gruinard/tableAssets/time_saved_per_action/time_saved_per_action.csv` — New file: static lookup data

**Reviewer Comments**: qri requested removal of useless comment.

---

### CR-262472179 — Specify metapackage in RIPHelperLocal to fix multiple metapackage runtime error

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-262472179 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-24 |
| **Approved by** | qri |
| **Category** | bugfix |
| **Package** | TransductionLambda |
| **Commits** | `3b59ae04efcd165d9a5ecb103ef45d34751302ef` (Specify metapackage in RIPHelperLocal constructor, 2 changes) |

**Description**: CR-260878889 introduced `RIPHelperLocal` without specifying a metapackage. At runtime, multiple metapackages are present (`PolymerRipEasyMetaPackage-1.0`, `RIPDataAllSQLite-1.0`, `RIPDataRegionsOnly-1.0`), causing non-deterministic region-to-partition resolution. Fix: Explicitly pass `metapackage='RIPDataAllSQLite-1.0'` to the constructor.

**File Changed**: `src/transduction_lambda/lib/utils.py` — Changed `RIPHelperLocal()` to `RIPHelperLocal(metapackage='RIPDataAllSQLite-1.0')`

---

### CR-262485660 — [ORDMetricsCDK] provide OAM sink access to gruinard gamma and prod accounts

| Field | Value |
|-------|-------|
| **URL** | https://code.amazon.com/reviews/CR-262485660 |
| **Status** | SHIPPED |
| **Shipped** | 2026-03-24 |
| **Approved by** | qbs, qri |
| **Category** | infra |
| **Package** | ORDMetricsCDK |
| **Commits** | `ba60852eedfae7df2e1073e59cd0a548143bcd92` (provide OAM sink access to gruinard gamma and prod accounts, 6 changes) |

**Description**: Added OAM sink access for Gruinard gamma and prod accounts in us-west-2. Grants tenant principals for gamma (071635261348) and prod (729044788820) alongside existing beta account.

**File Changed**: `lib/tenantConfig.ts` — Expanded `tenantPrincipals` array to include gamma and prod account principals.

---

## All Commits (Chronological)

| # | Date | Repository | Branch | Commit Hash | Message | Files Changed |
|---|------|-----------|--------|-------------|---------|---------------|
| 1 | 2026-03-02 15:08 | TransductionLambda | mainline | `950714e3` | Disable rate limiting for polymer_client | 4 |
| 2 | 2026-03-02 15:45 | TransductionLambda | mainline | `4df30497` | Add tests for polymer client rate limiting disabled | 32 |
| 3 | 2026-03-03 14:34 | TransductionLambda | mainline | `68922a08` | Enable SQS Fair Queues for workflow task distribution | 210 |
| 4 | 2026-03-03 14:34 | TransductionLambda | mainline | `ec4a7b80` | Use workflow_name for MessageGroupId instead of forced_workflow_name | 44 |
| 5 | 2026-03-03 14:34 | TransductionLambda | mainline | `da0506c0` | Simplify: use self.workflow_name directly for MessageGroupId | 14 |
| 6 | 2026-03-03 14:34 | TransductionLambda | mainline | `6b09714d` | fix test | 9 |
| 7 | 2026-03-03 14:34 | TransductionLambda | mainline | `b29215b7` | message group id truncation | 30 |
| 8 | 2026-03-05 15:01 | TransductionLambda | mainline | `d4de3a81` | Revert CTA deletion mechanism when value doesn't match allowed options | 4 |
| 9 | 2026-03-06 10:19 | TransductionLambda | mainline | `2e53c609` | cache get_sauron_team_configuration | 133 |
| 10 | 2026-03-06 10:19 | TransductionLambda | mainline | `89ba2b6f` | format | 2 |
| 11 | 2026-03-06 10:19 | TransductionLambda | mainline | `6ba3ec88` | add tests | 47 |
| 12 | 2026-03-06 10:19 | TransductionLambda | mainline | `af1d59d2` | fix dict key value fetch | 2 |
| 13 | 2026-03-06 10:19 | TransductionLambda | mainline | `aa84fc4c` | remove test | 47 |
| 14 | 2026-03-06 10:19 | TransductionLambda | mainline | `9609369e` | fix base task tests | 9 |
| 15 | 2026-03-06 10:19 | TransductionLambda | mainline | `18807797` | remove test | 7 |
| 16 | 2026-03-06 10:19 | TransductionLambda | mainline | `64cdf406` | generalize boto3 client method | 286 |
| 17 | 2026-03-06 10:19 | TransductionLambda | mainline | `8760de1b` | add docstring | 5 |
| 18 | 2026-03-06 10:19 | TransductionLambda | mainline | `f4e45693` | fix cache mechanism | 100 |
| 19 | 2026-03-06 10:23 | TransductionLambda | mainline | `3f804a4b` | Isolate caches across multiple clients | 52 |
| 20 | 2026-03-06 10:24 | TransductionLambda | mainline | `1c97818b` | format | 1 |
| 21 | 2026-03-06 11:28 | TransductionLambda | mainline | `e1a35da0` | handle comments | 18 |
| 22 | 2026-03-06 11:38 | TransductionLambda | mainline | `859d4398` | CR comment | 2 |
| 23 | 2026-03-09 15:43 | TransductionWorkflowsCDK | mainline | `690d5034` | format | 2 |
| 24 | 2026-03-09 15:43 | TransductionWorkflowsCDK | mainline | `41971bf8` | Fix personal stack | 3 |
| 25 | 2026-03-10 09:11 | TransductionLambda | mainline | `93f9e475` | monkey patch sqs put sqs method | 150 |
| 26 | 2026-03-10 15:04 | TransductionWorkflowsCDK | mainline | `1b804d50` | Add latency widgets to dashboard | 55 |
| 27 | 2026-03-10 15:10 | TransductionWorkflowsCDK | mainline | `5ab5c993` | use proper aggregation | 6 |
| 28 | 2026-03-12 08:19 | AWS_GruinardCDK | mainline | `b32ee8e4` | fix(monitoring): fix MalformedQueryException in automation metadata widgets | 9 |
| 29 | 2026-03-13 12:59 | TransductionWorkflowsCDK | mainline | `d80ab425` | Add QAndADDBReadOnlyRole for cloudsec prod Q&A DDB read access | 97 |
| 30 | 2026-03-13 12:59 | TransductionWorkflowsCDK | mainline | `a3734ffa` | Fix QAndADDBReadOnlyRole trust policy to survive role recreation | 15 |
| 31 | 2026-03-13 13:01 | AWS_GruinardCDK | mainline | `03de6fc2` | Bump DLQ alarm severity to SEV2.5 for prod stage | 2 |
| 32 | 2026-03-13 13:18 | TransductionWorkflowsCDK | mainline | `cb431bcf` | Restrict QAndADDBReadOnlyRole to AWS partition and fix trust policy | 49 |
| 33 | 2026-03-13 13:31 | TransductionWorkflowsCDK | mainline | `0f7aa95f` | Fix test tenant-stack name for non-AWS partition test case | 4 |
| 34 | 2026-03-13 13:39 | TransductionWorkflowsCDK | mainline | `fd7e0d03` | Trust entire account 831926624570 in QAndADDBReadOnlyRole | 21 |
| 35 | 2026-03-13 13:51 | TransductionWorkflowsCDK | mainline | `1856248d` | update role name | 4 |
| 36 | 2026-03-13 13:58 | TransductionWorkflowsCDK | mainline | `88c6f89e` | update role name | 4 |
| 37 | 2026-03-13 15:52 | TransductionWorkflowsCDK | mainline | `ef34c9d7` | update account | 4 |
| 38 | 2026-03-13 16:05 | TransductionWorkflowsCDK | mainline | `ebdfaf7c` | update comments | 6 |
| 39 | 2026-03-16 12:19 | TransductionLambda | mainline | `d929a160` | format | 8 |
| 40 | 2026-03-16 12:19 | TransductionLambda | mainline | `ce6263ee` | remove unecessary comments | 21 |
| 41 | 2026-03-16 12:19 | TransductionLambda | mainline | `df618188` | fix(retry_registry): Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits | 9 |
| 42 | 2026-03-16 12:35 | TransductionWorkflowsCDK | mainline | `b1ace728` | update account name | 4 |
| 43 | 2026-03-16 15:12 | TransductionTests | mainline | `7b07df77` | add test for llm summary with slack channel | 111 |
| 44 | 2026-03-16 15:36 | TransductionLambda | mainline | `1500cc6f` | fix(llm_summary): fix ExpiredToken error in Slack client by moving get_slack_channels_client back inside persona loop | 27 |
| 45 | 2026-03-17 14:47 | TransductionLambda | mainline | `26908fe0` | fix(utils): use RIPHelperLocal in region_to_partition to handle unknown partitions | 46 |
| 46 | 2026-03-19 09:41 | TransductionLambda | mainline | `9b5238c0` | remove caching on sts client | 1 |
| 47 | 2026-03-20 09:10 | TransductionLambda | mainline | `5afa1fdd` | fix(retry_registry): Add MAPS throttling retry support | 42 |
| 48 | 2026-03-20 09:10 | TransductionLambda | mainline | `b096a5b2` | fix mypy | 2 |
| 49 | 2026-03-20 09:10 | TransductionLambda | mainline | `a6faba81` | improve variable naming and type ignore | 8 |
| 50 | 2026-03-20 09:21 | TransductionLambda | mainline | `4f47da66` | address CR comments: use defaultdict and | None syntax | 21 |
| 51 | 2026-03-20 11:23 | TransductionWorkflowsCDK | rename-aws-it-security-tenant | `e87eb4b1` | Rename aws-it-security tenant to aws-it-security-2 | 4 |
| 52 | 2026-03-20 11:56 | TransductionWorkflowsCDK | mainline | `3491ad29` | Reduce ECS max capacity from 65 to 30 to prevent deployment failures due to unavailable IPs on tenant subnets | 2 |
| 53 | 2026-03-20 12:07 | TransductionWorkflowsCDK | rename-aws-it-security-tenant | `23de253d` | Remove aws-it-security tenant to unblock deployments | 10 |
| 54 | 2026-03-20 13:22 | TransductionWorkflowsCDK | mainline | `c6024d17` | Remove aws-it-security tenant to unblock deployments | 10 |
| 55 | 2026-03-20 13:22 | TransductionWorkflowsCDK | mainline | `5a424d5d` | Rename aws-it-security tenant to aws-it-security-2 | 4 |
| 56 | 2026-03-24 10:31 | ORDMetricsCDK | mainline | `9eaa7490` | feat(tenants): Add Gruinard tenant for ORDMetrics integration | 148 |
| 57 | 2026-03-24 11:11 | AWS_Gruinard | mainline | `b8f91196` | feat(metrics): Add UnzipCount and CleanSweepSampleCount EMF metrics | 8 |
| 58 | 2026-03-24 11:11 | AWS_GruinardCDK | mainline | `940e3f1e` | feat(monitoring): Add ORDMetrics OAM Link for CloudWatch metric streaming | 18 |
| 59 | 2026-03-24 14:48 | TransductionLambda | mainline | `3b59ae04` | Specify metapackage in RIPHelperLocal constructor | 2 |
| 60 | 2026-03-24 15:51 | ORDMetricsCDK | mainline | `ba60852e` | provide OAM sink access to gruinard gamma and prod accounts | 6 |

---

## Statistics by Repository

| Repository | Commits | Total Changes |
|-----------|---------|---------------|
| TransductionLambda | 38 | 1,637 |
| TransductionWorkflowsCDK | 17 | 283 |
| AWS_GruinardCDK | 3 | 29 |
| AWS_Gruinard | 1 | 8 |
| ORDMetricsCDK | 2 | 154 |
| TransductionTests | 1 | 111 |

## Key Themes

1. **SQS Fair Queues** (Mar 2-3): Enabled fair queue mechanism for workflow task distribution with message group ID handling
2. **Caching & Performance** (Mar 6): Major refactoring of boto3 client caching, sauron team configuration caching
3. **Infrastructure Hardening** (Mar 9-10): Dashboard latency widgets, personal stack fixes, fair queue mechanism fixes
4. **Security & Access** (Mar 12-13): QAndADDBReadOnlyRole for cloudsec prod, DLQ alarm severity bump, MalformedQueryException fix
5. **Retry & Resilience** (Mar 16-20): Added retry support for botocore timeouts, MAPS throttling, ExpiredToken fix in Slack client
6. **RIP Helper Fix** (Mar 17-24): Fixed region_to_partition with RIPHelperLocal, then fixed metapackage ambiguity
7. **Tenant Management** (Mar 20): Removed/renamed aws-it-security tenant, reduced ECS capacity for IP exhaustion mitigation
8. **ORDMetrics Automation** (Mar 24): Full Gruinard onboarding to ORDMetrics — EMF metrics, OAM Links, Athena views, tenant config (OpRes-EMEA-175)

---

*Report generated on 2026-05-06*
