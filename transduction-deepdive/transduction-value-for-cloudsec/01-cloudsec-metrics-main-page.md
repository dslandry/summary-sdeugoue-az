> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec Metrics Home - Full Page Content

**Primary Owner:** aws-secops-cloudsec (POSIX)
**Last Modified:** ~8 days ago by enlinnev

---

## Welcome to the Cloud Response - Metrics wiki!

*"You can't manage what you don't measure." - Peter Drucker*

This page provides comprehensive resources for understanding and measuring our incident response lifecycle. We track performance across each phase of our incident management process to ensure CloudSec remains effective, efficient, and continuously improving.

## Our Approach to Metrics

The CloudSec Metrics framework delivers actionable insights into our incident management performance. We've built a dynamic measurement system that:

* **Tracks performance** across all stages of our incident response lifecycle
* **Identifies bottlenecks** and opportunities for process improvement
* **Establishes baselines** to detect deviations requiring action
* **Evolves continuously** as our processes mature and organizational needs change

Metrics development is an ongoing, cyclical process refined through consultation and impact analysis. As our environment changes and new questions emerge, our metrics adapt to deliver the insights that matter most.

## Understanding Our Incident Response Lifecycle

CloudSec's incident management follows a structured lifecycle with clearly defined stages. Each stage has specific objectives, activities, and performance indicators that help us measure effectiveness and drive continuous improvement.

[Image: 2026-02-09_14-22-58.jpg - Incident Response Lifecycle Diagram]

## Lifecycle Stage Definitions

### New: Initial Issue Intake

The **New** state represents the entry point for all incoming security issues. This is the default state for newly reported incidents and persists for a single shift to ensure rapid initial assessment.

**Entry Criteria:** Issues are newly reported to CloudSec via ticket, portal, or automation workflow.

**Key Activities:** During this phase, engineers capture essential information from the requestor or automated process, including reference materials, context, and an initial summary. The focus is on gathering sufficient actionable information to enable effective triage.

**Exit Criteria:** The inbound ticket contains actionable information including affected services, impacted resources, preliminary impact assessment, and a clear issue summary ready for verification.

### Triage: Issue Verification and Assessment

The **Triage** state focuses on validating the reported issue and determining its severity and initial response requirements.

**Entry Criteria:** Required details such as documentation and proof of concept are available, along with preliminary data for investigation.

**Key Activities:** Engineers work to reproduce the issue, assess severity and associated risks, and determine initial response steps. This phase ensures that reported issues are legitimate security concerns requiring CloudSec engagement.

**Exit Criteria:** The issue is confirmed and documented in the summary, initial risk and impact statements are updated, and next steps are clearly identified.

### Scoping: Impact Analysis and Resource Identification

The **Scoping** state involves comprehensive analysis to understand the full extent of the security issue.

**Entry Criteria:** The issue has been verified and triaged, the service team to engage has been identified, and log analysis feasibility is confirmed.

**Key Activities:** Engineers determine the impact across AWS partitions and regions, assess exposure levels, evaluate external customer impact, and establish log dive requirements. This phase includes Technical Operational Support (TOS) calls with service teams to determine upper and lower bounds of impact and assess whether Privacy & Compliance (P&C) engagement is required.

**Exit Criteria:** A comprehensive understanding of issue scope is achieved, including prerequisites, exposure levels, Indicators of Compromise (IoCs), and external impact assessment.

### Mitigation: Containment and Risk Reduction

The **Mitigation** state marks a critical milestone in the incident response lifecycle—this is the Time To Mitigation (TTM) demarcation point.

**Entry Criteria:** The issue is verified, triaged, and scoped, with log analysis underway.

**Key Activities:** Engineers implement immediate measures to limit issue impact and begin fix deployment activities. This phase includes establishing owners for required action items, reviewing log analysis results, evaluating next steps, and providing Privacy & Compliance updates to leadership as required.

**Exit Criteria:** The issue is mitigated, systems are isolated, or unauthorized access is removed. An eradication plan is identified, and owners are established for action items with initial estimated completion dates (ECDs).

