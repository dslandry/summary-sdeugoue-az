# Monthly Commit Report — sdeugoue — April 2026

**Author:** Serge Deugoue (sdeugoue@amazon.fr)
**Period:** 2026-04-01 to 2026-04-30
**Total Commits Merged to Mainline:** 11
**Total Code Reviews:** 7 (5 shipped, 2 open)
**Repositories Touched:** AWS_Gruinard, AWS_Gruinard_Frontend, AWS_GruinardCDK, AWS_Gruinard_SandboxCDK, TransductionLambda, TransductionWorkflowsCDK, TransductionFrontendCDK, BrazilWorkspaceManagerCli

---

## Summary of Work Streams

| Work Stream | CRs | Status |
|---|---|---|
| LLM Summary Alarming (COE-385001) | CR-266129285 | SHIPPED |
| LLM Summary Alarm Severity Upgrade | CR-266410613 | SHIPPED |
| LLM Summary Canonical Log Lines | CR-265895856 | PENDING |
| Assembly Line (AL4) Sample Source | CR-264563413 | SHIPPED |
| Assembly Line EMF Metrics | CR-268890667 | SHIPPED |
| CloudFront Signer Auth Hardening | CR-268661583 | SHIPPED |
| Gruinard Sandbox Internet Connectivity | CR-266430198 | OPEN |
| Sandbox CDK Permissions + Log Groups | CR-266997215 | OPEN |

---

## CR #1: CR-266129285 — [COE-385001 AI#7] Add CloudWatch alarm on LLM summary section count

- **URL:** https://code.amazon.com/reviews/CR-266129285
- **Status:** SHIPPED (2026-04-09)
- **Approved by:** axp
- **Category:** telemetry
- **Packages:** TransductionLambda, TransductionWorkflowsCDK
- **Approvals overridden by:** sdeugoue (reason: "No business logic changed. CR is focused on the addition of a metric and an alarm")

### Description

Add a CloudWatch metric (SummarySectionCount) emitted after each LLM summary parse, and a composite alarm that fires when any tenant produces summaries with 0 sections for a sustained period.

**TransductionLambda:**
- Emit `SummarySectionCount` metric in `generate_and_validate_summary()` after `_parse_llm_response_to_summaries()` returns, to the `Transduction/LLMSummary` namespace with Tenant+Workflow dimensions.

**TransductionWorkflowsCDK:**
- Per-tenant child alarm: `Minimum(SummarySectionCount) < 1` over 3 consecutive 5-min periods, `TreatMissingData: NOT_BREACHING`, `actionsEnabled: false`.
- Composite alarm aggregating all tenant child alarms with `AlarmRule.anyOf()`, fires SIM ticket when any tenant triggers.
- Dashboard widget showing Min/Avg section count with alarm threshold annotation.

### Commits

| Hash | Date | Package | Message |
|---|---|---|---|
| `d4ed8259d63b498391cd86257a253c89d17365e1` | 2026-04-09T13:50:23Z | TransductionLambda | Emit SummarySectionCount CloudWatch metric after LLM summary parsing |
| `8f550660081a35eca4d11e98cc07d3daa2645718` | 2026-04-09T14:27:45Z | TransductionWorkflowsCDK | Add CloudWatch alarm and composite alarm for LLM summary 0 sections |
| `a69ff7592ca89cc5a58d6640ee4aa96d45e44989` | 2026-04-09T14:27:45Z | TransductionWorkflowsCDK | Set empty sections composite alarm severity to SEV3 for initial deployment |

### Files Changed
- `src/transduction_lambda/lib/workflows/summary/generation/generation.py`
- `lib/constructs/tenant_monitoring.ts`
- `lib/stacks/composite-alarms-stack.ts`

### Linked Ticket: OpRes-EMEA-268

- **URL:** https://taskei.amazon.dev/tasks/OpRes-EMEA-268
- **Referenced in:** commit body ("Issue: https://taskei.amazon.dev/tasks/OpRes-EMEA-268")
- **Context:** COE-385001 Action Item #7 — add alarming on LLM summary section count to detect regressions where summaries produce 0 sections.

---

## CR #2: CR-266410613 — Upgrade empty sections composite alarm severity to SEV2.5

- **URL:** https://code.amazon.com/reviews/CR-266410613
- **Status:** SHIPPED (2026-04-10)
- **Approved by:** axp
- **Package:** TransductionWorkflowsCDK

### Commit

