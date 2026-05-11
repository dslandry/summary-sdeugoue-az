# Kamerad Production Lambda Inventory
**Account:** 800766368269 | **Region:** us-west-2 | **Date:** 2026-05-11

## 1. Lambda Functions (39 total)

| Name | Runtime | Memory (MB) | Timeout (s) | Code Size |
|------|---------|-------------|-------------|-----------|
| KameradService-prod-MidwayLambda...-HmrhuIfFVsqj | python3.10 | 256 | 60 | 31.9 MB |
| KameradService-prod-ReaperEAC00597-2HepY0KoGXxi | python3.10 | 1024 | 900 | 31.9 MB |
| KameradService-prod-ReaperWorkflowDA127FE3-XrQZ2xlGlaSy | python3.10 | 1024 | 900 | 31.9 MB |
| KameradService-prod-StackCleanupLambda...-I5hqq5SXpvXJ | python3.10 | 1024 | 900 | 31.9 MB |
| KameradService-prod-CustomerGroupMapper...-MXKhGbRJ1OHl | python3.10 | 128 | 900 | 31.9 MB |
| KameradService-prod-Mailer...-6XCRYfQytKwM | python3.10 | 128 | 60 | 31.9 MB |
| KameradService-prod-LauncherDC0405AA-d3tgfnwLxCud | python3.10 | 256 | 300 | 31.9 MB |
| KameradService-prod-PermissionSyncA901DCFC-BOSqL2RNvuDN | python3.10 | 512 | 900 | 31.9 MB |
| KameradService-prod-DDBToOpenSearchCE44D7DE-s1imGLsLs1K7 | python3.10 | 128 | 60 | 31.9 MB |
| KameradService-prod-OpenSearchReingestor...-s6jWm6x9rsnZ | python3.10 | 128 | 900 | 31.9 MB |
| KameradService-prod-RestoreBatchOperationsLambda...-MvQHj0Ji1wAv | python3.10 | 1024 | 900 | 31.9 MB |
| KameradService-prod-SplunkLicenseCheckLambda...-hdpBIWH6228t | python3.10 | 256 | 600 | 31.9 MB |
| KameradService-prod-ResourceLookupLambda...-jjVMfiYbipuy | python3.10 | 256 | 600 | 31.9 MB |
| KameradService-prod-CloudFormationWatcherLambda...-XxeQ0cOl8T0T | python3.10 | 256 | 60 | 31.9 MB |
| KameradUpdater-prod-kameradInstanceRebooter...-efmEFqhJw1v1 | python3.10 | 128 | 900 | 31.9 MB |
| KameradUpdater-prod-kameradInstanceUpdater...-qAoI2woZrMBM | python3.10 | 128 | 900 | 31.9 MB |
| KameradUpdater-prod-updateSauronCTAFunction...-Hv9c54dufHCk | python3.10 | 512 | 900 | 31.9 MB |
| KameradFrontend-prod-FrontendCertificate...-r5TVytcPkNkB | nodejs22.x | 128 | 900 | 2.2 KB |
| KameradFrontend-prod-CustomCDKBucketDeployment...-N8Ipb15hz50N | python3.11 | 128 | 900 | 4.9 KB |
| KameradFrontend-prod-AWS679f53fac002430cb0da5...-E6M0ZgPnHBTR | nodejs22.x | 128 | 120 | 87.3 KB |
| KameradInfrastructure-pro-CustomCrossAccountZoneDe-bnvDCLT7g2l6 | nodejs22.x | 128 | 900 | 2.7 KB |
| KameradInfrastructure-pro-BucketNotificationsHandl-mW79utog0R9C | python3.11 | 128 | 300 | 1.6 KB |
| KameradInfrastructure-pro-AWS679f53fac002430cb0da5-sVjEpkP73o3P | nodejs22.x | 128 | 120 | 87.3 KB |
| KameradService-prod-LogRetention...-wJnATFO7HEvM | nodejs22.x | 128 | 900 | 1.5 KB |
| updateInstancesFunction | python3.12 | 128 | 900 | 737 B |
| updaterFunction | python3.12 | 128 | 900 | 646 B |
| rebootFunction | python3.12 | 128 | 3 | 299 B |
| CODETEST_CodeTestHistoryViewLambda_DO-NOT-DELETE | nodejs18.x | 1536 | 5 | 11.7 KB |
| CODETEST_Series_HydraCanary..._1372668646 | python3.10 | 2048 | 900 | 8.6 MB |
| BucketNotificationsHandler (x10 instances) | python3.11 | 128 | 300 | 1.6 KB |

## 2. Event Source Mappings (3 total)

All map to: **KameradService-prod-DDBToOpenSearchCE44D7DE-s1imGLsLs1K7**

| Source Table (DynamoDB Stream) | Batch Size | State | Last Result |
|-------------------------------|-----------|-------|-------------|
| stack-permissions-prod | 100 | Enabled | OK |
| stack-tracking-prod | 100 | Enabled | OK |
| stack-roles-prod | 100 | Enabled | OK |

- **Starting Position:** TRIM_HORIZON (all streams)
- **MaximumRecordAgeInSeconds:** 60
- **MaximumRetryAttempts:** -1 (infinite)
- **ParallelizationFactor:** 1

## 3. Layers (1 total)

| Layer Name | Version | Description | Last Updated |
|-----------|---------|-------------|--------------|
| FrontendDeploymentAwsCliLayer77737BA0 | 948 | /opt/awscli/aws | 2026-05-07 |

## 4. Concurrency Settings

No reserved or provisioned concurrency configured — all functions use account-level default concurrency.

## Summary Statistics

- **Total Functions:** 39
- **Runtimes:** python3.10 (19), python3.11 (12), python3.12 (3), nodejs22.x (5), nodejs18.x (1)
- **Memory Range:** 128 MB – 2048 MB
- **Largest Code Package:** ~31.9 MB (shared across KameradService/KameradUpdater functions)
- **Active Event Sources:** 3 DynamoDB Streams → OpenSearch sync function
