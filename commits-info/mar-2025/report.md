# Monthly Commit Report — sdeugoue — March 2025

**Author:** Serge Deugoue (sdeugoue@amazon.fr)  
**Period:** 2025-03-01 to 2025-03-31  
**Context:** Month 3 of tenure at Amazon  
**Team:** Transduction (AWS Security OpRes)

---

## Summary

| Metric | Count |
|--------|-------|
| Commits merged to mainline | 1 |
| Code Reviews (Shipped) | 1 |
| Code Reviews (Canceled) | 1 |
| Linked SIM Tickets | 1 |
| Total files changed (shipped) | 3 |
| Total lines changed (shipped) | 163 |

---

## Commit #1 — Merged to Mainline

### Commit Details

| Field | Value |
|-------|-------|
| **Hash** | `82c5f474a7085721de0920887a6589c68907246e` |
| **Date** | 2025-03-05T13:12:23.000Z |
| **Repository** | TransductionLambda (GitFarm) |
| **Branch** | mainline |
| **Author** | Serge Deugoue (sdeugoue@amazon.fr) |
| **Parent** | `13cb6a8ee372a5a26ab0fa31b7e48e330e8580e1` |

### Full Commit Message

```
add epoxy engage client

cr: https://code.amazon.com/reviews/CR-180668414
```

### Files Changed (3 files, 163 total changes)

1. **Config** — Modified (dependency additions/removals)
   - Added `EpoxyEngagePythonClient = 1.0;` dependency
   - Removed blank lines between dependency declarations

2. **src/transduction_lambda/lib/epoxy_engage.py** — New file (82 lines)
   - New `EpoxyEngage` client class wrapping boto3 client for Epoxy Engage API
   - Endpoints for prod/beta/alpha environments
   - Methods: `cut_tcorp_ticket()`, `get_ticket_details()`, `get_ctis_in_resolver_group()`
   - Configured with 10s connect/read timeout, 6 retries, standard mode
   - Region: eu-west-1 (only supported region)

3. **test/lib/test_lib_epoxy_engage.py** — New file (76 lines)
   - Unit tests for `EpoxyEngage` client
   - Tests: `test_get_epoxy_engage_client`, `test_cut_corp_ticket`, `test_get_ctis_in_resolver_group`
   - Uses mocked boto3 Session

### Local Branch Commits (4 commits squashed on merge)

| # | SHA | Date | Subject |
|---|-----|------|---------|
| 1 | `97f6556e79470f580d443d909b31df9dbd6dd4bc` | 2025-02-27 | add epoxy engage client |
| 2 | `d4dbc96c7106dbf2247e96e8886b5a39fe778daa` | 2025-03-03 | add epoxy engage dependency and region |
| 3 | `66e54f76028bac4f00fee469c006efed7bc9b4b6` | 2025-03-05 | fix tests and CR suggestions |
| 4 | `42e1c43e738e4dd97dcfae6ca26f48fbbed06420` | 2025-03-05 | fix lint |

---

## Code Review #1 — CR-180668414 (SHIPPED)

### CR Details

| Field | Value |
|-------|-------|
| **CR ID** | CR-180668414 |
| **URL** | https://code.amazon.com/reviews/CR-180668414 |
| **Title** | [TransductionLambda] add epoxy engage client |
| **Status** | SHIPPED |
| **Category** | Feature |
| **Created** | 2025-03-05T12:43:53.000Z |
| **Shipped** | 2025-03-05T13:12:27.000Z |
| **Revisions** | 4 |
| **Package** | TransductionLambda |
| **Source Branch** | epoxy-engage-lib-add |
| **Target Branch** | mainline |
| **Version Set** | Transduction/development |

### CR Description

```
### Notes
Issue : https://sim.amazon.com/issues/transduction-1360

This CR adds the necessary client to interact with epoxy engage from various lambdas.
This will progressively serve as replacement for epoxy ticketing.

### Testing
Describe how these changes were tested.
```

### Reviewers

