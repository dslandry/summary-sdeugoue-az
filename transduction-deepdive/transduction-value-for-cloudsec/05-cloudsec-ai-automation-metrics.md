# CloudSec AI & Automation Metrics — Deep Dive

**Date Extracted:** 2026-05-20
**Sources:** 5 wiki pages + Metrics Home + Datasets page + Builder Projects catalog

---

## 1. Page: Action Item Overview (AIOverview)

- **Title:** Action Item Overview
- **Owner:** aws-secops-cloudsec (POSIX)
- **Last Modified:** 3 years ago by enlinnev
- **Content:** Embedded QuickSight dashboard only
  - Account: 391375027873
  - Region: eu-west-1
  - Dashboard ID: `56665859-ce29-447e-b137-3366bebf6c3f`
- **Purpose (from Metrics Home):** "This dashboard provides visibility on all issues and focus on the state of action items."
- **Note:** "AI" in this context refers to **Action Items** (not Artificial Intelligence). The dashboard tracks action item states, completion rates, ECD compliance, and related ticket statuses.

---

## 2. Page: Human to Automated Issue Resolution

- **Title:** Human to Automated Issue Resolution
- **Owner:** aws-secops-cloudsec (POSIX)
- **Last Modified:** 3 months ago by enlinnev
- **Content:** Embedded QuickSight dashboard only
  - Account: 391375027873
  - Region: eu-west-1
  - Dashboard ID: `0260c12e-1e13-497a-9794-68d4bfea9bed`
- **Status:** Listed under **"In the Oven (DEV)"** on Metrics Home — labeled as "Manual to Automated Issue Resolution V1"
- **Purpose:** Measures the ratio of human-resolved vs. automated-resolved security issues
- **Key Insight:** This is still in development (DEV status), indicating CloudSec is actively building metrics to distinguish between:
  - Issues resolved by human engineers
  - Issues resolved by automation/ML systems (e.g., Grima, SMGS)

### What Likely Counts as "Automated Resolution"
Based on the datasets and tooling context:
- Issues where `created_by_type` or `last_updated_by_type` is an ARN (automation service) rather than a human
- The SQL in `dataset_cloudsec_oncall_historic_analysis_V3` filters: `r.last_updated_by_name LIKE 'arn:aws:%'` — this identifies automated actions
- Issues tagged with ML labels (SMGS - Wrong Team Redirect dashboard tracks ML-tagged issues)
- Issues processed by Grima (incoming channel tagging automation)

---

## 3. Page: DBR/WBR Pathologies (AI_Pathologies)

- **Title:** DBR/WBR Pathologies
- **Owner:** aws-secops-cloudsec (POSIX)
- **Last Modified:** 11 months ago by enlinnev
- **Content:** Embedded QuickSight dashboard only
  - Account: 391375027873
  - Region: eu-west-1
  - Dashboard ID: `9a42bb05-e53d-4bbe-bc3b-de84838de549`
- **Listed as:** "AI Pathologies (WBR)" in Core Metrics section of Metrics Home
- **Purpose:** Tracks pathological patterns in the incident response lifecycle for Weekly Business Reviews (WBR) and Daily Business Reviews (DBR)

### Pathology Definitions (Inferred from Dataset Analysis)

Based on the `dataset_cloudsec_ai_analysis_V1` dataset schema and SQL, pathologies likely include:

1. **ECD Change Count Violation:** Action items where `ecd_history_count >= 4` (ECD changed 4+ times = "Exceed Threshold")
2. **Lapsed ECD:** Open action items past their Estimated Completion Date
3. **Missing ECD:** Open action items with no ECD set
4. **Stale Issues:** Issues with no recent updates (tracked via `days_since_ai_update`, `days_since_relateditem_update`)
5. **Never Validated:** Action items where `days_since_last_validation IS NULL`
6. **Aging Issues:** Categorized into buckets: 0-30, 30-60, 60-90, 90-120, 120-365, >365 days
7. **Assignee Mismatch:** `sauron_primary_assignee_match` = 0 (Sauron owner ≠ ticket owner)
8. **Primary/Action Item Mismatch:** `primary_action_item_match` = 0

