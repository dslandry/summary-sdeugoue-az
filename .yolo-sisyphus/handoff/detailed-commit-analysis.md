# Detailed Commit Analysis — Work Streams

Author: sdeugoue | Packages: TransductionLambda (208 commits), TransductionWorkflowsCDK (76 commits)

---

## 1. Large Features (Multi-Commit)

### LLM Summary Workflow (25+ commits, Jun 2025 – Apr 2026)
Core feature enabling AI-powered ticket summarization via Bedrock.
- `cec18946` (Jul 3, 2025): Initial implementation on transduction workflows
- `e677bf04` (Jul 2): LLM summary helper configurability
- `00e98eb2` (Aug 20): Push CloudWatch metrics from LLM summary workflow
- `c2d35f76` (Oct 1): Push LLM summary SLA metrics, disable sauron update in prod
- `8169834b` (Oct 2): Custom parser on transduction v2 LLM summary
- `07795783` (Sep 15): Fix LLM summary workflow
- `ee37083a` (Sep 9): Onboard Maxis API and add fallback mechanism
- `da7a5739` (Aug 8): Remove DDB dependency on logdive condition
- `edc33b74` (Aug 18): Remove use of slack channels client when not necessary
- `56fb2fa4` (Nov 3): Log sauron alias on LLM summary start
- `1500cc6f` (Mar 16, 2026): Fix ExpiredToken error in Slack client (SIM: V2139440103)
- `d4ed8259` (Apr 9, 2026): Emit SummarySectionCount CloudWatch metric (OpRes-EMEA-268)
- CDK: Multiple commits enabling LLM summary per tenant (cloudsec beta/prod, transduction test)

### Bedrock Rate Limiting & Round Robin (15+ commits, May–Nov 2025)
Implementing rate limiting, token tracking, and multi-account round-robin for Bedrock API calls.
- `85319948` (May 19): Global rate limit for celery tasks
- `c4690163` (Jun 2): Add bedrock task and ratelimiting with usage
- `9d12eef5` (Jun 3): Separate bedrock token usage and RPM usage
- `3f2e5c26` (Jun 5): Rate limiter improvements and bedrock CloudWatch metrics
- `b8939d87` (Jun 5): Fix rate limiter
- `138cade6` (Jun 6): Prevent rate limit TTL from being reset
- `f40a6e38` (Jun 13): Reschedule task when rate limit hits
- `12b716a8` (Oct 24): Round robin scheduling on service quota accounts
- `2dc67f18` (Oct 28): Enable bedrock round robin on multiple workflows
- `43c6011e` (Nov 10): Enable round robin by default
- `027759ea` (Sep 16): Disable bedrock rate limit (temporary)
- CDK: `29b391a`, `f397b33` (Sep 23): Create tenant service quota accounts

### SQS Fair Queues (5 commits, Mar 2026)
Prevent noisy-neighbor issues across workflows.
- `68922a08` (Mar 2): Enable SQS Fair Queues for workflow task distribution
- `ec4a7b80` (Mar 3): Use workflow_name for MessageGroupId
- `da0506c0` (Mar 3): Simplify: use self.workflow_name directly
- `6b09714d` (Mar 3): Fix test
- `b29215b7` (Mar 3): Message group id truncation
- CR: CR-257529480

### Q&A Workflow Migration (6+ commits, Feb 2026)
- `42eeeb49` (Feb 18): Fix migration gap on Q&A workflow
- `6fa9b62b` (Feb 18): Filter only custom thread messages created on new infra
- `d6a01eca` (Feb 20): Revert migration (issues found)
- `0105191d` (Feb 24): Reapply migration
- `5878c4c7` (Feb 25): Fix N/A value Q&A response override
- `1c8cf07f` (Dec 2, 2025): Enable round robin on Q&A

### Epoxy Engage Client Migration (5 commits, Feb–Apr 2025)
Replacing Glass API with Epoxy Engage for ticket creation.
- `772867a4` (Feb 26): Add Epoxy engage client (initial)
- `2b4246a3` (Feb 26): Revert (issues)
- `82c5f474` (Mar 5): Re-add epoxy engage client
- `d3a36d21` (Apr 3): Use epoxy engage on wrong team automation
- `6e220b56` (Apr 10): Use epoxy engage in cloudops pred and log dive automation

