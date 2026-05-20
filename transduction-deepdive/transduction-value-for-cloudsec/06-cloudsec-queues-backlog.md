> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec Queues & Backlog Metrics — Deep Dive Findings

**Date:** 2026-05-20  
**Sources:** CloudSec Metrics Wiki (w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/)  
**Owner:** aws-secops-cloudsec (POSIX)

---

## 1. Dashboard Inventory (Requested Pages)

All 6 requested pages contain **embedded QuickSight dashboards** (no static textual data). The actual metrics are rendered dynamically from the Sauron Data Warehouse via QuickSight (Account: 391375027873, Region: eu-west-1).

| # | Page Title | Dashboard ID | Description |
|---|-----------|-------------|-------------|
| 1 | Security Issue Backlog (SEV2) | `70fe2a3f-cad4-4f0e-b4c4-0208d5331e27` | All issues in SEV2/SEV3 backlog in Sauron |
| 2 | SEV 3 T.Corp Queue | `3127eb44-d08d-4d46-a2ef-4bc250a48de1` | All issues in SEV3 queue within t.corp/SIM |
| 3 | SEV2/SEV3 Queue (Saurons) MTTR and MTTC | `f5ca8e1f-f5cd-458a-9500-a5037f9124dc` | Historical analysis of MTTD and MTTC for SEV2/SEV3 |
| 4 | SEV2 Issue New/Closed Rate Analysis by Month | `d314d41a-70e9-4344-baee-22ea65cd9684` | New issues vs closures per month |
| 5 | Drop and Close Rates | `8a34e471-0c09-4c73-bf5b-9986fa207a08` | Drop and close rate trends |
| 6 | Oncall / Dropped / New - Statistical Analysis | `e520b1bb-fbac-4c1b-8b41-620514cb58b9` | Oncall, new, and dropped issue trends |

---

## 2. Queue Definitions (from Metrics Home)

### 2.1 Incident Response Lifecycle States

CloudSec manages issues through a structured lifecycle:

1. **New** — Initial issue intake (persists for a single shift)
2. **Triage** — Issue verification and assessment
3. **Scoping** — Impact analysis and resource identification
4. **Mitigation** — Containment and risk reduction (TTM demarcation point)
5. **Eradication** — Permanent resolution implementation
6. **Remediation** — Verification and action item resolution
7. **Closed** — Incident resolution complete

### 2.2 Special States

#### Dropped State
- Issue transitions from **on-call rotation** to **Single Threaded Owner (STO)** model
- Assigned engineer becomes sole owner driving issue to Remediation/Closed
- Removed from on-call rotation but remains open and active
- Occurs when drop criteria defined in the IR function are met (normally before closure)
- **Key risk:** Engineers prioritize on-call issues over dropped items → hygiene challenges
- **Critical metrics:** Mean time to drop, time in dropped state (prevent context loss)
- Future: Will transition to an attribute rather than a distinct state

#### Pending Date State
- Temporary holding state for issues awaiting external factors
- Captures issues waiting on: service team responses, scheduled maintenance windows, external dependencies
- Prevents issues from appearing stagnant when blocked externally

### 2.3 Oncall States (IR vs IM)

**IR States** (L4-L6 Security Engineers):
- CSE, Embargo, Incident Response, New, Ongoing, Other, Pending_Date, Pending_Escalation, Researcher

**IM States** (L4 Security Analysts):
- Embargo IM, Ongoing IM, Pending Date IM, Pending Escalation IM, Researcher IM

**Sauron V3 hard limit:** 550 oncall issues

---

## 3. SLA Targets

| Metric | SLA/Target | Notes |
|--------|-----------|-------|
| SEV3-5 Initial Response Time | **1440 min (24 hours)** | Time from issue creation to first human response |
| New state duration | **Single shift** | Issues must be assessed within one shift |
| Oncall prioritization | P1 > P2 > P3 | New issues get highest priority regardless |

---

## 4. Key Metrics Tracked

### 4.1 MTTD / MTTC (Dashboard #3)
- **MTTD** — Mean Time To Detect (for SEV2/SEV3 Sauron issues)
- **MTTC** — Mean Time To Close (for SEV2/SEV3 Sauron issues)
- Historical analysis available via QuickSight

