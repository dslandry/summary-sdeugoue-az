# Involved Services Enrichment Workflow

## Overview
- Duration: February 2026 (concentrated)
- Role: Primary designer and implementer
- Scope: ~5 commits across Lambda and CDK

## Goal
Implement automated workflows that enrich security incidents with information about which AWS services are involved, enabling faster triage and routing to the correct service teams.

## Problem Statement
When a security incident is created in Sauron, it often doesn't clearly identify which AWS services are affected. Analysts had to manually investigate to determine:
- Which services are mentioned in the incident?
- Which service teams should be notified?
- What's the blast radius?

This manual enrichment delayed triage and sometimes resulted in incidents being routed to the wrong team.

## What Was Done
- Designed and implemented enrich_sauron_involved_services workflow
- Built map_involved_services_to_tags workflow (maps services to Sauron tags)
- Enabled on CloudSec tenant (largest consumer)
- Enabled on pipeline test for validation
- Iterated on improvements based on initial deployment feedback

## Technical Decisions
- **Two-stage workflow**: First enrich (identify services), then map (convert to tags for routing)
- **Tag-based routing**: Sauron tags enable automatic routing rules downstream
- **CloudSec-first rollout**: Validate with highest-volume tenant before broader rollout

## Impact/Results
- Automated service identification for security incidents
- Faster triage: analysts immediately see which services are affected
- Enables automatic routing to correct service teams via Sauron tags
- Reduced mean-time-to-triage for incidents involving multiple services

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)

---

## Technical Tradeoffs & Decisions

### 1. Two-Stage Workflow (Enrich → Map) vs Single Workflow
- **Chose:** Separate `enrich_sauron_involved_services` and `map_involved_services_to_tags` workflows connected by event chaining
- **Over:** Single workflow that enriches AND maps in one execution
- **Why:** Separation of concerns — enrichment logic (extract resolver groups from tickets) is independent of mapping logic (resolver group → Sauron tag). They can evolve independently. Event chaining means the map workflow also fires when involved services are updated by other means.
- **Tradeoff:** Two task executions instead of one (additional latency ~seconds). Event chaining adds complexity (must register `sauron_involved_services_updated` event in events.yaml).

### 2. Python Constants for Tag Mapping vs DynamoDB Config
- **Chose:** Tag mapping defined in `constants.py` (code)
- **Over:** DynamoDB-backed configuration (like CORGI config framework)
- **Why:** Tag mappings change rarely (new AWS services are infrequent). Code-based config means changes go through CR review, are version-controlled, and deploy atomically with the workflow.
- **Tradeoff:** Changing a tag mapping requires a code deployment (vs runtime config update). Acceptable given the low change frequency and the safety of CR-reviewed changes.

### 3. Fail-Fast vs Defensive Programming
- **Chose:** Fail fast on unexpected data (raise exception, let retry handle it)
- **Over:** Defensive checks with fallback values (e.g., default to empty list if field missing)
- **Why:** Defensive programming hides bugs. If a ticket is missing expected fields, that's a data quality issue that should surface as an error, not silently produce incomplete enrichment.
- **Tradeoff:** More workflow failures in DLQ when upstream data is malformed. Mitigated by DLQ monitoring and scan-queue Lambda for replay after data is fixed.

### 4. Idempotent Writes (Check-Before-Create)
- **Chose:** Check if involved services already exist before writing
- **Over:** Always overwrite with latest data
- **Why:** The workflow fires on multiple events (sauron_created, sauron_updated, sauron_related_items_updated). Without idempotency check, later events would overwrite enrichment from earlier events that may have had more complete data.
- **Tradeoff:** Additional read before every write (~5ms DynamoDB read). Acceptable for data correctness.