### Note on "AI" Terminology
In CloudSec metrics, "AI" is **dual-meaning**:
- **Action Items** (the dominant usage in datasets like `dataset_cloudsec_ai_analysis_V1`)
- **Artificial Intelligence** (in the context of builder projects and automation tools)

---

## 4. Page: Oncall Statistics / Prioritization

- **Title:** Oncall Statistics / Prioritization
- **Owner:** aws-secops-cloudsec (POSIX)
- **Last Modified:** 2 years ago by enlinnev
- **Content:** Embedded QuickSight dashboard only
  - Account: 391375027873
  - Region: eu-west-1
  - Dashboard ID: `e9be4ac2-91c2-460f-aa6a-a06fa1589295`
- **Purpose (from Metrics Home):** Provides visibility into daily on-call issues, updated hourly with site-specific metrics. Key purpose is to highlight stale issues for re-prioritization.

### Relevance to AI/Automation
- The oncall function mapping distinguishes between:
  - **IR (Incident Response):** States = CSE, Embargo, Incident Response, Ongoing, Other, Pending_Date, Pending_Escalation, Researcher
  - **IM (Incident Management):** States = Embargo IM, Ongoing IM, Pending Date IM, Pending_Escalation IM, Researcher IM
  - **Dropped:** Single Threaded Owner model
  - **New:** Initial intake
- Automation opportunities are identified where issues remain stale or in "Pending Date" state (noted as requiring "additional automation or LLM guidance to manage effectively")

---

## 5. Page: Oncall Issues Worked / Active Engineer Analysis

- **Title:** Oncall Issues Worked / Active Engineer Analysis
- **Owner:** aws-secops-cloudsec (POSIX)
- **Last Modified:** 3 years ago by enlinnev
- **Content:** Embedded QuickSight dashboard only
  - Account: 391375027873
  - Region: eu-west-1
  - Dashboard ID: `96821ce5-d4c5-4f3b-94c7-9babe5edae8f`
- **Purpose (from Metrics Home):** "Provides visibility into the daily average number of distinct issues touched by CloudSec and sites, it also includes the average number of oncall issues worked per engineer per day."

### Relevance to AI/Automation
- Establishes the **human baseline** for issue throughput
- Key metric: average oncall issues worked per engineer per day
- This baseline is critical for measuring automation impact — if automation handles more issues, the per-engineer workload should decrease or throughput should increase

---

## 6. Supporting Context: How AI/Automation is Measured

### Data Infrastructure
- **Data Warehouse:** Sauron Data Warehouse (Redshift)
- **Visualization:** Amazon QuickSight (Account: 391375027873, Region: eu-west-1)
- **Refresh Rate:** Hourly for all datasets
- **Key Tables:** `cloud_sec.saurons_latest`, `cloud_sec.tickets_latest`, `cloud_sec.action_items_latest`, `cloud_sec.handoff_reports`, `cloud_sec.handoff_report_snapshot_metrics`, `cloud_sec.oncall_activity`

### Automation Detection Method
The primary method for distinguishing automated vs. human actions:
```sql
WHERE r.last_updated_by_name LIKE 'arn:aws:%'
-- ARN-based identifiers = automation/service actions
-- Human names = manual engineer actions
```

Also tracked via:
- `created_by_type` field (distinguishes human vs. service)
- `submitted_by NOT LIKE 'arn:aws:sts:%'` (filters OUT automation to find human responses)
- ML tags applied to issues (SMGS use case)
- Grima incoming channel tagging

### Key Datasets for AI/Automation Analysis
1. **dataset_cloudsec_ai_analysis_V1** — Action item lifecycle analysis with pathology detection
2. **dataset_cloudsec_oncall_historic_analysis_V3** — Historical oncall volumes with automation filtering
3. **dataset_cloudsec_handoff_report_statistical_analysis_by_function_V1** — IR/IM function mapping

