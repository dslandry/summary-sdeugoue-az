# Epoxy Engage API Migration

## Overview
- Duration: February – April 2025 (3 months)
- Role: Primary implementer (early tenure project)
- Scope: ~8 commits in TransductionLambda

## Goal
Migrate all Transduction workflows from the deprecated Epoxy Ticketing (Glass) API to the new Epoxy Engage client before the API sunset deadline, ensuring zero disruption to automated ticket creation workflows.

## Problem Statement
Transduction's automated workflows create tickets in various systems (T-Corp, CloudOps) using the Epoxy Ticketing API (Glass). This API was being deprecated with a hard sunset date. Multiple workflows depended on it:
- Wrong Team Automation workflow
- CloudOps Pred Automation workflow
- Log Dive Automation workflow
- Create T-Corp Ticket Lambda

Failure to migrate would break automated ticket creation for security incident response.

## What Was Done
- Implemented the Epoxy Engage client as a drop-in replacement for Glass API routes
- Designed fallback mechanism for safe production rollout (could revert to Glass if issues)
- Migrated Wrong Team Automation workflow to use Epoxy Engage
- Migrated CloudOps Pred Automation and Log Dive Automation workflows
- Cleaned up error handling in Create T-Corp Ticket Lambda
- Removed deprecated get_cti calls from resolver group handler
- Handled a revert-and-reapply cycle when initial deployment had issues

## Technical Decisions
- **Drop-in replacement pattern**: New client exposed same interface as old one, minimizing workflow changes
- **Fallback mechanism**: Feature flag to switch between Glass and Engage during rollout
- **Workflow-by-workflow migration**: Each workflow migrated independently to isolate blast radius

## Impact/Results
- Zero customer-facing incidents during migration
- All ticket creation workflows migrated before API sunset deadline
- Removed technical debt (deprecated API dependency)
- Established pattern for future API migrations on the team
- First significant production contribution during onboarding period

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- This was an early-tenure project demonstrating ability to ship production changes independently

---

## Technical Tradeoffs & Decisions

### 1. Drop-In Replacement vs Clean Rewrite
- **Chose:** New Epoxy Engage client exposing the same interface as the old Glass client
- **Over:** Rewriting all calling code to use Engage's native API directly
- **Why:** Minimized blast radius — workflow code didn't need to change, only the client implementation. Faster migration with lower risk.
- **Tradeoff:** Engage's API has capabilities (async operations, richer metadata) that the Glass-compatible interface doesn't expose. Technical debt: eventually the interface should be updated to leverage Engage-native features.

### 2. Feature Flag Fallback vs Hard Cutover
- **Chose:** Feature flag to switch between Glass and Engage during rollout
- **Over:** Remove Glass code immediately after Engage deployment
- **Why:** If Engage had issues in production, could instantly revert to Glass without a code deployment. Safety net during API sunset transition.
- **Tradeoff:** Maintained two code paths temporarily, increasing complexity. Removed after 2 weeks of stable Engage operation.

### 3. Workflow-by-Workflow Migration vs Batch
- **Chose:** Migrate each workflow independently (wrong_team → cloudops_pred → log_dive)
- **Over:** Single PR migrating all workflows at once
- **Why:** Each workflow has different ticket creation patterns and error handling. Isolating migrations means a bug in one doesn't block others.
- **Tradeoff:** 3 separate CRs and deployments instead of 1. More pipeline cycles but lower risk per deployment.

### 4. Revert-and-Reapply Pattern
- **Chose:** Reverted initial deployment, fixed issues, then reapplied
- **Over:** Hotfix on top of broken deployment
- **Why:** Initial deployment had issues that were easier to fix from a clean state. Revert restored service immediately while fix was developed properly.
- **Tradeoff:** Brief period where Glass API was used again (already deprecated but still functional). Demonstrated disciplined incident response over rushing a fix.