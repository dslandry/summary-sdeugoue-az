# Kamerad-Related Tickets & Tasks (sdeugoue)

> Extracted from session 19fa475e | Source: /home/sdeugoue/.omkc/sessions/19fa475e.json
> Covers: January 2025 – May 2026

---

## Summary

**10 tickets/tasks** directly related to Kamerad were found across the session data. The work spans:
- **THF/ESC Region Migration** (Feb–Jun 2025): Dependency investigation for expanding Kamerad to THF/ESC partitions
- **ESC Codebase Audit** (Mar 2025): Full audit of Kamerad dependencies for multi-partition enabling
- **EUSC Operations** (Jan 2026): OpenSearch Lambda fix in EUSC partition
- **UX Improvements** (Jan–Mar 2026): Instance restriction and Quarry UI link for ESC
- **Pipeline Maintenance** (Feb 2026): Unblocking AWSSECKamerad pipeline
- **CN Partition Access** (Mar 2026): S3 bucket access for CN partition
- **Asset Configuration** (Nov 2025–Apr 2026): Ongoing maintenance checklist for Kamerad

---

## Ticket Details

### 1. [D212077194]: ELB V2 THF Availability

| Field | Value |
|-------|-------|
| **Status** | Open (Assigned) |
| **Severity** | Sev-3 |
| **Created** | 2025-02-19 |
| **Updated** | 2025-02-27 |
| **Requester** | sdeugoue |
| **Assigned Group** | ELB Region Builds |

**Description**: sdeugoue's team is building Kamerad (https://kameradv2.cse.security.aws.dev/) — a tool serving cloudsec incident responders — and plans to expand to the THF region with IA target of 2025-06-31. ELB V2 is a dependency. The IA RIP status on ELBV2 THF build is 294 days late, while ELB v1 THF has an IA ECD of 2025-06-02. Question: Does ELB team plan to migrate ELBV2 on THF?

**Outcome**: No response from ELB team. First Contact SLA expired. Ticket remains open.

**Related**: D208534600 (Quarry THF), part of Kamerad THF migration effort.

---

### 2. [D208534600]: Quarry availability in THF

| Field | Value |
|-------|-------|
| **Status** | Open (reopened) |
| **Severity** | Sev-3 |
| **Created** | 2025-02-10 |
| **Updated** | 2025-02-25 |
| **Requester** | sdeugoue |
| **Assignee** | immalaga |
| **Assigned Group** | asde-diver-ops |

**Description**: Kamerad uses Quarry to pull logs into S3 buckets for Splunk analysis. Planning to migrate to ESC partition starting with THF. Quarry marked "NOT_PLANNED" for THF on RMS.

**Key findings from conversation**:
- Quarry ECD for RBA completion: 2025-05-31
- THF region estimated launch: 2026-01-22, so Quarry GA ECD: 2026-02-22
- Kamerad currently GA in: us-east-1, us-west-1, us-west-2, us-gov-west-1, cn-north-1, us-iso-east-1, us-isob-east-1
- Alternative discussed: Using cloudhound directly instead of Kamerad if dependencies allow
- xan (Basin team) noted cloudhound for CloudResponse is not planned for THF at region launch

**Related**: D212077194 (ELB V2 THF), part of Kamerad THF migration effort.

---

### 3. [D210196712 / Kamerad-118]: [OpRes][ESC][Kamerad] Audit Codebase for multi-partition enabling

| Field | Value |
|-------|-------|
| **Status** | Closed |
| **Severity** | Sev-5 |
| **Created** | 2025-02-14 |
| **Resolved** | 2025-03-13 |
| **Requester** | pid |
| **Assignee** | sdeugoue |
| **Resolved by** | sdeugoue |
| **Assigned Group** | AWS Security OpRes |

**Description**: Audit the Kamerad codebase for ESC (European Sovereign Cloud) multi-partition dependencies.

**What was done**:
- sdeugoue investigated all dependencies for Kamerad ESC deployment
- Created Quip document: https://quip-amazon.com/NtXUAj0w7VOb/ESC-Kamerad
- Identified 2 risky dependencies for ECD 2025-09-30:
  1. **Quarry**: Quarry and Basin will merge; confirmation that features will be available on ESC
  2. **Elastic Load Balancer v2**: RBA shows no active build (likely an error); workarounds possible using ELBv1 but time estimate unknown
- Corrected incorrect dependencies in original template

**Related**: Parent task ff3e18ea-79cb-468d-9ecd-6367f45c40f8

---

### 4. [Kamerad-130 / D246521578]: [OpRes][ESC] Kamerad Update Kamerad to work with the newly released Quarry/Basin UI on THF

| Field | Value |
|-------|-------|
| **Status** | Open (Assigned) |
| **Severity** | None specified |
| **Created** | 2025-05-22 |
| **Updated** | 2025-06-03 |
| **Requester** | sdeugoue |
| **Assigned Group** | AWS Security OpRes |

**Description**: The Quarry/Basin team will release a new UI which may require adjustments on Kamerad. Quarry IA availability planned for 2025-08-26 per ticket DIVER-2014.

**What was done**: Ticket created by sdeugoue. Estimated start: 2025-08-26, estimated completion: 2025-09-11. Updated by hbevans on 2025-06-03.

**Related**: DIVER-2014, parent task ff3e18ea-79cb-468d-9ecd-6367f45c40f8

---