| Hash | Date | Package | Message |
|---|---|---|---|
| `b7a3e79de1ecaa1aec34b54ae092f2807b97357f` | 2026-04-10T12:08:25Z | TransductionWorkflowsCDK | Upgrade empty sections composite alarm severity to SEV2.5 |

### Files Changed (2 total)
- `lib/stacks/composite-alarms-stack.ts` (severity upgrade from SEV3 to SEV2.5)

---

## CR #3: CR-265895856 — [TransductionLambda] Add canonical log line to LLM summary workflow

- **URL:** https://code.amazon.com/reviews/CR-265895856
- **Status:** PENDING (revision 2, created 2026-04-09)
- **Reviewers:** axp, jeanschn, transduction team
- **Category:** feature
- **Package:** TransductionLambda

### Description

Add a structured observability event (LLMSummaryObservabilityEvent) emitted as a single canonical log line at the end of each successful llm_summary workflow run. This provides per-run visibility into identity, timing, context, and per-persona execution details (summary generation, sauron writes, auto updates, smart merges, incremental retries).

The canonical log line is only emitted for successful workflow completions. Workflow failures are already captured by existing alarms that provide full stack traces, so duplicating error observability here is unnecessary.

Implemented as a proof of concept on the llm summary workflow and may be generalised to other workflows in the future.

### Commits (in CR branch, not yet merged)

| Hash | Date | Message |
|---|---|---|
| `91393c081dfbce3472c3b140fe8ce31913d0e9cb` | 2026-04-09T15:17:03Z | feat(llm_summary): add canonical log line observability PoC |
| `4660aee2bd33529740d41023817f9ce8d435c919` | 2026-04-09T15:25:35Z | refactor(observability): rename persona_details to persona_output |

### Files Changed
- `src/transduction_lambda/workers/workflows/llm/summary/llm_summary_workflow.py`
- `src/transduction_lambda/workers/workflows/llm/summary/observability.py` (NEW)

### Review Comments Summary
1. **AutoSDE (workflow-failure-routing rule):** Guideline violation — new `failure_routing` uses `FailureSeverity.SEV_2_5` (business-hours paging). Recommends starting at SEV_3 first.
2. **AutoSDE:** Bug — canonical log line is never emitted on failure. Recommends `try/finally` pattern.
3. **AutoSDE:** `personas` field duplicates data from `persona_output` keys. Recommends using Pydantic `@computed_field`.

---

## CR #4: CR-264563413 — [AWS_Gruinard + 2 more] Add Assembly Line (AL4) as a sample source

- **URL:** https://code.amazon.com/reviews/CR-264563413
- **Status:** SHIPPED (2026-04-20)
- **Approved by:** qri
- **Category:** feature
- **Packages:** AWS_Gruinard, AWS_GruinardCDK, AWS_Gruinard_Frontend
- **Revisions:** 8

### Description

Adds Assembly Line AL4 as a third-step sample source in Gruinard, following the same pattern as the existing VirusTotal integration.

**Search flow:** When a user searches for a SHA256 hash that is not found in Gruinard or VirusTotal, Gruinard now checks Assembly Line (AL4). If found, the user is offered a "Request sample from Assembly Line" button that downloads the binary and ingests it through the existing S3 pipeline.

**AWS_Gruinard (Python backend):**
- bytebox_client.py: Added search_by_sha256() and download_file() to ByteBoxClient. AL4 uses the same API, SigV4 auth, and cross-account role as the existing ByteBox analyzer.
- bytebox/al4.py: New check_handler (GET /assemblyline/check/{sha256}) and download_handler (POST /assemblyline/request). Downloads binary from AL4 and puts it in gruinard-raw-{stage}, triggering the existing S3 ingestion pipeline.

**AWS_GruinardCDK (infrastructure):**
- constants.ts: Added 'AssemblyLine' to ACCEPTED_SAMPLE_SOURCES.
- analysisStack.ts: Two new DeploymentLambdas (gruinard-al4-check, gruinard-al4-download), IAM policies reusing the ByteBox cross-account role, raw bucket write grant, API Gateway routes, and CORS config.

**AWS_Gruinard_Frontend (React UI):**
- sample-index.tsx: AL4 check after sample is not found in gruinard, "Sample found in Assembly Line" info alert, and "Request sample from Assembly Line" button following the same UX pattern as VirusTotal.

### Commits Merged to Mainline

