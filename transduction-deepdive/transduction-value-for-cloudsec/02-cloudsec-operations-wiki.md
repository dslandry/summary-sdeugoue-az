> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec Operations Wiki - Deep Dive Findings

**Source:** AWS IT Security / Operations / CloudSec Wiki
**Primary Owner:** aws-secops-cloudsec (POSIX)
**Date Collected:** 2026-05-20

---

## 1. CloudSec Main Page (EXISTS)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/
**Last Modified:** ~2 years ago by bsf

### Mission
AWS CloudSec exists to ensure customers of AWS receive the most secure services at all times. For all classes of security issues, CloudSec Dives Deep to fully understand the risk, provides security expertise to define a Customer Obsessed end-state, and partners with service teams to establish a well-defined path forward to resolution. For well understood classes of security issues, CloudSec reinforces ownership of AWS service teams to mitigate and remediate issues, while remaining closely engaged to assist when ambiguity is encountered. We scale our response capability with the AWS business by maturing emergent classes of issues into well understood ones, and by mechanistically holding the AWS security bar in all our engagements.

### Vision
To ensure that our organization can respond effectively and confidently to any issue that threatens the integrity or confidentiality of our products, services, and or customers. Our teams strive towards a culture of ownership and bias for action for security and risk management. We are a team that views every issue as an opportunity for improvement, growth, and learning.

### Tenets
1. Responsible for maintaining trust through comprehensively assessing risk and impact, and aggressively driving mitigation/remediation of security issues impacting AWS services. Scope is "security of the cloud" side of shared responsibility model.
2. Ensure clarity from ambiguity. Clinically determine and account for risk and impact. Document analysis and actions. Identify systemic root causes.
3. Provide right visibility and clear reporting to senior leadership on most important security issues within AWS.
4. Escalate appropriately yet aggressively. Advocate for customers in all security engagements. Mechanistically ensure security issues are managed at appropriate severity and pace.
5. Highly engaged customers of supporting platforms/tooling teams. Speak with one voice when requesting features. Seek flexible and extensible platforms.
6. Continuously assess response capabilities, tooling, and processes to adapt to changing security landscape.
7. When faced with superficially handling more vs comprehensively handling fewer, choose to dive deep. Escalate and ask for help when unable to deeply dig into each issue.
8. Default owner of security issues of the AWS cloud. Work with senior leadership to align issue ownership to best-able teams.
9. Provide data and insights from response work to drive proactive, preventive and detective mechanisms to shift security left.

### Key Links
- Risk Assessment: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/RiskAssessment/
- New Hire Orientation: https://w.amazon.com/bin/view/AWS_IT_Security/NewHireOrientation/SecOps_Onboarding
- Wiki Meta/Editing: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/WikiMeta
- Legacy Links: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Docs/Legacy_Links
- GitFarm Package: https://code.amazon.com/packages/AWSSEC_CloudIR_Wiki/trees/mainline

---

## 2. Metrics/Definitions Page (404 - DOES NOT EXIST)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Definitions/

---

## 3. Metrics/SLA Page (404 - DOES NOT EXIST)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SLA/

---

## 4. Metrics/Dashboards Page (404 - DOES NOT EXIST)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Dashboards/
**Note:** Dashboard catalog is embedded in the main Metrics Home page instead.

---

## 5. Oncall Page (EXISTS)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Oncall/
**Last Modified:** 7 months ago by jnt

### Oncall Rotation Structure

| Role | Primary | Secondary | Escalation |
|------|---------|-----------|------------|
| CloudSec | aws-itsec-primary | aws-itsec-secondary | aws-itsec-escalation |
| CorpSec | aws-corpsec-response-primary | - | - |
| InfraSec-Ops | infrasec-ops | - | - |
| ACTI (ATIG) | acti-primary | - | - |
| US Restricted Regions | aws-itsec-dca-primary | - | GCS-Escalation |
| AppSec | aws-itsec-appsec-primary | aws-itsec-appsec-secondary | aws-itsec-appsec-escalation |
| OpRes | aws-ord-primary | aws-opres-emea-sde | aws-ord-secondary |
| SecDevOps | aws-secdevops | - | - |

**Owner:** spmora@

---

## 6. Triage Page (404 - DOES NOT EXIST)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Triage/
**Note:** Triage process is defined within the Metrics Home lifecycle definitions.

---

## 7. Processes Page (404 - DOES NOT EXIST)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Processes/

---

## 8. Metrics Home Page (EXISTS - COMPREHENSIVE)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/
**Last Modified:** 8 days ago by enlinnev