### 4.2 New/Closure Rate (Dashboard #4)
- Monthly comparison of new issues created vs issues closed
- Used to assess whether backlog is growing or shrinking
- Tracked per site

### 4.3 Drop and Close Rates (Dashboard #5)
- Rate at which issues are dropped from oncall
- Rate at which issues are closed
- Trend analysis over time

### 4.4 Oncall / Dropped / New Statistical Analysis (Dashboard #6)
- Daily average oncall issues by function (IR/IM) by month
- Daily average new/dropped volumes by month
- Does NOT show total dropped volume — only average daily issues entering dropped state

### 4.5 Backlog (Dashboard #1)
- All issues in SEV2/SEV3 backlog in Sauron
- Visibility across all lifecycle states

### 4.6 SEV3 Queue (Dashboard #2)
- All SEV3 issues in t.corp/SIM queue
- Separate from Sauron-tracked SEV2 issues

---

## 5. Issue Source Impact on Queue Duration

| Source Type | Avg Time Oncall | Complexity |
|-------------|----------------|------------|
| OCAS | ~0.5 days | Low |
| AppSec Findings | 8-10 days | High |
| Internal Reports | 8-10 days | High |
| Support Escalations | 8-10 days | High |

**Implication:** Significant increase in high-complexity sources directly impacts oncall volumes since these issues stay oncall longer.

---

## 6. MBR Core Metrics Catalog (by Lifecycle State)

| Category | Metric | Description |
|----------|--------|-------------|
| A. Issue Source | Figure A-1: Monthly Issues by Source | Volume by source over 13 months |
| B. SEV2/IR/Oncall | Figure B-1: Daily Oncall Report Statistical Analysis by Site/Shift | Oncall issue volumes |
| B. SEV2/IR/Oncall | Figure B-2: Monthly TOS Calls by Site | Technical Operational Support calls |
| B. SEV2/IR/Oncall | Figure B-3: Monthly TOS Calls by Initial Site / Escalation Volume | Escalation patterns |
| C. SEV3-5 Queue (STO) | Figure C-1: SEV3to5 GNC Initial Response Time (Min) | Response time vs 24h SLA |
| C. SEV3-5 Queue (STO) | Figure C-2: SEV3to5 Monthly Volume | Queue volume trends |
| D. Incident Management | Figure BD-1: Daily Average Oncall Issues by Function by Month | IR vs IM distribution |
| E. Dropped (STO) | Figure E-1: Monthly Dropped Issues by Site | Drop rate by site |
| F. Closure | Figure F-1: Total Issues Closed by Closure Date and Site | Closure rate by site |

---

## 7. Data Infrastructure

- **Data Warehouse:** Sauron Data Warehouse (Redshift)
- **Visualization:** Amazon QuickSight (Account: 391375027873, eu-west-1)
- **Key Datasets:**
  - `dataset_cloudsec_oncall_historic_analysis_V3` — oncall volumes, dropped issues
  - `dataset_all_issues_gcfc_summary_v1` — issue sources, closures
  - `dataset_cloudsec_toscall_summary_v1` — TOS call data
  - `dataset_sev3to5_queue_latest_v1` — SEV3-5 queue and response times
  - `dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1` — IR/IM distribution
  - `dataset_cloudsec_newclosed_issue_trend_V1` — new/closed trends

---

## 8. Limitations & Notes

1. **All dashboards are dynamic** — actual numeric values (current backlog size, current MTTC, etc.) are only visible within the QuickSight dashboards and cannot be scraped from wiki source
2. **TOS call data has low confidence** — depends on engineers recording "TOS call" in activity logs
3. **Dropped state metrics are critical** — mean time to drop and time in dropped state prevent engineers from losing context
4. **No explicit numeric SLA targets found** for MTTD/MTTC beyond the 24h initial response for SEV3-5
5. **QuickSight access required** — Account=391375027873, Role=QuickSight-Author (request via AWS/IT Security - OpRes/TPMHelper)

---

## 9. Related Pages for Further Investigation

- [CloudSec KPI V2](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSec_KPI_V2) — Latest KPI dashboard
- [CloudSec P0 (MBR/QBR)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSecPZero) — P0 metrics
- [AI Pathologies (WBR)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/AI_Pathologies) — Action item pathologies
- [Sauron Data Warehouse](https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse) — Direct data access
- [Data Warehouse ERD](https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse/ERD/) — Schema diagrams
