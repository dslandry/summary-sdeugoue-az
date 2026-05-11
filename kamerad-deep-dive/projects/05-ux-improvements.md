# Project: Kamerad UX Improvements

## Overview
| | |
|---|---|
| **Timeline** | November 2025 – March 2026 |
| **Role** | Implementer |
| **Scope** | Frontend validation improvements and partition-aware UX |
| **Tickets** | OpRes-EMEA-119 |
| **CRs** | CR-256689172 |
| **Commits** | 3 (af6b590, 11452bf, 71c1b9e) |

---

## Goal

Improve the Kamerad frontend user experience by:
1. Preventing invalid configurations that would cause downstream failures
2. Making the UI partition-aware so users in restricted environments (EUSC) see only valid options
3. Reducing support burden from users creating misconfigured stacks

---

## What Was Done

### Role Validation (November 2025)
- **Problem**: Users could create roles without an association list, which would result in a role that couldn't be assigned to any stack — a confusing dead-end
- **Fix**: Added frontend validation to prevent role creation without at least one association list entry
- **Commit**: `af6b590` — "prevent role creation without association list"

### EUSC Instance Type Restrictions (February 2026)
- **Problem**: EUSC partition has limited EC2 instance types available. Users selecting unavailable types would get cryptic CloudFormation failures 20+ minutes later
- **Fix**: Added `aws-eusc` partition detection in the frontend that filters the instance type dropdown to only show types available in EUSC
- **Implementation**: Partition-aware configuration in the stack creation Wizard form, conditional rendering of instance options
- **Commits**: `11452bf` — "Add aws-eusc partition support with instance restrictions", `71c1b9e` — "remove unnecessary condition"
- **CR**: CR-256689172

### Quarry UI Link (part of OpRes-EMEA-119)
- Added contextual link to the Quarry/Basin UI for EUSC users to help them understand data availability in their partition

---

## Technical Challenges

1. **Partition detection**: The frontend needs to know which partition it's running in (determined from the API config endpoint) to apply the correct restrictions
2. **Maintaining a single codebase**: The same React app deploys to all 5 partitions — restrictions must be data-driven, not hardcoded branches
3. **User experience**: Restrictions should be informative (explain WHY an option isn't available) rather than just hiding options silently

---

## Impact & Results

- **Eliminated a class of user errors** — no more roles without associations, no more invalid instance types in EUSC
- **Reduced support tickets** — users no longer hit cryptic CloudFormation failures from invalid instance types
- **Faster time-to-stack** — users in EUSC get a working stack on first try instead of waiting 20 minutes for a failure
- **Better partition onboarding** — EUSC users see a tailored experience that matches their environment's capabilities

---

## Interview Talking Points

1. **User empathy**: Identified pain points from user errors and proactively fixed them at the UI layer
2. **Shift-left validation**: Catching errors at input time (seconds) vs. CloudFormation deployment time (20+ minutes)
3. **Multi-partition UX**: Designing a single frontend that adapts to different environments without code branching
