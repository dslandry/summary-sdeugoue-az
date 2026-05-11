# Monthly Commit Report: January 2025 — sdeugoue (Serge Deugoue)

**Period:** 2025-01-01 to 2025-01-31  
**Author:** Serge Deugoue (sdeugoue@amazon.fr)  
**Context:** First month at Amazon (onboarding). Contributions include Builder Tools training exercises (BT101, BT102) and first production contribution to TransductionLambda.

---

## Summary

| Metric | Count |
|--------|-------|
| Total Commits (authored by sdeugoue) | 7 |
| Code Reviews Created | 4 (3 shipped, 1 canceled) |
| Packages Modified | 4 (BT101Sdeugoue, BT102-sdeugoue-v1-IceCreamData, BT102-sdeugoue-v1-IceCreamCli, TransductionLambda) |
| Linked SIM Tickets | 1 (transduction-1396 / D182828348) |

---

## Code Reviews

---

### CR-172337417 — [BT101Sdeugoue] Implement subtract function and enable subtract unit tests

- **URL:** https://code.amazon.com/reviews/CR-172337417
- **Status:** SHIPPED
- **Category:** feature
- **Created:** 2025-01-16T12:26:17Z
- **Last Updated:** 2025-01-16T12:37:46Z
- **Approved By:** gjm
- **Reviewers:** gjm (required)
- **Packages:** BT101Sdeugoue
- **Description:** 
  > ### Notes
  > Provide any additional information about your changes
  > ### Testing
  > Describe how these changes were tested.
- **Analyzers:** All passed (Amazon Q Scanner, Coverlay, InclusiveTechScanner, Integration Tests, Security Code Scanner, Software Assurance, Dry Run Build)
- **Coverage:** Lines 96.82% (61/63), New Lines 80.0% (8/10), Branches 77.77% (14/18)
- **Comments:** Coverlay automated report only (no human review comments)

#### Commits in this CR:

##### Commit 1: bcf98a3058fa4a1dfb8422234b2ac46de1b29315
- **Date:** 2025-01-16T12:13:19Z (committed) / 2025-01-16T12:03:20Z (authored)
- **Repository:** GitFarm
- **Package:** BT101Sdeugoue
- **Branch:** mainline
- **Message:** `Implement subtract function and enable subtract unit tests`
- **Total Changes:** 23
- **Files Changed:**
  - `src/com/amazon/bt101sdeugoue/lambda/calculator/Calculator.java` — Implemented the subtract() method: added logging, input parsing, null check, subtraction logic, and response
  - `tst/com/amazon/bt101sdeugoue/lambda/calculator/CalculatorTest.java` — Removed @Disabled annotation from subtract test to enable it

##### Commit 2: e84e88c7d2c175d963e317a689ae90977d974ab7
- **Date:** 2025-01-16T12:26:12Z (committed) / 2025-01-16T12:20:09Z (authored)
- **Repository:** GitFarm
- **Package:** BT101Sdeugoue
- **Branch:** mainline
- **Message:** `fix typo`
- **Total Changes:** 2
- **Files Changed:**
  - `src/com/amazon/bt101sdeugoue/lambda/calculator/Calculator.java` — Fixed log message from "Beginning add()" to "Beginning subtract()" in the subtract method

---

### CR-172357639 — [BT101Sdeugoue] fix bug on pipeline integration testing

- **URL:** https://code.amazon.com/reviews/CR-172357639
- **Status:** SHIPPED
- **Category:** bugfix
- **Created:** 2025-01-16T14:46:24Z
- **Last Updated:** 2025-01-16T14:51:01Z
- **Approved By:** gjm
- **Reviewers:** gjm (required)
- **Packages:** BT101Sdeugoue
- **Description:**
  > ### Notes
  > Provide any additional information about your changes
  > ### Testing
  > Describe how these changes were tested.