### Metrics Framework Approach
The CloudSec Metrics framework delivers actionable insights into incident management performance:
- **Tracks performance** across all stages of incident response lifecycle
- **Identifies bottlenecks** and opportunities for process improvement
- **Establishes baselines** to detect deviations requiring action
- **Evolves continuously** as processes mature and organizational needs change

### Incident Response Lifecycle Stage Definitions

#### New: Initial Issue Intake
- **Entry:** Issues newly reported via ticket, portal, or automation workflow
- **Activities:** Capture essential information from requestor/automated process (reference materials, context, initial summary)
- **Exit:** Inbound ticket contains actionable info (affected services, impacted resources, preliminary impact assessment, clear issue summary)
- **Duration:** Persists for a single shift

#### Triage: Issue Verification and Assessment
- **Entry:** Required details (documentation, PoC) available with preliminary data for investigation
- **Activities:** Reproduce issue, assess severity and risks, determine initial response steps
- **Exit:** Issue confirmed and documented, initial risk/impact statements updated, next steps identified

#### Scoping: Impact Analysis and Resource Identification
- **Entry:** Issue verified and triaged, service team identified, log analysis feasibility confirmed
- **Activities:** Determine impact across AWS partitions/regions, assess exposure levels, evaluate external customer impact, establish log dive requirements. Includes TOS calls with service teams.
- **Exit:** Comprehensive understanding of scope (prerequisites, exposure levels, IoCs, external impact assessment)

#### Mitigation: Containment and Risk Reduction (TTM Demarcation Point)
- **Entry:** Issue verified, triaged, and scoped with log analysis underway
- **Activities:** Implement immediate measures to limit impact, begin fix deployment, establish owners for action items, review log analysis, P&C updates
- **Exit:** Issue mitigated, systems isolated, or unauthorized access removed. Eradication plan identified, owners established with ECDs.

#### Eradication: Permanent Resolution Implementation
- **Entry:** Issue contained and immediate risks mitigated
- **Activities:** Develop/implement permanent fixes, complete log analysis, update summaries, eradicate impacted resources, sanitize logs, legal/leadership updates, rebuild infrastructure
- **Exit:** Fix created and deployment initiated, log analysis completed, VoF completed

#### Remediation: Verification and Action Item Resolution
- **Entry:** Fix deployment completed, log analysis finished, customer impact identified, communications plan established
- **Activities:** Address all action items, complete communications/documentation, conduct retrospective/COE, obtain fix confirmation from AppSec/VAPT
- **Exit:** Fix deployed and verified, all action items in Sauron completed or have acceptable ECD

#### Closed: Incident Resolution
- All items closed and completed. Associated inbound/outbound tickets updated and resolved.

### Special States

#### Dropped State
- Transitions from on-call rotation to Single Threaded Owner (STO) model
- Assigned engineer becomes sole owner responsible for driving to Remediation and Closed
- Issues removed from on-call rotation but remain open and active
- Historically a source of hygiene challenges
- Mean time to drop and time in dropped state are critical metrics
- Will eventually transition to an attribute rather than a distinct state

#### Pending Date State
- Temporary holding state for issues awaiting external factors
- Captures issues waiting on service team responses, scheduled maintenance windows, or external dependencies
- Prevents issues from appearing stagnant when progress depends on external timelines

### Core Metrics (MBR) Pages
1. **CloudSec KPI's V2 (New):** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSec_KPI_V2
2. **CloudSec KPI's V1:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/KPI/ (deprecation path)
3. **CloudSec P0 (MBR/QBR) Metrics:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSecPZero
4. **AI Pathologies (WBR):** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/AI_Pathologies
5. **WBR Metrics (Engineer View):** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRMetrics
6. **Finance - Business Overview/Impact Metrics:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/FinanceOverviewBrief
7. **MBR Metrics (Old):** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics
8. **WBR Site Lead Metrics (Managers Only):** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRSLMetrics/
9. **Oncall Statistics/Prioritization:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Oncall_Statistics_Prioritization/
10. **Escalation Origins and Destinations:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/IssueOriginsEscalationDestinations
11. **Cloud Security Response Cost Calculations:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudResponseIssueCost
12. **Builder Engagement:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/BuilderEngagement

**In Development:**
- Manual to Automated Issue Resolution V1: https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/HumanToAutomatedIssueResolution

