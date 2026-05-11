# Gruinard-Related Commits — January to May 2026

**Author:** sdeugoue (Serge Deugoue)
**Extracted from:** Monthly commit reports (Jan–May 2026)

---

## January 2026

**No Gruinard-related commits.**

---

## February 2026

**No Gruinard-related commits.**

---

## March 2026

### Commits

| Date | Repository | Hash | Message | CR |
|------|-----------|------|---------|-----|
| 2026-03-12 | AWS_GruinardCDK | `b32ee8e4` | fix(monitoring): fix MalformedQueryException in automation metadata widgets | CR-259737413 |
| 2026-03-13 | AWS_GruinardCDK | `03de6fc2` | Bump DLQ alarm severity to SEV2.5 for prod stage | CR-260023063 |
| 2026-03-24 | ORDMetricsCDK | `9eaa7490` | feat(tenants): Add Gruinard tenant for ORDMetrics integration | CR-262435172 |
| 2026-03-24 | AWS_Gruinard | `b8f91196` | feat(metrics): Add UnzipCount and CleanSweepSampleCount EMF metrics | CR-262434701 |
| 2026-03-24 | AWS_GruinardCDK | `940e3f1e` | feat(monitoring): Add ORDMetrics OAM Link for CloudWatch metric streaming | CR-262434701 |
| 2026-03-24 | ORDMetricsCDK | `ba60852e` | provide OAM sink access to gruinard gamma and prod accounts | CR-262485660 |

---

## April 2026

### Commits

| Date | Repository | Hash | Message | CR |
|------|-----------|------|---------|-----|
| 2026-04-20 | AWS_Gruinard | `6690650c` | Add Assembly Line as sample source | CR-264563413 |
| 2026-04-20 | AWS_Gruinard_Frontend | `14c57176` | Add Assembly Line as Step 3 sample source in search | CR-264563413 |
| 2026-04-20 | AWS_GruinardCDK | `f9c8856c` | Add Assembly Line source Lambdas and API routes | CR-264563413 |
| 2026-04-21 | AWS_Gruinard | `b2d435bc` | feat(metrics): Add VTDownload and AL4Download EMF metrics | CR-268890667 |
| 2026-04-10 | AWS_Gruinard | `f425ba31` | Add Outbound Proxy for sandbox internet connectivity | CR-266430198 (OPEN) |
| 2026-04-21 | AWS_Gruinard | `dab6b4be` | Replace IMDS curl with Fn::Sub for sandbox_id | CR-266430198 (OPEN) |
| 2026-04-21 | AWS_Gruinard | `02ab99c1` | Add IMDS endpoint to WinHTTP bypass list | CR-266430198 (OPEN) |
| 2026-04-27 | AWS_Gruinard | `edb3fd9a` | wip | CR-266430198 (OPEN) |
| 2026-04-30 | AWS_Gruinard | `55120344` | Fix proxy UserData: IMDSv2, S3 VPC endpoint policy, squid config | CR-266430198 (OPEN) |
| 2026-04-30 | AWS_Gruinard | `ec6c602a` | Add permissions boundary to OutboundProxyRole | CR-266430198 (OPEN) |
| 2026-04-13 | AWS_Gruinard_SandboxCDK | `09519c53` | Add persistent CloudWatch Log Groups for proxy audit logs | CR-266997215 (OPEN) |
| 2026-04-27 | AWS_Gruinard_SandboxCDK | `bdabf78b` | fix(iam): Add ssm:GetParameters to CrossAccountCFNRole for AMI lookup | CR-266997215 (OPEN) |
| 2026-04-30 | AWS_Gruinard_SandboxCDK | `64bf20f4` | Add IAM and DNS query logging permissions for CrossAccountCFNRole | CR-266997215 (OPEN) |
| 2026-04-30 | AWS_Gruinard_SandboxCDK | `32c79f66` | Add List permissions for resolver query log, scope PassRole | CR-266997215 (OPEN) |
| 2026-04-30 | AWS_Gruinard_SandboxCDK | `d229853c` | Add permissions boundary for sandbox proxy roles | CR-266997215 (OPEN) |
| 2026-04-30 | AWS_Gruinard_SandboxCDK | `c80699fa` | Add SourceAccount condition to DNS log group resource policy | CR-266997215 (OPEN) |

---

## May 2026 (partial: May 1–6)

**No Gruinard-related commits.**

---

## Grouped by Feature/Theme

### 1. ORDMetrics Automation (March 2026)
**Ticket:** OpRes-EMEA-175 — Automate Gruinard metrics
**Goal:** Replace manual monthly metrics_notebook.py with automated daily publishing to ORD Metrics Central.

| CR | Description | Packages |
|----|-------------|----------|
| CR-262434701 | Emit UnzipCount and CleanSweepSampleCount EMF metrics; Add OAM Link for metric streaming | AWS_Gruinard, AWS_GruinardCDK |
| CR-262435172 | Onboard Gruinard as ORDMetrics tenant (Athena view, time_saved lookup table, TimeSavedPublisherLambda) | ORDMetricsCDK |
| CR-262485660 | Grant OAM sink access to Gruinard gamma and prod accounts | ORDMetricsCDK |

