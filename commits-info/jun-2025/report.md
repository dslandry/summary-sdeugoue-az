# Monthly Commit Report — sdeugoue — June 2025

**Author:** Serge Deugoue (sdeugoue@amazon.fr)
**Period:** 2025-06-01 to 2025-06-30
**Total Commits:** 24
**Total Code Reviews (Shipped):** 20
**Repositories:** AWSSECKameradCDK, AWSSECKameradAccountsCDK, TransductionLambda, TransductionTests, TransductionAccountsCDK, SauronLlmAttributesConfiguration

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| Total Commits | 24 |
| Total CRs Shipped | 20 |
| Packages Modified | 6 |
| Total Files Changed | ~2,273 lines across all commits |
| Linked Tickets | 3 (Kamerad-131, V1813170528, V1810417489) |

---

## Code Reviews & Commits (Chronological Order)

---

### CR-199856893 — [TransductionLambda] separate bedrock token usage and rpm usage
- **CR URL:** https://code.amazon.com/reviews/CR-199856893
- **Status:** SHIPPED
- **Created:** 2025-06-03T07:29:46 PDT
- **Approved by:** dpradier
- **Category:** N/A (details unavailable due to API timeout)
- **Commit:** `9d12eef58828393ade1ac1eac7908e99ae15abdb`
- **Date:** 2025-06-03T14:29:42Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 30
- **Message:** "separate bedrock token usage and rpm usage"

---

### CR-200271658 — [TransductionLambda] FIx Sauron and bedrock rate limit
- **CR URL:** https://code.amazon.com/reviews/CR-200271658
- **Status:** SHIPPED
- **Created:** 2025-06-05T02:36:37 PDT
- **Approved by:** dpradier, qbs
- **Commit:** `b8939d8763bd402eaf05bb8eadabf98d0694ae63`
- **Date:** 2025-06-05T09:36:32Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 409
- **Message:** "Fix rate limiter"

---

### CR-200319764 — [TransductionLambda] rate limiter improvements and fix bedrock cloudwatch metrics
- **CR URL:** https://code.amazon.com/reviews/CR-200319764
- **Status:** SHIPPED
- **Created:** 2025-06-05T14:53:37Z
- **Shipped:** 2025-06-05T15:04:55Z
- **Approved by:** dpradier, qbs
- **Category:** perf
- **Description:**
  > ### Changes
  > - Addition of linear backoff to retries after delay (`wait time = base_wait_time * (1 + (backoff_factor * retry_count)) * (1 + jitter)`)
  > - Reset TTL if rate limit key exists with no TTL before starting incrementation.
  > - Increase bedrock token rate limit retries to 5
  > - Push metric to cloudwatch on bedrock usage only if the usage result exists
  >
  > ### Testing
  > Describe how these changes were tested.
- **Commit:** `3f2e5c26f2fdb4234ab73cf3385528339d022be9`
- **Date:** 2025-06-05T15:04:50Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 218
- **Files Changed:**
  - `src/transduction_lambda/lib/util/decorators.py`
  - `src/transduction_lambda/workers/lib/bedrock.py`
  - `src/transduction_lambda/workers/monitoring/rate_limiter.py`
  - `test/lib/util/test_decorators/test_rate_limit_decorator.py`
  - `test/workers/lib/test_bedrock_task.py`
- **Comments:** Self-comment explaining rate limit backoff behavior

---

### CR-200491001 — [TransductionLambda] Prevent rate limit ttl from being reset if the key exists
- **CR URL:** https://code.amazon.com/reviews/CR-200491001
- **Status:** SHIPPED
- **Created:** 2025-06-06T08:46:41Z
- **Shipped:** 2025-06-06T09:10:43Z
- **Approved by:** ayoubom, dpradier, qbs
- **Category:** bugfix
- **Description:**
  > ### Notes
  > A previous CR introduced a bug where the TTL for rate limit key was reset at each rate limit usage increment. This CR fixes the issue.
  >
  > ### Testing
  > Unit tests
