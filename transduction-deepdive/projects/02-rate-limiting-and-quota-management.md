# Rate Limiting & Bedrock Quota Management

## Overview
- **Duration:** May 2025 – March 2026 (11 months)
- **Role:** Primary designer and implementer
- **Scope:** ~45 commits across Lambda and CDK packages
- **Stack:** Python, Redis, Celery, AWS CDK, CloudWatch, Amazon Bedrock

## Goal
Design and implement a distributed rate limiting system that manages API quotas across multiple AWS services (Bedrock, Sauron, Polymer) and multiple AWS accounts, ensuring fair resource utilization without throttling while maximizing throughput.

## Problem Statement
Transduction's 95+ workflows make heavy API calls to Amazon Bedrock (LLM inference), Sauron (ticket system), and Polymer (service metadata). With 25 tenants and thousands of concurrent tasks, the system was hitting API throttling limits, causing workflow failures and degraded performance. A single AWS account's Bedrock quota was insufficient for the platform's scale.

## What Was Done

### Phase 1: Basic Rate Limiting (May–Jun 2025)
- Implemented Redis-based global rate limiter for Celery tasks using Lua scripts for atomicity
- Separated token usage tracking from RPM (requests per minute) tracking for Bedrock
- Built CloudWatch metrics for Bedrock usage monitoring (TPM, RPM per model)
- Implemented task rescheduling when rate limits hit (instead of blocking with `time.sleep`)
- Fixed TTL reset bugs that caused rate limit windows to never expire

### Phase 2: Round-Robin Quota Accounts (Sep–Nov 2025)
- Designed `ExtendedQuotaManager` distributing API calls across multiple AWS accounts
- Implemented Redis-based persistence with sticky sessions (workflow → account affinity)
- Created automatic fallback when an account's quota is exhausted
- Built CDK infrastructure: `TenantQuotaStack` provisioning service quota accounts
- Rolled out progressively: test tenant → cloudsec → all tenants (enabled by default)
- Added per-account tag dimensions on CloudWatch metrics for observability

### Phase 3: Consolidation & Tuning (Dec 2025–Mar 2026)
- Tuned TPS limits for Polymer (set to 1 TPS) and reduced max retries on throttling
- Disabled rate limiting for specific clients where it caused more harm than good
- Added comprehensive tests for rate limiting disabled scenarios
- Removed unnecessary rate limiting on Bedrock (quota accounts solved the problem)

## Technical Decisions

| Decision | Rationale |
|----------|-----------|
| **Redis + Lua scripts** | Atomic rate limit operations without race conditions in distributed environment |
| **Task rescheduling over blocking** | Celery tasks re-enqueue themselves instead of sleeping, freeing worker capacity |
| **Round-robin over load balancing** | Predictable distribution across accounts, easier to reason about quotas |
| **Sticky sessions** | Same workflow type routes to same account for cache locality and predictability |
| **Progressive rollout** | Each account addition validated independently before enabling globally |

## Architecture (Interview Talking Points)
1. **Request flow:** Celery task → Rate Limiter check (Redis) → Quota Manager selects account → API call
2. **Failure handling:** On throttle → task re-enqueues with backoff → next attempt may use different account
3. **Observability:** CloudWatch metrics per account/model/tenant → alarms on quota exhaustion
4. **Scaling:** Adding a new account = CDK deploy + config update, linear throughput increase

## Impact/Results
- **Eliminated** Bedrock throttling errors across all 25 tenants
- **Multiplied** available Bedrock TPS/TPM by N (number of quota accounts)
- **Reduced** workflow failure rate from throttling by >95%
- **Fair distribution** across tenants — no single tenant can starve others
- **Foundation** for SQS Fair Queues project (building on same principles)
- **Dashboards** provide real-time visibility into quota utilization per account

## Key Interview Questions & Answers
- **Why not a centralized rate limiter service?** Latency overhead; Redis Lua scripts give us distributed coordination without an extra hop.
- **How do you handle Redis failures?** Fail-open with conservative local limits; better to risk occasional throttling than block all requests.
- **Why rescheduling over sleeping?** Sleeping holds a Celery worker hostage; rescheduling frees it for other tasks, improving overall throughput.

## Collaborators
- **Team:** AWS Security Operational Research (OpRes EMEA)
- **Infrastructure:** CDK changes for `TenantQuotaStack` deployed via CI/CD pipeline
