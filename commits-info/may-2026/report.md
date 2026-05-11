# Monthly Commit Report — May 2026 (sdeugoue)

**Period:** 2026-05-01 to 2026-05-06 (partial month, in progress)  
**Author:** Serge Deugoue (sdeugoue)  
**Generated:** 2026-05-06T21:57 UTC

---

## Summary

| Metric | Count |
|--------|-------|
| Total Commits | 1 |
| Code Reviews Created | 1 |
| Linked Tickets | 1 |

---

## Commit #1

### Commit Details

| Field | Value |
|-------|-------|
| **Hash** | `f133e053b521c3f500f1e14e9a011aa8b1f2949a` |
| **Parent** | `92205bf34184ecc15ca672247e13d579a367cca5` |
| **Author** | Serge Deugoue <sdeugoue@amazon.fr> |
| **Author Date** | 2026-05-06T13:58:21.000Z |
| **Committer** | Serge Deugoue <sdeugoue@amazon.fr> |
| **Committer Date** | 2026-05-06T13:59:09.000Z |
| **Repository** | TransductionLambda |
| **Branch** | mainline |
| **Version Set** | TransductionWorkflows/development (revision 6453287289) |

### Full Commit Message

```
fix(maps): Add PRE_DRAFT to MapsState enum for Sauron integration

cr: https://code.amazon.com/reviews/CR-272531561
```

### Files Changed

| File | Change |
|------|--------|
| `src/transduction_lambda/models/maps.py` | Added `PRE_DRAFT = "preDraft"` to `MapsState` enum |

### Diff

```diff
--- src/transduction_lambda/models/maps.py
+++ src/transduction_lambda/models/maps.py
@@ -34,6 +34,7 @@
 
 
 class MapsState(Enum):
+    PRE_DRAFT = "preDraft"
     DRAFT = "draft"
     APPROVED = "approved"
     DISCARDED = "discarded"
```

---

## Code Review: CR-272531561

| Field | Value |
|-------|-------|
| **CR ID** | CR-272531561 |
| **URL** | https://code.amazon.com/reviews/CR-272531561 |
| **Title** | Add preDraft to MapsState enum for MAPS Sauron integration |
| **Author** | sdeugoue (Serge Deugoue) |
| **Status** | OPEN |
| **Category** | bugfix |
| **Created** | 2026-05-06T13:59:09.000Z |
| **Last Updated** | 2026-05-06T14:07:04.000Z |
| **Package** | TransductionLambda |
| **Workspace** | sdeugoue_Transduction |
| **Workspace Path** | /local/home/sdeugoue/workplace/Transduction |

### CR Description

> ## Issue
>
> https://t.corp.amazon.com/V2188215578
>
> ## Problem
>
> The MAPS Sauron integration creates messages with a new 'preDraft' state. Our MapsState Pydantic enum doesn't include this value, causing ValidationError on ingest_maps tasks (tasks.py:327 and tasks.py:332). 8 messages stuck in prod-cloudsec-workflow-default-dlq.
>
> ## Fix
>
> Add PRE_DRAFT = 'preDraft' to the MapsState enum.
>
> ## Testing
>
> brazil-build passes. No type errors on the modified file.

### Reviewers & Approval Status

| Reviewer | Type | Required | Granted | Status |
|----------|------|----------|---------|--------|
| ayoubom | USER | 0 | 1 (approved) | ✅ Approved |
| amzn1.abacus.team.rqbiuq7xsnxmso3emukq (transduction) | TEAM | 1 | 1 (ayoubom) | ✅ Requirements met |
| amzn1.abacus.team.ckiqaqox5dykypwavvmq | TEAM | 1 | 0 | ❌ Pending approval |

### Analyzers

| Analyzer | Status | Message |
|----------|--------|---------|
| Amazon Q Scanner | ✅ Pass | Analysis complete |
| AutoSDE - CR reviewer | ✅ Pass | No critical issues detected |
| Change Guardian | ✅ Pass | Skipped (no infra-as-code artifacts) |
| CodeApprovers | ✅ Pass | Added approvers successfully |
| Coverlay | ✅ Pass | All packages passed coverage check |
| Dry Run Build | ✅ Pass | 2 builds passed (Transduction/development, TransductionWorkflows/development) |
| InclusiveTechScanner | ✅ Pass | 0 issues identified |
| Security Code Scanner | ✅ Pass | All static analysis scans passed |
| Software Assurance | ✅ Pass | No SAS Risks Identified |

### Coverage Metrics

| Metric | Value |
|--------|-------|
| Line Coverage | 91.09% (50874/55847) |
| New Line Coverage | 100.0% (1/1) |
| Branch Coverage | 81.97% (10632/12970) |

### Dry Run Builds

| Build | Version Set | Status | Link |
|-------|-------------|--------|------|
| Transduction/development | autobuild | ✅ Pass | https://build.amazon.com/7823762620 |
| TransductionWorkflows/development | autobuild + workspace | ✅ Pass | https://build.amazon.com/7823762729 |

### Comments Summary

1. **CoverlayWorker** (2026-05-06T14:13:01Z) — Automated coverage report: All CRUX rules passed. New line coverage 100%, overall line coverage 91.09%.

### Auto-Merge Configuration

| Package | Merge Strategy | Merge Actor |
|---------|---------------|-------------|
| TransductionLambda | DEFAULT_MERGE | ayoubom |

