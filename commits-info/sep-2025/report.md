# Monthly Commit Report — sdeugoue — September 2025

## Summary

- **Total Commits:** 42
- **Total Code Reviews (Shipped):** 19
- **Repositories:** TransductionLambda, TransductionWorkflowsCDK, TransductionTests, KameradESCTestCDK, AWSSECKameradCDK, ORDDNSInfraCDK, AWSSEC_IR_Verdun_Vaux
- **Period:** 2025-09-01 to 2025-09-30
- **Linked Tickets:** OpRes-16625 (Taskei), transduction-1978 (SIM)

---

## Code Reviews (Shipped)

### CR-219164389 — [TransductionLambda] Onboard Maxis API and add fallback mechanism on llm summary workflow

- **URL:** https://code.amazon.com/reviews/CR-219164389
- **Status:** SHIPPED
- **Category:** feature
- **Created:** 2025-09-03T17:24:19Z (first commit)
- **Shipped:** 2025-09-09T12:01:28Z
- **Revisions:** 6
- **Approved by:** jeanschn, xan
- **Packages:** TransductionLambda, TransductionWorkflowsCDK
- **Description:** Added Maxis API integration as a fallback mechanism for ticket retrieval when Tickety fails. Creates a new MaxisIssueFetcher protocol and fallback function. Adds SIM client support in BaseTask class. Updates ticket retrieval to use Maxis as fallback. Fixes env variable secret name bug. Re-enables LLM summary workflow on cloudsec beta.
- **Linked Issue:** https://sim.amazon.com/issues/transduction-1978
- **Files Changed:** Config, related_item.py, slack/client.py, base_task.py, maxis.py, tasks.py, tickety.py, related_item_repository.py, ir_agent.py, start_outbound_ticket_llm_workflow.py, start_sauron_llm_workflow.py, llm_summary_workflow.py, + tests (20 files total)
- **Total Changes:** 771 (TransductionLambda) + 2 (TransductionWorkflowsCDK)
- **Reviewer Comments Summary:** dpradier asked about boto client equivalent; qbs suggested using logger.exception and dict instead of Dict; jeanschn provided extensive feedback on error handling, code structure, and Maxis return types; xan asked about MAXIS onboarding and suggested using HTTPStatus class
- **Commits:**
  - `ee37083a` — Onboard Maxis API and add fallback mechanism on llm summary workflow
  - `ae59894f` — re enable llm summary workflow on cloudsec beta

---

### CR-218664887 — [TransductionLambda] fix secret names

- **URL:** https://code.amazon.com/reviews/CR-218664887
- **Status:** SHIPPED
- **Shipped:** 2025-09-01T08:38:09Z
- **Approved by:** ayoubom, qbs, yboufata
- **Package:** TransductionLambda
- **Total Changes:** 6
- **Commit:** `149da7e5` — fix secret names (2025-09-01T08:15:22Z)

---

### CR-218685975 — [TransductionWorkflowsCDK] add default value and remove v2 on metric name

- **URL:** https://code.amazon.com/reviews/CR-218685975
- **Status:** SHIPPED
- **Shipped:** 2025-09-01T11:26:22Z
- **Approved by:** agabov, qbs, yboufata
- **Package:** TransductionWorkflowsCDK
- **Total Changes:** 3
- **Commit:** `bd7f8fd8` — add default value and remove v2 on metric name (2025-09-01T10:34:56Z)

---

### CR-218693412 — [TransductionLambda] keep secret names consistent across all stages and partitions

- **URL:** https://code.amazon.com/reviews/CR-218693412
- **Status:** SHIPPED
- **Shipped:** 2025-09-01T11:39:55Z
- **Approved by:** qbs, yboufata
- **Package:** TransductionLambda
- **Total Changes:** 16
- **Commit:** `ec6cf79c` — keep secret names consistent across all stages and partitions (2025-09-01T11:39:49Z)

---

