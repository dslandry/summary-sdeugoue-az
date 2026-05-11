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