### Dashboard Catalog (25 Dashboards)
1. MBR Core Metrics - core metrics used in monthly MBR
2. SEV2/SEV3 Issue Backlog - visibility on issue backlog in Sauron
3. SEV3 Queue - visibility on SEV3 queue within t.corp/sim
4. SEV2/SEV3 Queue MTTR/MTTC - historical analysis of MTTD and MTTC
5. Action Item Overview - state of action items
6. SEV2 Issue Source Analysis - volume by issue source by month, avg time to drop/close
7. SEV2 New/Closure Rate Analysis - new issues vs closures per month
8. Oncall Issues Worked / Active Engineer Analysis - daily avg distinct issues touched
9. Oncall Statistics - daily on call issues, updated hourly, highlights stale issues
10. WSM Issue Statistical Analysis - issues reviewed for WSM
11. Oncall / Dropped / New - Statistical Analysis - trends
12. SEV2 Issue Source Trending Analysis - MLOPS - ML prioritization
13. MLOPS Use Case - SMGS - Wrong Team Redirect
14. AppSec Handoffs - status of AppSec handoffs
15. CloudSec Runbook Overview - list of runbooks and last update dates
16. CSE Ticket Analysis - tickets cut to CloudSec CSE team
17. Custom Team Attributes - CTAs, specifically Log Dives
18. Grima Incoming Channel Tagging Analysis
19. Confirmed Actor Access Events (CAEs)
20. Log Dives
21. Saurons with Unaddressed Ticket Updates
22. Drop and Close Rates
23. Regulatory Regime Dashboard
24. Issue Escalation Origins
25. CloudSec Capacity/Demand - Finance Overviews
26. Related Item Overview

### General Metrics Catalog by Lifecycle State
- **A. Issue Source/Origin:** Figure A-1: Monthly Issues by Source
- **B. SEV2/IR/Oncall:**
  - Figure B-1: Daily Oncall Report Statistical Analysis by Site/Shift
  - Figure B-2: Monthly TOS Calls by Site
  - Figure B-3: Monthly TOS Calls by Initial Site / Escalation Volume
  - Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month
- **C. SEV 3-5 Queue (STO):**
  - Figure C-1: SEV3to5 GNC Initial Response Time (Min)
  - Figure C-2: SEV3to5 Monthly Volume
- **D. Incident Management (IM)/Oncall:**
  - Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month
- **E. Dropped (STO):**
  - Figure E-1: Monthly Dropped Issues by Site
- **F. Closure:**
  - Figure F-1: Total Issues Closed by Closure Date and Site

### Tooling & Data Infrastructure
- **Data Warehouse:** Sauron Data Warehouse (Redshift)
  - Guide: https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse
  - Table/View Glossary: https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse/Glossary/
  - ERD: https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse/ERD/
- **Visualization:** Amazon QuickSight (Account: 391375027873, Role: QuickSight-Author)
  - Access: Cut ticket to AWS / IT Security - OpRes / TPMHelper
- **Query Tool:** DataGrip (JetBrains License Server)
- **Key Contacts:** shkadati@ or enlinnev@ for questions

### QuickSight Dashboard IDs
- CloudSec KPI V2: dashboardId=5ed8eaee-4658-4124-b42f-3c1de2d44098 (eu-west-1)
- CloudSec P0 (MBR/QBR): dashboardId=99aa59e3-9988-4792-9917-9a834f8d3152 (eu-west-1)

---

## 9. Risk Assessment Page (EXISTS)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/RiskAssessment/
**Last Modified:** 1 year ago by costab

### 2022 Risk Assessment Overhaul

#### Goals for each on-call handoff (OCHO)
- Find correct judgment based on available facts
- Get the issue moving in the right direction, at the right pace, with the right owner
- Let your tickets stand on their own (critical for global company)

#### Core Principles
1. **If you are unsure if the issue reported is a Sev2 risk, it is Sev2 risk.**
2. Every issue is Sev2 risk until we determine otherwise. Facts, experience and solid judgement determines the risk; not the source.
3. "Would a reasonable, security-minded customer care?" If so, we care too.
4. Use the buddy system; when in doubt, escalate.
5. Security issues belong to us until we find a proper owner.
6. Lack of visibility is Sev2 risk. AWS Security expects implicated resource owners to provide all necessary information.
7. Think offensively - how quickly can you use this to create a Sev2 risk issue?
8. Absence of evidence is NOT evidence of absence.

#### Security Risk Assessment Questions (If YES to any = HIGH risk)
1. Is the issue caused by a failure or absence of an AWS security control?
2. Does the issue cause service impact to an AWS security control?
3. Does this issue negatively impact the reputation of AWS?
   - Customer obsession - Would a customer care if we left this unresolved?
   - If left unresolved, does the issue present additional risks?
4. Has confidential data been exposed, or is at risk of exposure, to an unauthorized party?
   - Confidential: Customer data, internal code repositories, proprietary AWS knowledge
   - Not confidential: AWS account IDs
5. Is this a security issue that requires legal consultation to resolve?
   - All issues requiring AWS to respond/communicate to a customer about security require legal consultation
6. Is an AWS service team pending AWS Security guidance to resolve an ongoing security incident?

