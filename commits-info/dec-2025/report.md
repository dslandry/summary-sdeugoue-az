# Monthly Commit Report — sdeugoue — December 2025

**Author:** Serge Deugoue (sdeugoue@amazon.fr)
**Period:** 2025-12-01 to 2025-12-31
**Repository:** TransductionLambda (GitFarm)
**Branch:** mainline
**Total Commits:** 23
**Total Code Reviews Shipped:** 8 (+ 1 shipped Jan 8 but created in Dec)

---

## Summary of Work

December 2025 focused on:
1. **Rate limiter refactoring** — Consolidated and simplified the rate limiting implementation, removed legacy code, added mock-based tests
2. **Throttling/exception handling** — Moved TooManyRequestsException to common module, added rate limits for Polymer API
3. **Dependency cleanup** — Removed python-lupa dependency blocking the pipeline
4. **Operational fixes** — Disabled broken FedRAMP workflow, increased task soft time limits, disabled sticky key on MAPS workflow
5. **Feature work** — Enabled round-robin on Q&A, extracted ticket ID from links

---

## Code Reviews (Shipped in December 2025)

---

### CR-238358397 — Increase soft time limit on task executions
- **URL:** https://code.amazon.com/reviews/CR-238358397
- **Status:** SHIPPED
- **Created:** 2025-12-01T11:12:35Z
- **Shipped:** 2025-12-01T12:24:02Z
- **Approved by:** gjm, jeanschn, qbs
- **Description:** Increased the task soft time limit from 5 minutes to 15 minutes. Needed due to high latency observed on recent bedrock calls. Time limit shall be updated once the bedrock issue is fixed.
- **Commits merged:** `46f31f29700744f5acccb7643c9bd2890478b1a8`
- **Files changed:** `src/transduction_lambda/workers/constants.py`
- **Linked ticket:** [V2020035326](https://t.corp.amazon.com/V2020035326)
- **Reviewer comments:** qbs asked to create an action item and revert commit; jeanschn asked about difference between soft/hard time limit; yboufata warned about task queueing risk.

---

### CR-238394940 — Disable FedRAMP workflow on transduction v2
- **URL:** https://code.amazon.com/reviews/CR-238394940
- **Status:** SHIPPED
- **Created:** 2025-12-01T15:40:09Z
- **Shipped:** 2025-12-01T16:22:41Z
- **Approved by:** ayoubom, jnt, qbs, yce
- **Description:** CR-238355139 enabled fedramp without the proper params hence making ingestion fail and blocking the pipeline. Disabling the workflow as it is not yet enabled in prod.
- **Commits merged:** `5e21daa39afe13bad4d9695bc2e2ec70ef94b0b2`
- **Files changed:** `configuration/events.yaml`, `src/transduction_lambda/workers/workflows/compliance/fedramp.py`
- **Reviewer comments:** gjm suggested moving it to llm_trigger instead of disabling; aht acknowledged the miss.

---

### CR-238623984 — Enable round robin on Q&A
- **URL:** https://code.amazon.com/reviews/CR-238623984
- **Status:** SHIPPED
- **Created:** 2025-12-02T16:56:03Z
- **Shipped:** 2025-12-02T17:08:38Z
- **Approved by:** gjm
- **Description:** Enabled extended quota functionality for Bedrock by setting `enabled=True` and adding a `sticky_key` based on the alias from metrics context. Implements round-robin capability.
- **Commits merged:** `1c8cf07f86ff9cb4dfa482d304c3db482b7a6d62`
- **Files changed:** `src/transduction_lambda/lib/context_builder/bedrock.py`
- **Linked ticket:** [V2021692846](https://t.corp.amazon.com/V2021692846)

---

### CR-239033406 — Extract ticket ID from link
- **URL:** https://code.amazon.com/reviews/CR-239033406
- **Status:** SHIPPED
- **Created:** ~2025-12-04
- **Shipped:** 2025-12-04T09:34:39 PST
- **Approved by:** jnt
- **Commits merged:**
  - `3580b0dbc9475f63f94805cef43fad0786186fcf` — "extract ticket id from link" (31 changes, 2025-12-04T15:31:05Z)
  - `231a81d6cebe4918d67af82e1bc9d80b5711fcc9` — "use url parser" (16 changes, 2025-12-04T16:52:37Z)
  - `4e18165783a7c9884478817a7d5ef6a7c6a5c6b2` — "use better mechanism to extract ticket id form url" (32 changes, 2025-12-04T17:21:18Z)
- **Note:** CR details could not be fully fetched due to GitFarm timeout.

---

### CR-241743914 — Remove python-lupa dependency
- **URL:** https://code.amazon.com/reviews/CR-241743914
- **Status:** SHIPPED
- **Created:** 2025-12-17T15:10:05Z
- **Shipped:** 2025-12-18T09:45:21Z
- **Approved by:** jnt
- **Description:** Removed Python-lupa dependency from Config file and commented out rate limiter test files to eliminate the dependency. Next steps: Remove Python-lupa from version sets.
- **Commits merged:**
  - `027871b8a4a89e42ed38b0d62cfe29be6bd3b60c` — "remove python-lupa dependency" (939 changes)
  - `a61fcc1bf44098d4062307c841ebb3a99659f051` — "remove unit tests on lock manager" (848 changes)
  - `2cf6927d437f193bf98a7fdc7bd040c2ce6d9a32` — "udpate lock manager tests" (933 changes)
- **Files changed:** `Config`, `test/workers/monitoring/test_linear_rate_limiter.py`, `test/workers/monitoring/test_rate_limiter.py`, `test/workers/repositories/common/lock/test_redis_lock_manager.py`, `test/workers/repositories/common/lock/test_redis_non_blocking_lock_manager.py`
- **Linked ticket:** [OpRes-EMEA-87](https://taskei.amazon.dev/tasks/OpRes-EMEA-87)
- **Reviewer comments:** AutoSDE flagged commented-out tests; ayoubom asked for mocked tests instead of commenting; jnt asked about naming conventions. sdeugoue explained lupa dependency prevents testing lua scripts.

---

### CR-241942290 — Simplify Rate limiter + add tests with mocks
- **URL:** https://code.amazon.com/reviews/CR-241942290
- **Status:** SHIPPED
- **Created:** 2025-12-19T09:15:11Z
- **Shipped:** 2025-12-19T13:34:54Z
- **Approved by:** ayoubom, jeanschn
- **Description:** Previous CR removed tests on rate limiter to unblock the pipeline. This CR re-implements the unit tests while mocking `.eval` and `.evalsha` calls where necessary. Removed basic rate limiter and forced use of Linear rate limiter by removing `use_linear_rate_limiter` param. Simplified decorator logic. Updated unit tests to mock .eval and .evalsha calls on fakeredis client.
- **Commits merged:**
  - `0ca6db16b1ddd2d87ad4450fa0c16d80e2668114` — "rate limiter tests with mocks" (930 changes)
  - `418cab1a23d10149741e3d2291f3e892d5892eae` — "remove type ignore" (2 changes)
  - `f24f55fd75189a9b21ee9b1232454eb16bf5c48e` — "CR suggestions" (86 changes)
- **Files changed:** `src/transduction_lambda/lib/util/decorators.py`, `src/transduction_lambda/workers/decorators.py`, `src/transduction_lambda/workers/monitoring/linear_rate_limiter.py`, `src/transduction_lambda/workers/monitoring/rate_limiter.py` (deleted), `src/transduction_lambda/workers/simulation/rate_limiter_simulator.py`, multiple test files
- **Reviewer comments:** jeanschn asked "why not rename the file as well?"

---

### CR-242769065 — Disable sticky key on maps prioritization workflow
- **URL:** https://code.amazon.com/reviews/CR-242769065
- **Status:** SHIPPED
- **Created:** 2025-12-22T17:37:52Z
- **Shipped:** 2025-12-22T17:55:59Z
- **Approved by:** dpradier
- **Description:** Removed sticky key parameter from maps prioritization workflow's LLM assessor and reduced ThrottlingException retry limit from 100 to 30. Optimizes quota management for the MAPS_PRIORITIZATION workflow.
- **Commits merged:**
  - `bec7d0a2e2b4fd1147a77e479ce52746503e31b2` — "disable stick key on maps prioritization workflow" (2025-12-22T16:58:51Z)
  - `ca61579855019ccaf315e0437142bcb1a26af973` — "reduce max retries on throttling exceptions" (2025-12-22T17:21:42Z)
  - `86488070af3455c5c9b40daefaa242506c8b9056` — "fix test" (2025-12-22T17:37:41Z)
- **Files changed:** `src/transduction_lambda/workers/exceptions/retry_registry.py`, `src/transduction_lambda/workers/workflows/maps_prioritization/llm_assessor.py`, `test/workers/exceptions/test_retry_registry.py`
- **Linked ticket:** [537a1839-697d-4227-aff8-411b20c69f39](https://t.corp.amazon.com/537a1839-697d-4227-aff8-411b20c69f39)

---

### CR-242730844 — Set TPS to 1 on Polymer GetCrDetails
- **URL:** https://code.amazon.com/reviews/CR-242730844
- **Status:** SHIPPED
- **Created:** 2025-12-24T09:45:40Z
- **Shipped:** 2025-12-24T12:55:18Z
- **Approved by:** ayoubom, dpradier, gjm, jnt
- **Description:** Moved TooManyRequestsException from sauron.py to common.py and added rate limits for Polymer's GetCrDetails operation (1 TPS). This reorganization improves exception handling consistency and prevents throttling for the Polymer service.
- **Commits merged:**
  - `573af5292b9440442030814de5a3614d46c2159c` — "set tps to 1 on polymer get cr details"
  - `d2ab7a1545c935f2b99089479948b55da9a90ec5` — "format"
  - `ebe7523629e6c3bd4b698af4ca44e16a045088cb` — "move too many reqeusts exception to common.py"
  - `dacb1b2eb28949c6ed86804a43805e5bdf669927` — "format"
  - `46c3a113d14da600d2ca39dc9a90868d3de0e809` — "move too many requests exception"
  - `584d662a66c4d55dae60f02eea2a2a33fdeae359` — "put too many requests exception in the list of client exceptions"
  - `0e24e8328a3f01dc6fcf05172cae65aa239b503b` — "format"
  - `4394a38c78f968bfb65d6906bb1aec5d5b16ffd9` — "remove TooManyRequestsException form DONT_AUTO_RETRY_SAURON_EXCEPTIONS"
- **Files changed:** `src/transduction_lambda/workers/client_config.py`, `src/transduction_lambda/workers/exceptions/boto3/sauron.py`, `src/transduction_lambda/workers/exceptions/common.py`, `src/transduction_lambda/workers/exceptions/retry_registry.py`, `src/transduction_lambda/workers/monitoring/operation_rate_limits.py`, `src/transduction_lambda/workers/monitoring/sauron_management.py`, `src/transduction_lambda/workers/workflows/gatekeeper_of_mordor/tasks.py`, `src/transduction_lambda/workers/workflows/maps_prioritization/llm_assessor.py`, `test/workers/monitoring/test_sauron_management.py`
- **Linked ticket:** [V2043753818](https://t.corp.amazon.com/V2043753818) — SEV-2 ticket about TooManyRequestsException on GetCrDetails in prod (see below)

---

## Linked Tickets

### V2043753818 — [Transduction][PROD][us-east-1][Failure] Task pipeline_cr_tracker_workflow failed
- **ID:** V2043753818
- **Status:** Closed (resolved 2026-01-06)
- **Severity:** SEV-2
- **Assigned Group:** aws-opres-emea-sde
- **CTI:** AWS / IT Security - OpRes / Transduction
- **Description:** Task pipeline_cr_tracker_workflow failed with `TooManyRequestsException` when calling GetCrDetails operation (reached max retries: 4). 1516 messages in DLQ. Impacted tenant: cloudsec. No real customer impact as workflow was in silent run mode.
- **Root Causes identified by sdeugoue:**
  - `ResourceNotFoundException` when transduction cannot find associated pipeline
  - `TooManyRequestsException` from Polymer API due to spike in sauron events
  - `ClientError 422` — Response larger than Lambda
- **Fix CRs:** CR-242709714, CR-242730844
- **Resolution:** DLQ redrive performed after fixes merged.

### OpRes-EMEA-87 (Taskei)
- **Linked from:** CR-241743914
- **Context:** Remove python-lupa dependency to unblock pipeline

### V2021692846
- **Linked from:** CR-238623984
- **Context:** Enable round robin on Q&A workflow

### V2020035326
- **Linked from:** CR-238358397
- **Context:** High latency on bedrock calls requiring increased soft time limit

---

## All Commits (Chronological)

| # | Date | Commit Hash | Message | CR | Changes |
|---|------|-------------|---------|-----|---------|
| 1 | 2025-12-01T12:23:56Z | `46f31f29` | increase soft time limit on tak executions | CR-238358397 | 2 |
| 2 | 2025-12-01T15:40:09Z | `5e21daa3` | disable fedramp workflow on transduction v2 | CR-238394940 | 3 |
| 3 | 2025-12-02T16:56:03Z | `1c8cf07f` | enable round robin on Q&A | CR-238623984 | 2 |
| 4 | 2025-12-04T15:31:05Z | `3580b0db` | extract ticket id from link | CR-239033406 | 31 |
| 5 | 2025-12-04T16:52:37Z | `231a81d6` | use url parser | CR-239033406 | 16 |
| 6 | 2025-12-04T17:21:18Z | `4e181657` | use better mechanism to extract ticket id form url | CR-239033406 | 32 |
| 7 | 2025-12-18T09:45:14Z | `027871b8` | remove python-lupa dependency | CR-241743914 | 939 |
| 8 | 2025-12-18T09:45:14Z | `a61fcc1b` | remove unit tests on lock manager | CR-241743914 | 848 |
| 9 | 2025-12-18T09:45:14Z | `2cf6927d` | udpate lock manager tests | CR-241743914 | 933 |
| 10 | 2025-12-19T13:34:46Z | `0ca6db16` | rate limiter tests with mocks | CR-241942290 | 930 |
| 11 | 2025-12-19T13:34:46Z | `418cab1a` | remove type ignore | CR-241942290 | 2 |
| 12 | 2025-12-19T13:34:46Z | `f24f55fd` | CR suggestions | CR-241942290 | 86 |
| 13 | 2025-12-22T16:58:51Z | `bec7d0a2` | disable stick key on maps prioritization workflow | CR-242769065 | 2 |
| 14 | 2025-12-22T17:21:42Z | `ca615798` | reduce max retries on throttling exceptions | CR-242769065 | 2 |
| 15 | 2025-12-22T17:37:41Z | `86488070` | fix test | CR-242769065 | 2 |
| 16 | 2025-12-24T12:55:10Z | `29bee00c` | set tps to 1 on polymer get cr details | CR-242730844 | 5 |
| 17 | 2025-12-24T12:55:10Z | `2d6ac3bb` | format | CR-242730844 | 4 |
| 18 | 2025-12-24T12:55:10Z | `0c016a1d` | move too many reqeusts exception to common.py | CR-242730844 | 5 |
| 19 | 2025-12-24T12:55:10Z | `6fe3bbd0` | format | CR-242730844 | 3 |
| 20 | 2025-12-24T12:55:10Z | `5990be78` | move too many requests exception | CR-242730844 | 19 |
| 21 | 2025-12-24T12:55:10Z | `80f8e1f0` | put too many requests exception in the list of client exceptions | CR-242730844 | 15 |
| 22 | 2025-12-24T12:55:10Z | `a65e8b9d` | format | CR-242730844 | 3 |
| 23 | 2025-12-24T12:55:10Z | `bb641b85` | remove TooManyRequestsException form DONT_AUTO_RETRY_SAURON_EXCEPTIONS | CR-242730844 | 3 |

---

## CR Shipped in January but Created in December

### CR-242989449 — Re-enable link pace to sauron workflow
- **URL:** https://code.amazon.com/reviews/CR-242989449
- **Status:** SHIPPED (2026-01-08)
- **Approved by:** ayoubom, dpradier, jnt
- **Package:** TransductionWorkflowsCDK

---

*Report generated on 2026-05-06. Data sourced from code.amazon.com API and t.corp.amazon.com.*
