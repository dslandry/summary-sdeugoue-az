# Monthly Commit Report - July 2025
## Author: sdeugoue (Serge Deugoue)
## Period: 2025-07-01 to 2025-07-31
## Team: AWS Security Operational Research (Transduction)

---

## Summary

- **Total Commits:** 30 (by sdeugoue, excluding 2 by agabov)
- **Total Code Reviews Shipped:** 28
- **Repositories:** TransductionLambda, TransductionWorkflowsCDK, TransductionTests, AWSSECKameradCDK
- **Linked Tickets:** transduction-1948, transduction-1968, V1879137848

---

## Code Reviews (Shipped in July 2025)

---

### CR-212024987
- **URL:** https://code.amazon.com/reviews/CR-212024987
- **Title:** [TransductionLambda] fix rate limiter
- **Description:** Fix rate limiter failure due to improper exception config
- **Category:** bugfix
- **Status:** SHIPPED
- **Created:** 2025-07-31T15:40:10Z
- **Approved by:** dpradier
- **Reviewers:** transduction (team), dpradier
- **Files Changed:**
  - `src/transduction_lambda/workers/monitoring/rate_limiter.py`
- **Commit:** `2d553b8f0215b69a952f13a0604570328e2aa2f4` (TransductionLambda, mainline, 2025-07-31)
- **Linked Tickets:** None directly (part of transduction-1948 work)

---

### CR-211998368
- **URL:** https://code.amazon.com/reviews/CR-211998368
- **Title:** [TransductionLambda] Rate limiter improvements
- **Description:** Remove backoff and max retries from decorator (retry logic already handled by `RetryRegistry`). Allow usage value to exceed usage and use overflow to schedule tasks in the future.
- **Category:** perf
- **Status:** SHIPPED
- **Created:** 2025-07-31T12:46:42Z
- **Approved by:** dpradier, jnt
- **Reviewers:** transduction (team), ayoubom, dpradier, jnt
- **Files Changed:**
  - `src/transduction_lambda/lib/util/decorators.py`
  - `src/transduction_lambda/workers/lib/sauron.py`
  - `src/transduction_lambda/workers/monitoring/rate_limiter.py`
  - `test/lib/util/test_decorators/test_rate_limit_decorator.py`
  - `test/workers/monitoring/test_rate_limiter.py`
  - `test/workers/test_base_task.py`
  - `test/workers/test_tasks.py`
- **Commits:**
  - `8f6460fd3aa3a40b72ed2ab80d554993a5134dea` - "remove unused variable" (2025-07-31)
  - `ad853a4c209f576e0eebe56b9fa338d97875b289` - "improve rate limiter" (2025-07-31)
