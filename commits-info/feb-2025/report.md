# Monthly Commit Report — February 2025

**Author:** Serge Deugoue (sdeugoue)  
**Email:** sdeugoue@amazon.fr  
**Period:** 2025-02-01 to 2025-02-28  
**Month of tenure:** 2 (joined January 2025)

---

## Summary

| Metric | Count |
|--------|-------|
| Total commits | 6 |
| Repositories | 2 (TransductionLambda, AWSSECKameradCDK) |
| Code Reviews | 3 |
| CRs Shipped | 2 |
| CRs Canceled | 1 |
| Linked SIM Tickets | 2 |

---

## Code Reviews

### CR-173942186 — [TransductionLambda] update sauron when CR details are inaccessible

| Field | Value |
|-------|-------|
| **CR ID** | CR-173942186 |
| **URL** | https://code.amazon.com/reviews/CR-173942186 |
| **Status** | SHIPPED |
| **Category** | bugfix |
| **Created** | 2025-01-27T14:32:59.000Z |
| **Last Updated** | 2025-02-03T10:14:19.000Z (shipped) |
| **Approved By** | dpradier, qbs |
| **Reviewers** | ayoubom, dpradier, gjm, qbs, yboufata, team:transduction |
| **Package** | TransductionLambda |
| **Branch** | mainline |
| **Workspace** | sdeugoue_Transduction |
| **Version Set** | Transduction/development |

#### Description

> **SIM Ticket:** https://sim.amazon.com/issues/transduction-1396
>
> **Notes:**
> - Update Sauron worklog when CR details are inaccessible due to packages being private
>
> **Testing:**
> - Added a unit test to verify that it works in the intended way
> - Deployed on alpha stack and added a private CR to the sauron and successfully saw the worklog entry updated

#### Author's Revision Notes (Revision 4)

> Changes in revision 4:
> - Added custom exception to handle polymer 403 error
> - moved update sauron to handler method
> - updated the `build_sauron_update_payload` method to handle payloads with cr details inaccessible

#### Comments Summary