### CR-218728390 — [TransductionLambda] Use SortifySettingsRepository in sortify_process_single_sauron

- **URL:** https://code.amazon.com/reviews/CR-218728390
- **Status:** SHIPPED
- **Shipped:** 2025-09-02T08:20:00Z
- **Approved by:** ayoubom, qbs
- **Package:** TransductionLambda
- **Total Changes:** 70
- **Commit:** `b93d10ed` — Use SortifySettingsRepository in sortify_process_single_sauron (2025-09-01T15:46:50Z)

---

### CR-218739570 — [TransductionLambda + 1 more] fix env vars

- **URL:** https://code.amazon.com/reviews/CR-218739570
- **Status:** SHIPPED
- **Shipped:** 2025-09-02T08:20:09Z
- **Approved by:** agabov, axp, qbs
- **Packages:** TransductionLambda, TransductionWorkflowsCDK
- **Total Changes:** 8 + 2 = 10
- **Commits:**
  - `3a24b814` — fix env vars (TransductionLambda, 2025-09-01T17:11:30Z)
  - `ab66b03e` — fix env vars on ECS workers (TransductionWorkflowsCDK, 2025-09-01T17:22:18Z)

---

### CR-219117774 — [TransductionLambda] Handle resource not found exception on embargo notification

- **URL:** https://code.amazon.com/reviews/CR-219117774
- **Status:** SHIPPED
- **Shipped:** 2025-09-03T13:55:27Z
- **Approved by:** qbs
- **Package:** TransductionLambda
- **Total Changes:** 3 + 25 = 28
- **Commits:**
  - `76d4e5ee` — Handle resource not found exception on embargo notification (2025-09-03T13:55:20Z)
  - `c63b1c68` — add test (2025-09-03T13:55:20Z)

---

### CR-219637435 — [AWSSECKameradCDK] Add ESC beta account on pipeline

- **URL:** https://code.amazon.com/reviews/CR-219637435
- **Status:** SHIPPED
- **Shipped:** 2025-09-08T13:26:20Z
- **Approved by:** jamclell
- **Package:** AWSSECKameradCDK
- **Total Changes:** 120
- **Commit:** `f3b9bd8d` — Add ESC beta account on pipeline (2025-09-05T18:48:00Z)

---

### CR-220581033 — [TransductionLambda] fix src imports

- **URL:** https://code.amazon.com/reviews/CR-220581033
- **Status:** SHIPPED
- **Shipped:** 2025-09-10T10:12:01Z
- **Approved by:** gjm, qbs
- **Package:** TransductionLambda
- **Total Changes:** 8 + 8 = 16
- **Commits:**
  - `5ae5dfbf` — fix src imports (2025-09-10T09:52:08Z)
  - `5990605c` — format (2025-09-10T09:52:34Z)

---

### CR-220607990 — [TransductionTests] Skip LLM summary tests on cloudsec momentarily

- **URL:** https://code.amazon.com/reviews/CR-220607990
- **Status:** SHIPPED
- **Shipped:** 2025-09-10T13:06:18Z
- **Approved by:** yce
- **Package:** TransductionTests
- **Total Changes:** 6 + 4 = 10
- **Commits:**
  - `5027405b` — skip llm summary test on cloudsec (2025-09-10T13:02:27Z)
  - `ccacb10b` — format (2025-09-10T13:03:12Z)

---

### CR-220804224 — [AWSSECKameradCDK] remove beta-eusc stage from pipeline

- **URL:** https://code.amazon.com/reviews/CR-220804224
- **Status:** SHIPPED
- **Shipped:** 2025-09-11T09:33:27Z
- **Approved by:** jeanschn, yboufata
- **Package:** AWSSECKameradCDK
- **Total Changes:** 42
- **Commit:** `c12e012d` — remove beta-eusc stage from pipeline (2025-09-11T08:55:36Z)

---

### CR-220863039 — [TransductionLambda] emit usage metric only after boto3 call