### Boto3 Client Refactoring & Monitoring Hooks (8 commits, Oct–Nov 2025)
- `95bf125b` (Oct 31): Move boto3 clients to base task, add monitoring hook
- `abf78fa9` (Oct 31): Add aftercall error hook for extended quota clients
- `14c1366d` (Nov 3): Move bedrock client to separate mixin
- `dbc8421c` (Nov 3): Refactor bedrock mixin for single hook registration method
- `629f04d2` (Nov 3): Move clients hook setup to separate file
- `b972182b` (Sep 11): Emit usage metric after boto3 call

### Sauron Team Configuration Caching (8 commits, Mar 2026)
- `2e53c609` (Mar 3): Cache get_sauron_team_configuration
- `af1d59d2` – `64cdf406` (Mar 3–5): Multiple iterations on cache mechanism
- `3f804a4b` (Mar 6): Isolate caches across multiple clients
- CR: CR-257708051

### Concurrency Decorator / Lock Manager (5 commits, Aug 2025)
- `b2c9a22a` (Aug 4): Limit concurrency on LLM summary task
- `a38ca6da` (Aug 5): Implement blocking and non-blocking mode
- `1f0370a7` (Aug 6): Unit test lock managers
- `027871b8` (Dec 17): Remove python-lupa dependency (OpRes-EMEA-87)
- CR: CR-212984067

### Enriched Sauron Services Workflows (3 commits, Feb 2026)
- `e4bfc7bf` (Feb 12): Implement Transduction V2 involved-services enrichment
- `a8b904e0` (Feb 12): Improvements on enriched sauron services workflows
- CDK: `c68bbc3` (Feb 12): Enable on cloudsec tenant

---

## 2. Bug Fixes & Incident Responses

### SEV-2 / High-Severity Fixes
- `6ff9c819` (Jan 13, 2026): Fix sev2_downgrade LLM prompt to ensure JSON-only output (SIM: V2070524564)
- `3565f9bc` (Jan 13, 2026): Fix taskification dynamic model selection for large content (SIM: V2070564108)
- `1500cc6f` (Mar 16, 2026): Fix ExpiredToken error in Slack client (SIM: V2139440103)
- `df618188` (Mar 16, 2026): Add botocore timeout errors to retry limits (SIM: V2139453187)
- `5afa1fdd` (Mar 17, 2026): Add MAPS throttling retry support (SIM: V2143159337)
- `26908fe0` (Mar 17, 2026): Fix region_to_partition for unknown partitions like aws-iso-g (SIM: V2143630178)

### Production Fixes
- `c56e8483` (Nov 27, 2025): Fallback to Claude 4 model when input too long (SIM: V2015876388)
- `276b6263` (Aug 20, 2025): Fix autoclose workflow (transduction-1927)
- `7aea970c` (Jul 29, 2025): Handle unauthorized tickets on LLM summary (SIM: V1877538579)
- `76d4e5ee` (Sep 3, 2025): Handle resource not found on embargo notification (SIM: V1920812185)
- `b93d10ed` (Sep 1, 2025): Use SortifySettingsRepository fix (SIM: V1918634390)
- `3580b0db` (Dec 4, 2025): Extract ticket id from link (SIM: V2022814501)
- `d4de3a81` (Mar 5, 2026): Revert CTA deletion mechanism (SIM: V2125684626)

### CDK Deployment Fixes
- `3491ad2` (Mar 20, 2026): Reduce ECS max capacity 65→30 due to IP exhaustion (SIM: V2146072509)
- `c6024d1` (Mar 20, 2026): Remove aws-it-security tenant to unblock deployments
- `5a424d5` (Mar 20, 2026): Rename tenant to avoid orphaned resource collision
- `152977a` (Jan 15, 2026): Fix EventBridge rule name conflicts during stack migration
- `b2b5231` (Jan 14, 2026): Revert Lambda Docker container image conversion

---

## 3. Infrastructure / CDK Changes

### New Stacks & Resources
- Service quota accounts stack (`f397b33`, Sep 2025)
- QAndADDBReadOnlyRole for cross-account DDB access (`d80ab42` – `fd7e0d0`, Mar 2026, OpRes-EMEA-252)
- Service account secrets from CDK (`acd0dde`, Jul 2025)
- OnCall role split into managed policies (`b8b6117`, Jan 2026) — 10240 char inline policy limit

### Pipeline Improvements
- `48b2c6e` (Feb 23, 2026): Replace alarm blockers with approval steps
- `9b50770` (Feb 18, 2026): Add pipeline alarm blockers to gate prod promotion
- `8e5ac90` (Feb 25, 2026): Add partition condition for DLQ check approval step

