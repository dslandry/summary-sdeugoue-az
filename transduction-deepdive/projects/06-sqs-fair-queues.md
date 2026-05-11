# SQS Fair Queues — Equitable Task Distribution

## Overview
- Duration: March 2026 (concentrated)
- Role: Primary designer and implementer
- Scope: ~8 commits in TransductionLambda

## Goal
Implement fair task distribution across Transduction's 95+ workflows using SQS FIFO queues with message group IDs, preventing any single workflow from monopolizing worker capacity (noisy neighbor problem).

## Problem Statement
With 25 tenants and 95+ workflows sharing ECS Fargate workers, high-volume workflows (like LLM summary or ticket enrichment) could flood the task queue and starve lower-volume but equally important workflows. A single tenant's burst of events could delay processing for all other tenants. The existing round-robin at the Celery level was insufficient because SQS delivery was already unfair.

## What Was Done
- Implemented SQS Fair Queues using FIFO queues with MessageGroupId based on workflow_name
- Built monkey-patch mechanism for the SQS put method to inject MessageGroupId transparently
- Handled MessageGroupId truncation (SQS has 128-char limit)
- Simplified implementation to use self.workflow_name directly
- Ensured backward compatibility with existing queue consumers

## Technical Decisions
- **MessageGroupId = workflow_name**: Each workflow type gets its own message group, ensuring SQS delivers messages fairly across groups
- **Monkey-patching over subclassing**: Transparent injection without requiring changes to every workflow
- **FIFO queues**: Guaranteed ordering within a workflow type while ensuring fairness across types
- **Truncation handling**: Graceful handling of long workflow names exceeding SQS limits

## Impact/Results
- Eliminated noisy-neighbor problem: no single workflow can starve others
- Fair processing across all 95+ workflows regardless of event volume
- Transparent to workflow developers (no code changes needed in individual workflows)
- Improved P99 latency for low-volume workflows during burst periods
- Built on top of rate limiting work (complementary systems)

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- This project built on the distributed systems patterns established in the rate limiting project