### Eradication: Permanent Resolution Implementation

The **Eradication** state focuses on implementing permanent fixes and eliminating the root cause of the security issue.

**Entry Criteria:** The issue is contained and immediate risks are mitigated.

**Key Activities:** Engineers develop and implement permanent fixes, complete log analysis and document outcomes, update summaries, refine scope if necessary, eradicate impacted resources, sanitize logs, complete legal and leadership updates, and rebuild or replace affected infrastructure.

**Exit Criteria:** The fix is created and deployment is initiated, log analysis is completed, and Verification of Fix (VoF) is completed. If new issues are identified during this phase, containment is reassessed.

### Remediation: Verification and Action Item Resolution

The **Remediation** state ensures that all aspects of the incident are fully resolved and documented.

**Entry Criteria:** Fix deployment is completed, log analysis is finished, customer impact is identified, and a communications plan is established.

**Key Activities:** Engineers address all action items, complete customer or internal communications and documentation updates, conduct retrospective or Correction of Error (COE) activities, and obtain confirmation of the fix from additional teams such as AppSec or VAPT when required.

**Exit Criteria:** The fix is deployed and verified, and all action items in Sauron are either completed or have an acceptable estimated completion date.

### Closed: Incident Resolution

The **Closed** state represents the successful completion of the incident response lifecycle.

**Description:** All items are closed and completed. Associated inbound and outbound tickets are updated and resolved, marking the end of active incident management.

---

### Special State Management: Dropped and Pending Date

In addition to the core lifecycle stages, CloudSec manages two special states that reflect the operational realities of incident response:

### Dropped State

When an issue moves to **Dropped**, it transitions from on-call rotation to a Single Threaded Owner (STO) model. The assigned engineer becomes the sole owner responsible for driving the issue to Remediation and Closed.

**Key Characteristics:**
* Issues are removed from on-call rotation but remain open and active
* Typically occurs when drop criteria defined in the IR function are met, normally before closure
* Requires engineers to actively review and engage on these issues without the benefit of shift-based visibility
* Historically a source of hygiene challenges as engineers prioritize on-call issues over dropped items
* Mean time to drop and time in dropped state are critical metrics to prevent engineers from losing context

The Dropped state will eventually transition to an attribute rather than a distinct state, as the Single Threaded Owner model is agnostic to the proposed lifecycle stages.

### Pending Date State

**Pending Date** represents a temporary holding state for issues awaiting external factors beyond CloudSec's immediate control.

**Key Characteristics:**
* Captures issues waiting on service team responses, scheduled maintenance windows, or external dependencies
* Requires additional automation or LLM guidance to manage effectively
* Helps distinguish between active work and external blockers in metrics and reporting
* Prevents issues from appearing stagnant when progress is actually dependent on external timelines

Both states require continuous oversight from managers to manage technical debt and ensure issues progress appropriately through the lifecycle.

---

## Core Metrics (MBR)

This section contains the core MBR metrics and a description of the related datasets (to follow). The metrics can be found on the MBR Metrics page:

