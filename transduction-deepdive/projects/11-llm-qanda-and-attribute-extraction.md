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
