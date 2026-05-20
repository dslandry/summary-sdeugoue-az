# How CloudSec Engineers Work Daily

## Executive Summary

This report documents the daily operations, workflows, metrics, and tooling of AWS CloudSec engineers. It serves as a comprehensive reference for understanding how the organization detects, triages, mitigates, and resolves security issues across all AWS services — 24 hours a day, 7 days a week, across four global sites.

---

## 1. Mission & Context

### What CloudSec Does

AWS CloudSec is the organization responsible for ensuring AWS customers receive the most secure cloud services possible. Within the AWS Shared Responsibility Model:

- **Customer responsibility:** "Security IN the cloud" (customer data, IAM, application-level controls)
- **AWS responsibility:** "Security OF the cloud" (infrastructure, hardware, networking, managed services)

**CloudSec owns the "Security OF the Cloud" side entirely.** They handle ALL classes of security issues that fall under AWS's responsibility.

### Core Operating Principles

1. **Partner, don't own:** CloudSec partners with service teams (builders) to mitigate and remediate. They don't fix the code — they ensure the right team does, with urgency.
2. **Scale through maturity:** They scale response capability by maturing emergent issue classes into well-understood ones. A novel attack vector today becomes an automated detection tomorrow.
3. **Follow the sun:** 24/7 global coverage ensures no security issue waits for a timezone to wake up.
4. **Measure everything:** Rigorous metrics drive continuous improvement in response times and resolution quality.

### The Scale of the Problem

- **~55,000 events per day** hit the CloudSec tenant
- These come from automated detections, support escalations, internal reports, and AppSec handoffs
- Not all are real issues — triage separates signal from noise
- The ones that ARE real can range from a single misconfigured resource to a multi-region, multi-service incident

---

## 2. Daily Operations Structure

### 2.1 Shift Rotations (Follow-the-Sun, 24/7 Coverage)

CloudSec operates on a follow-the-sun model with four global sites providing continuous coverage:

| Site | UTC Hours | Local Context | Coverage Window |
|------|-----------|---------------|-----------------|
| **SYD** (Sydney) | 00:00 – 08:00 UTC | APAC business hours | Night (US), Morning (APAC) |
| **DUB** (Dublin) | 08:00 – 14:00 UTC | EMEA business hours | Morning (EU), Night (APAC) |
| **IAD** (US East) | 14:00 – 20:00 UTC | US East business hours | Afternoon (US), Evening (EU) |
| **SEA** (Seattle) | 20:00 – 23:00 UTC | US West business hours | Evening (US West) |

**Key implications:**
- Every issue gets continuous attention — no "overnight" gaps
- Handoffs between sites are critical operational moments
- Each site has its own oncall engineers and capacity
- Issues don't "sleep" — they're actively worked across shifts

### 2.2 Oncall Roles (8 Rotations)

CloudSec maintains 8 distinct oncall rotations, each covering a different security domain:

| Rotation | Scope | Notes |
|----------|-------|-------|
| **CloudSec** (primary/secondary/escalation) | Core AWS service security issues | The main rotation; 3 tiers of escalation |
| **CorpSec** | Corporate infrastructure security | Internal Amazon systems, not customer-facing |
| **InfraSec-Ops** | Infrastructure security operations | Network, hardware, physical layer |
| **ACTI** | Amazon Cyber Threat Intelligence | Threat hunting, adversary tracking, intelligence |
| **US Restricted Regions** | GovCloud, ITAR, classified environments | Special compliance requirements |
| **AppSec** | Application security | Code-level vulnerabilities, pen testing handoffs |
| **OpRes** (Operational Research) | Analytics, automation, tooling | **THIS IS OUR TEAM** — we build the data/metrics/automation layer |
| **SecDevOps** | Security development operations | CI/CD security, deployment pipeline security |

**Escalation path for CloudSec rotation:**
1. Primary oncall handles initial triage
2. Secondary oncall provides backup and overflow
3. Escalation oncall handles SEV1/SEV2 or complex multi-service issues

### 2.3 A Day in the Life of a CloudSec Engineer

#### Phase 1: Start of Shift (Shift Handoff)

```
Engineer logs into Sauron → Reviews oncall board → Sees all issues in New/Triage state
```

- Open Sauron V3 oncall view
- Review issues handed off from previous site
- Check for any SEV1/SEV2 escalations that need immediate attention
- Read handoff notes from previous shift
- Identify issues in "Dropped" state that need STO (Single Threaded Owner) assignment
- Check the queue count against the **550 hard limit**

#### Phase 2: New Issues Arrive (~55K events/day)

Issues flow into the CloudSec tenant from multiple sources:

| Source | Type | Volume | Example |
|--------|------|--------|---------|
| **OCAS** | Automated detection | High | Unusual API patterns, policy violations |
| **GuardDuty** | Automated detection | High | Cryptocurrency mining, credential exfiltration |
| **Support Escalations** | Human-reported | Medium | Customer reports suspicious activity |
| **Internal Reports** | Human-reported | Low | Engineer notices anomaly during routine work |
| **AppSec Handoffs** | Cross-team | Low | Pen test finding needs operational response |
| **Grima** | Channel tagging | Medium | Incoming issues tagged and routed |

#### Phase 3: Triage

The most critical skill of a CloudSec engineer. For each issue:

1. **Is it real?** — False positives are common. Verify the signal.
2. **Can I reproduce it?** — If it's a vulnerability, can it be demonstrated?
3. **What's the severity?** — SEV1 (active exploitation, data loss) through SEV5 (informational)
4. **Is it mine?** — Does this belong to CloudSec, or should it be routed to CorpSec/AppSec/etc.?
5. **Is it a duplicate?** — Check if this is already being tracked under another issue

**Triage outcomes:**
- **Escalate:** Real, high-severity → immediate action
- **Accept:** Real, standard severity → add to working queue
- **Route:** Real, wrong team → transfer to correct rotation
- **Close:** False positive or duplicate → close with documentation
- **Drop:** Real but not urgent → move to Dropped state for STO pickup

#### Phase 4: Scoping (For Confirmed Issues)

Once an issue is confirmed real, the engineer must determine blast radius:

- **Which regions are affected?** — Is this us-east-1 only, or global?
- **Which customers are affected?** — Single account, or thousands?
- **Which services are involved?** — EC2 only, or does it chain through IAM/S3/Lambda?
- **Do we need a log dive?** — Use Kamerad/Quarry to search CloudTrail, VPC Flow Logs
- **Do we need a TOS call?** — Technical Operational Support call with the service team
- **Is there active exploitation?** — Changes urgency dramatically

**Tools used during scoping:**
- **Kamerad** — Splunk frontend for log analysis
- **Quarry** — Basin/CloudTrail log queries
- **ARF** — EC2/EBS forensic analysis (disk images, memory dumps)
- **Transduction** — Bulk EC2/Isengard attribute lookup
- **Agamotto** — GuardDuty findings correlation

#### Phase 5: Mitigation

This is the **TTM (Time To Mitigation)** critical point — the metric leadership cares about most.

Mitigation means the customer is no longer at active risk. This could mean:
- Blocking malicious access
- Revoking compromised credentials
- Isolating affected resources
- Applying emergency patches
- Engaging service team for hotfix deployment

**Mitigation ≠ Remediation.** Mitigation stops the bleeding. Remediation fixes the root cause.

#### Phase 6: Handoff (End of Shift)

At the end of each shift window:
- Update all active issues with current status
- Write handoff notes for the next site
- Issues in **Dropped** state get assigned to an **STO (Single Threaded Owner)**
- Ensure no issue is left in an ambiguous state
- Flag anything that needs immediate attention from the incoming shift

#### Phase 7: Action Items (Ongoing)

Every issue generates Action Items (AIs) that must be tracked:
- **ECDs** — Estimated Completion Dates for each action
- **VoF** — Verification of Fix (proving the fix actually works)
- **Communications** — Customer notifications, internal updates
- **Builder engagement** — Ensuring service teams are doing their part

**Note:** In CloudSec parlance, "AI" = Action Items, NOT Artificial Intelligence.

### 2.4 Key Operational Constraint

> **⚠️ Sauron V3 Hard Limit: 550 Oncall Issues**

If the oncall backlog exceeds 550 issues, the Sauron V3 system breaks. This is not a soft target — it's a hard technical limitation.

**Implications:**
- Engineers MUST keep the queue manageable through aggressive triage, drops, and closures
- Queue growth is monitored daily
- The New/Closure Ratio metric directly tracks whether the queue is growing or shrinking
- If the queue approaches 550, it becomes an operational emergency

---

## 3. Metrics That Matter to CloudSec

### 3.1 Critical KPIs (MBR-Level — Monthly Business Review)

These are the metrics that CloudSec leadership reviews monthly and reports upward:

| Metric | What It Measures | Target/Benchmark | Why It Matters |
|--------|-----------------|------------------|----------------|
| **MTTD** (Mean Time To Detect) | Time from issue creation to first engineer action | As low as possible | Speed of initial response — how quickly does a human look at this? |
| **MTTC** (Mean Time To Close) | Time from creation to closure | Varies by severity | End-to-end efficiency — total lifecycle duration |
| **TTM** (Time To Mitigation) | Time from creation to reaching Mitigation state | Critical for SEV1/2 | Customer risk exposure duration — how long are customers at risk? |
| **GNC Initial Response Time** | Time for SEV3-5 first response | **Target: 24 hours** | SLA compliance — contractual obligation |
| **Drop Rate** | % of issues moved to Dropped state | Monitor for trends | Workload management — are we overwhelmed? |
| **Close Rate** | Issues closed per month | Must exceed new issues | Throughput — are we keeping up? |
| **New/Closure Ratio** | New issues vs closures per month | Target: <1.0 | Queue growth/shrinkage — is the backlog growing? |
| **Issues per Engineer per Day** | Distinct issues touched daily | Capacity planning | Capacity utilization — are engineers overloaded? |
| **TOS Call Volume** | Technical Operational Support calls made | Trending metric | Engagement with service teams — are we collaborating? |
| **Issue Cost** | Cost per issue resolution | Efficiency metric | Financial efficiency — what does each issue cost us? |
| **Builder Engagement** | Service team participation in resolution | Increasing trend | Ownership transfer success — are builders taking ownership? |

### 3.2 WBR (Weekly Business Review) Metrics

Reviewed weekly to catch trends before they become MBR problems:

- **Daily oncall statistics by site** — How many issues each site handled, response times per site
- **Stale issues** — Issues with no activity in X days (configurable threshold)
- **Action Item pathologies** — ECD violations, lapsed ECDs, missing ECDs (see section 3.3)
- **Dropped issue trends** — Are drops increasing? Are STOs picking them up?
- **Queue depth over time** — Trending toward or away from the 550 limit
- **Site-to-site handoff quality** — Are handoffs clean or creating rework?

### 3.3 Action Item (AI) Pathologies

Action Items are the atomic units of work within an issue. Pathologies indicate process breakdown:

| Pathology | Definition | Signal |
|-----------|-----------|--------|
| **ECD Change Violations** | ≥4 changes to the Estimated Completion Date | Issue is stuck, team is repeatedly slipping |
| **Lapsed ECDs** | ECD is past due, work not complete | Broken commitment, needs escalation |
| **Missing ECDs** | No estimated completion date set | No accountability, no timeline |
| **Stale Issues** | No recent activity (configurable days) | Forgotten or deprioritized |
| **Never-Validated Items** | VoF never performed | Fix may not actually work |
| **Aging Buckets** | Issues grouped by age (30/60/90/180+ days) | Long-tail issues accumulating |

**Why pathologies matter:** They're leading indicators of queue growth. If AIs aren't being completed, issues can't close. If issues can't close, the queue grows toward 550.

### 3.4 Automation Metrics (In Development — OpRes Focus)

These metrics track the maturity of CloudSec's automation efforts:

#### Human-to-Automated Issue Resolution Ratio

**Detection method:**
```sql
-- Automated resolution detected when:
last_updated_by_name LIKE 'arn:aws:%'
-- This means a service/automation (not a human) last touched the issue
```

**GCFC (Guardrails for Closure) auto-closure criteria:**
```sql
-- Issue can be auto-closed when:
primary_item_closed = 1 AND total_action_items_pending = 0
-- Primary issue resolved AND no outstanding action items
```

**Goal:** Increase the ratio of automated-to-human resolutions over time. Every issue class that gets automated frees engineer capacity for novel threats.

---

## 4. Tools Ecosystem

### 4.1 Primary Tools

| Tool | Purpose | Used For | Key Details |
|------|---------|----------|-------------|
| **Sauron** | Primary issue tracking (SIEM-like) | All issue lifecycle management | V3 current version, 550 issue hard limit, oncall board view |
| **Kamerad** | Splunk frontend for log analysis | Deep-dive investigations | Query CloudTrail, VPC Flow Logs, service logs |
| **Quarry** | Basin/CloudTrail log queries | Scoping and evidence gathering | Structured queries against AWS audit logs |
| **ARF** | EC2/EBS forensic analysis | Incident response | Disk imaging, memory analysis, malware detection |
| **Agamotto** | GuardDuty findings | Threat detection correlation | Aggregates and correlates GuardDuty alerts |
| **Periph** | Tool discovery platform | Finding the right tool for the job | Catalog of all security tools available |
| **Transduction** | Bulk EC2/Isengard attribute lookup + workflow automation | Scoping, enrichment, bulk operations | **Our team's tool** — enriches issues with account/instance metadata |
| **Grima** | Incoming channel tagging | Issue routing and classification | Tags issues as they arrive for proper routing |
| **QuickSight** | BI dashboards | Metrics visualization and reporting | Account 391375027873, connected to Sauron Data Warehouse |

