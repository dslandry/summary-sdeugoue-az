# Gruinard Tickets Summary — January to May 2026 (sdeugoue)

> Generated: 2026-05-11 | Period: 2026-01-01 to 2026-05-06
> Filter: Gruinard-related tickets only

---

## 1. Sandbox Internet Connectivity

### [OpRes-EMEA-137]: Internet Connectivity in Gruinard
- **Status**: Open (Scoping)
- **Priority**: Not set | **Labels**: FR, WBR | **Tags**: Gruinard
- **Created**: 2026-01-26 | **Last Updated**: 2026-04-30 | **Need By**: 2026-04-16
- **Assignee**: sdeugoue | **Creator**: Chandler Tracy (chatrac)
- **Room**: Gruinard (Operational Research and Development)
- **RICE Score**: 0.13 (Reach: 5, Impact: 0.001, Confidence: 1.0, Effort: 4)
- **Estimate**: 4 points | **Time Spent**: 5 hours
- **Description**: Former InfoSec/Books security employee needs outbound internet connectivity from Gruinard sandbox to investigate potentially malicious URLs. Their EC2 Windows host was popped by SIRT. They have Gruinard access but no outbound internet from sandbox.
- **Work Done**:
  - 2026-01-26: Ticket created
  - 2026-01-26–29: SLA warnings (Status Out of Assigned SLA, First Contact SLA)
  - AppSec meeting held to discuss security design
  - Design doc work initiated (see OpRes-EMEA-282)
  - CR-266430198 implementing Squid proxy solution
- **Linked CRs**: CR-266430198 (Squid proxy implementation)
- **Linked Tickets**: D386471105 (AppSec discussion), OpRes-EMEA-282 (design doc)
- **Impact**: Enables realistic malware analysis with C2 callback observation; critical for Books security program

---

### [OpRes-EMEA-282]: [Gruinard][design]: Sandbox Internet Connectivity — Design Document
- **Status**: Open
- **Labels**: WBR | **Tags**: Gruinard
- **Created**: 2026-03-23 | **Last Updated**: 2026-04-03
- **Assignee**: sdeugoue
- **Room**: Gruinard (Operational Research and Development)
- **Description**: Prepare design document for implementing internet connectivity on Gruinard sandboxes. Design must be reviewed and approved by AppSec before implementation.
- **Work Done**:
  - Design document preparation in progress
  - Previous AppSec discussions documented in ticket eefb4467-ebab-48ec-a209-84eb63299226
  - Security considerations: egress filtering, logging, time-limited access controls
  - Sandbox VMs run in isolated AWS accounts
- **Acceptance Criteria**:
  1. Design document covers proposed network architecture
  2. Security considerations and threat model documented
  3. Design reviewed and approved by AppSec
  4. Document shared with leadership before implementation
- **Linked Tickets**: OpRes-EMEA-137, t.corp eefb4467-ebab-48ec-a209-84eb63299226
- **Impact**: Prerequisite for implementing internet connectivity; gates all implementation work

---

## 2. Sample Management & Detonation

### [OpRes-EMEA-461]: [Gruinard][bugfix]: Discontinue auto-detonation of samples on upload
- **Status**: Open
- **Labels**: BugFix | **Tags**: bugfix, Gruinard, ord-portal-river, River-Helpfinder
- **Created**: 2026-02-23 | **Last Updated**: 2026-04-29
- **Creator**: jrcansec
- **Description**: Gruinard auto-submits all samples to VMRay (and Bytebox). VMRay has limited monthly quota. NPM packages (zipped files) lead to 60+ files being submitted independently, exhausting quota.
- **Requested Changes**:
  1. Disable default auto-submission behavior
  2. Allow submission via direct call on existing sample (existing UI button + API)
  3. Add flag on upload to specify which sandbox for auto-submitting (non-existence defaults to not auto-submitting)
- **Work Done**: Bug fix task created and tracked. Work ongoing through April 2026.
- **Linked CRs**: None documented
- **Impact**: Prevents VMRay quota exhaustion; gives analysts control over detonation decisions

---

### [OpRes-EMEA-186]: [Gruinard][feature]: Pull existing samples from Assembly Line (AL4) to Gruinard
- **Status**: Open
- **Labels**: CorpSec, FR | **Tags**: Gruinard
- **Created**: 2026-02-18 | **Last Updated**: 2026-04-21
- **Affected Users**: 20+ CorpSec | **Engineer Hours Saved**: 5/month
- **Description**: Automatically pull samples from Assembly Line (AL4) to Gruinard. Currently samples in AL4 are not accessible in Gruinard, requiring manual transfers.
- **Acceptance Criteria**:
  1. Query AL4 API to retrieve sample metadata
  2. Samples automatically synced to Gruinard storage
  3. Metadata preserved and indexed
  4. Engineers can search/access AL4 samples through Gruinard UI
  5. Sync runs on scheduled basis (daily or on-demand)
- **Technical Considerations**: AL4 API auth, SHA256 deduplication, incremental vs full sync, error handling
- **Work Done**: Feature request in design/planning phase.
- **Linked CRs**: None
- **Impact**: Centralizes sample access; eliminates manual transfers between systems

