# Project: Sandbox Internet Connectivity (Squid Proxy)

## Overview

| Field | Value |
|-------|-------|
| Timeline | January–April 2026 (design + implementation) |
| Tickets | OpRes-EMEA-137, OpRes-EMEA-282 |
| Status | In Progress (CRs open, AppSec approved) |
| CRs | CR-266430198, CR-266997215 |
| Packages Modified | AWS_Gruinard, AWS_Gruinard_SandboxCDK |
| Design Doc | D386471105 (AppSec approved) |

---

## Goal

Enable controlled outbound internet access from Gruinard sandbox VMs so security engineers can observe malware command-and-control (C2) callbacks, investigate malicious URLs, and perform realistic dynamic analysis — all while maintaining full audit logging and security controls.

---

## Situation (STAR)

Gruinard provides on-demand isolated sandbox VMs (Windows and Linux) for malware detonation. These sandboxes are intentionally air-gapped — no internet access. However, a critical use case emerged: a former InfoSec/Books security employee needed to investigate potentially malicious URLs from a compromised EC2 host. Without outbound internet, the sandbox couldn't observe C2 callbacks or resolve malicious domains, severely limiting dynamic analysis capabilities.

This was a security-sensitive feature: giving malware internet access requires careful controls to prevent the sandbox from being used as an attack platform. The solution needed AppSec review and approval before implementation.

---

## What I Did

### Phase 1: Design & AppSec Approval (Jan–Mar 2026)

1. **Wrote design document** (D386471105) covering:
   - Network architecture (proxy-based vs NAT gateway vs VPC peering)
   - Threat model (sandbox as attack platform, data exfiltration, lateral movement)
   - Security controls (egress filtering, logging, time-limited access)
   - Cost analysis
2. **Presented to AppSec** for review and approval
3. **Received approval** with conditions on logging and attribution

### Phase 2: Implementation (April 2026)

#### Squid Proxy EC2 Instance (AWS_Gruinard)

Built a forward HTTP proxy using Squid on Amazon Linux 2023:
- **Instance type**: t3.small (cost-effective for proxy workload)
- **IMDSv2 enforced** — prevents SSRF attacks against instance metadata
- **UserData script**: Installs and configures Squid, sets up logging, configures S3 VPC endpoint
- **Security Group**: Allows inbound from sandbox VMs only (port 3128), outbound to internet (80/443)
- **Proxy configuration**: Injected into sandbox VMs (Malnix Linux + Windows) via environment variables and WinHTTP settings

#### DNS Query Logging

- Route 53 Resolver query logging enabled for the sandbox VPC
- All DNS queries from sandbox VMs are logged to CloudWatch with 10-year retention
- Enables attribution: which sandbox resolved which domains

#### Audit Logging

- Squid access logs → CloudWatch Log Groups (persistent, 10-year retention)
- Logs capture: timestamp, source IP (sandbox), destination URL, HTTP method, response code
- Enables post-incident forensics: "what did this malware sample connect to?"

#### Cross-Account IAM (AWS_Gruinard_SandboxCDK)

- Added `ssm:GetParameters` to CrossAccountCFNRole for AMI lookup
- Added IAM permissions for CloudWatch Log Group creation and DNS query log association
- Added permissions boundary to OutboundProxyRole (defense-in-depth)
- Scoped `iam:PassRole` to specific proxy roles only
- Added `SourceAccount` condition to DNS log group resource policy

#### Sandbox VM Configuration

