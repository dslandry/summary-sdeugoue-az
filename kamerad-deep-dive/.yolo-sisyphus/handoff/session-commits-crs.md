# Kamerad-Related Commits & CRs from Session 5622f7a7

**Source:** `/home/sdeugoue/.omkc/sessions/5622f7a7.json`
**Extracted:** 2026-05-11

---

## Summary

The session covers commits by sdeugoue from Jan 2025 – May 2026. Kamerad-related work appears in:
- **June 2025** — ESC experiment CN deployment (AWSSECKameradCDK, AWSSECKameradAccountsCDK)
- **February 2026** — Pydantic upgrade & ESC partition support (AWSSECKameradLambda, AWSSECKameradFrontend)

**Kamerad Packages Touched:**
- AWSSECKameradCDK
- AWSSECKameradAccountsCDK
- AWSSECKameradLambda
- AWSSECKameradFrontend

**Linked Ticket:** Kamerad-131 (ESC Experiment CN Deployment)

---

## June 2025 — Kamerad ESC Migration Preparation

### CR-203264473 — [AWSSECKameradAccountsCDK] create new cn isengard accounts
- **CR URL:** https://code.amazon.com/reviews/CR-203264473
- **Status:** SHIPPED
- **Created:** 2025-06-19T16:24:55Z
- **Shipped:** 2025-06-19T17:29:00Z
- **Approved by:** jamclell
- **Category:** infra
- **Description:** In preparation for ESC build. New prod and beta accounts are created in china partition to test building from scratch. These accounts will be deleted after the experiment is completed since Kamerad is already running on `aws-cn`.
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
- **Description:** Previous CR deployment failed due to the account name being too long. This CR reduces the length of the suffix to mitigate that.
- **Commit:** `d048c21fee16f1d6bc928c004738508d070e8dab`
- **Date:** 2025-06-19T20:21:16Z
- **Branch:** mainline
- **Package:** AWSSECKameradAccountsCDK
- **Total Changes:** 4
- **Files Changed:**
  - `lib/config/stages.ts` (changed `"esc-experiment"` → `"-esc-exp"`)
- **Linked Ticket:** Kamerad-131

---

### CR-204281413 — [AWSSECKameradCDK] deploy kamerad to cn accounts for deployment test on new partition
- **CR URL:** https://code.amazon.com/reviews/CR-204281413
- **Status:** SHIPPED
- **Created:** 2025-06-24T15:18:52Z
- **Shipped:** 2025-06-24T17:58:11Z
- **Approved by:** maevels
- **Category:** infra
- **Description:** This CR implements the changes to deploy Kamerad to the newly created accounts from CR-203264473. The subdomains for these deployments are `kamerad-beta-esc-exp` and `kamerad-esc-exp` respectively for beta and prod. This is a test deployment in preparation for ESC migration, as all the dependencies are not yet ready.
- **Commit:** `31bbca0f7453eada8ea4552a5d64bf9208b5b49d`
- **Date:** 2025-06-24T15:18:52Z
- **Branch:** mainline
- **Package:** AWSSECKameradCDK
- **Total Changes:** 94
- **Files Changed:**
  - `lib/config/stages.ts` (added `beta-china-esc-exp` and `prod-china-esc-exp` stage configurations with full DNS, auth, OpenSearch, and Midway settings)
- **Linked Ticket:** Kamerad-131

---

## February 2026 — Kamerad Pydantic Upgrade & ESC Partition Support

### CR-253788310 — [AWSSECKameradLambda] Update Python-pydantic to 2.x for FastAPI compatibility
- **CR URL:** https://code.amazon.com/reviews/CR-253788310
- **Status:** SHIPPED
- **Shipped:** 2026-02-13T06:14:00 PST
- **Approved by:** ayoubom, qri
- **Package:** AWSSECKameradLambda
- **Commit:** `16bb5a48ade62f45681683e4a8745ecc75cbed14`
- **Date:** 2026-02-13T13:27:02Z
- **Branch:** mainline
- **Total Changes:** 2
- **Commit Message:** "Update Python-pydantic to 2.x for FastAPI compatibility"
- **Linked Tickets:** None

---

### CR-256689172 — [AWSSECKameradFrontend] Add instance type restrictions on ESC partition
- **CR URL:** https://code.amazon.com/reviews/CR-256689172
- **Status:** SHIPPED
- **Shipped:** 2026-03-02T02:11:29 PST (commits in Feb 2026)
- **Approved by:** tgt
- **Package:** AWSSECKameradFrontend
- **Commits:**
  - `11452bf36f6aa4e8c00549233534225b49f96f01` (2026-02-26T17:08:48Z) — "Add aws-eusc partition support with instance restrictions" — 92 changes
  - `71c1b9ed975558a56fb5c887d46665144f962144` (2026-02-27T11:57:20Z) — "remove unecessary condition" — 2 changes
- **Branch:** mainline
- **Total Changes:** 94
- **Linked Tickets:** None

---

## Linked Ticket Details

### Kamerad-131 — ESC Experiment CN Deployment
- **ID:** Kamerad-131
- **Source:** https://sim.amazon.com/issues/Kamerad-131
- **Context:** Preparation for ESC (Enterprise Security Cloud) migration. New beta and prod accounts created in China partition (`aws-cn`) for testing Kamerad deployment from scratch.
- **Related CRs:** CR-203264473, CR-203323159, CR-204281413
- **Time Period:** June 19–24, 2025

---

## Chronological Summary Table

| Date | CR ID | Package | Description | Ticket |
|------|-------|---------|-------------|--------|
| 2025-06-19 | CR-203264473 | AWSSECKameradAccountsCDK | Create new CN Isengard accounts for ESC experiment | Kamerad-131 |
| 2025-06-19 | CR-203323159 | AWSSECKameradAccountsCDK | Reduce suffix name length on test CN accounts | Kamerad-131 |
| 2025-06-24 | CR-204281413 | AWSSECKameradCDK | Deploy Kamerad to CN accounts for ESC test | Kamerad-131 |
| 2026-02-13 | CR-253788310 | AWSSECKameradLambda | Update Python-pydantic to 2.x for FastAPI | — |
| 2026-02-26 | CR-256689172 | AWSSECKameradFrontend | Add ESC partition instance type restrictions | — |

---

## Statistics
- **Total Kamerad CRs:** 5
- **Total Kamerad Commits:** 6
- **Kamerad Packages:** 4 (AWSSECKameradAccountsCDK, AWSSECKameradCDK, AWSSECKameradLambda, AWSSECKameradFrontend)
- **Linked Tickets:** 1 (Kamerad-131)
- **Reviewers/Approvers:** jamclell, maevels, ayoubom, qri, tgt
- **Time Span:** June 2025 – February 2026