---

## Linked Ticket: V2188215578

| Field | Value |
|-------|-------|
| **Ticket ID** | V2188215578 |
| **URL** | https://t.corp.amazon.com/V2188215578 |
| **Title** | [Transduction][PROD][us-east-1][Failure] Task ingest_maps failed |
| **Severity** | SEV-2 |
| **Status** | Pending |
| **Pending Reason** | Pending Research |
| **Assigned Group** | aws-opres-emea-sde |
| **Category/Type/Item** | AWS / IT Security - OpRes / Transduction |
| **Is Secure** | Yes |

### Ticket Description

Task `ingest_maps` with id `ddb081a6-7f5b-4384-b0e5-f965a968ccea` failed with exception:

```
GetMessageResponseContent._from_openapi_data() missing 1 required positional argument: 'dates'
```

**Related Resource:**
- Resource ID: `69eb9a45363cf3ca35da84e9`
- Resource Type: `maps`
- Direct Link: https://aws-secops-maps.corp.amazon.co/69eb9a45363cf3ca35da84e9

**Workflow:** N/A  
**Task name:** ingest_maps  
**Retry limit:** 3  
**Exception Type:** builtins.TypeError  
**Approximate failure time:** 2026-04-24T16:28:57.231718+00:00  
**Tenant:** cloudsec  
**Stage:** PROD  

### Ticket Conversation Thread (chronological)

#### 1. cgx (2026-04-27T07:38:24Z)
> 4 messages in the cloudsec tenant default DLQ

#### 2. cgx (2026-04-27T11:14:21Z)
> **Analysis: 4 Failed ingest_maps Tasks (cloudsec tenant, PROD)**
>
> All 4 are DLQ messages from the ingest_maps workflow, all exhausted 3 retries. Two distinct root causes:
>
> **Failure 1: Maps API Schema Mismatch (3 messages)**
> - IDs: 7ff87c89, ddb081a6, ccd301e1
> - Same eventTargetId: 69eb9a45363cf3ca35da84e9
> - Exception: `TypeError: GetMessageResponseContent._from_openapi_data() missing 1 required positional argument: 'dates'`
> - Root cause: Maps API added a new required `dates` field; deployed maps_client package is stale.
> - Fix: Bump maps_client dependency.
>
> **Failure 2: Maps API Rate Limiting (1 message)**
> - ID: 9cdb6f78
> - Exception: `HTTP 429 Too Many Requests on search_audit_trail`
> - Root cause: Transient rate-limit from Maps API.
> - Fix: DLQ replay; optionally add backoff.

#### 3. cgx (2026-04-28T15:51:57Z)
> Reached out to kirkpart@ (secdevops oncall) to understand if this behavior is expected.

#### 4. cgx (2026-04-28T16:16:46Z)
> Jack confirmed this is a bug on their side. They added a Sauron integration that creates pre draft messages. This route does not set dates on input, and their read route was not filling the object if it was not present on the item. They will be updating it now to respond with an empty object if dates are not set.

#### 5. sdeugoue (2026-05-05T14:10:10Z)
> Reached out to the secdevops oncall @msaphire

#### 6. kirkpart (2026-05-05T16:30:31Z)
> The fix has been released to prod and is working as expected. `dates` are now returned on each MAPS message. New response for the problematic message confirmed working with empty `dates` object.

#### 7. sdeugoue (2026-05-06T13:44:45Z)
> Redrove the DLQ (prod-cloudsec-workflow-default-dlq). 1 message processed successfully, 8 returned to DLQ with a NEW error (different from the original `dates` TypeError which is now resolved).
>
> **New Error:**
> ```
> pydantic_core._pydantic_core.ValidationError: 1 validation error for MapsMessage
> state
>   Input should be 'draft', 'approved', 'discarded', 'pendingApproval', 'pendingRequesterChanges', 'delivered' or 'pendingRequesterAction' [type=enum, input_value='preDraft', input_type=str]
> ```
>
> The MAPS Sauron integration creates messages with a new `preDraft` state that our Pydantic models don't recognize. Error occurs at tasks.py:327 and tasks.py:332.
>
> Affected MAPS message IDs: `69f8e3a7dbc72c0ca6e2f0a4`, `69f2255475a8d4c91175073b`, `69eb9a45363cf3ca35da84e9`
>
> **Resolution:** This is a Transduction-side fix — need to add `preDraft` to the state enum.

#### 8. AutoSIM (2026-05-06T14:06:08Z)
> CR published for this issue: [CR-272531561](https://code.amazon.com/reviews/CR-272531561)

### Sauron Action Items Linked

17 Sauron action items are linked to this ticket (all from `us-east-1` region, account `140023396519`).

---

## Notes

- **No shipped CRs** by sdeugoue were found in the May 1–6 period.
- **No canceled CRs** by sdeugoue were found in the May 1–6 period.
- **No pending CRs** by sdeugoue were found in the May 1–6 period (beyond CR-272531561 which is OPEN).
- The ASCI changes API returned empty results for this date range, likely because the commit has not yet been merged to mainline (CR is still OPEN as of report generation).
- CR-272531561 has auto-merge configured and is awaiting one remaining team approval (amzn1.abacus.team.ckiqaqox5dykypwavvmq).

---

*End of report.*