### 5. [TRINTEG-133704]: Log Dive Workflow test ticket (Kamerad stack test)

| Field | Value |
|-------|-------|
| **Status** | Open (Assigned) |
| **Severity** | Sev-3 |
| **Created** | 2025-04-07 |
| **Updated** | 2025-05-02 |
| **Requester** | sdeugoue |
| **Assigned Group** | AWS SecOps Transduction - Test |

**Description**: Log Dive Workflow test execution. Kamerad stack created successfully but Quarry job submission encountered an error.

**What was done**: Test ticket. Kamerad stack created (URL: https://kameradv2.cse.security.aws.dev/stack/42c5a7a935a2). Quarry job submission failed.

**Related**: TRINTEG-124783

---

### 6. [OpRes-EMEA-57]: Investigate Kamerad EUSC OpenSearch Lambda-Fault-Count-Warning

| Field | Value |
|-------|-------|
| **Status** | Closed |
| **Severity** | N/A (Taskei) |
| **Created** | 2025-11-18 |
| **Resolved** | 2026-01-19 |
| **Assignee** | sdeugoue |
| **Creator** | qbs |
| **Room** | AWS Security - OpRes |

**Description**: Follow-up on previous SEV-2 (H6030598). Lambda experiencing 502 Bad Gateway error when indexing to OpenSearch. Error in `kamerad/handlers/ddb_to_opensearch.py` at line 43 in `handler` function when calling `client.index()`. TransportError(502) propagates through opensearchpy transport layer.

**What was done**: sdeugoue commented "Opensearch issue fixed on Kamerad during ESC partition expansion" on 2026-01-19. Task closed.

**Related**: SEV-2 H6030598

---

### 7. [OpRes-EMEA-119]: Kamerad EUSC - UX Improvements

| Field | Value |
|-------|-------|
| **Status** | Closed |
| **Severity** | N/A (Taskei) |
| **Created** | 2026-01-28 |
| **Resolved** | 2026-03-06 |
| **Assignee** | sdeugoue |
| **Creator** | sdeugoue |
| **Room** | AWS Security - OpRes |
| **Time Spent** | 4 hours |

**Description**: Two UX improvements for Kamerad EUSC:
1. **Restrict available instances on EUSC**: Only `c7i.4xlarge` is available on Kamerad ESC — must be enforced as users may select wrong instance
2. **Provide link to Quarry UI**: Kamerad should provide link to https://web.shared.quarry.security.a2z.eu/#/submit on the UI

**What was done**: CR-256689172 published 2026-02-26. Fix deployed in prod 2026-03-06.

**Related**: CR-256689172

---

### 8. [OpRes-EMEA-154]: Unblock Kamerad pipeline

| Field | Value |
|-------|-------|
| **Status** | Open |
| **Severity** | N/A (Taskei) |
| **Created** | 2026-02-13 |
| **Updated** | 2026-02-17 |
| **Assignee** | sdeugoue (inferred) |

**Description**: Unblock the AWSSECKamerad pipeline. Pipeline URL: https://pipelines.amazon.dev/pipelines-wip/AWSSECKamerad

**What was done**: Task created and updated in Feb 2026. Status unclear.

**Related**: AWSSECKamerad pipeline

---

### 9. [OpRes-21137 / P396378066]: Need S3 access to 212320267879 (CN partitions) — Kamerad Bucket

| Field | Value |
|-------|-------|
| **Status** | Closed |
| **Severity** | Sev-3 |
| **Created** | 2026-03-10 |
| **Resolved** | 2026-03-10 (same day) |
| **Requester** | (Cloud Security Response team) |
| **Resolved by** | sdeugoue |

**Description**: Request for AWS Cloud Security Response team to have S3 operations access on Kamerad Bucket in CN partition for uploading heavy files.

**What was done**: sdeugoue created S3Uploader role on https://isengard.bjs.aws-border.cn/manage-accounts/212320267879/console-roles. Resolved same day.

---

### 10. [ASSETS-25]: Kamerad (Asset Configuration)

| Field | Value |
|-------|-------|
| **Status** | Open |
| **Severity** | High (Taskei) |
| **Created** | 2025-11-05 |
| **Updated** | 2026-04-02 |
| **Labels** | Maintenance, WBR |

**Description**: Kamerad asset configuration checklist:
- [X] THF Accounts configuration with `aws-opres-esc-rotation` configured as Operators
- [X] Runbook existence
- [X] Limina Configuration
- [ ] Black Mirror Configuration ← **PENDING**
- [X] CTI Configuration: configured to page the right oncall rotation

**What was done**: Ongoing maintenance. Black Mirror Configuration still pending as of April 2026.

---

## Key References

| Resource | URL |
|----------|-----|
| Kamerad V2 (Production) | https://kameradv2.cse.security.aws.dev/ |
| ESC Kamerad Dependencies Doc | https://quip-amazon.com/NtXUAj0w7VOb/ESC-Kamerad |
| AWSSECKamerad Pipeline | https://pipelines.amazon.dev/pipelines-wip/AWSSECKamerad |
| Quarry UI (ESC) | https://web.shared.quarry.security.a2z.eu/#/submit |
| CN Partition Account | 212320267879 |

## Kamerad Regions (as of Feb 2025)

Currently GA in: us-east-1, us-west-1, us-west-2, us-gov-west-1, cn-north-1, us-iso-east-1, us-isob-east-1

Expansion targets: THF (European Sovereign Cloud / ESC partition)