- **Commit:** `138cade6d36c504bf4f5ee85d329953cc8435258`
- **Date:** 2025-06-06T09:09:41Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 17
- **Files Changed:**
  - `src/transduction_lambda/workers/monitoring/rate_limiter.py`
  - `test/workers/monitoring/test_rate_limiter.py`
- **Comments:** ayoubom asked about redundancy of TTL reset line; sdeugoue explained the design choice.

---

### CR-201721345 — [TransductionTests] skipping cve tests temporarily
- **CR URL:** https://code.amazon.com/reviews/CR-201721345
- **Status:** SHIPPED
- **Created:** 2025-06-12T07:52:56Z
- **Shipped:** 2025-06-13T08:00:03Z
- **Approved by:** qbs, yboufata
- **Category:** test
- **Description:**
  > ## Changes
  > Skipping CVE tests temporarily as they are failing on beta integration tests and blocking the pipeline.
  > Proper investigation will be done to understand the root cause before re-enabling the tests
- **Commit:** `5a5b44cfadbca45613c46769bff81ed70a4dce58`
- **Date:** 2025-06-12T07:52:56Z
- **Branch:** mainline
- **Package:** TransductionTests
- **Total Changes:** 6
- **Files Changed:**
  - `src/transduction_tests/test_workflow_cve_metadata_update_sauron.py`
  - `src/transduction_tests/test_workflow_cve_sauron_mapping_update_sauron.py`
- **Comments:** jnt asked about the root cause of the failure (`RetryError`).

---

### CR-201774119 — [TransductionAccountsCDK] Add role to redrive dlq
- **CR URL:** https://code.amazon.com/reviews/CR-201774119
- **Status:** SHIPPED
- **Created:** 2025-06-13T01:03:16 PDT
- **Approved by:** dpradier, qbs
- **Commit:** `6995efbf4fcd3aa155bcd4cc0ba2dac545085f8e`
- **Date:** 2025-06-12T14:18:29Z
- **Branch:** mainline
- **Package:** TransductionAccountsCDK
- **Total Changes:** 1

---

### CR-201769802 — [TransductionLambda] Avoid updating next on call state when current state is dropped or empty
- **CR URL:** https://code.amazon.com/reviews/CR-201769802
- **Status:** SHIPPED
- **Created:** 2025-06-13T01:21:21 PDT
- **Approved by:** jnt, qbs
- **Commit:** `7ed4afa9da802e81bad2f766ca152812d365b5c5`
- **Date:** 2025-06-13T08:21:16Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 38

---

### CR-201969304 — [TransductionLambda] increase token budget on LLM workflows
- **CR URL:** https://code.amazon.com/reviews/CR-201969304
- **Status:** SHIPPED
- **Created:** 2025-06-13T11:11:12Z
- **Shipped:** 2025-06-13T12:29:53Z
- **Approved by:** axp
- **Category:** config
- **Description:**
  > ### Notes
  > Increase token budget to prevent truncating output string from LLM
  >
  > ### Issues
  > https://t.corp.amazon.com/V1813170528
- **Commit:** `56e2fc0aacc2a0438d5ddf2831be62c2eaff498e`
- **Date:** 2025-06-13T11:11:12Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 2
- **Files Changed:**
  - `src/transduction_lambda/lib/llm.py` (changed `BEDROCK_DEFAULT_MAX_TOKENS_TO_SAMPLE` from 1024 to 2048)
- **Linked Ticket:** V1813170528 (see below)

---

### CR-200595023 — [TransductionLambda] reschedule task when rate limit hits and remove maximum retries by default on rate limit decorators
- **CR URL:** https://code.amazon.com/reviews/CR-200595023
- **Status:** SHIPPED
- **Created:** 2025-06-13T11:59:58Z
- **Shipped:** 2025-06-13T13:24:09Z
- **Approved by:** dpradier
- **Category:** bugfix
- **Description:**
  > ### Changes
  > Reschedule tasks with delay when rate limit hits instead of keeping workers busy while sleeping
  >
  > ### Testing
  > Unit tests