| Reviewer | Type | Required | Approved |
|----------|------|----------|----------|
| qbs | USER | Yes (1) | ✅ Yes |
| ayoubom | USER | No | — |
| dpradier | USER | No | — |
| yboufata | USER | No | — |
| transduction (team) | TEAM | Yes (1) | ✅ Yes (by qbs) |

### Approval Status

- **Approved by:** qbs
- **All requirements met:** Yes

### Analyzers

| Analyzer | Status |
|----------|--------|
| Amazon Q Scanner | ✅ Pass |
| CodeApprovers | ✅ Pass |
| Coverlay | ✅ Pass (100% new line coverage, 87.48% total line coverage) |
| Dry Run Build | ✅ Pass (build.amazon.com/7262998940) |
| InclusiveTechScanner | ✅ Pass (0 issues) |
| Integration Tests | ✅ Pass (skipped — no supported test targets) |
| Security Code Scanner | ✅ Pass (0 issues) |
| Software Assurance | ✅ Pass (no SAS risks) |

### Comments Summary (Human Reviewer Feedback)

**Reviewer: qbs (Revision 2)**

1. **Line 83 (epoxy_engage.py):** "`Dict` is on deprecation path, use `dict`" — **Fixed**
2. **Line 91 (epoxy_engage.py):** "`List` is on deprecation path, use `list`" — **Fixed**
3. **Line 55 (epoxy_engage.py):** "`Dict` is on deprecation path, use `dict`" — **Fixed**
4. **Line 35 (epoxy_engage.py):** "nit: remove?" (re: comment referencing EpoxyHelpers source)
   - **sdeugoue response:** "I think it could help other devs to know where this came from" — **Not fixed (kept)**
5. **Line 77-81 (epoxy_engage.py):** "Are we sure that the epoxy ticketing was only returning those 3 fields?"
   - **sdeugoue response:** "Yes, the EpoxyTicketing.cut_tcorp_ticket returns a dict with this structure"
6. **Line 7 (epoxy_engage.py):** "Can you use the full path please? `from transduction_lambda.lib.utils import get_logger`" — **Fixed**
7. **Line 33 (epoxy_engage.py):** "why are we default to beta?"
   - **sdeugoue response:** "My reasoning is that, if the STAGE env var is not configured, we are probably not in production, and therefore should not create valid tickets"
8. **Line 85-88 (epoxy_engage.py):** "I don't see much value adding this information as your code read by itself. Also your function signature does not match with your docstring" — **Fixed (docstring removed)**
9. **Line 56-59 (epoxy_engage.py):** Same feedback about docstring — **Fixed (docstring removed)**
10. **Line 30 (test_lib_epoxy_engage.py):** "This test case fail, can you have a second look please?" — **Fixed**

**Reviewer: sdeugoue (Revision 2)**

11. **Config line 112:** "This dependency is needed for epoxy engage to be accessible via a boto3 client"

---

## Code Review #2 — CR-181859554 (CANCELED)

### CR Details

| Field | Value |
|-------|-------|
| **CR ID** | CR-181859554 |
| **URL** | https://code.amazon.com/reviews/CR-181859554 |
| **Title** | [TransductionGeneratedWorkflows + 1 more] update wrong team redirection workflow |
| **Status** | CANCELED |
| **Created** | 2025-03-14T14:50:55.000Z |
| **Last Updated** | 2025-03-18T17:11:33.000Z |
| **Revisions** | 4 |
| **Packages** | TransductionGeneratedWorkflows, TransductionLambda, TransductionTests |
| **Version Set** | Transduction/development |

### CR Description

```
### Notes
issue : https://sim.amazon.com/issues/transduction-1360

This CR is part of the Epoxy ticketing=> Epoxy engage migration. This changes the epoxy ticketing
calls in the wrong team redirection workflow.
Epoxy engage API doc here:
https://prod.artifactbrowser.brazil.aws.dev/api/v1/packages/EpoxyEngageSmithyModel/versions/1.0.21072.0/platforms/AL2_x86_64/flavors/DEV.STD.PTHREAD/documentation

### Testing
- Stack deployed on alpha with `dsl` disambiguator.
Local integration test run on alpha stack (src/transduction_tests/test_sfn_wrong_team_automation_workflow.py)
Corresponding workflow runs for the 2 test cases:
- workflow run (https://tiny.amazon.com/frg6kfin/IsenLink) -- Ticket created (https://t.corp.amazon.com/D220567756)
- Workflow run (https://tiny.amazon.com/160xeiv95/IsenLink) -- Ticket created (https://t.corp.amazon.com/D220567767)

Integration tests: 2 passed in 74.91s
```