- **Analyzers:** All passed (Amazon Q Scanner, Coverlay, InclusiveTechScanner, Integration Tests, Security Code Scanner, Software Assurance, Dry Run Build)
- **Coverage:** Lines 100.0% (66/66), New Lines 100.0% (3/3), Branches 85.0% (17/20), Lines % Delta: Increased at least 3.18% (compared to CR-172337417#2)
- **Comments:** Coverlay automated report only (no human review comments)

#### Commits in this CR:

##### Commit 3: 3ef364ac23a20940e791d38aac95ee12eeb4bcb5
- **Date:** 2025-01-16T14:46:24Z (committed) / 2025-01-16T14:46:01Z (authored)
- **Repository:** GitFarm
- **Package:** BT101Sdeugoue
- **Branch:** mainline
- **Message:** `fix bug on pipeline integration testing`
- **Total Changes:** 11
- **Files Changed:**
  - `src/com/amazon/bt101sdeugoue/lambda/calculator/Calculator.java` — Added null check for operands in divide() method with early return
  - `tst/com/amazon/bt101sdeugoue/lambda/calculator/CalculatorTest.java` — Removed @Disabled from subtract bad data test; Added new test `WHEN_divide_called_bad_data_THEN_responds_null`

---

### CR-173501395 — [BT102-sdeugoue] update table print dependencies

- **URL:** https://code.amazon.com/reviews/CR-173501395
- **Status:** SHIPPED
- **Category:** dependencyChange
- **Created:** 2025-01-22T13:56:01Z
- **Last Updated:** 2025-01-22T14:24:05Z
- **Approved By:** gjm
- **Reviewers:** gjm (required)
- **Packages:** BT102-sdeugoue-v1-IceCreamCli, BT102-sdeugoue-v1-IceCreamData
- **Description:**
  > ### Notes
  > Provide any additional information about your changes
  > ### Testing
  > Describe how these changes were tested.
- **Analyzers:** All passed (Amazon Q Scanner, Coverlay, InclusiveTechScanner, Integration Tests, Security Code Scanner, Software Assurance, Dry Run Build)
- **Coverage (IceCreamData):** Lines 54.54% (12/22), New Lines 0.0% (0/1)
- **Comments:** Coverlay automated report only (no human review comments)

#### Commits in this CR:

##### Commit 4: 1e2ff4b9ce056eb4d50178e6ccea8314569613a9
- **Date:** 2025-01-22T13:55:43Z (committed) / 2025-01-22T13:44:26Z (authored)
- **Repository:** GitFarm
- **Package:** BT102-sdeugoue-v1-IceCreamData
- **Branch:** dev
- **Message:** `update table print dependency`
- **Total Changes:** 17
- **Files Changed:**
  - `Config` — Updated interfaces from 1.0 to 2.0; updated build-tools, dependencies, and test-dependencies version keys from 1.0 to 2.0; changed BT102-TablePrinting dependency from 1.0 to 2.0
  - `src/main/java/com/amazon/bt102/IceCream.java` — Uncommented `List<String> getContains()` method declaration
  - `src/main/java/com/amazon/bt102/IceCreamData.java` — Changed columnWidths from `List<Integer>` to `int[]` for TablePrinting 2.0 compatibility
  - `src/test/java/com/amazon/bt102/IceCreamDataTest.java` — Uncommented assertion for `getContains()` method test

##### Commit 5: 951aec066c9258abdf0cc257674c4fb4b8900ab6
- **Date:** 2025-01-22T13:48:54Z (committed) / 2025-01-22T13:46:21Z (authored)
- **Repository:** GitFarm
- **Package:** BT102-sdeugoue-v1-IceCreamCli
- **Branch:** dev
- **Message:** `update dependency`
- **Total Changes:** 85
- **Files Changed:**
  - `Config` — Updated BT102-TablePrinting from 1.0 to 2.0; updated BT102-sdeugoue-v1-IceCreamData from 1.0 to 2.0
  - `build.gradle.kts` — Uncommented `application` plugin; uncommented application configuration block (mainClass, run task with standardInput)
  - `src/main/java/com/amazon/bt102/cli/IceCreamHandler.java` — Changed columnWidths from `List<Integer>` to `int[]`; uncommented entire `printCommandSafe()` method (allergen-safe ice cream filtering feature)

---

### CR-173501287 — [BT102-sdeugoue-v1-IceCreamData] update table print dependency (CANCELED)

- **URL:** https://code.amazon.com/reviews/CR-173501287
- **Status:** CANCELED
- **Created:** 2025-01-22T13:48:08Z
- **Last Updated:** 2025-01-30T15:01:35Z
- **Approved By:** gjm
- **Reviewers:** gjm (required)
- **Packages:** BT102-sdeugoue-v1-IceCreamData
- **Description:**
  > ### Notes
  > Provide any additional information about your changes
  > ### Testing
  > Describe how these changes were tested.
- **Note:** This CR was superseded by CR-173501395 which included both IceCreamData and IceCreamCli packages together. Same changes as commit 4 above.

---

### CR-173942186 — [TransductionLambda] update sauron when CR details are inaccessible

- **URL:** https://code.amazon.com/reviews/CR-173942186
- **Status:** SHIPPED
- **Category:** bugfix
- **Created:** 2025-01-24T15:50:36Z (first commit) / CR revision 4 created 2025-01-27T14:32:59Z
- **Last Updated:** 2025-02-03T10:14:19Z (shipped)
- **Approved By:** dpradier, qbs
- **Reviewers:** dpradier (required), ayoubom, gjm, qbs, yboufata, team:transduction (required by CRUX rule)
- **Packages:** TransductionLambda
- **Description:**
  > ### SIM Ticket
  > https://sim.amazon.com/issues/transduction-1396
  >
  > ### Notes
  > - Update Sauron worklog when CR details are inaccessible due to packages being private
  >
  > ### Testing
  > - Added a unit test to verify that it works in the intended way
  > - I deployed on alpha stack and added a private CR to the sauron and successfully saw the worklog entry updated [here](https://gamma.sauron.security.aws.dev/r/sauron/ORD-32894?comment=worklog_ff865d78-9266-4c2c-b7b1-3046346511f3)
- **Analyzers:** All passed (Amazon Q Scanner, AutoSDE, CodeApprovers, Coverlay, Dry Run Build, InclusiveTechScanner, Integration Tests, Security Code Scanner, Software Assurance)
- **Coverage:** Lines 86.5% (10493/12130), New Lines 85.71% (24/28), Branches 79.69% (3022/3792)

#### Review Comments Summary:
- **AutoSDE (automated):** Suggested fixing test mock setup order; noted missing parentheses on `assert_not_called`; suggested sanitizing error messages; noted unreachable code in error handling
- **dpradier:** Agreed with AutoSDE on test mock order (☝️); questioned usage of class for tests; confirmed `assert_not_called` fix needed
- **qbs:** Noted indentation issues; suggested moving sauron update out of exception handler for readability; commented "seems legit to implement" on early return pattern
- **gjm:** Requested moving `update_sauron` call to handler method to keep mutative actions in same place; suggested using `build_sauron_update_payload` function
- **sdeugoue (author):** Explained early return pattern choice; explained pytest class usage; acknowledged fixes; noted larger refactoring should be separate CR; described revision 4 changes

#### Commits in this CR:

##### Commit 6: cf452a7d0e7e9935a7823f1e4258e2633955a426
- **Date:** 2025-01-24T15:50:36Z (committed) / 2025-01-24T15:47:25Z (authored)
- **Repository:** GitFarm
- **Package:** TransductionLambda
- **Branch:** mainline
- **Message:** `update sauron when CR details are inaccessible`

##### Commit 7: dc230f6c80da42b6e8ca89a24bfd893bc93fc1ee
- **Date:** 2025-01-24T16:50:10Z (committed) / 2025-01-24T16:50:00Z (authored)
- **Repository:** GitFarm
- **Package:** TransductionLambda
- **Branch:** mainline
- **Message:** `call assert_not_called method on related items mock`

##### Commit 8: 5c09cc52b25a09711d8ca308b21bc5fee4b169cc
- **Date:** 2025-01-24T17:18:20Z (committed) / 2025-01-24T17:18:14Z (authored)
- **Repository:** GitFarm
- **Package:** TransductionLambda
- **Branch:** mainline
- **Message:** `use debug logging to display full errors`

##### Commit 9: d37a4d55292ad47044f441d7c547674eb22c3e77
- **Date:** 2025-01-27T14:32:49Z (committed) / 2025-01-27T14:32:41Z (authored)
- **Repository:** GitFarm
- **Package:** TransductionLambda
- **Branch:** mainline
- **Message:** `move update sauron to handler method and add custom exception for CR access denied`

#### Final Diff (all files changed across all revisions):
- **`src/transduction_lambda/exceptions.py`** — Added new `CRDetailsForbiddenAccessError` exception class for handling unauthorized CR access (403 errors from polymer client)
- **`src/transduction_lambda/handlers/workflows/cr_validation.py`** — Added ClientError import; added CRDetailsForbiddenAccessError import; added 403 error handling in `generate_fix_validation_results`; refactored `build_sauron_update_payload` to accept `cr_access_denied` parameter with conditional worklog body; moved update_sauron call to handler with try/except for CRDetailsForbiddenAccessError
- **`test/handlers/workflow/test_cr_validation.py`** — Added ClientError import; refactored tests into `TestCRValidationHandler` class; added new test `test_handler_updates_sauron_properly_when_access_to_cr_details_is_unauthorized` simulating 403 Forbidden scenario

---

## Linked Tickets

### transduction-1396 (D182828348) — [Transduction][Fix validation] Workflow silently failing for private packages

- **URL:** https://sim.amazon.com/issues/transduction-1396
- **Short ID:** D182828348
- **Title:** [Transduction][Fix validation] Workflow silently failing for private packages
- **Status:** Closed
- **Severity:** NONE
- **Category/Type/Item:** AWS / IT Security - OpRes / Issues
- **Assigned Group:** AWS Security OpRes
- **Description:**
  > Follow up https://t.corp.amazon.com/D182730711/communication#a8adfc27-a76b-4367-9c43-27700e86ffc8
  >
  > Fix validation workflow is silently failing when a CR contains a private package: https://code.amazon.com/packages/TransductionLambda/blobs/1a2f7a022552ae0d98320e3bbaffa69b27a95d91/--/src/transduction_lambda/handlers/workflows/cr_validation.py#L34
  >
  > We should update the worklog entry to give feedback to cloudsec. Polymer will return 403 in these cases.
- **Comments:**
  - AutoSIM: CR published notification with CR-173942186 details (2025-01-24)
  - hbevans: RICE scoring — Reach: All users of fix validation workflow (50+), Impact: 0.01 (token saving), C: 1 (cause known), E: 4 (error handling) (2024-12-05)
  - AutoSIM: Requested Impact value in custom fields (2024-11-29)
  - AutoSIM: No CTIs detected, moved to default opres CTI (2024-11-29)
- **Linked CR:** CR-173942186

---

## Timeline

| Date | Activity |
|------|----------|
| 2025-01-15 | BT101Sdeugoue package created by BuilderHub (initial content) |
| 2025-01-16 12:13 | Commit: Implement subtract function (BT101Sdeugoue) |
| 2025-01-16 12:26 | Commit: fix typo (BT101Sdeugoue); CR-172337417 created & shipped |
| 2025-01-16 14:46 | Commit: fix bug on pipeline integration testing (BT101Sdeugoue); CR-172357639 created & shipped |
| 2025-01-21 16:41 | source-swap bot creates BT102-sdeugoue-v1-IceCreamData and BT102-sdeugoue-v1-IceCreamCli packages |
| 2025-01-22 13:48 | Commit: update table print dependency (IceCreamData); CR-173501287 created (later canceled) |
| 2025-01-22 13:49 | Commit: update dependency (IceCreamCli) |
| 2025-01-22 13:56 | CR-173501395 created (combined both packages); shipped same day |
| 2025-01-24 15:50 | First commit for TransductionLambda CR-173942186 (production bugfix) |
| 2025-01-24 16:07 | CR-173942186 linked to SIM transduction-1396 |
| 2025-01-24–27 | Multiple revisions addressing review feedback (4 revisions total) |
| 2025-01-27 14:33 | Final revision (rev 4) of CR-173942186 submitted |
| 2025-02-03 | CR-173942186 shipped |

---

## Notes

- January 2025 was sdeugoue's first month at Amazon. The BT101 and BT102 commits are part of the standard Builder Tools onboarding training exercises.
- The TransductionLambda contribution (CR-173942186) represents the first real production code contribution, fixing a bug in the fix validation workflow where private packages caused silent failures.
- All CRs were reviewed and approved. The TransductionLambda CR went through 4 revisions incorporating feedback from team members (dpradier, qbs, gjm) before being shipped.