- **Commit:** `f40a6e3840b47762af64e547918fa7bfa1c1f07e`
- **Date:** 2025-06-13T13:24:02Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 307
- **Files Changed:**
  - `src/transduction_lambda/lib/util/decorators.py` (major refactor: replaced `time.sleep` with Celery `self.retry` for rate limiting)
  - `src/transduction_lambda/workers/base_task.py` (added `dont_cut_ticket_for` for RateLimitQuotaExceeded)
  - `test/lib/util/test_decorators/test_rate_limit_decorator.py` (updated tests for new retry mechanism)

---

### CR-201540503 — [TransductionLambda] Include custom attributes from LLM only if format is valid
- **CR URL:** https://code.amazon.com/reviews/CR-201540503
- **Status:** SHIPPED
- **Created:** 2025-06-16T06:34:21 PDT
- **Approved by:** axp
- **Category:** bugfix
- **Commits:**
  - `f045f4feafcddaaeec082c5a3b97f4d17d45b749` (TransductionLambda, 165 changes, 2025-06-16T13:34:12Z)
  - `c7959fd6f9276b2489c3ae7006c8610bd1afb37a` (TransductionTests, 11 changes, 2025-06-16T13:34:15Z)
- **Linked Ticket:** V1810417489 (see below)

---

### CR-202549443 — [SauronLlmAttributesConfiguration] Revert "fix: remove date questions"
- **CR URL:** https://code.amazon.com/reviews/CR-202549443
- **Status:** SHIPPED
- **Created:** 2025-06-16T12:25:38Z
- **Shipped:** 2025-06-16T13:06:27Z
- **Approved by:** axp
- **Category:** revert
- **Description:**
  > This reverts commit from CR: https://code.amazon.com/reviews/CR-202032130/revisions/1
- **Commit:** `dbef93270b77d82da90e580196450763f03f1a51`
- **Date:** 2025-06-16T12:25:38Z
- **Branch:** mainline
- **Package:** SauronLlmAttributesConfiguration
- **Total Changes:** 21
- **Files Changed:**
  - `configuration/tenants/amzn1.abacus.team.gwht7s3l3l4tdpitb44a/questions/ir_attributes.jsonl` (re-added date/timestamp questions and new AWS-specific attributes)

---

### CR-202579005 — [TransductionLambda] handle attributes without actions
- **CR URL:** https://code.amazon.com/reviews/CR-202579005
- **Status:** SHIPPED
- **Created:** 2025-06-16T10:39:09 PDT
- **Approved by:** axp
- **Commit:** `a61253541264211c1e35512087599defea443afc`
- **Date:** 2025-06-16T17:39:04Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 137

---

### CR-202730882 — [TransductionTests] wait for deployment date to be set before moving forward in llm test
- **CR URL:** https://code.amazon.com/reviews/CR-202730882
- **Status:** SHIPPED
- **Created:** 2025-06-17T07:22:42Z
- **Shipped:** 2025-06-17T08:19:38Z
- **Approved by:** agabov, jnt
- **Category:** bugfix
- **Description:**
  > ### Notes
  > LLM workflows tests failing on pipeline after CR-201540503 due to `fix_deployment_date` custom field not found on sauron.
  > This CR updates the test to wait for the custom attribute to be available before moving forward to asserts
- **Commit:** `2a1c6d6f8776561bab9b732a6ef866312a0cd809`
- **Date:** 2025-06-17T07:22:42Z
- **Branch:** mainline
- **Package:** TransductionTests
- **Total Changes:** 3
- **Files Changed:**
  - `src/transduction_tests/test_workflow_cloudsec_llm.py`
- **Comments:** jnt posted a "Ship it!" ASCII art comment.

---

