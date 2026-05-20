> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec KPIs & Core Metrics — Complete Findings

**Date Extracted:** 2026-05-20  
**Primary Owner:** aws-secops-cloudsec (POSIX)  
**Last Modified By:** enlinnev  
**Source:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/

---

## 1. CloudSec KPI V2 (New — Active)

**Page:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSec_KPI_V2  
**Dashboard:** QuickSight Dashboard `5ed8eaee-4658-4124-b42f-3c1de2d44098`  
**Account:** 391375027873 | **Region:** eu-west-1  
**Last Modified:** ~9 months ago by enlinnev  

**Note:** The KPI V2 page is a QuickSight embed only — no textual metric definitions are stored on the wiki page itself. The dashboard contains the actual KPI visualizations.

---

## 2. CloudSec KPI V1 (Deprecated Path)

**Page:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/KPI/  
**Dashboard:** QuickSight Dashboard `a61ea391-b42d-4eb2-9919-07b1af6b4fef`  
**Account:** 391375027873 | **Region:** eu-west-1  
**Last Modified:** ~1 year ago by enlinnev  
**Status:** On deprecation path — being replaced by KPI V2

---

## 3. MBR Core Metrics (Detailed)

**Page:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics  
**Last Modified:** ~3 years ago by enlinnev  
**Status:** To Be Deprecated (replaced by newer dashboards)

### Metric: Figure B-1 — Daily Oncall Report Statistical Analysis by Site/Shift

- **Dashboard:** `mbr_oncall_issues_V1` (ID: `11633066-c284-436f-af70-2fbe685f474a`)
- **Dataset:** `dataset_cloudsec_oncall_historic_analysis_V3`
- **Description:** Statistical analysis of oncall issue volumes over a defined period (default: last 13 months, configurable).
- **Key Details:**
  - Issues exist in states: CSE, Embargo, Incident Response, New, Ongoing, Other, Pending_Date, Pending_Escalation, Researcher (IR states) AND Embargo IM, Ongoing IM, Pending Date IM, Pending Escalation IM, Researcher IM (IM states)
  - **IR states** = total issues investigated by IR team (L4-L6 Security Engineers)
  - **IM states** = total issues worked towards remediation by IM team (L4 Security Analysts)
  - Smaller sites (SYD, DUB) have L4/L5 Security Engineers rotating in/out of IM function
  - Priority levels: P1, P2, P3 (New state gets highest priority; P1 > P2 > P3)
  - **Hard limit:** Sauron V3 has a hard limit of **550 oncall issues**
  - Duration on-call determined by complexity, priority, and source

### Metric: Figure A-1 — Monthly Issues by Source

- **Dashboard:** `mbr_new_issues_by_source_historic_analysis_V1` (ID: `1b1ce8c5-87b3-4edd-ac7a-a87f1eb837f2`)
- **Dataset:** `dataset_all_issues_gcfc_summary_v1`
- **Description:** Statistical analysis of issue source volumes over time (default: 13 months, configurable).
- **Key Details:**
  - Filterable by Site or Issue Owner
  - Provides summaries: total issues, total engineers, good closure candidates vs not
  - **OCAS issues:** generally short-lived, avg ~half a day on-call
  - **AppSec Findings, Internal Reports, Support Escalations:** avg 8-10 days on-call
  - Precursor metric for explaining oncall volume fluctuations

### Metric: Figure B-2 — Monthly TOS Calls by Site

- **Dashboard:** `mbr_toscall_historical_analysis_V1` (ID: `d2a99cdc-9156-4925-9fe3-a177c8f816f8`)
- **Dataset:** `dataset_cloudsec_toscall_summary_v1`
- **Description:** Statistical analysis of TOS (Technical Operational Support) calls by Site.
- **Confidence:** LOW — measures references to "TOS call" in oncall activity; not all TOS calls are recorded.
- **Note:** Efforts underway to improve recording via new metadata.

### Metric: Figure B-3 — Monthly TOS Calls by Initial Site / Escalation Volume

- **Dashboard:** Same as B-2 (`mbr_toscall_historical_analysis_V1`)
- **Dataset:** `dataset_cloudsec_toscall_summary_v1`