### Reviewers

| Reviewer | Type | Required | Approved |
|----------|------|----------|----------|
| qbs | USER | Yes (1) | ❌ No |
| ayoubom | USER | Yes (1) | ❌ No |
| dpradier | USER | Yes (1) | ❌ No |
| yboufata | USER | No | ❌ No |
| transduction (team) | TEAM | Yes (1) | ❌ No |

### Files Changed (9 files across 3 packages)

**TransductionGeneratedWorkflows:**
- `lib/cloudsec/wrong_team.ts` — Updated lambda payload parameters for epoxy engage migration

**TransductionLambda:**
- `src/transduction_lambda/handlers/epoxy.py` — Replaced EpoxyTicketing with EpoxyEngage client
- `src/transduction_lambda/lib/epoxy_engage.py` — Updated `cut_tcorp_ticket` signature (requester, full_access params)
- `test/handlers/test_epoxy_handler.py` — Updated tests for new API
- `test/lib/test_lib_epoxy_engage.py` — Added test for optional params

**TransductionTests:**
- `src/transduction_tests/lib/sauron_helper.py` — Fixed disambiguator check for alpha
- `src/transduction_tests/test_sfn_get_access_key_details.py` — Changed `os.environ[]` to `os.environ.get()`
- `src/transduction_tests/test_sfn_get_instance_details.py` — Same env var fix
- `src/transduction_tests/test_sfn_get_ip_details.py` — Same env var fix
- `src/transduction_tests/test_sfn_wrong_team_automation_workflow.py` — Updated test parametrize

### Local Branch Commits

**TransductionGeneratedWorkflows (1 commit):**
| SHA | Date | Subject |
|-----|------|---------|
| `c32452936830bf011ac16b802f384dcac7735cd3` | 2025-03-05 | update wrong team redirection workflow |

**TransductionLambda (4 commits):**
| SHA | Date | Subject |
|-----|------|---------|
| `1ab384e2a375463ff44c33a0b4f3e5a77828e0e9` | 2025-03-05 | replace epoxy ticketing with epoxy engage on wrong team automation workflow |
| `1ba7a6f07a61e877979ef03ab51c67b8aa6333c0` | 2025-03-12 | use empty array as default on tags |
| `fcf60c753ab0b43797cb0b597d3c6b60a71c2b43` | 2025-03-13 | handle optional params on create tcorp ticket lambda |
| `54894ee06ab44e21e6b27fbe821e9e7d1645f613` | 2025-03-14 | remove unecessary logging |

**TransductionTests (1 commit):**
| SHA | Date | Subject |
|-----|------|---------|
| `b1268395d8a0539ae73605b3b59b5e89c7e32abc` | 2025-03-13 | enable test local run |

### Comments Summary (Human Reviewer Feedback)

**Revision 1:**
- **qbs:** "are we sure that the requester will always be midway alias?"
- **qbs:** "how did you check any dependencies did not call with `resolver_groups` set?"
- **qbs:** "Nice, please describe how you tested and a final result that show everything works"
- **sdeugoue:** Explained full_access rationale and resolver_groups removal

**Revision 2:**
- **qbs:** "Update your CR description, the testing part link to something in beta but copy/pasted a message testing on alpha. Also state how you deployed on alpha + run all integration test cases please"

**Revision 3:**
- **qbs:** "what happens when this is none?" (re: transduction_role)
- **qbs:** "This is the second time it change on the same CR, why?" (re: handler params)
- **qbs:** "We can't log this, this will log into CloudWatch sensitive information. We should remove it."
- **qbs:** "I don't understand this change and the formatting seems weird. If the change is not directly related to the change being implemented please move it into another CR" (re: sauron_helper.py)
- **qbs:** "I don't understand what you means? But it seems this is not directly related to the feature" (re: env var changes)
- **sdeugoue:** Provided explanations for all feedback items