- **URL:** https://code.amazon.com/reviews/CR-220863039
- **Status:** SHIPPED
- **Shipped:** 2025-09-11T15:56:18Z
- **Approved by:** ayoubom
- **Package:** TransductionLambda
- **Total Changes:** 6
- **Commit:** `1a25d17b` — emit usage metric only after boto3 call (2025-09-11T15:40:02Z)

---

### CR-220887336 — [TransductionLambda] Remove boto3 push metric hook

- **URL:** https://code.amazon.com/reviews/CR-220887336
- **Status:** SHIPPED
- **Shipped:** 2025-09-11T18:20:48Z
- **Approved by:** agabov, ayoubom
- **Package:** TransductionLambda
- **Total Changes:** 12 + 3 = 15
- **Commits:**
  - `9dfb53f4` — disable metrics event handler (2025-09-11T17:53:44Z)
  - `b4cbf2bd` — format (2025-09-11T17:55:16Z)

---

### CR-220893533 — [TransductionLambda] push cloudwatch metrics after boto3 call

- **URL:** https://code.amazon.com/reviews/CR-220893533
- **Status:** SHIPPED
- **Category:** telemetry
- **Created:** 2025-09-11T18:26:29Z
- **Shipped:** 2025-09-18T14:52:09Z
- **Approved by:** dpradier
- **Package:** TransductionLambda
- **Description:** Enabled metrics collection for AWS service clients (Sauron, Tickety, and Bedrock) by uncommenting the metrics_event_handler registration in base_task.py and fixing a parameter issue in the metrics event handler function. Provides operational visibility into API calls.
- **Files Changed:** base_task.py, boto3/events.py
- **Total Changes:** 12 + 3 = 15
- **Reviewer Comments:** qbs asked for more context on why/how/impact; sdeugoue clarified it prevents pushing CW metrics when boto3 calls fail
- **Commits:**
  - `b972182b` — emit usage metric after boto3 call (2025-09-18T14:52:02Z)
  - `bbab3e77` — format (2025-09-18T14:52:02Z)

---

### CR-221835120 — [TransductionLambda] disable bedrock rate limit

- **URL:** https://code.amazon.com/reviews/CR-221835120
- **Status:** SHIPPED
- **Category:** perf
- **Created:** 2025-09-16T09:10:22Z
- **Shipped:** 2025-09-16T09:32:56Z
- **Approved by:** dpradier
- **Package:** TransductionLambda
- **Description:** Disable the bedrock rate limiter momentarily to maximize TPS.
- **Files Changed:** bedrock.py
- **Total Changes:** 3
- **Reviewer Comments:** yboufata noted this is not retrying but invoking bedrock directly, suggested replacing rate limiter with retry
- **Commit:** `027759ea` — disable bedrock rate limit (2025-09-16T09:32:50Z)

---

### CR-221659255 — [TransductionLambda + 1 more] fix LLM summary workflow

- **URL:** https://code.amazon.com/reviews/CR-221659255
- **Status:** SHIPPED
- **Shipped:** 2025-09-15T16:31:20Z
- **Approved by:** axp
- **Packages:** TransductionLambda, TransductionTests
- **Total Changes:** 257 + 2 + 3 + 4 = 266
- **Commits:**
  - `077957834` — fix LLM summary workflow (2025-09-15T15:29:15Z)
  - `182e0e58` — format (2025-09-15T15:30:00Z)
  - `3c1e26b4` — remove skip test on cloudsec (TransductionTests, 2025-09-15T15:29:15Z)

---

### CR-222553742 — [TransductionLambda] Filter primary items not existing on llm workflows

