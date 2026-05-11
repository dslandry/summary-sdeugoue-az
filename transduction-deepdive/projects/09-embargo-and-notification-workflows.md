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