### Cancellation Note

This CR was canceled on 2025-03-18 and superseded by **CR-184458845** (created 2025-03-18), which was a cleaner implementation of the same feature addressing the reviewer feedback.

---

## Linked SIM Ticket — transduction-1360

### Ticket Details

| Field | Value |
|-------|-------|
| **ID** | D175265518 (transduction-1360) |
| **UUID** | d1c78c02-c31c-4b4d-8ef6-05710b7c29ab |
| **Title** | [Transduction][Maintenance] Migrate from EpoxyTicketing to EpoxyEngage - Migrate call to EpoxyTicketing |
| **Status** | Closed |
| **Severity** | NONE |
| **CTI** | AWS / IT Security - OpRes / Issues |
| **Assigned Group** | AWS Security OpRes |
| **URL** | https://sim.amazon.com/issues/transduction-1360 |

### Ticket Description

```
[Transduction][Maintenance] Migrate from EpoxyTicketing to EpoxyEngage - Migrate call to EpoxyTicketing

Migrate all EpoxyTicketing calls identified (https://sim.amazon.com/issues/transduction-1359) to EpoxyEngage
```

### Ticket Activity (relevant to March 2025)

1. **2025-02-26 (sdeugoue):** Identified API routes to replace:
   - `cut_tcorp_ticket` and `get_ctis_in_resolver_group` in epoxy.py
   - Referenced CDK constructs needing updates

2. **2025-02-26:** CR-180469572 published (start of deprecation)

3. **2025-02-27:** CR-180668414 published (add epoxy engage client) — **This is the shipped CR**

4. **2025-03-10 (sdeugoue):** Updated analysis of routes needing replacement

5. **2025-03-12:** CR-181859554 published (wrong team workflow update) — **Canceled**

6. **2025-03-18:** CR-184458845 published (replacement CR for wrong team workflow)

7. **2025-03-20:** CR-184902220 published (missing test fix)

8. **2025-04-03:** CR-187664742 published (final migration completion)

9. **2025-04-10:** Ticket closed by OpRes automation

### Context

This ticket is part of a broader initiative to migrate from the sunsetting Epoxy Ticketing API to the newer Epoxy Engage API. The Epoxy Ticketing API routes starting with `/tt` (which use Glass API behind the scenes) were being deprecated in 2025. The two functions requiring migration were:
- `cut_tcorp_ticket` — creates trouble tickets
- `get_ctis_in_resolver_group` — retrieves CTIs for a resolver group

---

## Timeline of Activity (March 2025)

| Date | Activity |
|------|----------|
| 2025-03-03 | Commit: add epoxy engage dependency and region |
| 2025-03-05 | Commit: fix tests and CR suggestions |
| 2025-03-05 | Commit: fix lint |
| 2025-03-05 | CR-180668414 shipped (approved by qbs) |
| 2025-03-05 | Commit merged to mainline: `82c5f474a7085721de0920887a6589c68907246e` |
| 2025-03-05 | Started work on wrong team workflow migration (CR-181859554 rev 1) |
| 2025-03-12 | CR-181859554 revision 2 published with testing evidence |
| 2025-03-13 | CR-181859554 revision 3 with test fixes |
| 2025-03-14 | CR-181859554 revision 4 (final before cancellation) |
| 2025-03-18 | CR-181859554 canceled; replaced by CR-184458845 |

---

## Notes

- Only **1 commit** was merged to mainline in March 2025 for user sdeugoue.
- The canceled CR (CR-181859554) represents significant work that was later re-submitted as a cleaner CR (CR-184458845) after incorporating reviewer feedback from qbs.
- All work in March 2025 was focused on the Epoxy Ticketing → Epoxy Engage migration (SIM: transduction-1360).
- The shipped CR had 100% new line test coverage and passed all automated checks.
