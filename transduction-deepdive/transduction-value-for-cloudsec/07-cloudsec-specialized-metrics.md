> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec Specialized Metrics Pages

> Extracted: 2026-05-20
> Owner: aws-secops-cloudsec (POSIX)
> All dashboards hosted in QuickSight Account: 391375027873, Region: eu-west-1

## Summary

All 8 specialized metrics pages are thin wiki wrappers around embedded QuickSight dashboards. They contain no textual documentation beyond a "Go Back to Metrics Home" link. The actual metrics data lives entirely within the QuickSight dashboards (interactive, not scrapable as static content).

---

## 1. CloudSecurity P0 (MBR/QBR) Metrics

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSecPZero
- **Dashboard ID**: `99aa59e3-9988-4792-9917-9a834f8d3152`
- **Last Modified**: ~5 months ago by `enlinnev`
- **Purpose**: P-Zero metrics for Monthly/Quarterly Business Reviews
- **Content**: QuickSight embed only

## 2. Issue Escalation Origins and Destinations

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/IssueOriginsEscalationDestinations
- **Dashboard ID**: `7abfa253-806a-4bb5-9a0e-c122df4fb9e0`
- **Last Modified**: ~3 months ago by `enlinnev`
- **Purpose**: Tracks where security issues originate and where they get escalated to
- **Content**: QuickSight embed only

## 3. Cloud Response - Issue Cost Analysis

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudResponseIssueCost
- **Dashboard ID**: `ea219960-5fbf-4be8-95d3-2c24400fe2e3`
- **Last Modified**: ~2 months ago by `enlinnev`
- **Purpose**: Analyzes the cost (effort/time/resources) of cloud security issue response
- **Content**: QuickSight embed only

## 4. Builder Engagement - Timely Response

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/BuilderEngagement
- **Dashboard ID**: `59de502e-86ea-48f1-acbc-9943c74c19d5`
- **Last Modified**: ~8 days ago by `enlinnev` (most recently updated)
- **Purpose**: Measures how quickly builders/service teams respond to security issues
- **Content**: QuickSight embed only

## 5. CloudSec Runbooks

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Runbooks/
- **Dashboard ID**: `6f7eef04-079f-4b30-917b-7ac6269029c0`
- **Last Modified**: ~2 years ago by `enlinnev`
- **Purpose**: Metrics related to runbook usage/execution within CloudSec operations
- **Content**: QuickSight embed only

## 6. Custom Team Attributes Stats

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CustomTeamAttributes
- **Dashboard ID**: `8b0cdb0b-fb54-4aba-b751-dcbb0ea521ef`
- **Last Modified**: ~2 years ago by `shkadati`
- **Purpose**: Statistics on custom team attributes (team-level metadata/tagging)
- **Content**: QuickSight embed only

## 7. CAE Dashboard

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CAE_Dashboard/
- **Dashboard ID**: `b79e6b9b-2988-466b-a834-28ae1e96e604`
- **Last Modified**: ~1 year ago by `rvt`
- **Purpose**: CAE (Cloud Automation Engine / Cloud Assessment Engine) metrics dashboard
- **Content**: QuickSight embed only (no back-link to Metrics Home)

## 8. Log Dive Metrics

- **URL**: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/LogDive_Dashboard/
- **Dashboard ID**: `16907bda-ff65-4da9-a26e-e216b299ccfb`
- **Last Modified**: ~1 year ago by `awww`
- **Purpose**: Metrics for the LogDive tool/capability (log analysis for security investigations)
- **Content**: QuickSight embed only (no back-link to Metrics Home)

---

## Key Observations

1. **All pages are QuickSight embeds** — no static textual metrics content exists on the wiki pages themselves
2. **Single AWS account** — all dashboards live in account `391375027873` (eu-west-1)
3. **Primary maintainer**: `enlinnev` maintains 6 of 8 dashboards
4. **Activity levels vary**: Builder Engagement is actively maintained (8 days ago); Runbooks and Custom Team Attributes haven't been updated in ~2 years
5. **Metrics categories covered**:
   - Executive reporting (P0/MBR/QBR)
   - Issue flow tracking (origins/escalations)
   - Cost analysis (issue response cost)
   - Builder responsiveness (engagement/timely response)
   - Operational tooling (runbooks, LogDive)
   - Team metadata (custom attributes)
   - Automation (CAE)

## QuickSight Dashboard ID Reference Table

| Dashboard | ID |
|-----------|-----|
| P0 MBR/QBR | 99aa59e3-9988-4792-9917-9a834f8d3152 |
| Issue Origins/Escalations | 7abfa253-806a-4bb5-9a0e-c122df4fb9e0 |
| Issue Cost Analysis | ea219960-5fbf-4be8-95d3-2c24400fe2e3 |
| Builder Engagement | 59de502e-86ea-48f1-acbc-9943c74c19d5 |
| Runbooks | 6f7eef04-079f-4b30-917b-7ac6269029c0 |
| Custom Team Attributes | 8b0cdb0b-fb54-4aba-b751-dcbb0ea521ef |
| CAE Dashboard | b79e6b9b-2988-466b-a834-28ae1e96e604 |
| LogDive | 16907bda-ff65-4da9-a26e-e216b299ccfb |