- **Linked Ticket:** [transduction-1968](#ticket-transduction-1968)

---

### CR-211553386
- **URL:** https://code.amazon.com/reviews/CR-211553386
- **Title:** [TransductionLambda] Update bedrock token usage calculations
- **Description:** Correct token calculation to consider cache tokens. Use total_tokens field on the bedrock rate limiter. Explanations on token calculations were obtained from the `bedrock-interest` Slack channel.
- **Category:** bugfix
- **Status:** SHIPPED
- **Created:** 2025-07-29T16:45:03Z
- **Approved by:** axp, dpradier
- **Reviewers:** aws-secops-radar (POSIX group), transduction (team), axp, ayoubom, dpradier
- **Files Changed:**
  - `src/transduction_lambda/lib/llm.py`
  - `src/transduction_lambda/lib/util/decorators.py`
  - `src/transduction_lambda/workers/workflows/llm/summary/llm_summary_workflow.py`
  - `test/lib/test_lib_llm.py`
  - `test/lib/util/test_decorators/test_rate_limit_decorator.py`
  - `test/workers/workflows/test_llm/test_summary/test_llm_summary_workflow.py`
- **Commits:**
  - `fbdadd9eefb0eac6554b947dd58a7e90ec7f22f9` - "SIM: https://sim.amazon.com/issues/transduction-1948" (2025-07-30)
- **Linked Ticket:** [transduction-1948](#ticket-transduction-1948)
- **CR Comments:** axp noted that read_tokens and write_tokens have different weight/multiplier. sdeugoue clarified that token usage evaluation is different from pricing.

---

### CR-211761492
- **URL:** https://code.amazon.com/reviews/CR-211761492
- **Title:** [TransductionWorkflowsCDK] fix app config policy on oncall role
- **Description:** Fix AppConfig ARN in oncall role policy (was missing `appconfig:` service prefix).
- **Category:** infra
- **Status:** SHIPPED
- **Created:** 2025-07-30T12:04:19Z
- **Approved by:** dpradier, qbs
- **Reviewers:** transduction (team), dpradier, qbs
- **Files Changed:**
  - `lib/stacks/service-stack.ts`
- **Commit:** `ce1ee34cb21e72dffc9dd024138a3dd26cfca877` (TransductionWorkflowsCDK, mainline, 2025-07-30)
- **Linked Ticket:** [V1879137848](#ticket-v1879137848)

---

### CR-211528792
- **URL:** https://code.amazon.com/reviews/CR-211528792
- **Title:** [TransductionWorkflowsCDK] fix on call role permissions
- **Status:** SHIPPED
- **Created:** 2025-07-29 (shipped 2025-07-30)
- **Approved by:** dpradier
- **Commit:** `d8f5d46ea2aa3eedfd9fa4bbf18807652c553a09` (TransductionWorkflowsCDK, mainline, 2025-07-30)

---

### CR-211573387
- **URL:** https://code.amazon.com/reviews/CR-211573387
- **Title:** [TransductionLambda] remove worklog update from llm summary
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-30
- **Approved by:** dpradier, qbs
- **Commit:** `4ff32fdf1d5ebee4cbc2e95051c32ee2b37f1c15` (TransductionLambda, mainline, 2025-07-29)

---

### CR-211299988
- **URL:** https://code.amazon.com/reviews/CR-211299988
- **Title:** [TransductionLambda] handle unauthorized tickets on llm summary workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-29
- **Approved by:** aht, dpradier
- **Commit:** `7aea970c3163473a4cf5a2964924b0eb252ef5a6` (TransductionLambda, mainline, 2025-07-29)

---

### CR-210535850
- **URL:** https://code.amazon.com/reviews/CR-210535850
- **Title:** [TransductionLambda] Remove direct sauron client calls from ingestion tasks
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-25
- **Approved by:** dpradier
- **Commit:** `fd5ac617acc1a17e518def26ed3ab13de37aca5b` (TransductionLambda, mainline, 2025-07-25)

---

### CR-210737990
- **URL:** https://code.amazon.com/reviews/CR-210737990
- **Title:** [TransductionWorkflowsCDK] remove default secret value
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-25
- **Approved by:** dpradier, qbs
- **Commit:** `aa9ff44d824ed166baf024f8351662e92826cd7e` (TransductionWorkflowsCDK, mainline, 2025-07-25)

---

### CR-210716739
- **URL:** https://code.amazon.com/reviews/CR-210716739
- **Title:** [TransductionWorkflowsCDK] create service account secrets from CDK
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-25
- **Approved by:** qbs
- **Revision:** 4
- **Commit:** `acd0dde1fc8558efbcdaf4eea64aa9344683d9ec` (TransductionWorkflowsCDK, mainline, 2025-07-25)

---

### CR-210697972
- **URL:** https://code.amazon.com/reviews/CR-210697972
- **Title:** [TransductionLambda] use celery task to update sauron on embargo early alert workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-25
- **Approved by:** qbs
- **Commit:** `ca302315efe365fbe08a662c57707620c6b460ef` (TransductionLambda, mainline, 2025-07-25)

---

### CR-210537199
- **URL:** https://code.amazon.com/reviews/CR-210537199
- **Title:** [TransductionLambda] add missing enum values to TicketEventActionAttribute
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-25
- **Approved by:** dpradier, jnt, yboufata
- **Commit:** `918d3bdf0c487b1ca3bfb3a7e754b36d8f690a45` (TransductionLambda, mainline, 2025-07-25)

---

### CR-210470140
- **URL:** https://code.amazon.com/reviews/CR-210470140
- **Title:** [TransductionLambda + 1 more] Fix embargo_notify_lifts workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-24
- **Approved by:** gjm
- **Commits:**
  - `0eaf67fca347c88f91dd434b259773f5bc728fa7` (TransductionLambda, mainline, 2025-07-24)
  - `7e3a727311b29c55cbfac409efc6ae2964d5c3e0` (TransductionWorkflowsCDK, mainline, 2025-07-24)

---

### CR-210456060
- **URL:** https://code.amazon.com/reviews/CR-210456060
- **Title:** [TransductionLambda + 1 more] fix sauron call in embargo_early_alert workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-24
- **Approved by:** jnt, yce
- **Commits:**
  - `5c75f4896fdd0620c75d7778e62673dd9fb64f17` (TransductionLambda, mainline, 2025-07-24)
  - `c81b5f1242844a4c39fe1a4428906761cad8f8fc` (TransductionWorkflowsCDK, mainline, 2025-07-24)

---

### CR-210451328
- **URL:** https://code.amazon.com/reviews/CR-210451328
- **Title:** [TransductionLambda] Add missing enum value on tickety event
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-24
- **Approved by:** yce
- **Commit:** `331bf2473367733ca387ab4333663e7164d15b33` (TransductionLambda, mainline, 2025-07-24)

---

### CR-210237786
- **URL:** https://code.amazon.com/reviews/CR-210237786
- **Title:** [TransductionLambda] Use sauron search celery task on embargo_early_alert workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-23
- **Approved by:** dpradier
- **Commit:** `a02eaeaf353c5b4de4b26ea14cbab2b7abd0a8ea` (TransductionLambda, mainline, 2025-07-23)

---

### CR-210066680
- **URL:** https://code.amazon.com/reviews/CR-210066680
- **Title:** [TransductionWorkflowsCDK] provide appconfig permission to oncall role
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-23
- **Approved by:** dpradier
- **Revision:** 3
- **Commit:** `549a90ae6ef91fdfbafc088b28217c73af31d06e` (TransductionWorkflowsCDK, mainline, 2025-07-23)

---

### CR-209836263
- **URL:** https://code.amazon.com/reviews/CR-209836263
- **Title:** [TransductionWorkflowsCDK] Increase evaluation period for ECS max capacity alarm
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-22
- **Approved by:** jnt, qbs
- **Commit:** `05c79374b759dc7ad3bb11206c39ba4398b8112f` (TransductionWorkflowsCDK, mainline, 2025-07-22)

---

### CR-209025334
- **URL:** https://code.amazon.com/reviews/CR-209025334
- **Title:** [TransductionLambda] Fix bedrock limit quota on transductionWorkflows Beta
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-18
- **Approved by:** aht, axp, dpradier, qbs, yce
- **Commit:** `367cbc803b1f8ed0868e22a57db2f60c7ab85ebd` (TransductionLambda, mainline, 2025-07-18)

---

### CR-206408872
- **URL:** https://code.amazon.com/reviews/CR-206408872
- **Title:** [AWSSECKameradCDK] move test build account to end of pipeline
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** agabov
- **Commit:** `20b873251ff7dc601b91e65f45a925c9eff63303` (AWSSECKameradCDK, mainline, 2025-07-04)

---

### CR-206393740
- **URL:** https://code.amazon.com/reviews/CR-206393740
- **Title:** [AWSSECKameradCDK] remove test prod account from pipeline
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** ayoubom
- **Commit:** `3fbc2ec19c36179200052492983bf0259e673838` (AWSSECKameradCDK, mainline, 2025-07-04)

---

### CR-206353054
- **URL:** https://code.amazon.com/reviews/CR-206353054
- **Title:** [TransductionLambda] enable LLM summary on transduction test tenant and make workflow names lowercase to match CDK
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** agabov
- **Revision:** 2
- **Commits:**
  - `64550d55a46dd9ece17bec128bbd101156a64af9` - "enable LLM summary on transduction test tenant" (2025-07-04)
  - `9af4adb7a428e8081b75cdbd1ac13a0b270fca53` - "make workflow names lowercase" (2025-07-04)

---

### CR-206359803
- **URL:** https://code.amazon.com/reviews/CR-206359803
- **Title:** [TransductionLambda] Fix autoclose sev3 workflow
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** ayoubom
- **Commit:** `d1262b09deaca585b1a19cd9e731863c5b27c4ff` (TransductionLambda, mainline, 2025-07-04)

---

### CR-206341637
- **URL:** https://code.amazon.com/reviews/CR-206341637
- **Title:** [AWSSECKameradCDK] specify partition on lambda execution role
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** gjm
- **Commit:** `ab31e6745253fe9138dfc5bc2f37a54d2b92ae02` (AWSSECKameradCDK, mainline, 2025-07-04)

---

### CR-204270944
- **URL:** https://code.amazon.com/reviews/CR-204270944
- **Title:** [TransductionLambda] LLM Summary transduction workflows migration
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-04
- **Approved by:** axp
- **Revision:** 8
- **Commits:**
  - `cec189469d0e28069810c5a8a2cf7f871af26520` - "Implement LLM summary on transduction workflows" (2025-07-04, 1130 changes)
  - `8ccd95ac840940fe750a6591402e60cc9a89a094` - "add integration test for llm summary" (TransductionTests, 2025-07-04, 180 changes)

---

### CR-205921277
- **URL:** https://code.amazon.com/reviews/CR-205921277
- **Title:** [TransductionLambda] Prompt config: Raise Error when mapping is created for a tenant but module does not exist
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-03
- **Approved by:** axp
- **Revision:** 2
- **Commit:** `4d8ab7e0bff8cb7c32a34df637aab1112a5446e2` (TransductionLambda, mainline, 2025-07-03)

---

### CR-205917076
- **URL:** https://code.amazon.com/reviews/CR-205917076
- **Title:** [AWSSECKameradCDK] use transduction dns account for dns config of esc-exp accounts
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-02
- **Approved by:** gjm
- **Commit:** `78142b6107c8d7c1979ab28dc4e31052434aead6` (AWSSECKameradCDK, mainline, 2025-07-02)

---

### CR-205757981
- **URL:** https://code.amazon.com/reviews/CR-205757981
- **Title:** [TransductionLambda] LLM Summary: Helper configurability
- **Status:** SHIPPED
- **Created/Shipped:** 2025-07-02
- **Approved by:** axp
- **Revision:** 2
- **Commit:** `e677bf04bda01c057a816e87bd8f1fcc3eba68cb` (TransductionLambda, mainline, 2025-07-02)

---

## Additional Commits (from TransductionWorkflowsCDK and TransductionTests)

| Date | Hash | Package | Branch | Message | Changes |
|------|------|---------|--------|---------|---------|
| 2025-07-03 | `6c5df16dc1fff7cb2614a9db429c0d78c6d5d189` | TransductionWorkflowsCDK | mainline | rename llm summary workflow | 2 |
| 2025-07-03 | `f6cc914f640c57fdcc8e724988e0b8c08bdfd7d9` | TransductionWorkflowsCDK | mainline | enable llm summary on transduction test tenant | 2 |
| 2025-07-04 | `5b5ef739117b4d938f4b8a9a1917afc7f1bcae27` | TransductionTests | mainline | convert workflow pytest markers to lowercase | 4 |

---

## All Commits (Chronological)

| # | Date | Hash | Package | Message | Changes |
|---|------|------|---------|---------|---------|
| 1 | 2025-07-02 | `e677bf04bda01c057a816e87bd8f1fcc3eba68cb` | TransductionLambda | LLM summary helper configurability | 271 |
| 2 | 2025-07-02 | `78142b6107c8d7c1979ab28dc4e31052434aead6` | AWSSECKameradCDK | use transduction dns account for dns config of esc-exp accounts | 17 |
| 3 | 2025-07-03 | `4d8ab7e0bff8cb7c32a34df637aab1112a5446e2` | TransductionLambda | raise error when mapping is added but prompt config module does not exist | 129 |
| 4 | 2025-07-03 | `6c5df16dc1fff7cb2614a9db429c0d78c6d5d189` | TransductionWorkflowsCDK | rename llm summary workflow | 2 |
| 5 | 2025-07-03 | `f6cc914f640c57fdcc8e724988e0b8c08bdfd7d9` | TransductionWorkflowsCDK | enable llm summary on transduction test tenant | 2 |
| 6 | 2025-07-04 | `cec189469d0e28069810c5a8a2cf7f871af26520` | TransductionLambda | Implement LLM summary on transduction workflows | 1130 |
| 7 | 2025-07-04 | `8ccd95ac840940fe750a6591402e60cc9a89a094` | TransductionTests | add integration test for llm summary | 180 |
| 8 | 2025-07-04 | `ab31e6745253fe9138dfc5bc2f37a54d2b92ae02` | AWSSECKameradCDK | specify partition on lambda execution role | 2 |
| 9 | 2025-07-04 | `d1262b09deaca585b1a19cd9e731863c5b27c4ff` | TransductionLambda | Fix autoclose sev3 workflow | 114 |
| 10 | 2025-07-04 | `5b5ef739117b4d938f4b8a9a1917afc7f1bcae27` | TransductionTests | convert workflow pytest markers to lowercase | 4 |
| 11 | 2025-07-04 | `9af4adb7a428e8081b75cdbd1ac13a0b270fca53` | TransductionLambda | make workflow names lowercase | 12 |
| 12 | 2025-07-04 | `64550d55a46dd9ece17bec128bbd101156a64af9` | TransductionLambda | enable LLM summary on transduction test tenant | 2 |
| 13 | 2025-07-04 | `3fbc2ec19c36179200052492983bf0259e673838` | AWSSECKameradCDK | remove test prod account from pipeline | 52 |
| 14 | 2025-07-04 | `20b873251ff7dc601b91e65f45a925c9eff63303` | AWSSECKameradCDK | move test build account to end of pipeline | 80 |
| 15 | 2025-07-18 | `367cbc803b1f8ed0868e22a57db2f60c7ab85ebd` | TransductionLambda | update limit quota for bedrock claude 3.7 | 7 |
| 16 | 2025-07-22 | `05c79374b759dc7ad3bb11206c39ba4398b8112f` | TransductionWorkflowsCDK | increase evaluation period for ECS max capacity alarm | 4 |
| 17 | 2025-07-23 | `549a90ae6ef91fdfbafc088b28217c73af31d06e` | TransductionWorkflowsCDK | provide appconfig permission to oncall role | 3 |
| 18 | 2025-07-23 | `a02eaeaf353c5b4de4b26ea14cbab2b7abd0a8ea` | TransductionLambda | update searchembargo to use sauron search task | 67 |
| 19 | 2025-07-24 | `331bf2473367733ca387ab4333663e7164d15b33` | TransductionLambda | cr: CR-210451328 | 1 |
| 20 | 2025-07-24 | `5c75f4896fdd0620c75d7778e62673dd9fb64f17` | TransductionLambda | fix sauron call in embargo_early_alert workflow | 22 |
| 21 | 2025-07-24 | `c81b5f1242844a4c39fe1a4428906761cad8f8fc` | TransductionWorkflowsCDK | add embargo_early_alert workflow config and enable on cloudsec tenant | 3 |
| 22 | 2025-07-24 | `0eaf67fca347c88f91dd434b259773f5bc728fa7` | TransductionLambda | cr: CR-210470140 | 67 |
| 23 | 2025-07-24 | `7e3a727311b29c55cbfac409efc6ae2964d5c3e0` | TransductionWorkflowsCDK | enable embargo_notify_lifts on cloudsec tenant | 5 |
| 24 | 2025-07-25 | `918d3bdf0c487b1ca3bfb3a7e754b36d8f690a45` | TransductionLambda | add missing enum values to TicketEventActionAttribute | 21 |
| 25 | 2025-07-25 | `ca302315efe365fbe08a662c57707620c6b460ef` | TransductionLambda | use celery task to update sauron on embargo early alert workflow | 22 |
| 26 | 2025-07-25 | `acd0dde1fc8558efbcdaf4eea64aa9344683d9ec` | TransductionWorkflowsCDK | create service account secrets from CDK | 39 |
| 27 | 2025-07-25 | `aa9ff44d824ed166baf024f8351662e92826cd7e` | TransductionWorkflowsCDK | remove default secret value | 2 |
| 28 | 2025-07-25 | `fd5ac617acc1a17e518def26ed3ab13de37aca5b` | TransductionLambda | remove direct sauron client calls from ingestion tasks | 25 |
| 29 | 2025-07-29 | `7aea970c3163473a4cf5a2964924b0eb252ef5a6` | TransductionLambda | commit: 62535ca... (handle unauthorized tickets) | 88 |
| 30 | 2025-07-29 | `4ff32fdf1d5ebee4cbc2e95051c32ee2b37f1c15` | TransductionLambda | remove worklog update from llm summary | 27 |
| 31 | 2025-07-30 | `d8f5d46ea2aa3eedfd9fa4bbf18807652c553a09` | TransductionWorkflowsCDK | fix on call role permissions | 2 |
| 32 | 2025-07-30 | `ce1ee34cb21e72dffc9dd024138a3dd26cfca877` | TransductionWorkflowsCDK | fix app config policy on oncall role | 2 |
| 33 | 2025-07-30 | `fbdadd9eefb0eac6554b947dd58a7e90ec7f22f9` | TransductionLambda | SIM: transduction-1948 (token usage calc) | 51 |
| 34 | 2025-07-31 | `ad853a4c209f576e0eebe56b9fa338d97875b289` | TransductionLambda | improve rate limiter | 253 |
| 35 | 2025-07-31 | `8f6460fd3aa3a40b72ed2ab80d554993a5134dea` | TransductionLambda | remove unused variable | 2 |
| 36 | 2025-07-31 | `2d553b8f0215b69a952f13a0604570328e2aa2f4` | TransductionLambda | fix rate limiter | 1 |

---

## Linked Tickets

---

### <a name="ticket-transduction-1948"></a> transduction-1948
- **ID:** transduction-1948 (UUID: dab496f2-c7ef-457d-9ab4-68c5f013a958)
- **Title:** [TransductionWorkflows] Fix calculation of token consumption by rate limiter
- **Status:** Closed
- **Priority:** (none set)
- **Assignee:** Serge Deugoue (sdeugoue)
- **Creator:** Serge Deugoue (sdeugoue)
- **Room:** AWS Security Operational Research
- **Sprint:** OpRes Sprint-Jul-25
- **Labels:** Auto-RICEd, Needs review, Transduction
- **Planning Estimate:** 8 points
- **Spent:** 3 points
- **Created:** 2025-07-17T17:07:26Z
- **Actual Start:** 2025-07-29T14:10:20Z
- **Resolved:** 2025-07-31T12:43:46Z
- **Description:**
  > The current implementation of the rate limiters only considers input tokens+output tokens as the token consumption.
  > The correct token consumption calculation should be: input tokens + output tokens + cache write tokens + (cache read tokens/10)
  > https://aws.amazon.com/blogs/machine-learning/effectively-use-prompt-caching-on-amazon-bedrock/
- **Related CR:** CR-211553386
- **Key Comments:**
  - CR published with changes: correct token calculation to consider cache tokens, use total_tokens field on the bedrock rate limiter

---

### <a name="ticket-transduction-1968"></a> transduction-1968
- **ID:** transduction-1968 (UUID: 3038a85b-620e-4a67-89af-f5beeebdfd95)
- **Title:** Improve rate limiting on transduction v2
- **Status:** Closed
- **Priority:** (none set)
- **Assignee:** (unassigned)
- **Creator:** Serge Deugoue (sdeugoue)
- **Room:** AWS Security Operational Research
- **Labels:** Auto-RICEd, Needs review, Transduction
- **Planning Estimate:** 8 points
- **Spent:** 1 point
- **Created:** 2025-07-30T15:33:19Z
- **Resolved:** 2025-08-04T17:29:00Z
- **Description:**
  > The rate limiting mechanism on transduction v2 has to be improved in order to spread calls more evenly
- **Related CR:** CR-211998368
- **Key Comments:**
  - CR published with changes: remove backoff and max retries from decorator, allow usage value to exceed usage and use overflow to schedule tasks in the future

---

### <a name="ticket-v1879137848"></a> V1879137848 (OpRes-15957)
- **ID:** V1879137848
- **Title:** TransductionWorkflows - Pipeline blocked
- **Status:** Closed
- **Severity:** SEV-3
- **Assignee:** aws-opres-emea-sde-primary
- **Assigned Group:** aws-opres-emea-sde
- **Requester:** aws-opres-emea-sde
- **Resolved by:** dpradier
- **CTI:** AWS / IT Security - OpRes / Transduction
- **Created:** 2025-07-30T10:09:15Z
- **Resolved:** 2025-07-30 (same day)
- **Description:**
  > TransductionWorkflows pipeline is blocked and needs attention.
  > https://pipelines.amazon.com/pipelines/TransductionWorkflows
  > Monitor: TransductionWorkflows.Pipeline.Monitor (460166490) - Status: ALERT
  > Agent: Alarm(Pipelines, status_blocked, TransductionWorkflows)
  > Cut by CloudWatch us-east-1

---

## Statistics by Repository

| Repository | Commits | Total Changes |
|-----------|---------|---------------|
| TransductionLambda | 22 | ~2,382 |
| TransductionWorkflowsCDK | 10 | ~64 |
| AWSSECKameradCDK | 4 | ~151 |
| TransductionTests | 2 | ~184 |
| **Total** | **38 (36 by sdeugoue)** | **~2,781** |

## Key Themes in July 2025

1. **LLM Summary Feature (Major):** Implemented LLM summary on transduction workflows (CR-204270944, 1130 changes), added helper configurability, integration tests, prompt config validation, and enabled on test tenant.
2. **Rate Limiter Improvements:** Fixed token consumption calculation (transduction-1948), improved rate limiting to spread calls more evenly (transduction-1968), removed backoff/max retries in favor of overflow scheduling.
3. **Embargo Workflows:** Fixed sauron calls in embargo_early_alert, enabled embargo_notify_lifts on cloudsec tenant, used celery tasks for sauron updates.
4. **Infrastructure (AWSSECKameradCDK):** Pipeline reorganization, partition specification on lambda execution role, DNS config for esc-exp accounts.
5. **Operational Fixes:** Fixed autoclose sev3 workflow, added missing enum values, fixed oncall role permissions, increased ECS alarm evaluation period.

---
*Report generated on 2025-05-06 from code.amazon.com commit history and CR data.*