| Hash | Date | Package | Message |
|---|---|---|---|
| `6690650cfe22db284fa84763056311f5275ee0e1` | 2026-04-20T15:40:42Z | AWS_Gruinard | Add Assembly Line as sample source |
| `14c5717696caff209029d9a5bd141c60574f0194` | 2026-04-20T15:40:39Z | AWS_Gruinard_Frontend | Add Assembly Line as Step 3 sample source in search |
| `f9c8856c0646aa7bfa522593ce7d2d8586db2dcb` | 2026-04-20T15:40:37Z | AWS_GruinardCDK | Add Assembly Line source Lambdas and API routes |

### Files Changed
- `src/aws_gruinard/handler/analysis/bytebox/al4.py` (NEW)
- `src/aws_gruinard/handler/analysis/bytebox/bytebox_client.py`
- `test/test_handler_al4.py` (NEW)
- `Config`
- `lib/constants.ts`
- `lib/stacks/analysisStack.ts`
- `src/pages/sample/sample-index.tsx`

### Linked Ticket: OpRes-EMEA-186

- **URL:** https://taskei.amazon.dev/tasks/OpRes-EMEA-186
- **Referenced in:** CR description

---

## CR #5: CR-268890667 — feat(metrics): Add VTDownload and AL4Download EMF metrics

- **URL:** https://code.amazon.com/reviews/CR-268890667
- **Status:** SHIPPED (2026-04-30)
- **Approved by:** qri
- **Package:** AWS_Gruinard

### Commit

| Hash | Date | Package | Message |
|---|---|---|---|
| `b2d435bc52dc9064bd1b70091494a2e8066dcc8d` | 2026-04-21T09:53:02Z | AWS_Gruinard | feat(metrics): Add VTDownload and AL4Download EMF metrics |

### Files Changed (5 total)
- EMF metric emission for VirusTotal and Assembly Line download operations

---

## CR #6: CR-268661583 — Migrate CloudFront Signer to V2 API + EXTERNAL_JS

- **URL:** https://code.amazon.com/reviews/CR-268661583
- **Status:** SHIPPED (2026-04-20)
- **Approved by:** ayoubom, yboufata
- **Category:** infra
- **Package:** TransductionFrontendCDK

### Description

Migrates all CloudFront Signer usages in TransductionFrontendCDK from the legacy /sign API to V2 + EXTERNAL_JS, as required by the Auth Hardening Campaign (ticket P376880545).

Changes:
- frontend.ts: Added EXTERNAL_JS + V2 to CloudFrontSigner for StaticWebsite
- website.ts: Added EXTERNAL_JS + V2 to both CloudFrontSigner (StaticWebsite) and DistributionSigner.apply() (standalone Distribution)
- Removed per-partition authorizerJavaScriptSource since EXTERNAL_JS is now universal for both AWS and AWS_CN
- V2 properties placed after ...signerOptions spread to prevent accidental override

Post-deploy: Invalidate CloudFront cache for 403.html. Verify by checking Midway redirect URL contains /v2/authorize.

### Commit

| Hash | Date | Package | Message |
|---|---|---|---|
| `5b19dceed33910df4e4438aad3c1134cb399a8a0` | 2026-04-20T12:51:48Z | TransductionFrontendCDK | Migrate CloudFront Signer to V2 API + EXTERNAL_JS (Auth Hardening P376880545) |

### Files Changed
- `lib/stacks/frontend.ts`
- `lib/stacks/website.ts`

### Linked Ticket: P376880545

- **URL:** https://i.amazon.com/P376880545
- **Context:** Auth Hardening Campaign — CloudFront Signer migration to V2 API

---

## CR #7: CR-266430198 — Gruinard Sandbox Connectivity

- **URL:** https://code.amazon.com/reviews/CR-266430198
- **Status:** OPEN (created 2026-04-10, last updated 2026-04-30)
- **Reviewers:** qri, cjq, transduction team, gruinard team
- **Category:** feature
- **Package:** AWS_Gruinard

### Description

Implements approved AppSec design (D386471105) for controlled outbound internet access from Gruinard sandbox VMs via a dedicated Squid HTTP proxy.

Changes:
- sandbox.yaml: New OutboundProxy EC2 (AL2023, t3.small), SecurityGroup, IAM role, UserData with squid + CloudWatch agent, updated Malnix/Windows SGs and UserData for proxy config
- sandboxStack.ts: SSM lookup for latest AL2023 AMI, passed as env var to sandbox Lambdas
- Added 169.254.169.254 (EC2 IMDS endpoint) to the WinHTTP proxy bypass list to prevent metadata requests from being routed through the proxy