### 4.2 Tool Usage by Workflow Phase

```
Issue Arrives → Grima (tagging/routing)
     ↓
Triage → Sauron (issue management) + Agamotto (GuardDuty context)
     ↓
Scoping → Kamerad (logs) + Quarry (CloudTrail) + Transduction (bulk lookup)
     ↓
Investigation → ARF (forensics) + Kamerad (deep dive)
     ↓
Mitigation → Service team engagement (TOS calls)
     ↓
Metrics/Reporting → QuickSight (dashboards) + Sauron Data Warehouse (SQL)
```

---

## 5. Data Infrastructure

### 5.1 Sauron Data Warehouse

The analytics backbone for all CloudSec metrics:

- **Technology:** Amazon Redshift
- **Refresh rate:** Hourly
- **Datasets:** 8 distinct datasets for analytics
- **Access:** DataGrip for SQL development, QuickSight for visualization

### 5.2 Analytics Stack

```
Sauron (Operational) → Sauron Data Warehouse (Redshift, hourly ETL)
                              ↓
                    DataGrip (SQL Development)
                              ↓
                    QuickSight (Dashboards & Reporting)
                              ↓
                    MBR/WBR Decks (Leadership Reviews)
```

### 5.3 Key Data Relationships

The 8 datasets likely cover:
1. **Issues** — Core issue records (states, timestamps, assignments)
2. **Action Items** — AI records with ECDs, status, ownership
3. **Events** — Raw event stream (~55K/day)
4. **Engineer Activity** — Who touched what, when
5. **TOS Calls** — Service team engagement records
6. **Handoffs** — Site-to-site transition records
7. **Automation** — Auto-closure and auto-triage records
8. **Historical/Aggregate** — Pre-computed metrics for dashboards

---

## 6. How OpRes (Our Team) Fits In

### Our Role

OpRes (Operational Research) is one of the 8 oncall rotations, but our primary mission is different from the reactive security work:

**We build the data, metrics, and automation layer that makes CloudSec more efficient.**

### What We Provide

1. **Metrics & Dashboards** — QuickSight dashboards for WBR/MBR
2. **Automation** — GCFC auto-closure, automated triage assistance
3. **Tooling** — Transduction for bulk lookups and workflow automation
4. **Analytics** — SQL queries against Sauron Data Warehouse for trend analysis
5. **Capacity Planning** — Issues-per-engineer, queue growth projections

### Why This Matters for Interviews

Understanding CloudSec's daily operations is critical because:
- Every tool we build must fit into the engineer's workflow (Phases 1-7 above)
- Every metric we track must answer a question leadership asks
- Every automation we deploy must reduce the queue toward staying under 550
- We measure our success by the Human-to-Automated ratio improving over time

---

## 7. Issue Lifecycle State Machine

```
[New] → [Triage] → [Scoping] → [Mitigation] → [Remediation] → [Closed]
  ↓                                                                  ↑
  → [Dropped] → [STO Assigned] → [Working] ─────────────────────────┘
  ↓
  → [Closed] (false positive / duplicate)
```

**Critical states for metrics:**
- **New → First Touch** = MTTD
- **New → Mitigation** = TTM
- **New → Closed** = MTTC
- **Any → Dropped** = Drop Rate

---

## 8. Interview-Ready Talking Points

### "Tell me about the scale of CloudSec operations"
> "CloudSec processes approximately 55,000 events per day across a follow-the-sun model with four global sites — Sydney, Dublin, US East, and Seattle — providing 24/7 coverage. We maintain 8 distinct oncall rotations covering everything from core cloud security to threat intelligence to operational research."

### "What metrics drive CloudSec decision-making?"
> "The critical metrics are TTM (Time To Mitigation) which measures customer risk exposure, MTTC for end-to-end efficiency, and the New/Closure Ratio which tells us if our queue is growing or shrinking. We have a hard system limit of 550 oncall issues, so queue management is existential."

### "How does automation fit into CloudSec?"
> "We track the Human-to-Automated Issue Resolution ratio. Automated resolutions are detected when the last updater is an AWS service ARN rather than a human. Our GCFC system auto-closes issues when the primary item is resolved and no action items are pending. Every issue class we automate frees engineer capacity for novel threats."

### "What does OpRes/your team contribute?"
> "OpRes builds the data and automation layer. We own the QuickSight dashboards, the Sauron Data Warehouse analytics, tools like Transduction for bulk operations, and automation systems like GCFC. Our goal is to continuously improve the human-to-automated ratio while giving leadership clear visibility into operational health."

---

*Report generated for interview preparation. Last updated: 2026-05-20.*