**Metrics defined:**
- `UnzipCount` — ~12 mins saved per extraction
- `CleanSweepSampleCount` — ~6 mins saved per sample

**Accounts:** beta (109772645795), gamma (071635261348), prod (729044788820)

### 2. Monitoring & Alarming (March 2026)

| CR | Description | Package |
|----|-------------|---------|
| CR-259737413 | Fix MalformedQueryException in automation metadata dashboard widgets | AWS_GruinardCDK |
| CR-260023063 | Bump DLQ alarm severity to SEV2.5 for prod stage | AWS_GruinardCDK |

### 3. Assembly Line (AL4) Sample Source (April 2026)
**Ticket:** OpRes-EMEA-186
**Goal:** Add Assembly Line AL4 as a third-step sample source (after Gruinard local + VirusTotal).

| CR | Description | Packages |
|----|-------------|----------|
| CR-264563413 | Full AL4 integration: backend (bytebox_client, check/download handlers), CDK (Lambdas, API routes, IAM), Frontend (search UX) | AWS_Gruinard, AWS_GruinardCDK, AWS_Gruinard_Frontend |
| CR-268890667 | Add VTDownload and AL4Download EMF metrics for ORDMetrics tracking | AWS_Gruinard |

**Flow:** SHA256 search → not in Gruinard → not in VirusTotal → check AL4 → offer download → ingest via S3 pipeline.

### 4. Sandbox Internet Connectivity (April 2026, in progress)
**Ticket:** OpRes-EMEA-137 — Internet Connectivity in Gruinard
**Design:** D386471105 (approved by AppSec)
**Goal:** Controlled outbound internet access from sandbox VMs via Squid HTTP proxy.

| CR | Description | Package | Status |
|----|-------------|---------|--------|
| CR-266430198 | Outbound Proxy EC2 (AL2023, Squid), SecurityGroups, UserData, proxy config for Malnix/Windows VMs | AWS_Gruinard | OPEN |
| CR-266997215 | SSM permissions for AMI lookup, CloudWatch Log Groups for proxy/DNS audit, permissions boundaries | AWS_Gruinard_SandboxCDK | OPEN |

**Key design decisions:**
- Squid proxy on t3.small AL2023 instance
- IMDSv2 enforced
- Permissions boundary on proxy role
- DNS queries routed to VPC resolver with logging
- 10-year log retention for audit
- Pending: DNS egress (UDP 53), HTTP egress (TCP 80), attribution in logs

---

## All Code Reviews Referenced

| CR | Title | Status | Approver(s) | Month |
|----|-------|--------|-------------|-------|
| CR-259737413 | fix(monitoring): fix MalformedQueryException in automation metadata widgets | SHIPPED | qri | Mar |
| CR-260023063 | Bump DLQ alarm severity to SEV2.5 for prod stage | SHIPPED | qri | Mar |
| CR-262434701 | feat: Automate Gruinard time_saved metrics via ORDMetrics | SHIPPED | qri | Mar |
| CR-262435172 | feat(tenants): Onboard Gruinard to ORDMetrics | SHIPPED | qri | Mar |
| CR-262485660 | provide OAM sink access to gruinard gamma and prod accounts | SHIPPED | qbs, qri | Mar |
| CR-264563413 | Add Assembly Line (AL4) as a sample source | SHIPPED | qri | Apr |
| CR-268890667 | feat(metrics): Add VTDownload and AL4Download EMF metrics | SHIPPED | qri | Apr |
| CR-266430198 | Gruinard Sandbox Connectivity | OPEN | — | Apr |
| CR-266997215 | fix(sandbox): Add SSM and internet connectivity permissions | OPEN | — | Apr |

---

## All Tickets/SIMs Referenced

| Ticket | Title | Status | Context |
|--------|-------|--------|---------|
| OpRes-EMEA-175 | Automate Gruinard metrics | Closed (2026-03-25) | ORDMetrics automation |
| OpRes-EMEA-186 | (Assembly Line sample source) | Referenced | AL4 integration |
| OpRes-EMEA-137 | Internet Connectivity in Gruinard | Open | Sandbox proxy |
| D386471105 | AppSec design for sandbox connectivity | Approved | Design doc for CR-266430198 |

---

## Repositories Involved

- **AWS_Gruinard** — Python backend (Lambda handlers)
- **AWS_GruinardCDK** — Infrastructure (CDK/TypeScript)
- **AWS_Gruinard_Frontend** — React UI
- **AWS_Gruinard_SandboxCDK** — Sandbox infrastructure (CDK)
- **ORDMetricsCDK** — ORD Metrics Central tenant onboarding

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Total Gruinard commits (merged) | 6 (March) + 4 (April shipped) = 10 |
| Total Gruinard commits (open CRs) | 12 (April) |
| Shipped CRs | 7 |
| Open CRs | 2 |
| Tickets resolved | 1 (OpRes-EMEA-175) |
| Tickets in progress | 1 (OpRes-EMEA-137) |