### CR-202794327 — [TransductionTests] Provide context on ticket for Q&A question
- **CR URL:** https://code.amazon.com/reviews/CR-202794327
- **Status:** SHIPPED
- **Created:** 2025-06-17T14:48:18Z
- **Shipped:** 2025-06-17T14:54:14Z
- **Approved by:** axp, qbs
- **Category:** test
- **Description:**
  > ### Summary
  > LLM workflow integration test is failing due to a Q&A question that is not answered properly by the LLM (fix_development_date).
  > This CR provides context on the ticket containing the answer to this question
- **Commit:** `608806dfdeb6c30ea77f1fdd370bfe72cebe826e`
- **Date:** 2025-06-17T14:48:18Z
- **Branch:** mainline
- **Package:** TransductionTests
- **Total Changes:** 2
- **Files Changed:**
  - `src/transduction_tests/test_workflow_cloudsec_llm.py`

---

### CR-202974350 — [SauronLlmAttributesConfiguration + 2 more] fix incorrect type on custom attributes
- **CR URL:** https://code.amazon.com/reviews/CR-202974350
- **Status:** SHIPPED
- **Created:** 2025-06-18T09:24:42Z
- **Shipped:** 2025-06-18T09:41:46Z
- **Approved by:** agabov, axp
- **Category:** bugfix
- **Description:**
  > ## Issue
  > https://t.corp.amazon.com/V1810417489
  > - timestamps CTAs are not handled properly at Sauron attribute extraction.
  > - Incorrect type was set for a CTA which did not match the type on Sauron
  >
  > ## Changes
  > - Add formatting for timestamp types
  > - put correct type on sauron llm attribute
- **Commits:**
  - `21db7d4ddf21c39d6e0bd7396a460dfb25df2d2e` (SauronLlmAttributesConfiguration, 10 changes, 2025-06-18T09:41:40Z)
  - `e539f24c40f2d523a5a8ac82129a8b92f7c2fbe7` (TransductionLambda, 79 changes, 2025-06-18T09:41:36Z)
  - `3ea9f4e0a5eabe12b6c859bc5f78696834618d18` (TransductionTests, 13 changes, 2025-06-18T09:01:44Z)
- **Packages:** SauronLlmAttributesConfiguration, TransductionLambda, TransductionTests
- **Files Changed:**
  - `configuration/tenants/.../questions/ir_attributes.jsonl` (changed `string` → `timestamp` type)
  - `src/sauron_llm_attributes_configuration/models.py` (added `TIMESTAMP` to `AttributeTypes` enum)
  - `src/transduction_lambda/handlers/llm/sauron_attributes_extraction_actions_worker.py` (added `parse_timestamp`, `parse_attribute` functions)
  - `test/handlers/llm/test_sauron_attributes_extraction_actions_worker.py`
  - `src/transduction_tests/test_workflow_cloudsec_llm.py`
- **Comments:** jnt asked about timestamp format (`YYYY-MM-DDTHH:MM:SS+HH:MM` vs Zulu)
- **Linked Ticket:** V1810417489 (see below)

---

### CR-203004756 — [TransductionLambda] Use transduction workflows service account in outbound topic ARN
- **CR URL:** https://code.amazon.com/reviews/CR-203004756
- **Status:** SHIPPED
- **Created:** 2025-06-18T05:56:44 PDT
- **Approved by:** agabov, dpradier, qbs
- **Commit:** `4266bd681c3bbb9ec18b29372301688e6d573c63`
- **Date:** 2025-06-18T12:43:07Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 8

---

### CR-203038925 — [TransductionLambda] attribute extraction timestamp
- **CR URL:** https://code.amazon.com/reviews/CR-203038925
- **Status:** SHIPPED
- **Created:** 2025-06-18T09:57:34 PDT
- **Approved by:** agabov, axp
- **Commit:** `d08649bd62d95b2cb16744392e08ccb3b6dfa8a7`
- **Date:** 2025-06-18T16:26:35Z
- **Branch:** mainline
- **Package:** TransductionLambda
- **Total Changes:** 4

---