---

## 7. CloudSec AI/ML Builder Projects (Active Development)

From the Builder Projects catalog, CloudSec has extensive AI/automation tooling in development:

| Project | Purpose |
|---------|---------|
| **AWSCloudSec_Amaterasu (Security Swarm)** | Multi-agent system for automated SEV2 triage using Bedrock/Strands |
| **AWSCloudSec_SauronCategorizer** | AI-powered issue classification (80+ categories) using Claude Sonnet 3.7 |
| **AWSCloudSec_Hansei** | Independent bias-checking of engineer dispositions using multi-agent review |
| **AWSCloudSec_Rikugan** | Security inspection orchestration with 11 specialized AI agents |
| **AWSCloudSec_AkatsukiCollective (Sauron Orchestration Agent)** | Multi-agent risk assessment using Quantum States + ARIMA |
| **AWSCloudSec_DomainDetector** | ML-based domain/URL categorization |
| **AWSCloudSec_SauronAnalysisAgent** | ARIMA time-series + quantum state analysis for security events |
| **AWSCloudSecSEATFrontend-poc** | Security Engineering and Automation Tooling UI |

### Common Architecture Patterns
- **Framework:** Strands Agents (with Strands Swarm for multi-agent coordination)
- **LLM Backend:** AWS Bedrock (Claude Haiku/Sonnet models)
- **Integration:** Model Context Protocol (MCP) for data gathering
- **Data Source:** Sauron security cases
- **Output:** Structured markdown reports, risk scores, triage recommendations

---

## 8. Incident Response Lifecycle & Automation Touchpoints

From the Metrics Home page, the full lifecycle with automation relevance:

| Stage | Description | Automation Potential |
|-------|-------------|-------------------|
| **New** | Initial intake (single shift) | High — Grima auto-tagging, SMGS routing |
| **Triage** | Issue verification | High — AI triage agents (Amaterasu, Rikugan) |
| **Scoping** | Impact analysis | Medium — Automated log analysis, IoC detection |
| **Mitigation** | Containment (TTM point) | Medium — Automated containment playbooks |
| **Eradication** | Permanent fix | Low — Requires human judgment |
| **Remediation** | Verification & action items | Medium — Automated validation checks |
| **Closed** | Resolution complete | High — Auto-close when criteria met (GCFC) |
| **Dropped** | STO model | Medium — LLM guidance for stale issue management |
| **Pending Date** | External dependency wait | High — "Requires additional automation or LLM guidance" |

### GCFC (Good Closure/Full Closure) Status
Automated closure readiness check:
```sql
CASE WHEN sauron_status = 'Open' AND primary_item_closed = '1' AND total_action_items_pending = '0' THEN 1
     WHEN sauron_status = 'Closed' AND primary_item_closed = '1' AND total_action_items_pending = '0' THEN 1
     ELSE 0
END AS gcfc_status
```

---

## 9. Key Observations

1. **All 5 target pages are QuickSight dashboard embeds** — no textual definitions on the pages themselves. Definitions must be inferred from the Metrics Home page, dataset schemas, and SQL queries.

2. **"Human to Automated Issue Resolution" is still in DEV** — CloudSec is actively building this capability but hasn't finalized the measurement methodology.

3. **Automation is detected via ARN patterns** — the primary technical mechanism for distinguishing human vs. automated actions in the data warehouse.

4. **Pathologies are data-quality/process-health indicators** — not AI model pathologies. They track things like lapsed ECDs, stale issues, and validation gaps.

5. **Massive AI/ML investment in builder projects** — at least 8 active AI projects using Strands/Bedrock for automated triage, classification, bias-checking, and risk assessment.

6. **The Pending Date state explicitly calls for AI/LLM** — the Metrics Home page states it "Requires additional automation or LLM guidance to manage effectively."

7. **Finance/Cost metrics exist** — CloudSec tracks "Cloud Security Response Cost Calculations" which would be the denominator for automation ROI calculations.
