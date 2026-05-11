# Kamerad Production Monitoring Inventory

**Account:** 800766368269 | **Region:** us-west-2 | **Date:** 2026-05-11

---

## 1. CloudWatch Alarms (33 total)

| Name | Metric | Namespace | Threshold | State |
|------|--------|-----------|-----------|-------|
| Splunk License Expiration - Critical | Composite | - | 7.0 | OK |
| Splunk License Expiration - Warning | Composite | - | 30.0 | OK |
| Hydra Canary Failure Count - Critical | Composite | - | 0.0 | OK |
| API Lambda Fault Count - Critical | Composite | - | 19.0 | OK |
| API Lambda Fault Count - Warning | Composite | - | 0.0 | OK |
| Application Health ERROR Logs - Error | ERROR logs | kamerad | 9.0 | OK |
| Application Health ERROR Logs - Warning | ERROR logs | kamerad | 2.0 | OK |
| Audit Table SystemError - Critical | Composite | - | 4.0 | OK |
| Audit Table SystemError - Warning | Composite | - | 0.0 | OK |
| CF Stack Watcher DLQ - Critical | Composite | - | 2.0 | INSUFFICIENT_DATA |
| CF Stack Watcher DLQ - Warning | Composite | - | 0.0 | INSUFFICIENT_DATA |
| CF Stack Watcher Fault - Critical | Composite | - | 2.0 | OK |
| CF Stack Watcher Fault - Warning | Composite | - | 0.0 | OK |
| DDB->OpenSearch Fault - Critical | Composite | - | 19.0 | OK |
| DDB->OpenSearch Fault - Warning | Composite | - | 0.0 | OK |
| Glacier Restore Detected - Critical | Composite | - | 0.0 | INSUFFICIENT_DATA |
| Lambda Launcher Fault - Critical | Composite | - | 2.0 | OK |
| Lambda Launcher Fault - Warning | Composite | - | 0.0 | OK |
| Mailer Lambda Fault - Warning | Composite | - | 0.0 | OK |
| Permission Sync Fault - Warning | Composite | - | 1.0 | OK |
| Permission Table SystemError - Critical | Composite | - | 4.0 | OK |
| Permission Table SystemError - Warning | Composite | - | 0.0 | OK |
| Reaper Worker Fault - Critical | Composite | - | 4.0 | OK |
| Reaper Worker Fault - Warning | Composite | - | 0.0 | OK |
| Reaper Workflow Failure - Critical | Composite | - | 2.0 | OK |
| Reaper Workflow Failure - Warning | Composite | - | 0.0 | OK |
| Reaper Workflow TimedOut - Warning | Composite | - | 0.0 | OK |
| Role Table SystemError - Critical | Composite | - | 4.0 | OK |
| Role Table SystemError - Warning | Composite | - | 0.0 | OK |
| Stack Tracker SystemError - Critical | Composite | - | 4.0 | OK |
| Stack Tracker SystemError - Warning | Composite | - | 0.0 | OK |
| PcapEcs Queue Scaling Lower Alarm | ApproximateNumberOfMessagesVisible | AWS/SQS | 0.0 | INSUFFICIENT_DATA |
| PcapEcs Queue Scaling Upper Alarm | ApproximateNumberOfMessagesVisible | AWS/SQS | 1.0 | INSUFFICIENT_DATA |

**Summary:** 28 OK, 5 INSUFFICIENT_DATA, 0 ALARM

---

## 2. CloudWatch Dashboards (4)

| Dashboard | Last Modified | Size |
|-----------|--------------|------|
| Kamerad-prod | 2025-10-10 | 71.6 KB |
| Kamerad-prod-Summary | 2025-10-10 | 35.6 KB |
| Kamerad-prod-Alarms | 2025-02-26 | 24.1 KB |
| CODETEST_Dashboard_us-west-2_DO-NOT-DELETE | 2025-06-18 | 1.3 KB |

---

## 3. Log Groups (150+ total, key groups shown)

**⚠️ CRITICAL: Almost all log groups have NO retention policy set (infinite retention)**

### Key Service Log Groups (by stored bytes)

| Log Group | Retention | Stored Bytes |
|-----------|-----------|-------------|
| KameradUpdater-prod-pcapJsonConverter | None | ~80.3 GB |
| KameradService-prod-StackCleanupLambda | None | ~25.2 GB |
| KameradService-prod-RestoreBatchOperationsLambda | None | ~4.7 GB |
| KameradService-prod-MidwayLambda | None | ~1.9 GB |
| KameradService-prod-PermissionSync | None | ~937 MB |
| KameradService-prod-Reaper | None | ~591 MB |
| CODETEST_Series_HydraCanary | None | ~515 MB |
| KameradService-prod-CloudFormationWatcher | None | ~51 MB |
| KameradService-prod-SplunkLicenseCheck | None | ~33 MB |
| KameradService-prod-ResourceLookup | None | ~26 MB |
| KameradService-prod-DDBToOpenSearch | None | ~15 MB |
| KameradService-prod-Mailer | None | ~8 MB |
| KameradService-prod-CustomerGroupMapper | None | ~5.5 MB |

### Bulk Log Groups
- **~150+ `kamerad-*-BucketNotificationsHandler` log groups** — each ~1 KB, no retention set
- Only 1 log group has retention configured: `KameradService-prod-LogRetentionaae0aa3c5b4d4f87b0` → **1 day**

---

## 4. Synthetics Canaries

**None configured.** (Empty canaries list returned)

---

## 5. RUM App Monitors (1)

| Name | ID | State | Created |
|------|-----|-------|---------|
| Kamerad-prod | 6d4e6915-8ccb-4f2e-92c5-43f946859a53 | CREATED | 2022-08-02 |

---

## Key Observations & Risks

1. **No log retention policies** — ~110+ GB of logs accumulating with no expiration. Major cost risk.
2. **No Synthetics canaries** — No external endpoint monitoring configured.
3. **5 alarms in INSUFFICIENT_DATA** — DLQ and SQS scaling alarms may not be receiving metrics.
4. **All critical alarms are OK** — No active incidents at time of inventory.
5. **RUM monitor exists** but was created in 2022 — verify it's still actively collecting data.