### CR-203264473 — [AWSSECKameradAccountsCDK] create new cn isengard accounts
- **CR URL:** https://code.amazon.com/reviews/CR-203264473
- **Status:** SHIPPED
- **Created:** 2025-06-19T16:24:55Z
- **Shipped:** 2025-06-19T17:29:00Z
- **Approved by:** jamclell
- **Category:** infra
- **Description:**
  > ### Notes
  > In preparation for ESC build. New prod and beta accounts are created in china partition to test building from scratch.
  > These accounts will be deleted after the experiment is completed since Kamerad is already running on `aws-cn`
  >
  > ### Issue
  > https://sim.amazon.com/issues/Kamerad-131
- **Commit:** `9578754ec0c3d30f1b58c7e9167f03b51543fedd`
- **Date:** 2025-06-19T17:28:58Z
- **Branch:** mainline
- **Package:** AWSSECKameradAccountsCDK
- **Total Changes:** 28
- **Files Changed:**
  - `lib/config/stages.ts` (added `accountNameSuffix` field, new CN accounts)
  - `lib/stack.ts` (use suffix in stack name)
  - `lib/stacks/account.ts` (pass suffix to account creation)
- **Linked Ticket:** Kamerad-131

---

### CR-203323159 — [AWSSECKameradAccountsCDK] reduce suffix name length on test CN accounts
- **CR URL:** https://code.amazon.com/reviews/CR-203323159
- **Status:** SHIPPED
- **Created:** 2025-06-19T20:21:16Z
- **Shipped:** 2025-06-20T12:00:55Z
- **Approved by:** jamclell
- **Category:** infra
- **Description:**
  > ### Notes
  > Previous CR deployment failed due to the account name being too long.
  > This CR reduces the length of the suffix to mitigate that
  >
  > ### Issue
  > https://sim.amazon.com/issues/Kamerad-131
- **Commit:** `d048c21fee16f1d6bc928c004738508d070e8dab`
- **Date:** 2025-06-19T20:21:16Z
- **Branch:** mainline
- **Package:** AWSSECKameradAccountsCDK
- **Total Changes:** 4
- **Files Changed:**
  - `lib/config/stages.ts` (changed `"esc-experiment"` → `"-esc-exp"`)
- **Linked Ticket:** Kamerad-131

---

### CR-204281413 — [AWSSECKameradCDK] deploy kamerad to cn accounts fr deployment test on new partition
- **CR URL:** https://code.amazon.com/reviews/CR-204281413
- **Status:** SHIPPED
- **Created:** 2025-06-24T15:18:52Z
- **Shipped:** 2025-06-24T17:58:11Z
- **Approved by:** maevels
- **Category:** infra
- **Description:**
  > ### Summary
  > This CR implements the changes to deploy Kamerad to the newly created accounts from CR-203264473.
  > The subdomains for these deployments are `kamerad-beta-esc-exp` and `kamerad-esc-exp` respectively for beta and prod.
  > This is a test deployment in preparation for ESC migration, as all the dependencies are not yet ready.
  >
  > ### Issue
  > https://sim.amazon.com/issues/Kamerad-131
- **Commit:** `31bbca0f7453eada8ea4552a5d64bf9208b5b49d`
- **Date:** 2025-06-24T15:18:52Z
- **Branch:** mainline
- **Package:** AWSSECKameradCDK
- **Total Changes:** 94
- **Files Changed:**
  - `lib/config/stages.ts` (added `beta-china-esc-exp` and `prod-china-esc-exp` stage configurations with full DNS, auth, OpenSearch, and Midway settings)
- **Linked Ticket:** Kamerad-131

---

## Additional Commit (no separate CR found — part of CR-200271658)

### Commit: c4690163d2a2d4bf882f794a695f3fb7de66dac9
- **Date:** 2025-06-02T16:28:42Z
- **Package:** TransductionLambda
- **Branch:** mainline
- **Message:** "Add bedrock task and ratelimiting with usage"
- **Total Changes:** 697
- **Associated CR:** CR-200271658 (shipped 2025-06-05) — this was likely the initial commit in the branch that was later shipped as part of the rate limiter fix series.