### Commits in CR (not yet merged)

| Hash | Date | Message |
|---|---|---|
| `f425ba31813878b31be09bacace365a19dc92cc6` | 2026-04-10T14:18:05Z | Add Outbound Proxy for sandbox internet connectivity |
| `dab6b4be20e78a861f1bfb8c051db729280c7b54` | 2026-04-21T11:01:27Z | Replace IMDS curl with Fn::Sub for sandbox_id, add instance_id to proxy logs |
| `02ab99c1c214cea23f955e86a97669e8d895c185` | 2026-04-21T14:45:51Z | Add IMDS endpoint to WinHTTP bypass list, add uppercase proxy env vars |
| `edb3fd9a07b715e9151319de9a09b0372140c4ed` | 2026-04-27T15:40:49Z | wip |
| `55120344be219ad1d5fcdaeb749db94cd40bfa6e` | 2026-04-30T08:48:03Z | Fix proxy UserData: IMDSv2, S3 VPC endpoint policy, squid config, CFN-native AMI resolution |
| `ec6c602a32e993bb90766ebca9f26efda4eddefd` | 2026-04-30T09:41:25Z | Add permissions boundary to OutboundProxyRole |

### Files Changed
- `configuration/sandbox.yaml` (major additions: ~200 lines)
- `src/aws_gruinard/handler/sandbox/create_sandbox.py` (minor whitespace)

### Review Comments Summary (Human)
- **qri:** "Let's use defense in depth principle and make that range smaller here what probably makes more sense is `10.0.0.0/16`" (re: Squid ACL)
- **qri:** "We might need to allow DNS as well otherwise the engineers might not be able to resolve C2 dns. Perhaps http as well?"
- **qri:** "Where are the DNS logs?" / "From these logs how will we be able to get back to a customer from a specific dns query?"
- **sdeugoue:** "proxy instance only accepts ingress from malnix and windows instances as per the security group rules"
- **sdeugoue:** "DNS queries shall be routed to the VPC resolver and logged in the appropriate resolver group"

### Linked Ticket: OpRes-EMEA-137

- **URL:** https://taskei.amazon.dev/tasks/OpRes-EMEA-137
- **Title:** Internet Connectivity in Gruinard
- **Status:** Open
- **Assignee:** Serge Deugoue (sdeugoue)
- **Creator:** Chandler Tracy (chatrac)
- **Workflow Step:** Scoping
- **Need By Date:** 2026-04-16
- **Estimate:** 4 points
- **Spent:** 5 hours
- **Room:** Gruinard (under Operational Research and Development)
- **Labels:** FR, WBR
- **Tags:** Gruinard
- **Kanban Board:** OpRes-EMEA Team Kanban

**Full Description:**
> Hi! I am a Former InfoSec, CS Sec, and HealthSec employee who is now in Books running the books security program. I am leveraging free tools to investigate potentially malicious URLs within Books/Kindle and need a way to better identify if a site is malicious. I was checking these manually with an EC2 Windows host but it got popped by SIRT. I have access to Gruinard but I can't seem to access any outbound internet connection via the sandbox. I imagine this is by design but cannot find any documentation on it. If there is no outbound connection by default, is there a way to work around it and get outbound connections?

**Key Comments:**
- 2026-04-03 (sdeugoue): "Design doc is pending review (Meeting planned on 2026/04/07). Moving need by date to 2026/04/10"
- 2026-04-10 (sdeugoue): "Design doc approved by appsec. Moving ECD to next week due to pending CR Reviews"
- 2026-04-30 (AutoSIM): CR published with implementation details
- 2026-04-30 (qri): Design review with findings — missing UDP 53 DNS egress, missing TCP 80 egress, attribution gap in logs. Waiting on sdeugoue to address security bugs before approval.

---

## CR #8: CR-266997215 — fix(sandbox): Add SSM and internet connectivity permissions for sandbox provisioning + Log groups

- **URL:** https://code.amazon.com/reviews/CR-266997215
- **Status:** OPEN (created 2026-04-13, last updated 2026-04-30)
- **Reviewers:** qri, transduction team, gruinard team
- **Category:** infra
- **Package:** AWS_Gruinard_SandboxCDK

### Description

