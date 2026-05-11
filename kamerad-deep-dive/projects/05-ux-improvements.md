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

## Tradeoffs & Alternatives Considered

**Decision**: Filter instance types in the frontend (client-side) vs. backend API validation  
**Alternative**: Backend rejects invalid instance types with a descriptive error; frontend shows all options  
**Reasoning**: Frontend filtering gives instant feedback (no API round-trip). Users see only valid options — impossible to select a wrong one. Backend validation would still allow users to fill out the entire form before learning their choice is invalid  
**Accepted downside**: Frontend config can drift from actual partition availability if not updated. No backend enforcement as defense-in-depth (a determined API caller could still submit invalid types). Mitigated by CloudFormation ultimately rejecting invalid types

---

**Decision**: Data-driven restrictions (static config object per partition) vs. fetching availability from AWS APIs at runtime  
**Alternative**: Call EC2 DescribeInstanceTypeOfferings at page load to get real-time availability  
**Reasoning**: API call adds latency to page load, requires additional IAM permissions, and the available instance types in a partition change extremely rarely (quarterly at most). Static config is simpler and faster  
**Accepted downside**: Manual update needed when new instance types become available in EUSC. Acceptable because partition instance type additions are announced and infrequent

---

**Decision**: Hide unavailable instance types entirely vs. showing them disabled with an explanation  
**Alternative**: Show all types but grey out unavailable ones with tooltip "Not available in EUSC"  
**Reasoning**: Showing disabled options clutters the UI and creates confusion ("why can't I use this?"). Hiding keeps the form clean and focused on actionable choices  
**Accepted downside**: Users don't learn what's unavailable — they might not realize EUSC has restrictions at all. Mitigated by adding a partition info banner explaining the environment's constraints

---

## Interview Talking Points

1. **User empathy**: Identified pain points from user errors and proactively fixed them at the UI layer
2. **Shift-left validation**: Catching errors at input time (seconds) vs. CloudFormation deployment time (20+ minutes)
3. **Multi-partition UX**: Designing a single frontend that adapts to different environments without code branching