### Metric: Figure E-1 — Monthly Dropped Issues by Site

- **Dashboard:** `mbr_dropped_issues_V1` (ID: `7435fdab-e437-43ca-91ca-d8d965077e83`)
- **Dataset:** `dataset_cloudsec_oncall_historic_analysis_V3`
- **Description:** Statistical analysis of issues dropped from oncall by Site (default: 13 months).
- **Note:** Only shows issues dropped FROM oncall, not total dropped issues within the Site.

### Metric: Figure F-1 — Total Issues Closed by Closure Date and Site

- **Dashboard:** `mbr_issues_closed_by_site_V1` (ID: `0e6cf5c4-ad68-49e3-8c7f-e7580f449936`)
- **Dataset:** `dataset_all_issues_gcfc_summary_v1`
- **Description:** Statistical analysis of issues closed by Site over time (default: 13 months).

### Metric: Figure C-1 — SEV3to5 GNC Initial Response Time (Min)

- **Dashboard:** `mbr_response_time_sev3to5_issues_V1` (ID: `f88be725-70eb-4fb2-ae5b-ad5322c312fc`)
- **Dataset:** `dataset_sev3to5_queue_latest_v1`
- **Description:** Average initial response time to SEV3-5 issues.
- **Formula:** Time from issue creation → first human response
- **SLA/Target:** **1440 minutes (24 hours)**

### Metric: Figure C-2 — SEV3to5 Monthly Volume

- **Dashboard:** Same as C-1
- **Dataset:** `dataset_sev3to5_queue_latest_v1`
- **Description:** Monthly SEV3-5 issue volumes over time.

### Metric: Figure BD-1 — Daily Average Oncall Issues by Oncall Function by Month

- **Dashboard:** `mbr_ir_im_distribution_statistical_analysis_V1` (ID: `e5897d6f-4148-4bfa-b4f9-c8343875fcad`)
- **Dataset:** `dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1`
- **Description:** Historical analysis of daily average oncall volumes by function (IR/IM). Also provides daily average New/Dropped volumes by month.
- **Note:** Does NOT provide total dropped volume — only average daily issues entering dropped state per month.

---

## 4. WBR Metrics (Engineer View)

**Page:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRMetrics  
**Dashboard:** QuickSight Dashboard `4fd7c051-619d-4bd9-8f4b-5e034e56ae8b`  
**Account:** 391375027873 | **Region:** eu-west-1  
**Last Modified:** ~2 years ago by enlinnev  

**Note:** QuickSight embed only — no textual definitions on wiki page.

---

## 5. WBR Site Lead Metrics (Managers Only)

**Page:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRSLMetrics/  
**Status:** 403 Forbidden — access restricted to managers only (aws-secops-cloudsec group)  
**Note:** Could not retrieve content due to permission restrictions.

---

## Incident Response Lifecycle (Context for Metrics)

CloudSec tracks metrics across a structured lifecycle:

### Lifecycle Stages

| Stage | Description | Key Metric Focus |
|-------|-------------|-----------------|
| **New** | Initial issue intake (single shift) | Time in New state |
| **Triage** | Issue verification and assessment | Triage accuracy, time to triage |
| **Scoping** | Impact analysis, TOS calls | Scope completeness, TOS call volume |
| **Mitigation** | Containment (TTM demarcation point) | **Time To Mitigation (TTM)** |
| **Eradication** | Permanent resolution | Fix deployment time |
| **Remediation** | Verification and action items | Action item completion rate |
| **Closed** | Incident resolution complete | **Mean Time To Close (MTTC)** |

### Special States

| State | Description | Key Metrics |
|-------|-------------|-------------|
| **Dropped** | Moves from on-call to Single Threaded Owner (STO) model | Mean time to drop, time in dropped state |
| **Pending Date** | Awaiting external factors (service team responses, maintenance windows) | Time in pending state |

### Key SLAs and Targets Identified

| Metric | Target/SLA | Notes |
|--------|-----------|-------|
| SEV3-5 Initial Response Time | **1440 min (24h)** | Time from creation to first human response |
| Sauron V3 Oncall Hard Limit | **550 issues** | System capacity constraint |
| OCAS Issues Avg Time On-Call | **~0.5 days** | Short-lived issues |
| AppSec/Internal/Support Issues Avg Time On-Call | **8-10 days** | Complex issues |

