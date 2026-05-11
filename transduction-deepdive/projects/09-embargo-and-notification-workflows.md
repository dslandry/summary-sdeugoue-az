# Embargo & Notification Workflows

## Overview
- Duration: July 2025 (concentrated) + ongoing maintenance
- Role: Primary implementer
- Scope: ~7 commits across Lambda and CDK + related notification work

## Goal
Migrate and implement embargo notification workflows on the V2 platform, ensuring security teams are alerted about embargo dates, early alerts, and lift notifications through automated Slack and Sauron integrations.

## Problem Statement
Security embargoes (e.g., CVE embargoes, coordinated disclosure deadlines) require timely notifications to multiple teams. The V1 embargo workflows used direct Sauron client calls which:
- Bypassed rate limiting (causing throttling)
- Didn't benefit from V2's retry and deduplication mechanisms
- Were inconsistent with the V2 architecture pattern

## What Was Done
- Migrated embargo_early_alert workflow to use Celery task pattern (sauron search task)
- Migrated embargo_notify_lifts workflow to V2
- Removed direct Sauron client calls from ingestion tasks (used Celery tasks instead)
- Updated search_embargo to use the sauron_search_task for consistency
- Enabled embargo workflows on CloudSec tenant (CDK configuration)
- Added embargo_early_alert workflow config

## Technical Decisions
- **Celery tasks over direct API calls**: Consistent with V2 pattern, benefits from rate limiting and retry
- **Per-tenant enablement**: Each team opts into embargo notifications via CDK config
- **Slack webhook per team**: Each team has their own embargo Slack webhook (stored in Secrets Manager)

## Impact/Results
- Timely embargo notifications delivered to all onboarded security teams
- Consistent with V2 architecture (rate limited, deduplicated, retried)
- Eliminated throttling from direct Sauron API calls during embargo searches
- Teams never miss embargo deadlines (early alerts + lift notifications)
- 25 teams × embargo Slack webhooks configured in production

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)

---

## Technical Tradeoffs & Decisions

### 1. Celery Tasks vs Direct Sauron API Calls
- **Chose:** Route all Sauron interactions through Celery tasks (sauron_search_task)
- **Over:** Direct Sauron client calls from within workflow functions
- **Why:** Direct calls bypassed the rate limiting infrastructure. During embargo searches (which scan many tickets), direct calls caused Sauron API throttling affecting all tenants.
- **Tradeoff:** Additional task dispatch overhead (~100ms per call). Slightly more complex code (async task dispatch vs synchronous function call). Acceptable for rate limiting protection.

### 2. Event-Driven + Scheduled Hybrid
- **Chose:** Both event-triggered (embargo_date_notification) and scheduled (embargo_early_alert, embargo_notify_lifts)
- **Over:** Purely event-driven or purely scheduled
- **Why:** Event-driven catches embargo changes in real-time. But embargoes can approach their deadline without any event (no one updates the ticket). Scheduled workflows catch these "silent" approaching deadlines.
- **Tradeoff:** Potential duplicate notifications (event fires AND schedule runs for same embargo). Mitigated by deduplication at the notification level (don't notify if already notified within 24h).

### 3. Per-Team Slack Webhooks vs Shared Channel
- **Chose:** Dedicated Slack webhook per team (stored in Secrets Manager)
- **Over:** Single shared embargo notification channel
- **Why:** Teams have different Slack channels for different purposes. Embargo notifications need to go to the team's security channel, not a shared channel they might not monitor.
- **Tradeoff:** 25 secrets to manage (one per team). More operational overhead for webhook rotation. Mitigated by Secrets Manager's built-in rotation capabilities.

### 4. Batch Ticket Updates via Celery Group
- **Chose:** Parallel ticket updates using Celery `group()` pattern
- **Over:** Sequential ticket updates in a loop
- **Why:** Embargo lift notifications may need to update 50+ tickets simultaneously. Sequential processing would take minutes; parallel processing completes in seconds.
- **Tradeoff:** Burst of API calls may trigger rate limiting. Mitigated by the rate limiter infrastructure (tasks reschedule themselves if rate limited).