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
