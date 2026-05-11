# LLM Summary System — Automated Security Incident Summarization

## Overview
- **Duration:** May 2025 – May 2026 (13 months)
- **Role:** Primary designer and implementer
- **Scope:** ~75 commits across Lambda, CDK, and Tests packages

## Goal
Design and implement an end-to-end LLM-based summarization system that automatically generates structured summaries of security incidents (Sauron issues) using Amazon Bedrock (Claude models). The system needed to serve 25 security teams across AWS, processing thousands of incidents daily with strict SLA requirements.

## Problem Statement (Situation)
Security analysts spent significant time reading through lengthy incident threads, comments, and related data to understand the current state of an issue. Manual summarization was inconsistent, slow, and didn't scale across 25 tenant teams. Each analyst spent ~15 minutes per incident just to reach baseline understanding — a bottleneck that compounded across thousands of daily incidents.

## What Was Done (Task & Action)

### Phase 1: Core Implementation (May–Jul 2025)
- Designed the LLM summary workflow architecture as a Celery task
- Implemented prompt engineering with configurable context builders
- Built structured persona-based parsing (sections for different audiences)
- Integrated with Slack for summary delivery to security channels
- Deployed to test tenant first, then progressive rollout

### Phase 2: Hardening & Scale (Aug–Nov 2025)
- Implemented concurrency control via distributed Redis locks (`@lock_task` decorator)
- Added deduplication to prevent duplicate summaries
- Built SLA metrics (CloudWatch) tracking summary generation time
- Implemented custom parser for V2 format
- Added Maxis API fallback mechanism for resilience
- Onboarded CloudSec (largest tenant with 38 ECS tasks)
- Model selection logic with fallback to Claude 4 for long inputs

### Phase 3: Observability & Reliability (Dec 2025–May 2026)
- Built composite CloudWatch alarms for empty sections detection
- Upgraded alarm severity to SEV2.5 for critical failures
- Emitted SummarySectionCount metrics for quality monitoring
- Fixed ExpiredToken errors in Slack client
- Removed DynamoDB dependency on logdive condition for performance
- Moved context builder configuration to prompt configuration for flexibility

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| **Celery over Step Functions** | Flexibility in retry logic and rate limiting integration with existing task infrastructure |
| **Redis distributed locks** | Prevented concurrent summary generation for the same issue without external coordination service |
| **Persona-based parsing** | Different summary sections for different audiences (analysts, managers, responders) |
| **Progressive rollout** | Test tenant → beta → individual prod tenants, validating quality at each stage |
| **Model fallback** | Automatic fallback to larger context window model when input exceeds limits |

## Impact/Results (Result)
- Serves 50+ CloudSec users in production across 25 tenant teams
- Reduced analyst time-to-understand from ~15 minutes to seconds per incident
- Processes thousands of security incidents daily with <5 minute SLA
- Zero-downtime rollout across all tenants
- Composite alarms catch quality degradation before users notice
- Foundation for all subsequent LLM features (Q&A, attribute extraction, comments triggers)

## STAR Summary (Interview Quick Reference)
- **Situation:** 25 security teams manually reading lengthy incident threads; inconsistent, slow, unscalable
- **Task:** Build an automated LLM summarization system with strict SLAs and multi-tenant support
- **Action:** Designed Celery-based workflow with Bedrock integration, Redis locks for concurrency, persona-based parsing, progressive rollout, and composite alarms for quality monitoring
- **Result:** Seconds instead of 15 minutes per incident, thousands processed daily, zero-downtime deployment across all tenants

## Technical Tradeoffs & Decisions

### 1. Celery Tasks vs Step Functions for LLM Orchestration
- **Chose:** Celery tasks on ECS Fargate
- **Over:** AWS Step Functions (used in V1)
- **Why:** Step Functions charge per state transition — at thousands of summaries/day, cost was prohibitive. Celery gives full control over retry logic, rate limiting integration, and deduplication. Single Python file per workflow vs separate handler + state machine definition + CDK construct.
- **Tradeoff:** Lost built-in Step Functions visualization and execution history. Mitigated with CloudWatch metrics and custom execution tracking in DynamoDB.

### 2. Persona-Based Parsing vs Single Summary
- **Chose:** Multiple persona-specific summary sections (analyst, manager, responder)
- **Over:** Single monolithic summary
- **Why:** Different stakeholders need different information density. Analysts need technical details, managers need impact/timeline, responders need immediate actions.
- **Tradeoff:** More complex prompt engineering, higher token usage (multiple LLM calls per incident). Mitigated with fan-out pattern (`llm_summary` → multiple `llm_summary_persona` tasks in parallel).

### 3. Redis Distributed Locks vs DynamoDB Conditional Writes
- **Chose:** Redis-based `@lock_task` decorator
- **Over:** DynamoDB conditional writes for deduplication
- **Why:** Redis already deployed as Celery broker (4× r5.4xlarge). Sub-millisecond lock acquisition vs DynamoDB's ~5ms. Lock TTL with automatic expiry prevents deadlocks.
- **Tradeoff:** Redis is not durable — lock state lost on failover. Acceptable because duplicate summaries are annoying but not dangerous (idempotent writes to Sauron).

### 4. Model Fallback Strategy (Claude 3.5 → Claude 4)
- **Chose:** Automatic fallback to larger context window model when input exceeds limits
- **Over:** Truncating input to fit smaller model, or failing the task
- **Why:** Security incidents vary wildly in size. Truncation loses critical context. Failing means no summary at all.
- **Tradeoff:** Claude 4 is more expensive and slower. Mitigated by only falling back when necessary (majority of incidents fit in Claude 3.5's context window).

### 5. Maxis API Fallback vs Single Bedrock Endpoint
- **Chose:** Primary Bedrock + Maxis API fallback
- **Over:** Single Bedrock endpoint with retries
- **Why:** Bedrock quota exhaustion affected all tenants simultaneously. Maxis provides independent capacity.
- **Tradeoff:** Two different API interfaces to maintain, slightly different response formats. Mitigated with adapter pattern normalizing responses.

### 6. Progressive Tenant Rollout vs Big-Bang
- **Chose:** Test tenant → beta → individual prod tenants (one at a time)
- **Over:** Enable for all tenants simultaneously
- **Why:** LLM outputs are non-deterministic. Each tenant has different incident patterns. Progressive rollout catches tenant-specific issues before they affect others.
- **Tradeoff:** Slower time-to-value for later tenants (13 months to full rollout). Acceptable given the risk of bad summaries eroding analyst trust.

## Collaborators
- **Team:** AWS Security Operational Research (OpRes EMEA)
- **Reviewer:** qbs (code review feedback addressed)
- **Stakeholders:** CloudSec, CorpSec, and 23 other security teams