---

## Dashboard & Metrics Catalog (Full Index)

### Core MBR Metrics Pages
1. CloudSec KPI's V2 (New) — Active
2. CloudSec KPI's V1 — On deprecation path
3. CloudSec P0 (MBR/QBR) Metrics
4. AI Pathologies (WBR)
5. WBR Metrics (Engineer View)
6. Finance - Business Overview/Impact Metrics
7. MBR Metrics (Old) — To Be Deprecated
8. WBR Site Lead Metrics (Managers Only)
9. Oncall Statistics/Prioritization
10. Escalation Origins and Destinations
11. Cloud Security Response Cost Calculations
12. Builder Engagement

### Dashboard Catalog (Operational)
1. MBR Core Metrics (To Be Deprecated)
2. SEV2/SEV3 Issue Backlog
3. SEV3 Queue
4. SEV2/SEV3 Queue MTTR/MTTC — Historical analysis of Mean Time To Respond/Close
5. Action Item Overview
6. SEV2 Issue Source Analysis — Volume by source, avg time to drop/close per source
7. SEV2 New/Closure Rate Analysis
8. Oncall Issues Worked / Active Engineer Analysis — Daily avg distinct issues touched, avg issues per engineer per day
9. Oncall Statistics — Updated hourly, highlights stale issues for re-prioritization
10. WSM Issue Statistical Analysis
11. Oncall / Dropped / New - Statistical Analysis
12. SEV2 Issue Source Trending Analysis - MLOPS
13. AppSec Handoffs
14. CloudSec Runbook Overview
15. CSE Ticket Analysis
16. Custom Team Attributes (Log Dives)
17. Grima Incoming Channel Tagging Analysis
18. Confirmed Actor Access Events (CAEs)
19. Log Dives
20. Saurons with Unaddressed Ticket Updates
21. Drop and Close Rates
22. Regulatory Regime Dashboard
23. Issue Escalation Origins
24. CloudSec Capacity/Demand - Finance Overviews
25. Related Item Overview

### In Development
1. Manual to Automated Issue Resolution V1

---

## Dataset Catalog

| Dataset | Used By |
|---------|---------|
| `dataset_cloudsec_oncall_historic_analysis_V3` | Figures B-1, E-1 |
| `dataset_all_issues_gcfc_summary_v1` | Figures A-1, F-1 |
| `dataset_cloudsec_toscall_summary_v1` | Figures B-2, B-3 |
| `dataset_sev3to5_queue_latest_v1` | Figures C-1, C-2 |
| `dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1` | Figure BD-1 |
| `dataset_cloudsec_ai_analysis_V1` | Action Item analysis |
| `analysis_cloudsec_source_trend_V1` | Source trending |
| `dataset_cloudsec_newclosed_issue_trend_V1` | New/Closed trends |

---

## Infrastructure & Tooling

- **QuickSight Account:** 391375027873
- **Region:** eu-west-1
- **Data Source:** Sauron Data Warehouse (Redshift)
- **Access:** Request via AWS/IT Security - OpRes/TPMHelper ticket (Account=391375027873, Role=QuickSight-Author)
- **Query Tool:** DataGrip (JetBrains License Server)
- **Key Contacts:** shkadati@, enlinnev@

---

## Metrics by Lifecycle Category

### A. Issue Source / Issue Origin
- Figure A-1: Monthly Issues by Source

### B. SEV2 / Incident Response (IR) / On-call
- Figure B-1: Daily Oncall Report Statistical Analysis by Site/Shift
- Figure B-2: Monthly TOS Calls by Site
- Figure B-3: Monthly TOS Calls by Initial Site / Escalation Volume
- Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month

### C. SEV 3-5 Queue (STO)
- Figure C-1: SEV3to5 GNC Initial Response Time (Min) — **SLA: 24h**
- Figure C-2: SEV3to5 Monthly Volume

### D. Incident Management (IM) / On-call
- Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month (shared with B)

### E. Dropped (STO)
- Figure E-1: Monthly Dropped Issues by Site

### F. Closure
- Figure F-1: Total Issues Closed by Closure Date and Site
