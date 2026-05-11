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