- Linux (Malnix): `http_proxy`/`https_proxy` environment variables pointing to proxy
- Windows: WinHTTP proxy settings with IMDS endpoint in bypass list
- Replaced IMDS curl with CloudFormation `Fn::Sub` for sandbox_id (more reliable)

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Sandbox Account                          │
│                                                          │
│  ┌──────────────┐     ┌──────────────┐                  │
│  │ Sandbox VM   │────▶│ Squid Proxy  │────▶ Internet    │
│  │ (malware)    │3128 │ (t3.small)   │80/443            │
│  └──────────────┘     └──────┬───────┘                  │
│         │                     │                          │
│         │ DNS queries         │ Access logs              │
│         ▼                     ▼                          │
│  ┌──────────────┐     ┌──────────────┐                  │
│  │ Route 53     │     │ CloudWatch   │                  │
│  │ Resolver     │     │ Log Groups   │                  │
│  │ Query Logs   │     │ (10yr retain)│                  │
│  └──────────────┘     └──────────────┘                  │
└─────────────────────────────────────────────────────────┘
```

---

## Security Controls

| Control | Implementation |
|---------|---------------|
| Egress filtering | Squid proxy (allowlist/denylist capable) |
| IMDSv2 enforcement | Prevents SSRF against proxy metadata |
| Permissions boundary | Limits what proxy role can do even if compromised |
| DNS logging | Full query log with 10-year retention |
| HTTP logging | Squid access logs with 10-year retention |
| Network isolation | Proxy only accepts connections from sandbox SG |
| Scoped IAM | PassRole limited to specific proxy roles |
| Source account conditions | Prevents cross-account resource policy abuse |
| Time-limited access | Sandbox auto-purge (EventBridge Scheduler) destroys proxy too |

---

## Technical Decisions & Trade-offs

1. **Squid proxy over NAT Gateway** — NAT Gateway provides transparent internet access but offers no URL-level logging or filtering. Squid gives full HTTP/HTTPS visibility, domain-level allowlisting capability, and detailed access logs. Trade-off: requires managing an EC2 instance, but the audit requirements made this necessary.

2. **Per-sandbox proxy instance** — Each sandbox gets its own proxy (created/destroyed with the sandbox CloudFormation stack). Trade-off: slightly higher cost vs shared proxy, but provides perfect attribution (all traffic from one proxy = one sandbox = one analyst's session) and eliminates cross-contamination risk.

3. **10-year log retention** — Security team requirement for forensic investigations. Trade-off: storage cost, but CloudWatch Logs are relatively cheap for text logs and the audit value is critical.

4. **IMDSv2 + Fn::Sub over IMDS curl** — Originally used `curl` to IMDS for sandbox_id in UserData. Replaced with CloudFormation `Fn::Sub` which is more reliable (no network dependency during boot) and works with IMDSv2's token requirement.

5. **Permissions boundary pattern** — Even though the proxy role has limited permissions, added a permissions boundary as defense-in-depth. If the role's trust policy is ever expanded, the boundary prevents privilege escalation.

---

## Challenges & How I Overcame Them

1. **AppSec concerns about malware using proxy as attack platform** — Addressed by: per-sandbox isolation, auto-purge TTL, full logging, and the fact that the proxy only forwards HTTP(S) — no raw TCP/UDP tunneling.

2. **Windows proxy configuration** — WinHTTP requires special handling. Had to add IMDS endpoint (169.254.169.254) to bypass list so Windows instances could still reach their own metadata service.

3. **Cross-account IAM complexity** — The sandbox runs in a separate AWS account. Had to carefully scope the CrossAccountCFNRole to allow creating log groups and resolver associations without granting overly broad permissions.

4. **S3 VPC endpoint policy** — Proxy needed to reach S3 for package installation (yum repos) but the VPC endpoint policy was too restrictive. Fixed by adding appropriate policy statements.

---

## Impact & Results

| Metric | Before | After |
|--------|--------|-------|
| Dynamic analysis capability | Limited (no C2 observation) | Full (observe callbacks, resolve domains) |
| Malicious URL investigation | Impossible in sandbox | Fully supported |
| Audit trail | None (no internet = no traffic) | Complete DNS + HTTP logs |
| Security posture | Air-gapped (secure but limited) | Controlled access (secure AND capable) |

- Unblocks a critical security investigation workflow
- Enables realistic malware behavior observation (C2 callbacks, domain resolution, payload downloads)
- Full forensic audit trail for every connection attempt
- Pattern reusable for future controlled-access features

---

## Interview Talking Points

- **Security-first design**: Wrote design doc, got AppSec approval, implemented defense-in-depth (permissions boundaries, scoped IAM, logging)
- **Cross-account infrastructure**: Managed IAM and resources across two AWS accounts with least-privilege
- **Trade-off analysis**: Chose Squid over NAT Gateway for auditability; per-sandbox proxy over shared for attribution
- **End-to-end ownership**: Design doc → AppSec review → implementation → cross-account IAM → VM configuration
- **Operational excellence**: 10-year audit logs, auto-cleanup via sandbox TTL, no manual maintenance
- **Stakeholder management**: Balanced security team's audit requirements with analyst's usability needs