1. [CloudSec KPI's V2 (New)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSec_KPI_V2)
2. [CloudSec KPI's V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/KPI/) (on deprecation path)
3. [CloudSec P0 (MBR/QBR) Metrics](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudSecPZero)
4. [AI Pathologies (WBR)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/AI_Pathologies)
5. [WBR Metrics (Engineer View)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRMetrics)
6. [Finance - Business Overview/Impact Metrics](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/FinanceOverviewBrief)
7. [MBR Metrics](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics) (Old)
8. [WBR Site Lead Metrics (Managers Only)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WBRSLMetrics/)
9. [Oncall Statistics/Prioritization](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Oncall_Statistics_Prioritization/)
10. [Escalation Origins and Destinations](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/IssueOriginsEscalationDestinations)
11. [Cloud Security Response Cost Calculations](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CloudResponseIssueCost)
12. [Builder Engagement](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/BuilderEngagement)

**In the Oven (DEV):**
1. [Manual to Automated Issue Resolution V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/HumanToAutomatedIssueResolution)

## Dashboard Catalog

Dashboards are designed to dive deeper into the different dimensions of a particular use case and allows analysis to occur by considering different data points relevant to the problem statement. The dashboards in question are useful and commonly used in site weekly metrics review and to support narratives written in MBRs.

1. [MBR Core Metrics](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics) - core metrics used in monthly MBR (To Be Deprecated)
2. [SEV2/SEV3 Issue Backlog](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/BacklogSev2Issues/) - visibility on all issues within the issue backlog for SEV2/SEV3 Issues in Sauron
3. [SEV3 Queue](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SEV3Queue/) - visibility on all issues within the SEV3 queue within t.corp/sim
4. [SEV2/SEV3 Queue MTTR/MTTC](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SEV2_SEV3_Queue_MTTD_MTTC) - historical analysis of SEV2/SEV3 Sauron MTTD and MTTC
5. [Action Item Overview](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/AIOverview) - visibility on all issues and focus on the state of action items
6. [SEV2 Issue Source Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SEV2IssueSourceAnalysis/) - volume based on issue source by month, avg time to drop and time to close
7. [SEV2 New/Closure Rate Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SEV2NewClosureRateAnalysis/) - new issue vs issue closures per month
8. [Oncall Issues Worked / Active Engineer Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/OncallIssuesWorkedActiveEngineerAnalysis/) - daily average distinct issues touched by CloudSec and sites
9. [Oncall Statistics](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CurrentOncallStatistics) - daily on call issues, updated hourly with site specific metrics
10. [WSM Issue Statistical Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/WSM_Issues_Statistical_Analysis/) - visibility of all issues reviewed for WSM
11. [Oncall / Dropped / New - Statistical Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/OncallDroppedNewStatisticalAnalysis) - on call, new and dropped issue trends
12. [SEV2 Issue Source Trending Analysis - MLOPS](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Issue_Source_Trend_Analysis) - prioritization of ML related work
13. [MLOPS Use Case - SMGS - Wrong Team Redirect](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MLOPS_SMGS/) - ML tag application and manual issue handling
14. [AppSec Handoffs](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/AppSecHandoff/) - status of AppSec handoffs
15. [CloudSec Runbook Overview](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Runbooks/) - list of CloudSec Runbooks and last update dates
16. [CSE Ticket Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/cseticketanalysis) - analysis of tickets cut to CloudSec CSE team
17. [Custom Team Attributes](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CustomTeamAttributes) - quick statistics on CTAs, specifically Log Dives
18. [Grima Incoming Channel Tagging Analysis](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/GrimaTagAnalysis/)
19. [Confirmed Actor Access Events (CAEs)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/CAE_Dashboard/)
20. [Log Dives](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/LogDive_Dashboard/)
21. [Saurons with Unaddressed Ticket Updates](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/SauronTicketThreshold_Dashboard/)
22. [Drop and Close Rates](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/DropCloseRates/)
23. [Regulatory Regime Dashboard](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/RegulatoryRegimeDashboard/)
24. [Issue Escalation Origins](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/IssueEscalationOrigin)
25. [CloudSec Capacity/Demand - Finance Overviews](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/FinanceOverviewBrief)
26. [Related Item Overview](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/RelatedItem_Overview)

## General Metrics Catalog by Lifecycle State

1. **A. Issue Source / Issue Origin**
   - [Figure A-1: Monthly Issues by Source](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureA-1:MonthlyIssuesbySource)

2. **B. SEV2 / Incident Response (IR) / On call**
   - [Figure B-1: Daily Oncall Report Statistical Analysis by Site/Shift](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureB-1:DailyOncallReportStatisticalAnalysisbySite2FShift)
   - [Figure B-2: Monthly TOS Calls by Site](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureB-2:MonthlyTOSCallsbySite)
   - [Figure B-3: Monthly TOS Calls by Initial Site / Escalation Volume](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureB-3:MonthlyTOSCallsbyInitialSite2FEscalationVolume)
   - [Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureBD-1:DailyAverageOncallIssuesbyOncallFunctionbyMonth)

3. **C. SEV 3-5 Queue (STO)**
   - [Figure C-1: SEV3to5 GNC Initial Response Time (Min)](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureC-1:SEV3to5GNCInitialResponseTime28Min29)
   - [Figure C-2: SEV3to5 Monthly Volume](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureC-2:SEV3to5MonthlyVolume)

4. **D. Incident Management (IM) / On call**
   - [Figure BD-1: Daily Average Oncall Issues by Oncall Function by Month](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureBD-1:DailyAverageOncallIssuesbyOncallFunctionbyMonth)

5. **E. Dropped (STO)**
   - [Figure E-1: Monthly Dropped Issues by Site](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureE-1:MonthlyDroppedIssuesbySite)

6. **F. Closure**
   - [Figure F-1: Total Issues Closed by Closure Date and Site](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/MBRCoreMetrics#HMetricName:FigureF-1:TotalIssuesClosedbyClosureDateandSite)

## Dataset Catalog (For Power and Advanced Users)

The data set catalog provides technical detail of the SQL query used to define the dataset and lists the available fields:

1. [dataset_cloudsec_oncall_historic_analysis_V3](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_oncall_historic_analysis_V3)
2. [dataset_all_issues_gcfc_summary_v1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_all_issues_gcfc_summary_v1)
3. [dataset_cloudsec_toscall_summary_v1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_toscall_summary_v1)
4. [dataset_sev3to5_queue_latest_v1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_sev3to5_queue_latest_v1)
5. [dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1)
6. [dataset_cloudsec_ai_analysis_V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_oncall_historic_analysis_V3)
7. [analysis_cloudsec_source_trend_V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_source_trend_V1)
8. [dataset_cloudsec_newclosed_issue_trend_V1](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Datasets/#HDatasetName:dataset_cloudsec_newclosed_issue_trend_V1)

## Tooling (For Power and Advanced Users): How do I build my own datasets?

### Step 1: Get Access to Sauron Data Warehouse
* To develop custom SQL datasets you need access to Sauron DW: [Sauron Data Warehouse](https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse)

### Step 2: Setup Tools to Interact with Data
* **DataGrip** - used to build, test, and refine queries
* **QuickSight** - used to build interactive visualizations
* DataGrip Installation: [JetBrains License Server](https://w.amazon.com/bin/view/JetBrains_Licenses)
  * Note: Change to JetBrains License Activation Server at 2023-04-15!
* QuickSight Access: Cut a ticket to AWS / IT Security - OpRes / TPMHelper. Account=391375027873, Role=QuickSight-Author.

### Step 3: Understand Data Warehouse
* [Data Warehouse Table/View Glossary](https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse/Glossary/)
* [Entity Relationship Diagrams (ERD) for Sauron Data Warehouse](https://w.amazon.com/bin/view/AWS_IT_Security/SecDevOps/Sauron/Sauron_Data_Warehouse/ERD/)

## Training

* [Data Analytics Fundamentals](https://explore.skillbuilder.aws/learn/course/44/data-analytics-fundamentals)
* [Introduction to Amazon Quicksight](https://explore.skillbuilder.aws/learn/course/137/introduction-to-amazon-quicksight)
* [Visualizing with Quicksight](https://explore.skillbuilder.aws/learn/course/41/visualizing-with-quicksight)

---

## Key Contacts
* **shkadati@** - Metrics questions
* **enlinnev@** - Metrics questions (last editor)

## Key Tools Referenced
* **Sauron** - Issue tracking/data warehouse for CloudSec
* **DataGrip** - SQL query development
* **QuickSight** - BI/Visualization (Account: 391375027873)
* **Grima** - Incoming channel tagging
* **t.corp/sim** - Ticketing system

## Key Metrics/KPIs Referenced
* TTM (Time To Mitigation)
* MTTR (Mean Time To Resolve)
* MTTC (Mean Time To Close)
* MTTD (Mean Time To Detect/Drop)
* Mean time to drop
* Time in dropped state
* GNC Initial Response Time
* New/Closure Rate
* TOS Call volume
* Issues per engineer per day
