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

---

## Technical Tradeoffs & Decisions

### 1. Standard Queues with MessageGroupId vs FIFO Queues
- **Chose:** Standard SQS queues with `ReceiveMessageWaitTimeSeconds` and MessageGroupId-based fair delivery
- **Over:** SQS FIFO queues (which natively support message groups)
- **Why:** FIFO queues have a hard 3,000 messages/second throughput limit per queue. With 25 tenants and 95+ workflows generating thousands of tasks/minute during bursts, FIFO would be a bottleneck. Standard queues have virtually unlimited throughput.
- **Tradeoff:** Standard queues don't guarantee ordering within a message group. Acceptable because workflow tasks are idempotent and order-independent.

### 2. Monkey-Patching SQS Put vs Subclassing
- **Chose:** Monkey-patch the SQS put method via a mixin in the MRO chain
- **Over:** Subclassing the Celery SQS transport or modifying each workflow's send logic
- **Why:** Transparent injection — zero changes needed in any of the 95+ workflow files. The mixin intercepts at the transport layer, adding MessageGroupId before the message hits SQS.
- **Tradeoff:** Monkey-patching is fragile — Celery library updates could break it. Mitigated by pinning Celery version and adding integration tests that verify the patch works.

### 3. workflow_name as MessageGroupId vs tenant_id
- **Chose:** `forced_workflow_name or self.name` as the MessageGroupId
- **Over:** Using `tenant_id` as the group (fair across tenants) or `tenant_id:workflow_name` (fair across both)
- **Why:** The noisy-neighbor problem was workflow-level, not tenant-level. One high-volume workflow (e.g., `process_sauron_related_items`) was starving low-volume workflows regardless of tenant. Grouping by workflow ensures each workflow type gets equal delivery priority.
- **Tradeoff:** A single tenant with many workflows still gets more total throughput than a tenant with few workflows. Acceptable because all tenants have roughly the same workflow set enabled.

### 4. MessageGroupId Truncation vs Hashing
- **Chose:** Truncate long workflow names to 128 characters (SQS limit)
- **Over:** Hash the workflow name to a fixed-length string
- **Why:** Truncation preserves readability in SQS console and CloudWatch metrics. All current workflow names are under 128 chars, so truncation is a safety net, not a regular operation.
- **Tradeoff:** If two workflows share the same 128-char prefix (extremely unlikely given naming conventions), they'd share a message group. Acceptable risk.

### 5. Mixin MRO Ordering (SqsFairQueueMixin before SqsDelayMixin)
- **Chose:** Insert SqsFairQueueMixin before SqsDelayMixin in the Method Resolution Order
- **Over:** After SqsDelayMixin or at the end of the chain
- **Why:** MessageGroupId must be set before the delay mixin potentially modifies the message. MRO ordering ensures the fair queue logic runs first in the send pipeline.
- **Tradeoff:** Tight coupling to MRO order — reordering mixins could break fair queuing silently. Mitigated by explicit test asserting mixin order.