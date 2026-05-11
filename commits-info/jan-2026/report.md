# Monthly Commit Report — January 2026

**Author:** sdeugoue (Serge Deugoue)
**Period:** 2026-01-01 to 2026-01-31
**Repositories:** TransductionLambda, TransductionWorkflowsCDK
**Total Commits:** 20
**Total CRs Shipped:** 11

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Total commits merged to mainline | 20 |
| Code Reviews shipped | 11 |
| Packages modified | 2 (TransductionLambda, TransductionWorkflowsCDK) |
| Total lines changed | ~1,645 |
| Linked tickets resolved | 2 |

---

## CR #1: CR-247794934 — Fix model selection to consider usecase_prompt

- **URL:** https://code.amazon.com/reviews/CR-247794934
- **Status:** SHIPPED
- **Category:** bugfix
- **Created:** 2026-01-16T16:16:47Z
- **Shipped:** 2026-01-16T18:19:33Z
- **Revisions:** 3
- **Approved by:** axp
- **Reviewers:** axp, jeanschn, jnt, team:transduction

### Description

The `get_model_and_flags_for_content` function was only using `prompt_items` for token counting. When workflows used `usecase_prompt` instead, the token count was 0, causing incorrect model selection. This was introduced in CR-247308905 which added automatic model selection but didn't account for the `usecase_prompt` parameter.

**Solution:**
- Added `usecase_prompt` parameter to `get_model_and_flags_for_content`
- Pass `usecase_prompt` to `count_tokens` for accurate token estimation
- Updated fallback logic to consider `usecase_prompt`
- Updated all callers to use named parameters
- Added test coverage for `usecase_prompt` scenarios

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `8768ae28` | 2026-01-16T17:56:23Z | format | 1 |
| `2758353a` | 2026-01-16T17:36:33Z | add bedrock counter function | 15 |
| `9e103eeb` | 2026-01-16T17:36:33Z | fix(bedrock): include usecase_prompt in model selection | 60 |

### Files Modified
- `src/transduction_lambda/lib/antihallucination/llm_checker.py`
- `src/transduction_lambda/lib/context_builder/bedrock.py`
- `src/transduction_lambda/lib/workflows/summary/generation/generation.py`
- `src/transduction_lambda/workers/lib/bedrock.py`
- `test/lib/antihallucination/test_llm_checker.py`
- `test/lib/context_builder/test_bedrock.py`
- `test/workers/lib/test_bedrock_task.py`

