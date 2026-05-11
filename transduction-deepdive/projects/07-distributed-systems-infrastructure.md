# Distributed Systems Infrastructure — Concurrency, Caching & Deduplication

## Overview
- Duration: August 2025 – March 2026 (8 months)
- Role: Primary designer and implementer
- Scope: ~28 commits across Lambda and Tests packages
- Sub-projects: Concurrency control, caching refactoring, workflow deduplication, boto3 client architecture

## Goal
Build the foundational distributed systems primitives that enable Transduction's 95+ workflows to execute reliably at scale: distributed locks, intelligent caching, deduplication, and observable client infrastructure.

## Problem Statement
As Transduction scaled to 25 tenants with 73 ECS services processing thousands of events concurrently:
- Race conditions: Multiple workers processing the same incident simultaneously produced duplicate/conflicting results
- API waste: Redundant calls to Sauron/Polymer for the same data within seconds
- Duplicate execution: Same event triggering the same workflow multiple times
- Observability gaps: No visibility into boto3 client errors across workflows

## What Was Done

### Concurrency Control (Aug 2025)
- Implemented @lock_task decorator with blocking and non-blocking modes
- Built Redis-based distributed lock managers
- Applied to LLM summary task (most critical for preventing duplicates)
- Unit tested lock managers with edge cases (expiry, contention, deadlock prevention)

### Boto3 Client Architecture (Sep–Nov 2025)
- Refactored all boto3 clients into base task mixins
- Added monitoring hooks (aftercall error hooks) for automatic error tracking
- Moved Bedrock client to separate mixin for clean separation
- Built hook registration system for extensible client monitoring
- Emitted usage metrics after every boto3 call

### Workflow Deduplication (Jan 2026)
- Moved deduplication mechanism to the @workflow decorator level
- Configurable deduplication windows per workflow
- Redis-based dedup with automatic expiry
- Unique dedup IDs per workflow step

### Caching Refactoring (Mar 2026)
- Cached get_sauron_team_configuration (most frequently called)
- Isolated caches across multiple clients (preventing cross-contamination)
- Generalized boto3 client caching method
- Removed problematic STS client caching that caused credential expiry issues

## Technical Decisions
- **Redis for all coordination**: Single source of truth for locks, dedup, and caching (already deployed for Celery broker)
- **Decorator pattern**: @lock_task and @workflow decorators keep business logic clean
- **Mixin architecture for clients**: Composable, testable, each client independently configurable
- **Cache isolation**: Separate cache namespaces per client instance prevent stale data leaks

## Impact/Results
- Eliminated race conditions in LLM summary and other critical workflows
- Reduced redundant API calls by ~60% through intelligent caching
- Zero duplicate workflow executions with deduplication enabled
- Full observability into boto3 client errors across all 95+ workflows
- Foundation used by every workflow on the platform (decorator-based, zero workflow code changes)
- Removed STS caching bug that caused intermittent credential expiry failures

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)

---

## Technical Tradeoffs & Decisions

### 1. Redis for All Coordination vs Purpose-Built Systems
- **Chose:** Redis for locks, deduplication, caching, and rate limiting
- **Over:** DynamoDB for locks, ElastiCache Serverless for caching, SQS deduplication IDs
- **Why:** Redis already deployed as Celery broker (4× r5.4xlarge). Sub-millisecond latency. Lua scripts enable atomic multi-step operations. Single system to monitor and operate.
- **Tradeoff:** Redis is not durable — data lost on failover. Acceptable for coordination primitives (locks, dedup, cache) where loss means at-most temporary duplicate processing, not data loss.

### 2. Decorator Pattern (@lock_task) vs Explicit Lock Calls
- **Chose:** `@lock_task` decorator on workflow functions
- **Over:** Explicit `acquire_lock()` / `release_lock()` calls inside each workflow
- **Why:** Separation of concerns — workflow authors focus on business logic, not distributed systems. Decorator handles acquisition, TTL, release, and error cases uniformly.
- **Tradeoff:** Less flexibility — can't lock on a subset of the workflow or use different lock keys mid-execution. Mitigated by supporting both blocking and non-blocking modes via decorator parameters.

### 3. Blocking vs Non-Blocking Lock Modes
- **Chose:** Support both modes via decorator parameter
- **Over:** Only non-blocking (skip if locked) or only blocking (wait for lock)
- **Why:** Different workflows need different semantics. LLM summary needs blocking (wait for previous summary to finish). Enrichment workflows need non-blocking (skip if already being enriched).
- **Tradeoff:** More complex lock manager implementation. Two code paths to test and maintain.

### 4. Mixin Architecture for Boto3 Clients vs Single Base Class
- **Chose:** Composable mixins (BedrockMixin, SauronMixin, etc.) with hook registration
- **Over:** Single monolithic BaseTask with all clients
- **Why:** Not all workflows need all clients. Mixins allow workflows to compose only what they need. Hook system enables per-client monitoring without modifying client code.
- **Tradeoff:** MRO complexity — Python's multiple inheritance can produce surprising method resolution. Mitigated by explicit MRO tests and documentation.

### 5. Deduplication at Workflow Decorator vs Celery Task ID
- **Chose:** Custom deduplication in `@workflow` decorator with configurable windows
- **Over:** Celery's built-in task ID deduplication
- **Why:** Celery's dedup is per-task-ID (exact match). We need semantic dedup (same incident + same workflow = duplicate, regardless of task ID). Configurable windows allow different workflows to have different dedup tolerances.
- **Tradeoff:** Additional Redis lookups on every task execution (~1ms overhead). Acceptable given workflow execution takes seconds to minutes.

### 6. Removing STS Client Caching
- **Chose:** Remove caching on STS client (AssumeRole)
- **Over:** Keep caching for performance
- **Why:** STS credentials have a TTL. Caching the client meant reusing expired credentials, causing `ExpiredTokenException` in long-running workers. The bug was intermittent and hard to reproduce.
- **Tradeoff:** Every cross-account call now makes a fresh AssumeRole request (~100ms). Mitigated by caching the credentials (not the client) with TTL-aware expiry.