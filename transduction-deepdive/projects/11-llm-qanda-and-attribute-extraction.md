# LLM Q&A & Attribute Extraction Workflows

## Overview
- Duration: June 2025 – March 2026 (10 months)
- Role: Primary implementer
- Scope: ~20 commits across Lambda, CDK, SauronLlmAttributesConfiguration, and Tests

## Goal
Build and migrate LLM-powered workflows that extract structured attributes from unstructured security incident text and answer analyst questions about incidents, enabling automated decision-making and compliance reporting.

## Problem Statement
Security incidents contain critical information buried in unstructured text (comments, descriptions, attachments). Analysts needed to manually read through incidents to determine:
- Is this FedRAMP-relevant? Which services are impacted?
- Does this require NIS2 notification? What's the cross-border impact?
- What's the ontology classification?
- What are the action items?

This manual extraction was slow, inconsistent, and didn't scale across 25 teams.

## What Was Done

### LLM Attribute Extraction (Jun 2025)
- Implemented timestamp handling for date-type attributes
- Built validation for custom attributes (only write if format is valid)
- Handled attributes without actions gracefully
- Configured log_dive_exists as a Sauron team attribute
- Fixed type issues on custom attributes in SauronLlmAttributesConfiguration

### Q&A Workflow (Aug 2025 – Mar 2026)
- Parsed boolean attributes from Q&A responses before updating Sauron
- Used optional sauron action items fetcher on question sections
- Enabled round-robin Bedrock scheduling on Q&A workflow
- Migrated Q&A to V2 infrastructure with deduplication
- Fixed N/A value override bug (Q&A responses overwriting valid data)
- Filtered only custom thread messages created on new infra (migration fix)
- Handled revert-and-reapply cycle during migration
- Added QAndADDBReadOnlyRole for CloudSec prod access (CDK)
- Restricted role to AWS partition only (security)

### LLM Comments Triggers (Feb 2026)
- Implemented triggering LLM workflows on Sauron comments and action item updates
- Added employee filter to prevent bot-triggered loops
- Refactored inline filtering logic for maintainability

## Technical Decisions
- **Typed attribute validation**: Only write to Sauron if LLM output matches expected type (prevents data corruption)
- **Round-robin for Q&A**: High-volume workflow benefits from multi-account Bedrock distribution
- **Employee filter on comments**: Prevents infinite loops (bot comment → triggers workflow → bot comment)
- **Partition-restricted IAM roles**: Security best practice for cross-account access

## Impact/Results
- Automated extraction of structured attributes from thousands of incidents daily
- FedRAMP, NIS2, and ontology classification happens automatically (previously manual)
- Q&A workflow enables analysts to ask natural language questions about incidents
- Consistent attribute extraction across all 25 tenant teams
- Compliance reporting automated (FedRAMP materiality, NIS2 notification requirements)
- Foundation for downstream automation (auto-triage, auto-routing based on extracted attributes)

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- SauronLlmAttributesConfiguration: Shared config package used by multiple teams

---

## Technical Tradeoffs & Decisions

### 1. Typed Validation Before Sauron Write vs Write-Then-Validate
- **Chose:** Validate LLM output matches expected type BEFORE writing to Sauron
- **Over:** Write to Sauron and let Sauron's own validation reject bad data
- **Why:** Sauron's validation errors are opaque and hard to debug. Pre-validation gives clear error messages and prevents partial writes (some attributes written, others rejected).
- **Tradeoff:** Additional validation logic to maintain per attribute type (bool, string, list, date, timestamp, int, url, choices). Must keep in sync with Sauron's actual type system.

### 2. Round-Robin Bedrock for Q&A vs Dedicated Account
- **Chose:** Share the round-robin Bedrock scheduling with all LLM workflows
- **Over:** Dedicated Bedrock account for Q&A (guaranteed capacity)
- **Why:** Q&A is high-volume but not latency-critical (analysts can wait seconds). Sharing accounts maximizes overall throughput across all LLM workflows.
- **Tradeoff:** Q&A competes with LLM summary for Bedrock capacity during bursts. Mitigated by fair queues ensuring Q&A tasks aren't starved.

### 3. Employee Filter on Comment Triggers vs Bot Detection
- **Chose:** Filter by `user_type == employee` before triggering LLM on comments
- **Over:** Detecting bot comments by username pattern or content analysis
- **Why:** Simple, deterministic check. Bot detection via patterns is fragile (new bots, renamed bots). Employee filter is authoritative (Sauron knows who's a bot vs human).
- **Tradeoff:** Misses legitimate bot comments that should trigger analysis (e.g., automated enrichment bots adding useful context). Acceptable because bot comments are typically structured data, not natural language needing LLM analysis.

### 4. Revert-and-Reapply for Q&A Migration vs Hotfix
- **Chose:** Full revert of Q&A migration, fix the root cause, then reapply
- **Over:** Patching the N/A override bug in-place
- **Why:** The migration gap was subtle (new infra processing old messages). A hotfix might miss edge cases. Clean revert + proper fix with the filter (`only custom thread messages created on new infra`) was more reliable.
- **Tradeoff:** Q&A workflow disabled for ~1 week during fix development. Acceptable for a non-critical workflow.

### 5. Partition-Restricted IAM Roles vs Global Roles
- **Chose:** Restrict QAndADDBReadOnlyRole to AWS partition only
- **Over:** Global IAM role accessible from any partition
- **Why:** Security principle of least privilege. Q&A DynamoDB tables in commercial partition should not be accessible from China or EU sovereign partitions.
- **Tradeoff:** If Q&A needs cross-partition access in the future, a new role must be created. Acceptable — cross-partition access should always be an explicit, deliberate decision.