### Comments Summary
- **jnt** (rev 1): Suggested updating `mock_count_tokens.return_value` to > 180k to demonstrate model selection behavior. (Fixed in rev 3)
- **AutoSDE** (rev 1): Flagged defensive programming patterns in fallback logic.
- **sdeugoue**: "done in latest rev" (addressing jnt's comment)

### Linked Ticket: V2059498983 / OpRes-19466

| Field | Value |
|-------|-------|
| **Title** | [Transduction][PROD][us-east-1][Failure] Task arima failed |
| **Status** | Closed |
| **Severity** | SEV-2 |
| **Assigned Group** | aws-opres-emea-sde |
| **Created** | 2026-01-03T09:03:52Z |
| **Resolved** | 2026-01-16 (by cgx) |
| **Resolution** | No new errors since this fix (CR-247794934) was merged on January 16th |
| **Description** | Task arima failed with ValidationException: input length and `max_tokens` exceed context limit: 185851 + 24096 > 204658. Tenant: cloudsec, Stage: PROD, Region: us-east-1 |

---

## CR #2: CR-247785452 — [TransductionLambda] fix lambda suffix on replay script

- **URL:** https://code.amazon.com/reviews/CR-247785452
- **Status:** SHIPPED
- **Created/Shipped:** 2026-01-16T05:11:24Z (PST)
- **Approved by:** jeanschn, jnt

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `fa0b98c2` | 2026-01-16T12:56:01Z | fix lambda suffix on replay script | 2 |

---

## CR #3: CR-247542707 — [TransductionWorkflowsCDK] fix: add suffix to EventBridge rule names to resolve stack migration conflicts

- **URL:** https://code.amazon.com/reviews/CR-247542707
- **Status:** SHIPPED
- **Created/Shipped:** 2026-01-15T03:07:37Z (PST)
- **Approved by:** ayoubom, dpradier

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `152977a1` | 2026-01-15T10:55:47Z | fix: add suffix to EventBridge rule names to resolve stack migration conflicts | 2 |

---

## CR #4: CR-247540757 — [TransductionWorkflowsCDK] fix: add suffix to EventBridge rule names to avoid conflict during stack migration

- **URL:** https://code.amazon.com/reviews/CR-247540757
- **Status:** SHIPPED
- **Created/Shipped:** 2026-01-15T02:51:26Z (PST)
- **Approved by:** cfland

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `46f3f195` | 2026-01-15T10:41:43Z | fix: add suffix to EventBridge rule names to avoid conflict during stack migration | 2 |

---

## CR #5: CR-247335410 — [TransductionWorkflowsCDK] Split OnCall role inline policy into managed policies

- **URL:** https://code.amazon.com/reviews/CR-247335410
- **Status:** SHIPPED
- **Category:** infra
- **Created:** 2026-01-14T13:53:21Z
- **Shipped:** 2026-01-15T10:14:29Z
- **Approved by:** dpradier, mhv, qbs, yce
- **Reviewers:** dpradier, mhv, qbs, yce, team:transduction

### Description

Split OnCall role inline policy into managed policies to avoid 10240 character limit. Organized into 4 semantic groups: Compute, Messaging, Data, and Infrastructure policies.

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `b8b6117a` | 2026-01-14T13:53:21Z | Split OnCall role inline policy into managed policies | 47 |

### Files Modified
- `lib/stacks/service-stack.ts`

### Key Changes
- Created 4 new managed policies: Compute (lambda, ECS, autoscaling), Messaging (SQS, EventBridge, replay), Data (KMS, Secrets Manager, AppConfig), Infrastructure (CloudFormation)
- Removed single inline policy, attached 4 managed policies to OnCall role
- Each policy stays under 6144 char managed policy limit

### Comments Summary
- No human reviewer comments (automated analyzers only: Coverlay ✅, Change Guardian ✅, Dry Run Build ✅)

---

## CR #6: CR-247400783 — [TransductionWorkflowsCDK] Revert CR-247086117: Convert Lambda functions back to zip-based deployment

- **URL:** https://code.amazon.com/reviews/CR-247400783
- **Status:** SHIPPED
- **Category:** infra
- **Created:** 2026-01-14T20:07:02Z
- **Shipped:** 2026-01-14T23:37:37Z
- **Approved by:** dpradier
- **Reviewers:** ayoubom, dpradier, jeanschn, jnt, team:transduction

### Description

This CR reverts the changes from CR-247086117 which converted all Lambda functions to Docker container images.

**Reverted commits:**
- 7d3987c: build: add TransductionWorkflowsLambdaImageBuild to pipeline autobuild
- 5bdefaa: refactor(lambda): convert all Lambda functions to Docker container images
- a3b2c49: test: update tests for Docker image Lambda conversion

**Changes in this revert:**
- Restored zip-based Lambda deployment using LambdaAsset
- Converted DockerImageFunction back to lambda.Function
- Removed TransductionWorkflowsLambdaImageBuild from pipeline autobuild
- Restored runtime and handler properties for all Lambda functions
- Updated tests to validate zip-based Lambda properties

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `b5b2231a` | 2026-01-14T20:24:18Z | Revert "refactor(lambda): convert all Lambda functions to Docker container images" | 208 |
| `cb066e29` | 2026-01-14T20:17:14Z | Revert "build: add TransductionWorkflowsLambdaImageBuild to pipeline autobuild" | 3 |

### Files Modified
- `lib/app.ts`
- `lib/constructs/api/api-lambda.ts`
- `lib/stacks/service-stack.ts`
- `lib/stacks/tenant-deployment-stack.ts`
- `test/constructs/api/api-lambda.test.ts`
- `test/stacks/api-stack.test.ts`
- `test/stacks/service-stack.test.ts`
- `test/stacks/tenant-deployment-stack.test.ts`

### Comments Summary
- **ayoubom**: "Is the error of communication with redis really due to the move to docker in the lambda?" (inline on lib/app.ts:97)

---

## CR #7: CR-247139303 — [TransductionLambda] early return on akid enrichment workflow

- **URL:** https://code.amazon.com/reviews/CR-247139303
- **Status:** SHIPPED
- **Created/Shipped:** 2026-01-15T02:05:53Z (PST)
- **Approved by:** ayoubom, jnt, qbs

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `34a44444` | 2026-01-14T09:25:46Z | early return on akid enrichment workflow | 133 |
| `74c42026` | 2026-01-14T09:25:46Z | use primary_item["type"] instead of primary_item.get("type", "") | 2 |

---

## CR #8: CR-247112664 — Fix taskification workflow model selection for large content

- **URL:** https://code.amazon.com/reviews/CR-247112664
- **Status:** SHIPPED
- **Created/Shipped:** 2026-01-15T02:03:45Z (PST)
- **Approved by:** jnt, qbs, yboufata, yce

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `3565f9bc` | 2026-01-13T15:46:28Z | fix(taskification): Use dynamic model selection for large content | 9 |

---

## CR #9: CR-247073340 — [TransductionLambda] fix(sev2_downgrade): improve LLM prompt to ensure JSON-only output

- **URL:** https://code.amazon.com/reviews/CR-247073340
- **Status:** SHIPPED
- **Revisions:** 3
- **Created/Shipped:** 2026-01-15T01:59:54Z (PST)
- **Approved by:** axp, qbs

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `6ff9c819` | 2026-01-13T17:46:03Z | fix(sev2_downgrade): improve LLM prompt to ensure JSON-only output | 242 |

---

## CR #10: CR-246913129 — Truncate ARIMA base_rationale

- **URL:** https://code.amazon.com/reviews/CR-246913129
- **Status:** SHIPPED
- **Category:** bugfix
- **Created:** 2026-01-12T18:00:16Z
- **Shipped:** 2026-01-13T08:46:24Z
- **Approved by:** axp, jnt
- **Reviewers:** axp, jnt, yce, team:transduction

### Description

Added automatic truncation for `base_rationale` field in `ArimaAssessmentOutputModel` to ensure it never exceeds 1024 characters. The implementation uses a Pydantic field validator to truncate long inputs and append "..." when necessary, with comprehensive test coverage for short, exact-length, and oversized inputs.

- Truncating the output when too long is a lesser evil than not having ARIMA scores updated on Sauron
- Previous CR (CR-246101164) introduced a model selection feature for large saurons which was needed for large saurons exceeding the context limit. The new model has a different behaviour and does not properly respect the 1024 field size hence requiring this temporary truncation

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `4d325c9a` | 2026-01-12T18:00:16Z | fix: update ARIMA models and tests | 98 |

### Files Modified
- `src/transduction_lambda/lib/workflows/arima/models.py`
- `test/lib/workflow/arima/test_arima_models.py`

### Comments Summary
- **yce**: "I think it is important to mention this size constraint elsewhere like in description because we are injecting this model into ARIMA prompt. It would help the LLM to 'respect' the expected CTA limit. Without this, I expect the rationale to be truncated often."
- **jnt**: "I've had the same length issue for another field. Maybe you could take inspiration for the long-term fix: https://code.amazon.com/reviews/CR-236355583"
- **AutoSDE**: Flagged defensive programming pattern (silent truncation vs fail-fast)
- **GuruArtifactBuilder**: Suggested adding type checking for None input

### Linked Ticket: V2070140132 / OpRes-19859

| Field | Value |
|-------|-------|
| **Title** | [ALARM] [us-east-1] [TransductionWorkflows][PROD][cloudops-resp-eng] Task failures rate above SLA |
| **Status** | Closed |
| **Severity** | SEV-2 |
| **Assigned Group** | aws-opres-emea-sde |
| **Created** | 2026-01-12T16:35:10Z |
| **Resolved by** | sdeugoue |
| **Resolution** | Pipeline unblocked and arima workflow failures fixed |
| **Description** | CloudWatch Alarm triggered: Task failures rate above SLA in us-east-1 (PROD). Threshold Crossed: 12/12 datapoints below 80% success rate. Most recent: 77.4%, 30.3%, 38.6%, 53.4%, 35.9%. Account: 140023396519 |

---

## CR #11: CR-236176537 — [TransductionLambda] add dedup logic to workflow decorator

- **URL:** https://code.amazon.com/reviews/CR-236176537
- **Status:** SHIPPED
- **Revisions:** 21
- **Created/Shipped:** 2026-01-09T01:57:05Z (PST)
- **Approved by:** jeanschn

### Commits

| Hash | Date | Message | Files Changed |
|------|------|---------|---------------|
| `2292af17` | 2026-01-09T09:56:57Z | Move deduplication mechanism to workflow decorator | 773 |

---

## CR #12 (additional commit): re enable link pace to sauron workflow

This commit was part of TransductionWorkflowsCDK mainline but no separate CR was found in the shipped list for January.

| Hash | Date | Message | Package | Files Changed |
|------|------|---------|---------|---------------|
| `c8d1cc73` | 2026-01-08T08:43:48Z | re enable link pace to sauron workflow | TransductionWorkflowsCDK | 3 |

---

## Additional Commits (part of multi-commit CRs)

These commits were merged as part of the CRs listed above:

| Hash | Date | Message | Package | Part of CR |
|------|------|---------|---------|------------|
| `c517c6b4` | 2026-01-16T11:26:05Z | fix: update tickety model and autoclose workflow for Pydantic v2 Identity type | TransductionLambda | CR-247794934 (earlier in branch) |
| `c21c6e7d` | 2026-01-16T11:26:05Z | remove unecessary condition | TransductionLambda | CR-247794934 (earlier in branch) |
| `e6653460` | 2026-01-16T11:26:05Z | format | TransductionLambda | CR-247794934 (earlier in branch) |
| `92b268a7` | 2026-01-16T11:26:05Z | format | TransductionLambda | CR-247794934 (earlier in branch) |

**Note:** These 4 commits (c517c6b4, c21c6e7d, e6653460, 92b268a7) appear in the commit log for January 16 but were merged as part of the mainline branch between CRs. They may belong to a separate CR not captured in the shipped list for this date range.

---

## Timeline View

| Date | Activity |
|------|----------|
| 2026-01-08 | Re-enabled link pace to sauron workflow (TransductionWorkflowsCDK) |
| 2026-01-09 | Shipped CR-236176537: Deduplication logic in workflow decorator (773 changes) |
| 2026-01-12 | Shipped CR-246913129: Truncate ARIMA base_rationale; resolved V2070140132 |
| 2026-01-13 | Shipped CR-247073340: Improve LLM prompt for JSON-only output (242 changes) |
| 2026-01-13 | Shipped CR-247112664: Dynamic model selection for large content |
| 2026-01-14 | Shipped CR-247335410: Split OnCall role inline policy into managed policies |
| 2026-01-14 | Shipped CR-247139303: Early return on akid enrichment workflow (133 changes) |
| 2026-01-14 | Shipped CR-247400783: Revert Docker Lambda conversion (211 changes) |
| 2026-01-15 | Shipped CR-247540757: EventBridge rule name suffix (stack migration) |
| 2026-01-15 | Shipped CR-247542707: EventBridge rule name suffix (stack migration) |
| 2026-01-16 | Shipped CR-247785452: Fix lambda suffix on replay script |
| 2026-01-16 | Shipped CR-247794934: Fix model selection for usecase_prompt; resolved V2059498983 |

---

## Key Themes

1. **LLM/Bedrock Integration Fixes** — Multiple CRs addressed model selection, token counting, and prompt engineering issues (CR-247794934, CR-247112664, CR-247073340)
2. **Infrastructure Reliability** — Reverted Docker Lambda conversion, split IAM policies, fixed EventBridge naming conflicts (CR-247400783, CR-247335410, CR-247542707, CR-247540757)
3. **Operational Excellence** — Added deduplication to workflow decorator, fixed ARIMA truncation, improved akid enrichment workflow (CR-236176537, CR-246913129, CR-247139303)
4. **Incident Response** — Resolved 2 SEV-2 tickets related to ARIMA task failures and task success rate SLA breaches

---

*Report generated on 2026-05-06*