Added SSM parameter read permissions to the cross-account CloudFormation role to resolve public AMI lookup failures during sandbox provisioning. Also created two CloudWatch log groups for proxy access and DNS logging with 10-year retention to support operational monitoring requirements.

### Commits in CR (not yet merged)

| Hash | Date | Message |
|---|---|---|
| `09519c53316d10a31f8cd33cafcd679e3e135dce` | 2026-04-13T09:52:28Z | Add persistent CloudWatch Log Groups for proxy audit logs |
| `bdabf78bc9f2ddb83cb36d1d045892c426996381` | 2026-04-27T15:41:47Z | fix(iam): Add ssm:GetParameters to CrossAccountCFNRole for AMI lookup |
| `64bf20f464dba46acdd960238beaa85d35a7913e` | 2026-04-30T08:48:03Z | Add IAM and DNS query logging permissions for CrossAccountCFNRole |
| `32c79f66e15bdd1c8cb597d1c76baf5de946efbe` | 2026-04-30T09:31:37Z | Add List permissions for resolver query log, scope PassRole to ec2.amazonaws.com |
| `d229853cd26a3d0ccfdc3d3b775edbde5ce0dd54` | 2026-04-30T09:41:23Z | Add permissions boundary for sandbox proxy roles, mitigate privilege escalation |
| `c80699fa4994aeefdffe7b42d450b69e2eb2e4fe` | 2026-04-30T09:51:19Z | Add SourceAccount condition to DNS log group resource policy |

### Files Changed
- `lib/stacks/sandboxInfra.ts` (major additions: ~170 lines of IAM policies and log groups)

### Review Comments Summary
- **AutoSDE:** IAM ARN uses wildcard `*` for account ID — unnecessarily broad, should use `this.account`
- **sdeugoue:** "Resolver needs to be created on each VPC for each sandbox instance, so this is necessary."
- **qri:** "Each sandbox will be on the same account no? That makes this relevant."

---

## Additional Commits (BrazilWorkspaceManagerCli)

### Commit: `b65147f32c40a73397a2b24bc71a2007b4a0abae`
- **Date:** 2026-04-09T14:54:25Z
- **Package:** BrazilWorkspaceManagerCli
- **Branch:** mainline
- **Message:** initial commit
- **Files Changed:** 446

### Commit: `7293af6964b9f78127ee1d97cc64743712518361`
- **Date:** 2026-04-09T15:08:22Z
- **Package:** BrazilWorkspaceManagerCli
- **Branch:** mainline
- **Message:** readme update
- **Files Changed:** 2

**Note:** These commits represent the creation of a new package (BrazilWorkspaceManagerCli) — a CLI tool for managing Brazil workspaces. No associated CR was found in the April 2026 shipped/open CRs list.

---

## Statistics

| Metric | Value |
|---|---|
| Total commits to mainline | 11 |
| Total commits in open CRs (not yet merged) | 12 |
| Shipped CRs | 5 |
| Open CRs | 2 |
| Pending CRs | 1 |
| Packages modified | 8 |
| Total file changes (mainline) | 1,541 |
| Linked Taskei tickets | 3 (OpRes-EMEA-137, OpRes-EMEA-268, OpRes-EMEA-186) |
| Linked SIM tickets | 1 (P376880545) |
| Unique reviewers who approved | axp, qri, ayoubom, yboufata |

---

## Timeline

| Date | Event |
|---|---|
| 2026-04-02 | CR-264563413 initial commits (AL4 feature) |
| 2026-04-09 | CR-266129285 shipped (LLM summary alarm) |
| 2026-04-09 | CR-265895856 created (canonical log lines) |
| 2026-04-09 | BrazilWorkspaceManagerCli initial commit |
| 2026-04-10 | CR-266410613 shipped (alarm severity upgrade) |
| 2026-04-10 | CR-266430198 created (sandbox connectivity) |
| 2026-04-13 | CR-266997215 created (sandbox CDK permissions) |
| 2026-04-20 | CR-268661583 shipped (CloudFront Signer V2) |
| 2026-04-20 | CR-264563413 shipped (Assembly Line AL4) |
| 2026-04-21 | CR-268890667 commit (VTDownload/AL4Download metrics) |
| 2026-04-30 | CR-268890667 shipped (metrics) |
| 2026-04-30 | CR-266430198 and CR-266997215 updated with latest revisions |

---

*Report generated on 2026-05-06 from code.amazon.com API data.*