- **URL:** https://code.amazon.com/reviews/CR-222553742
- **Status:** SHIPPED
- **Category:** bugfix
- **Created:** 2025-09-19T09:23:21Z
- **Shipped:** 2025-09-19T10:13:28Z
- **Approved by:** yboufata
- **Package:** TransductionLambda
- **Description:** Added a null check for "primaryItem" in the Sauron LLM workflow to prevent exceptions when processing data without a primary item. Includes a new test case.
- **Files Changed:** start_sauron_llm_workflow.py, test_start_sauron_llm_workflow.py
- **Total Changes:** 22 + 4 + 29 = 55
- **Commits:**
  - `b69d3eb4` — filter saurons without primary items (2025-09-19T10:13:22Z)
  - `8edc3228` — format (2025-09-19T10:13:22Z)
  - `1a621252` — use sauron typed dict on tests (2025-09-19T10:13:22Z)

---

### CR-223370699 — [TransductionWorkflowsCDK] create tenant service quota accounts

- **URL:** https://code.amazon.com/reviews/CR-223370699
- **Status:** SHIPPED
- **Category:** infra
- **Created:** 2025-09-23T11:01:46Z (first commit)
- **Shipped:** 2025-09-25T16:40:29Z
- **Revisions:** 3
- **Approved by:** dpradier
- **Package:** TransductionWorkflowsCDK
- **Description:** Added support for creating multiple Isengard accounts per tenant to distribute service quota load. Tenants can specify `serviceQuotaAccounts` parameter to create additional accounts with unique aliases, each with proper IAM roles and tenant stacks for load distribution. Architecture: ECS worker assumes roles in chain: Worker Role → Tenant Role → Multiple Service Quota Roles (across different accounts) → Access to distributed Bedrock quotas.
- **Linked Issue:** https://taskei.amazon.dev/tasks/OpRes-16625
- **Files Changed:** lib/app.ts, lib/config/tenants.ts, lib/stacks/service-principal-stack.ts, lib/stacks/service-stack.ts, lib/stacks/tenant-account-stack.ts, lib/stacks/tenant-quota-stack.ts (NEW), lib/stacks/tenant-service-stack.ts, lib/stacks/tenant-stack.ts, test/stacks/service-principal-stack.test.ts, test/stacks/tenant-quota-stack.test.ts (NEW)
- **Total Changes:** 113 + 433 + 2 + 45 + 1 + 61 = 655
- **Reviewer Comments:** dpradier suggested moving logic to TenantStack, then acknowledged it's not possible due to env requirements
- **Commits:**
  - `29b391a7` — create tenant service quota accounts (2025-09-25T16:40:25Z)
  - `f397b331` — separate tenant quota stack and add quota accounts to service principal (2025-09-25T16:40:25Z)
  - `83b8b173` — fix sortify management role (2025-09-25T16:40:25Z)
  - `197da874` — fix tenant account stack (2025-09-25T16:40:25Z)
  - `0d4c35b3` — add service quota accounts on transduction test (2025-09-25T16:40:25Z)
  - `5cc87939` — reduce name and email length (2025-09-25T16:40:25Z)

---

### CR-224610470 — [ORDDNSInfraCDK] Add Kamerad ESC beta account

- **URL:** https://code.amazon.com/reviews/CR-224610470
- **Status:** SHIPPED
- **Category:** infra
- **Created:** 2025-09-29T08:18:41Z
- **Shipped:** 2025-09-29T08:39:21Z
- **Approved by:** qbs, yboufata
- **Package:** ORDDNSInfraCDK
- **Description:** Adding Kamerad ESC beta account to DNS delegation config.
- **Files Changed:** lib/config.ts (added account '288045296244' to trustedAccounts)
- **Total Changes:** 1
- **Commit:** `ad334f40` — Add Kamerad beta account (2025-09-29T08:18:41Z)

---

## Additional Commits (without dedicated CRs — part of KameradESCTestCDK setup)

These commits were to the KameradESCTestCDK package, primarily for setting up ESC (Elastic Security Cloud) test infrastructure:

| Date | Hash | Message | Changes |
|------|------|---------|---------|
| 2025-09-30 | `79c920fa` | use acm managed certificate | 59 |
| 2025-09-29 | `24eea611` | specify dns delegation role | 2 |
| 2025-09-25 | `6dfc9d3d` | Add DNS delegation account | 5 |
| 2025-09-23 | `e5d5594d` | import sort | 2 |
| 2025-09-23 | `90bd9298` | Use ACM managed certificates on ESC deployment | 28 |
| 2025-09-22 | `6598a337` | remove approval workflows on pipeline | 12 |
| 2025-09-22 | `834c9214` | use t3 small search on beta account | 69 |
| 2025-09-19 | `9125cbc1` | add check eip scripts | 84 |
| 2025-09-10 | `1ed84183` | update CDK | 6 |
| 2025-09-10 | `02119ca0` | update CDK | 4 |
| 2025-09-09 | `44cf254c` | update cdk | 18 |
| 2025-09-09 | `f964e5de` | change package branch (branch: esc-build) | 6 |
| 2025-09-09 | `504bdbde` | copy cdk (mainline + esc-build) | 651 |
| 2025-09-09 | `a4bf72db` | copy cdk (mainline + esc-build) | 15620 |

### AWSSEC_IR_Verdun_Vaux commit:

| Date | Hash | Message | Branch | Changes |
|------|------|---------|--------|---------|
| 2025-09-04 | `c0cdbdd9` | add fincd command to yum install | esc-build-test | 2 |

---

## Linked Tickets

### OpRes-16625 — Create service quota accounts for each tenant

- **URL:** https://taskei.amazon.dev/tasks/OpRes-16625
- **Status:** Resolved (Closed)
- **Priority:** Not specified (no severity)
- **Assignee:** sdeugoue
- **Parent Task:** OpRes-16586 — "Improve bedrock TPS on transduction v2"
- **Description:** Transduction v2 workflows are hitting AWS Bedrock rate limits, preventing optimal throughput for LLM processing. To maximize available tokens per minute (TPM) and transactions per second (TPS), we need to distribute the load across multiple AWS accounts per tenant. Solution: Implement service quota accounts functionality that allows tenants to specify multiple AWS accounts for load distribution. Each service quota account will have its own Bedrock quotas, effectively multiplying the available rate limits for a single tenant.
- **Architecture:** ECS worker assumes roles in chain: Worker Role → Tenant Role → Multiple Service Quota Roles (across different accounts) → Access to distributed Bedrock quotas.
- **Related CR:** CR-223370699

### transduction-1978 — (SIM issue referenced in CR-219164389)

- **URL:** https://sim.amazon.com/issues/transduction-1978
- **Related CR:** CR-219164389
- **Context:** Maxis API onboarding and fallback mechanism for LLM summary workflow

---

## Repositories Breakdown

| Repository | Commits | Key Work |
|-----------|---------|----------|
| TransductionLambda | 20 | LLM workflows, Maxis API, metrics, bug fixes |
| TransductionWorkflowsCDK | 9 | Service quota accounts, env vars, workflow config |
| KameradESCTestCDK | 14 | ESC test infrastructure setup |
| TransductionTests | 3 | Test fixes for LLM summary |
| AWSSECKameradCDK | 2 | Pipeline configuration |
| ORDDNSInfraCDK | 1 | DNS delegation |
| AWSSEC_IR_Verdun_Vaux | 1 | Build configuration |

---

## Key Themes

1. **LLM Workflow Improvements:** Onboarded Maxis API as fallback, fixed LLM summary workflow, filtered invalid primary items
2. **Bedrock Rate Limit Optimization:** Disabled rate limiter, created service quota accounts for load distribution across multiple AWS accounts
3. **Observability:** Pushed CloudWatch metrics after boto3 calls, fixed metrics event handler
4. **Infrastructure (Kamerad ESC):** Set up ESC test CDK, ACM certificates, DNS delegation, pipeline configuration
5. **Bug Fixes:** Secret names consistency, env vars, src imports, resource not found exception handling