### Tenant Onboarding
- `753c95b` (Feb 25, 2026): Onboard assets tenant
- Multiple SMGS tenant commits (Aug 2025)
- aws-it-security tenant (Mar 2026, with deployment issues)

### Dashboard & Monitoring (CDK)
- `1b804d5` (Mar 10, 2026): Add latency widgets to dashboard
- `8f55066` (Apr 9, 2026): Add CloudWatch alarm for LLM summary 0 sections
- `b7a3e79` (Apr 10, 2026): Upgrade empty sections alarm to SEV2.5

---

## 4. Operational Improvements

### Monitoring & Metrics
- `d4ed8259` (Apr 9, 2026): SummarySectionCount CloudWatch metric (OpRes-EMEA-268)
- `df8b3585` (Oct 28, 2025): Default account tag dimension on bedrock token usage metric
- `1a02956f` (Nov 24, 2025): Add metrics to autoclose sev3 workflow
- `f2502e84` (Oct 7, 2025): Use custom metrics logger
- `00e98eb2` (Aug 20, 2025): Push CloudWatch metrics from LLM summary
- `c2d35f76` (Oct 1, 2025): Push LLM summary SLA metrics

### Retry & Resilience
- `df618188` (Mar 16, 2026): Add botocore timeout errors to retry registry
- `5afa1fdd` (Mar 17, 2026): MAPS throttling retry support with extensible registry
- `bb641b85` (Dec 24, 2025): Remove TooManyRequestsException from DONT_AUTO_RETRY list
- `ca615798` (Dec 22, 2025): Reduce max retries on throttling exceptions
- `46f31f29` (Dec 1, 2025): Increase soft time limit on task executions

### Rate Limiting
- `950714e3` (Mar 2, 2026): Disable rate limiting for polymer_client
- `0ca6db16` (Dec 18, 2025): Rate limiter tests with mocks
- `027871b8` (Dec 17, 2025): Remove python-lupa dependency (OpRes-EMEA-87)

### Deduplication
- `2292af17` (Jan 9, 2026): Move deduplication mechanism to workflow decorator

---

## 5. New Workflow Implementations

| Workflow | Date | CR |
|----------|------|----|
| Autoclose SEV3 | May 6, 2025 | CR-191869287 |
| Embargo Early Alert | Jul 24, 2025 | CR-210456060 |
| Embargo Notify Lifts | Jul 24, 2025 | CR-210470140 |
| LLM Summary (Transduction V2) | Jul 3, 2025 | CR-204270944 |
| Sauron Comments LLM Workflow | Feb 4–6, 2026 | CR-249872559, CR-252059646, CR-252250906 |
| Enriched Sauron Services | Feb 12, 2026 | CR-252242545 |
| MAPS Prioritization | Dec 22, 2025 | CR-242769065 |
| Sortify Process Single Sauron | Sep 1, 2025 | CR-218728390 |

---

## 6. Multi-Person Collaborations

### CR Feedback Addressed (explicit mentions)
- `4f47da66` (Mar 20, 2026): "Replace Optional[int] with int | None per **qbs** feedback; Replace _custom_limits dict with defaultdict for clarity per **qbs** feedback" — CR-260897920
- `ec4a7b80` (Mar 3, 2026): "Address CR feedback to use self.workflow_name" — CR-257529480

### Referenced SIMs / Tickets Suggesting Cross-Team Work
- OpRes-EMEA-268 (LLM summary sections alarm)
- OpRes-EMEA-252 (Q&A DDB read access for cloudsec-scheduled-runbooks)
- OpRes-EMEA-87 (Remove python-lupa)
- TransductionWorkflows-173 (Autoclose metrics)
- Multiple transduction-XXXX SIMs (cross-team feature requests)

### Cross-Account Trust Policies (Collaboration Indicators)
- `d80ab42` (Mar 12, 2026): QAndADDBReadOnlyRole trusting account 831926624570 (cloudsec-scheduled-runbooks-role)
- `69ad1fa` (Aug 8, 2025): Trust policy for cloudsec tenant to assume transduction v1 lambda role

---

## Summary Statistics

- **Total commits analyzed**: 284 (208 Lambda + 76 CDK)
- **Time span**: Feb 2025 – May 2026 (15 months)
- **Major work streams**: 8 large features, 13+ production bug fixes, 6+ new workflows
- **Key themes**: LLM/AI integration, rate limiting & resilience, multi-tenant infrastructure, operational excellence
- **Collaborator explicitly named**: qbs (CR reviewer)