---

### [OpRes-EMEA-187]: [Gruinard][feature]: Push samples to Recorded Future for enrichment
- **Status**: Open
- **Priority**: High | **Labels**: CorpSec, FR | **Tags**: Gruinard
- **Created**: 2026-02-18 | **Last Updated**: 2026-04-13
- **Affected Users**: 20+ CorpSec | **Engineer Hours Saved**: 10/month
- **Description**: Push samples to Recorded Future for threat intelligence enrichment with quota management. Includes API key storage (Secrets Manager), quota tracking, 90% threshold prevention, enrichment results in Gruinard metadata, admin dashboard.
- **Acceptance Criteria**:
  1. Submit samples to Recorded Future API
  2. Secure API key storage (AWS Secrets Manager)
  3. Quota management tracking API usage
  4. Prevent submissions at 90% quota threshold
  5. Store enrichment results in Gruinard metadata
  6. View RF data in Gruinard UI
  7. Failed submissions logged and retried with backoff
  8. Admin dashboard for quota usage
- **Work Done**: Feature request in design phase. High priority.
- **Linked CRs**: None
- **Impact**: Automatic threat intelligence enrichment; reduces 10 hours/month manual work

---

## 3. Metrics & Operational Visibility

### [OpRes-EMEA-245]: Baseline Gruinard Metrics and Propose Roadmap
- **Status**: Open
- **Labels**: CorpSec, WBR | **Tags**: Gruinard (implied)
- **Created**: 2026-03-02 | **Last Updated**: 2026-03-29
- **Description**: Fix broken metrics on the Gruinard dashboard; Update ticket default severity from sev3 to sev 2.5; Export useful metrics to ORD Metrics central; Prioritize tasks on roadmap with respect to customer asks.
- **Work Done**: Actively worked on throughout March 2026.
- **Linked CRs**: None documented
- **Impact**: Improves operational visibility and roadmap prioritization for Gruinard

---

### [OpRes-EMEA-302]: Add Gruinard Operational Metrics to Page0 wiki
- **Status**: Open
- **Tags**: Gruinard
- **Created**: 2026-03-25 | **Last Updated**: 2026-03-30
- **Description**: No description provided. Task to add Gruinard operational metrics to the Page0 wiki.
- **Work Done**: Task created and updated within March 2026.
- **Linked CRs**: None
- **Impact**: Improves team visibility into Gruinard operational health

---

### [OpRes-EMEA-175]: [Gruinard][ticket-type-other]: Automate Gruinard metrics
- **Status**: Open
- **Labels**: WBR | **Tags**: Gruinard, ord-portal-river, requester-ORD, River-Helpfinder
- **Created**: 2025-06-04 | **Last Updated**: 2026-03-25
- **Creator**: hbevans | **Engineer Hours Saved**: 1/month
- **Description**: Gruinard metrics currently require manual run of a metrics AR each month to send metrics to ORD Metrics Central. Goal: Automatic running of the AR at end of each month.
- **Acceptance Criteria**: Engineer action no longer required to update Gruinard metrics.
- **Work Done**: Updated in March 2026 with attachments showing progress on automation.
- **Linked CRs**: None documented
- **Impact**: Eliminates monthly manual metrics collection effort

---

## Summary Table

| Ticket ID | Title | Status | Theme |
|-----------|-------|--------|-------|
| OpRes-EMEA-137 | Internet Connectivity in Gruinard | Open | Sandbox Connectivity |
| OpRes-EMEA-282 | Sandbox Internet Connectivity — Design Document | Open | Sandbox Connectivity |
| OpRes-EMEA-461 | Discontinue auto-detonation of samples on upload | Open | Sample Management |
| OpRes-EMEA-186 | Pull existing samples from AL4 to Gruinard | Open | Sample Management |
| OpRes-EMEA-187 | Push samples to Recorded Future for enrichment | Open | Sample Management |
| OpRes-EMEA-245 | Baseline Gruinard Metrics and Propose Roadmap | Open | Metrics |
| OpRes-EMEA-302 | Add Gruinard Operational Metrics to Page0 wiki | Open | Metrics |
| OpRes-EMEA-175 | Automate Gruinard metrics | Open | Metrics |

---

## Key CRs & Commits

| CR | Description | Ticket |
|----|-------------|--------|
| CR-266430198 | Squid proxy implementation for sandbox internet | OpRes-EMEA-137 |

---

## Overall Status

- **All 8 Gruinard tickets are Open** — none resolved in this period
- **Highest priority**: OpRes-EMEA-187 (Recorded Future integration, marked High)
- **Most progressed**: OpRes-EMEA-137 (Internet Connectivity) — has AppSec discussions, design doc, and implementation CR
- **Blocked**: Implementation work on internet connectivity blocked pending AppSec design approval (OpRes-EMEA-282)
- **Need By date missed**: OpRes-EMEA-137 had a need-by of 2026-04-16, still open as of May 2026