---

## Linked Tickets

### V1810417489 — [ALARM] [us-east-1] [transduction] cloudsec-prod-sauron-attributes-actions-queue-alarm
- **ID:** V1810417489
- **Title:** [ALARM] [us-east-1] [transduction] cloudsec-prod-sauron-attributes-actions-queue-alarm
- **Status:** Closed
- **Severity:** SEV-2
- **Category:** AWS / IT Security - OpRes / Transduction
- **Assigned Group:** aws-opres-emea-sde
- **Description:** CloudWatch alarm triggered due to DLQ messages in sauron-attributes-actions-queue. Root cause: a CR introduced date-type attributes to Sauron LLM configuration, but the LLM output "N/A" for dates which didn't match the `yyyy-mm-dd` format required by Sauron API, causing `InvalidInputException`.
- **Resolution:** sdeugoue identified the issue, published CR-201540503 to validate date format before sending to Sauron, then CR-202974350 to fix timestamp types. DLQ was redriven and all messages processed.
- **Related CRs:** CR-201540503, CR-202974350, CR-202828512

### V1813170528 — [ALARM] [us-east-1] [transduction] prod-cloudsec-oncall-activity-dlq-alarm
- **ID:** V1813170528
- **Title:** [ALARM] [us-east-1] [transduction] prod-cloudsec-oncall-activity-dlq-alarm
- **Status:** Closed
- **Severity:** SEV-2
- **Category:** AWS / IT Security - OpRes / Transduction
- **Assigned Group:** aws-opres-emea-sde
- **Description:** CloudWatch alarm triggered due to DLQ messages in oncall-activity queue. Root cause: LLM output was truncated due to insufficient token budget (1024 tokens), causing `RuntimeError("unable to parse the LLM output")`.
- **Resolution:** sdeugoue increased `BEDROCK_DEFAULT_MAX_TOKENS_TO_SAMPLE` from 1024 to 2048 in CR-201969304. DLQ was replayed and alarm dropped.
- **Related CRs:** CR-201969304

### Kamerad-131 — ESC Experiment CN Deployment
- **ID:** Kamerad-131
- **Source:** https://sim.amazon.com/issues/Kamerad-131
- **Context:** Preparation for ESC (Enterprise Security Cloud) migration. New beta and prod accounts created in China partition (`aws-cn`) for testing Kamerad deployment from scratch.
- **Related CRs:** CR-203264473, CR-203323159, CR-204281413

---

## Work Themes in June 2025

### 1. Bedrock Rate Limiting & LLM Infrastructure (Jun 2-13)
Major effort to implement and fix rate limiting for Bedrock LLM API calls:
- Added bedrock task with rate limiting and usage tracking (697 changes)
- Fixed rate limiter bugs (TTL reset, token/RPM separation)
- Added linear backoff with jitter
- Refactored from `time.sleep` to Celery task rescheduling for better worker utilization
- Increased token budget to prevent output truncation

### 2. Sauron LLM Attribute Extraction — Date/Timestamp Handling (Jun 11-18)
Resolved SEV-2 production incident caused by invalid date formats in Sauron custom attributes:
- Validated date format before sending to Sauron API
- Added timestamp type support
- Fixed incorrect type declarations in configuration
- Updated integration tests

### 3. Kamerad ESC Migration Preparation (Jun 19-24)
Infrastructure work to prepare Kamerad deployment in China partition for ESC experiment:
- Created new Isengard accounts in `cn-north-1`
- Fixed account name length issues
- Deployed full Kamerad stack to new CN accounts

### 4. Test Maintenance (Jun 12-18)
- Temporarily skipped failing CVE tests blocking pipeline
- Fixed LLM workflow integration tests (wait conditions, context for Q&A)
- Added timestamp attribute tests

---

*Report generated on 2026-05-06 from code.amazon.com commit history and CR data.*