**If still unsure, it is Sev2 risk.**

---

## 10. Datasets Page (EXISTS)
**URL:** https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/
**Last Modified:** 3 years ago by enlinnev

### Available Datasets (Sauron Data Warehouse - Redshift)

#### dataset_cloudsec_oncall_historic_analysis_V3
- **Description:** Statistical analysis of daily oncall volumes over time. Each state represented separately.
- **Refresh:** Hourly
- **Key Fields:** cloudsec_function, report_id, zone, nominal_date, oncall_state, num_issues, team
- **Source Tables:** cloud_sec.handoff_report_snapshot_metrics, cloud_sec.handoff_reports

#### dataset_all_issues_gcfc_summary_v1
- **Description:** Summary of current state of all issues (open/closed) with relationships to primary items, action items, and related items.
- **Refresh:** Hourly
- **Key Fields:** site, total_action_items, total_external/internal_action_items, sauron_primary_id, sev, sauron_owner, sauron_status, issue_oncall, issue_source, gcfc_status, im_candidate
- **Source Tables:** cloud_sec.saurons_latest, cloud_sec.tickets_latest, cloud_sec.action_items_latest

#### dataset_cloudsec_toscall_summary_v1
- **Description:** Visibility into TOS calls conducted across CloudSec. Searches for '% TOS %' phrase.
- **Refresh:** Hourly
- **Data Quality Note:** Low confidence due to inconsistent documentation standards
- **Source Tables:** cloud_sec.saurons_latest, cloud_sec.oncall_activity

#### dataset_sev3to5_queue_latest_v1
- **Description:** Initial response times on SEV3 issues. Calculates difference between creation and first human correspondence.
- **Refresh:** Hourly
- **Key Fields:** create_date, assignee, first_response, ticket_id, impact, response_min
- **Site Mapping (by hour UTC):** SYD (0-8), DUB (8-14), IAD (14-20), SEA (20-23)
- **Source Tables:** cloud_sec.ticket_logs_latest, cloud_sec.tickets_latest
- **Assigned Groups:** 'AWS Security Operations', 'AWS IT Security', 'AWS Security Operations Triage'

#### dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1
- **Description:** Summarized version with IR/IM function mapping for statistical analysis.
- **Refresh:** Hourly
- **Function Mapping:**
  - IR: CSE, Embargo, Incident Response, Ongoing, Other, Pending_Date, Pending_Escalation, Researcher
  - IM: Embargo IM, Ongoing IM, Pending Date IM, Pending_Escalation IM, Researcher IM, Pending Escalation IM
  - Dropped: Dropped
  - New: New

#### dataset_cloudsec_ai_analysis_V1
- **Description:** Comprehensive action item analysis with ECD tracking, validation status, age analysis.
- **Refresh:** Hourly
- **Key Fields:** All issue/action item metadata, ECD/EDD tracking, validation dates, age analysis buckets
- **ECD Change Threshold:** >= 4 changes = "Exceed Threshold"
- **Issue Age Buckets:** 0-30, 30-60, 60-90, 90-120, 120-365, >365 days
- **Source Tables:** cloud_sec.saurons_latest, cloud_sec.tickets_latest, cloud_sec.action_items_latest

#### dataset_cloudsec_source_trend_V1
- **Description:** Monthly trending analysis of issue sources with ranking, 3/6 month moving averages.
- **Refresh:** Hourly
- **Key Fields:** total_issues, source, month, percent_change, rank, mavg_3mon_source, mavg_6mon_source

#### dataset_cloudsec_newclosed_issue_trend_V1
- **Description:** Monthly trending of new inbound vs closed issues with moving averages and percentage change.
- **Refresh:** Hourly
- **Key Fields:** total_new_issues, total_closed_issues, month, percent_change_new/closed_issues, mavg_3mon/6mon

---

## Key Sauron Data Warehouse Tables Referenced
- `cloud_sec.saurons_latest` - Main issues table
- `cloud_sec.tickets_latest` - Tickets (t.corp/SIM)
- `cloud_sec.action_items_latest` - Action items
- `cloud_sec.handoff_report_snapshot_metrics` - Oncall handoff metrics
- `cloud_sec.handoff_reports` - Handoff reports
- `cloud_sec.oncall_activity` - Oncall activity logs
- `cloud_sec.ticket_logs_latest` - Ticket correspondence logs

---

## Pages That Do NOT Exist (404)
- Metrics/Definitions/ - Content is in Metrics Home lifecycle definitions
- Metrics/SLA/ - No dedicated SLA page found
- Metrics/Dashboards/ - Dashboard catalog is in Metrics Home
- Triage/ - Triage process defined in Metrics Home lifecycle
- Processes/ - No dedicated processes page