1. **CoverlayWorker** (2025-01-27): Coverage report — ✅ PASSED. New line coverage 85.71% (>= 80%), Line coverage 86.5% (>= 50%).
2. **AutoSDE** (2025-01-27): Suggested reordering test mock setup and assertions to prevent flaky tests.
3. **dpradier** (2025-01-28): Replied "☝️" (agreeing with AutoSDE's suggestion).
4. **sdeugoue** (2025-01-27): Described revision 4 changes.

#### Analyzers

| Analyzer | Status |
|----------|--------|
| Amazon Q Scanner | ✅ Pass |
| AutoSDE - CR reviewer | ✅ Pass |
| CodeApprovers | ✅ Pass |
| Coverlay | ✅ Pass |
| Dry Run Build | ✅ Pass (build.amazon.com/7210326083) |
| InclusiveTechScanner | ✅ Pass |
| Integration Tests | ✅ Pass (skipped) |
| Security Code Scanner | ✅ Pass |
| Software Assurance | ✅ Pass |

#### Files Changed

1. **src/transduction_lambda/exceptions.py** — Added `CRDetailsForbiddenAccessError` exception class for handling unauthorized CR access (403 errors from polymer client)
2. **src/transduction_lambda/handlers/workflows/cr_validation.py** — Added ClientError handling for 403 responses, moved `update_sauron` call into handler method, added `cr_access_denied` parameter to `build_sauron_update_payload`
3. **test/handlers/workflow/test_cr_validation.py** — Refactored tests into `TestCRValidationHandler` class, added `test_handler_updates_sauron_properly_when_access_to_cr_details_is_unauthorized` test

#### Commits in this CR

| # | Hash | Date | Subject |
|---|------|------|---------|
| 1 | `cf452a7d0e7e9935a7823f1e4258e2633955a426` | 2025-01-24T15:47:25Z | update sauron when CR details are inaccessible |
| 2 | `dc230f6c80da42b6e8ca89a24bfd893bc93fc1ee` | 2025-01-24T16:50:00Z | call assert_not_called method on related items mock |
| 3 | `5c09cc52b25a09711d8ca308b21bc5fee4b169cc` | 2025-01-24T17:18:14Z | use debug logging to display full errors |
| 4 | `d37a4d55292ad47044f441d7c547674eb22c3e77` | 2025-01-27T14:32:41Z | move update sauron to handler method and add custom exception for CR access denied |

#### Merge Commit (on mainline, Feb 3)

| Hash | Date | Subject |
|------|------|---------|
| `5bd5256a7a82e2856ce87da63ff00f79dea579d4` | 2025-02-03T09:49:43Z | move update sauron to handler method and add custom exception for CR access denied |

---

### CR-177699051 — [AWSSECKameradCDK] replace DnsValidatedCertificate with Certificate in multiple stacks

| Field | Value |
|-------|-------|
| **CR ID** | CR-177699051 |
| **URL** | https://code.amazon.com/reviews/CR-177699051 |
| **Status** | SHIPPED |
| **Category** | infra |
| **Created** | 2025-02-12T12:43:05.000Z |
| **Last Updated** | 2025-02-18T15:07:43.000Z (shipped) |
| **Approved By** | jamclell |
| **Reviewers** | jamclell, suzue, team:amzn1.abacus.team.qhtvtdbfln2yhatfvtea |
| **Package** | AWSSECKameradCDK |
| **Branch** | update-certificate-creation → mainline |
| **Workspace** | sdeugoue_AWSSECKamerad |
| **Version Set** | AWSSECKamerad/live |

#### Description

> **Notes:**
> The `DnsValidatedCertificate` class has been deprecated on CDK and was replaced with `Certificate` instead.
> Certificates created with this method use a lambda with nodejs 14 runtime behind the hood which is not available anymore.
>
> **Testing:**
> I was able to deploy my stacks successfully:
> - Kamerad-sdeugoueService-dev
> - Kamerad-sdeugoueFrontend-dev
> - Kamerad-sdeugoueInfrastructure-dev

#### Comments Summary

No human comments on this CR.

#### Analyzers

| Analyzer | Status |
|----------|--------|
| Dry Run Build | ✅ Pass (build.amazon.com/7232688638) |
| InclusiveTechScanner | ✅ Pass |
| Integration Tests | ✅ Pass (skipped) |
| Security Code Scanner | ✅ Pass |
| Software Assurance | ✅ Pass |

#### Files Changed

1. **lib/stacks/frontend.ts** — Replaced `DnsValidatedCertificate` with `Certificate` + `CertificateValidation.fromDns()` for frontend certificate creation
2. **lib/stacks/infrastructure.ts** — Replaced `DnsValidatedCertificate` with `Certificate` + `CertificateValidation.fromDns()` for ALB certificate
3. **lib/stacks/service.ts** — Replaced `DnsValidatedCertificate` with `Certificate` + `CertificateValidation.fromDns()` for Midway domain certificate

#### Commits in this CR

| # | Hash | Date | Subject |
|---|------|------|---------|
| 1 | `25937ef7435c8ad036a7c9e6ead575deea666166` | 2025-02-12T12:26:32Z | replace DnsValidatedCertificate with Certificate in multiple stacks |

#### Commits on mainline

| Hash | Date | Subject | Branch |
|------|------|---------|--------|
| `1ec95b4baf5f9420691209846838367a24aab124` | 2025-02-12T12:26:32Z | replace DnsValidatedCertificate with Certificate in multiple stacks | update-certificate-creation |
| `25937ef7435c8ad036a7c9e6ead575deea666166` | 2025-02-12T12:43:05Z | replace DnsValidatedCertificate with Certificate in multiple stacks | mainline |

---

### CR-180469572 — [TransductionLambda] Add Epoxy engage client with replacement for glass API routes on epoxy ticketing

| Field | Value |
|-------|-------|
| **CR ID** | CR-180469572 |
| **URL** | https://code.amazon.com/reviews/CR-180469572 |
| **Status** | CANCELED |
| **Created** | 2025-02-27T13:20:33.000Z |
| **Last Updated** | 2025-02-27T13:43:15.000Z (canceled) |
| **Approved By** | (none) |
| **Reviewers** | ayoubom, dpradier, qbs, yboufata, team:transduction |
| **Package** | TransductionLambda |
| **Branch** | CRUX/CR-180469572/r1/mainline → mainline |
| **Workspace** | sdeugoue_Transduction |
| **Version Set** | Transduction/development |

#### Description

> **Issue:** [SIM Ticket](https://sim.amazon.com/issues/transduction-1360)
>
> We want to progressively move away Epoxy ticketing API, as it will be sunsetted in 2025.
> This CR starts the deprecation with removing the use of epoxy ticketing api routes that make use of glass API behind the scenes.
> Those are:
> - `/tt/ticket`
> - `tt/ctis`
>
> **Testing:**
> - Unit tests on functions that make use of the new epoxy engage client

#### Comments Summary

1. **CoverlayWorker** (2025-02-27): Coverage report — ✅ PASSED. New line coverage 100.0% (>= 80%), Line coverage 87.2% (>= 50%).
2. **qbs** (2025-02-27): "This diff does not reflect on what is currently on mainline. Could you rebase with mainline?" — This led to the CR being canceled and reworked.

#### Analyzers

| Analyzer | Status |
|----------|--------|
| Amazon Q Scanner | ✅ Pass |
| CodeApprovers | ✅ Pass |
| Coverlay | ✅ Pass |
| Dry Run Build | ✅ Pass (build.amazon.com/7254105667) |
| InclusiveTechScanner | ✅ Pass |
| Integration Tests | ✅ Pass (skipped) |
| Security Code Scanner | ✅ Pass |
| Software Assurance | ✅ Pass |

#### Files Changed

1. **src/transduction_lambda/handlers/epoxy.py** — Reverted EpoxyEngage usage back to EpoxyTicketing for `cut_tcorp_ticket` and `get_ctis_in_resolver_group`
2. **src/transduction_lambda/lib/epoxy_engage.py** — Major refactor: replaced raw `requests` + SigV4 auth with boto3 Session client for epoxy-engage service
3. **src/transduction_lambda/lib/workflows/cloudops_pred_automation/cloudops_pred_automation_lib.py** — Removed EpoxyEngage dependency, replaced with EpoxyTicketing
4. **src/transduction_lambda/lib/workflows/log_dive_helper/log_dive_utils.py** — Replaced EpoxyEngage with EpoxyTicketing for ticket creation
5. **test/handlers/test_epoxy_handler.py** — Updated mocks from EpoxyEngage to EpoxyTicketing
6. **test/lib/test_lib_epoxy_engage.py** — NEW FILE: Unit tests for the refactored EpoxyEngage class using boto3 client
7. **test/lib/workflow/cloudops_pred_automation/test_cloudops_pred_automation_lib.py** — Updated tests to remove EpoxyEngage references
8. **test/lib/workflow/log_dive_helper/test_log_dive_utils.py** — Updated test mocks from EpoxyEngage to EpoxyTicketing

#### Commits in this CR

| # | Hash | Date | Subject |
|---|------|------|---------|
| 1 | `772867a44355fb4dfc5f22eb812ea350308e9de7` | 2025-02-26T15:27:31Z | Add Epoxy engage client with replacement for glass API routes on epoxy ticketing |
| 2 | `28fd3856641b17f2d76d254d91408f5ed6689ae4` | 2025-02-26T18:00:34Z | use boto3 client instead of requests |
| 3 | `764972be40877e7dfde2690233dfc7c737d968e0` | 2025-02-27T13:19:42Z | Remove implementation changes using epoxy engage and add tests on epoxyEngage class |

#### Related Mainline Commits (Feb 26)

| Hash | Date | Subject | Branch |
|------|------|---------|--------|
| `4de43a3f7f0d8b1225c917b086995fdea073b7eb` | 2025-02-26T15:21:40Z | Add Epoxy engage client with replacement for glass API routes on epoxy ticketing | epoxy-ticketing-to-epoxy-engage-glass-api |
| `772867a44355fb4dfc5f22eb812ea350308e9de7` | 2025-02-26T15:27:36Z | Add Epoxy engage client with replacement for glass API routes on epoxy ticketing | mainline |
| `2b4246a37ef0cbc4b4385e2753fa1c3d003f1f21` | 2025-02-26T15:33:33Z | Revert "Add Epoxy engage client with replacement for glass API routes on epoxy ticketing" | mainline |

---

## All Commits (Chronological)

| # | Date | Hash | Repository | Branch | Message | Total Changes |
|---|------|------|------------|--------|---------|---------------|
| 1 | 2025-02-03T09:49:43Z | `5bd5256a7a82e2856ce87da63ff00f79dea579d4` | TransductionLambda | mainline | move update sauron to handler method and add custom exception for CR access denied | 203 |
| 2 | 2025-02-12T12:26:32Z | `1ec95b4baf5f9420691209846838367a24aab124` | AWSSECKameradCDK | update-certificate-creation | replace DnsValidatedCertificate with Certificate in multiple stacks | 25 |
| 3 | 2025-02-12T12:43:05Z | `25937ef7435c8ad036a7c9e6ead575deea666166` | AWSSECKameradCDK | mainline | replace DnsValidatedCertificate with Certificate in multiple stacks | 25 |
| 4 | 2025-02-26T15:21:40Z | `4de43a3f7f0d8b1225c917b086995fdea073b7eb` | TransductionLambda | epoxy-ticketing-to-epoxy-engage-glass-api | Add Epoxy engage client with replacement for glass API routes on epoxy ticketing | 246 |
| 5 | 2025-02-26T15:27:36Z | `772867a44355fb4dfc5f22eb812ea350308e9de7` | TransductionLambda | mainline | Add Epoxy engage client with replacement for glass API routes on epoxy ticketing | 246 |
| 6 | 2025-02-26T15:33:33Z | `2b4246a37ef0cbc4b4385e2753fa1c3d003f1f21` | TransductionLambda | mainline | Revert "Add Epoxy engage client with replacement for glass API routes on epoxy ticketing" | 246 |

---

## Linked SIM Tickets

### transduction-1396 — [Transduction][Fix validation] Workflow silently failing for private packages

| Field | Value |
|-------|-------|
| **ID** | D182828348 (transduction-1396) |
| **URL** | https://sim.amazon.com/issues/transduction-1396 |
| **Title** | [Transduction][Fix validation] Workflow silently failing for private packages |
| **Status** | Closed |
| **Severity** | NONE |
| **Assigned Group** | AWS Security OpRes |
| **CTI** | AWS / IT Security - OpRes / Issues |
| **Linked CR** | CR-173942186 |

#### Description

> Follow up https://t.corp.amazon.com/D182730711/communication#a8adfc27-a76b-4367-9c43-27700e86ffc8
>
> Fix validation workflow is silently failing when a CR contains a private package: https://code.amazon.com/packages/TransductionLambda/blobs/1a2f7a022552ae0d98320e3bbaffa69b27a95d91/--/src/transduction_lambda/handlers/workflows/cr_validation.py#L34
>
> We should update the worklog entry to give feedback to cloudsec. Polymer will return 403 in these cases.

#### Comments

1. **AutoSIM** (2024-11-29): No CTIs detected, moving the ticket to the default opres CTI.
2. **AutoSIM** (2024-11-29): Requested RICE prioritization data (Impact value).
3. **hbevans** (2024-12-05): "Reach: All users of fix validation workflow.. 50+? Impact: 0.01 (token saving) C: 1 (cause known) E: 4, sounds like error handling"
4. **AutoSIM** (2025-01-24): CR published for this issue: CR-173942186

---

### transduction-1360 — [Transduction][Maintenance] Migrate from EpoxyTicketing to EpoxyEngage - Migrate call to EpoxyTicketing

| Field | Value |
|-------|-------|
| **ID** | D175265518 (transduction-1360) |
| **URL** | https://sim.amazon.com/issues/transduction-1360 |
| **Title** | [Transduction][Maintenance] Migrate from EpoxyTicketing to EpoxyEngage - Migrate call to EpoxyTicketing |
| **Status** | Closed |
| **Severity** | NONE |
| **Assigned Group** | AWS Security OpRes |
| **CTI** | AWS / IT Security - OpRes / Issues |
| **Linked CRs** | CR-180469572 (canceled, Feb 2025), CR-180668414, CR-181859554, CR-184458845, CR-184902220, CR-187664742 |

#### Description

> [Transduction][Maintenance] Migrate from EpoxyTicketing to EpoxyEngage - Migrate call to EpoxyTicketing
>
> Migrate all EpoxyTicketing calls [identified](https://sim.amazon.com/issues/transduction-1359) to EpoxyEngage

#### Key Comments (relevant to Feb 2025)

1. **rgn** (2025-02-17): "Hello @hbevans, Any update on this ticket? The ECD was mentioned as end of December 2024."
2. **qbs** (2025-02-18): "We will do it in the next couple of weeks"
3. **sdeugoue** (2025-02-26): Identified the API routes on epoxy ticketing that use Glass API behind the scenes (routes starting with `/tt`): `cut_tcorp_ticket` and `get_ctis_in_resolver_group`
4. **AutoSIM** (2025-02-26): CR-180469572 published for this issue
5. **AutoSIM** (2025-02-27): CR-180668414 published for this issue

---

## Work Themes

### 1. TransductionLambda — Fix Validation Workflow (CR-173942186)
- **Problem:** The fix validation workflow was silently failing when processing CRs containing private packages. Polymer returns 403 when trying to access private package CR details.
- **Solution:** Added a custom `CRDetailsForbiddenAccessError` exception, moved the `update_sauron` call into the handler method, and added graceful handling that updates the Sauron worklog with an informative message when CR access is denied.
- **Impact:** ~50+ users of the fix validation workflow now get proper feedback instead of silent failures.

### 2. AWSSECKameradCDK — Certificate Deprecation Fix (CR-177699051)
- **Problem:** `DnsValidatedCertificate` was deprecated in CDK and used a Lambda with Node.js 14 runtime (no longer available).
- **Solution:** Replaced all instances with the new `Certificate` class using `CertificateValidation.fromDns()` across frontend, infrastructure, and service stacks.
- **Impact:** Infrastructure stacks can now be deployed without relying on deprecated constructs.

### 3. TransductionLambda — Epoxy Ticketing Migration (CR-180469572)
- **Problem:** Epoxy Ticketing API is being sunsetted in 2025. Need to migrate to Epoxy Engage.
- **Solution (in progress):** Refactored `EpoxyEngage` class to use boto3 client instead of raw requests + SigV4. Started replacing EpoxyTicketing calls with EpoxyEngage. CR was canceled due to needing a rebase; work continued in subsequent CRs (March 2025+).
- **Status:** Initial CR canceled after reviewer feedback about stale diff; work continued in later months.

---

## Pipeline Tracking

| Commit | Pipeline Track URL |
|--------|-------------------|
| `5bd5256a7a82e2856ce87da63ff00f79dea579d4` | https://pipelines.amazon.dev/changes/PKG/TransductionLambda/mainline/GitFarm:5bd5256a7a82e2856ce87da63ff00f79dea579d4 |
| `1ec95b4baf5f9420691209846838367a24aab124` | https://pipelines.amazon.dev/changes/PKG/AWSSECKameradCDK/update-certificate-creation/GitFarm:1ec95b4baf5f9420691209846838367a24aab124 |
| `25937ef7435c8ad036a7c9e6ead575deea666166` | https://pipelines.amazon.dev/changes/PKG/AWSSECKameradCDK/mainline/GitFarm:25937ef7435c8ad036a7c9e6ead575deea666166 |
| `4de43a3f7f0d8b1225c917b086995fdea073b7eb` | https://pipelines.amazon.dev/changes/PKG/TransductionLambda/epoxy-ticketing-to-epoxy-engage-glass-api/GitFarm:4de43a3f7f0d8b1225c917b086995fdea073b7eb |
| `772867a44355fb4dfc5f22eb812ea350308e9de7` | https://pipelines.amazon.dev/changes/PKG/TransductionLambda/mainline/GitFarm:772867a44355fb4dfc5f22eb812ea350308e9de7 |
| `2b4246a37ef0cbc4b4385e2753fa1c3d003f1f21` | https://pipelines.amazon.dev/changes/PKG/TransductionLambda/mainline/GitFarm:2b4246a37ef0cbc4b4385e2753fa1c3d003f1f21 |

---

*Report generated on 2026-05-06*
