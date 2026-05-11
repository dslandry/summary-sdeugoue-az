# Kamerad Production Workflows Inventory (us-west-2, Account 800766368269)

*Generated: 2026-05-11*

## 1. Step Functions State Machines (2)

| Name | Type | Created |
|------|------|---------|
| StackCleanupStateMachine9AD436B9-nQIX1a1v4jLo | STANDARD | 2022-06-25 |
| StackCleanupWorkflowStateMachine24E112D3-sc2KarAbpvqi | STANDARD | 2025-08-07 |

Both are stack cleanup workflows (likely for tearing down customer CloudFormation stacks).

## 2. SQS Queues (4)

| Queue | Retention | DLQ Config | Messages |
|-------|-----------|------------|----------|
| AppRestoreQueue (KameradInfrastructure) | 14 days | None | 0 |
| PcapSQSQueue-prod (KameradPcap) | 4 days | → PcapSQSQueue-dlq (maxReceiveCount: 3) | 0 |
| PcapSQSQueue-dlq-prod (KameradPcap) | 4 days | None (is DLQ) | 0 |
| CloudFormationWatcherDLQ (KameradService) | 14 days | None (is DLQ) | 0 |

**Notes:**
- PcapSQSQueue is the only queue with a redrive policy (3 retries before DLQ)
- All queues currently have 0 messages in flight

## 3. SNS Topics (1)

| Topic | Subscriptions |
|-------|---------------|
| KameradInfrastructure-prod-CloudFormationMonitorTopic | 1 confirmed |

Minimal SNS footprint — single topic for CloudFormation deployment notifications.

## 4. EventBridge Rules (20)

### Scheduled Rules (Kamerad-owned, all ENABLED)

| Rule | Schedule | Target |
|------|----------|--------|
| ReaperRule | rate(1 minute) | λ KameradService-prod-Reaper |
| PermissionSyncRule | rate(5 minutes) | λ KameradService-prod-PermissionSync |
| SplunkLicenseCheckRule | rate(15 minutes) | λ KameradService-prod-SplunkLicenseCheck |
| CustomerGroupMapperRule | rate(6 hours) | λ KameradService-prod-CustomerGroupMapper |
| ResourceLookup-amazonipranges | rate(6 hours) | Lambda (resource lookup) |
| ResourceLookup-dogfish | rate(6 hours) | Lambda (resource lookup) |
| ResourceLookup-ip2asn | rate(6 hours) | Lambda (resource lookup) |
| ResourceLookup-topdomains | rate(6 hours) | Lambda (resource lookup) |
| ResourceLookup-torexitaddresses | rate(6 hours) | Lambda (resource lookup) |
| KameradInstanceUpdaterRule | cron(0 6 * * ? *) — daily 6AM UTC | λ kameradInstanceUpdaterFunction |
| KameradInstanceRebooterRule | cron(0 8 ? * SAT *) — Saturdays 8AM UTC | λ kameradInstanceRebooterFunction |

### Event-Pattern Rules (no schedule)

| Rule | Purpose |
|------|---------|
| AEP-CDoDAssociationStatusUpdate | SSM association state changes |
| AEP-MaintenanceWindowExecutionStateChange | SSM maintenance window events |
| AEP-SsmChangeCalendarStateChange | SSM change calendar events |
| KameradPcap-prod-PcapRule | PCAP events → SQS PcapSQSQueue |
| DO-NOT-DELETE-GatedGarden-Audit-AWSLambda | GatedGarden compliance audit |
| DO-NOT-DELETE-GatedGarden-Audit-CodeArtifact | GatedGarden compliance audit |
| DO-NOT-DELETE-GatedGarden-Audit-CodeBuild | GatedGarden compliance audit |
| DO-NOT-DELETE-GatedGarden-Audit-CodeDeploy | GatedGarden compliance audit |
| DO-NOT-DELETE-GatedGarden-Audit-ECS | GatedGarden compliance audit |

## Summary

- **High-frequency**: Reaper (1min), PermissionSync (5min), SplunkLicenseCheck (15min)
- **Periodic data refresh**: 5 ResourceLookup lambdas every 6 hours
- **Maintenance**: Daily instance updates, weekly Saturday reboots
- **Event-driven**: PCAP capture pipeline (EventBridge → SQS → processor), SSM state tracking
- **Infrastructure**: 2 Step Functions for stack cleanup, CFN monitoring via SNS
