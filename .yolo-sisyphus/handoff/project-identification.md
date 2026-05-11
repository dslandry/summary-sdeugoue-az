# Project Identification — Transduction Commits Analysis

> Source: transduction-commits.md (303 commits across 4 repos)
> Period: February 2025 – May 2026

---

## 1. LLM Summary Feature (End-to-End)

**Date range:** May 2025 – May 2026 (13 months)
**Approximate commits:** ~75

**Description:** Design and implementation of an LLM-based summarization system for security incidents (Saurons). Includes prompt engineering, context building, summary parsing, Slack integration, metrics, alarming, and multi-tenant rollout.

**Key commits:**
- `cec18946` 2025-07-03 — Implement LLM summary on transduction workflows
- `e677bf04` 2025-07-02 — LLM summary helper configurability
- `64550d55` 2025-07-04 — Enable LLM summary on transduction test tenant
- `00e98eb2` 2025-08-20 — Push cloudwatch metrics from LLM summary workflow
- `c2d35f76` 2025-10-01 — Push LLM summary SLA metrics
- `8169834b` 2025-10-02 — Use custom parser on transduction v2 llm summary
- `ee37083a` 2025-09-09 — Onboard Maxis API and add fallback mechanism
- `e055947` 2025-11-17 — Enable LLM summary on cloudsec
- `1500cc6f` 2026-03-16 — Fix ExpiredToken error in Slack client
- `d4ed8259` 2026-04-09 — Emit SummarySectionCount CloudWatch metric
- `8f55066` 2026-04-09 — Add CloudWatch alarm for LLM summary 0 sections
- `b7a3e79` 2026-04-10 — Upgrade empty sections composite alarm severity to SEV2.5
- `da7a5739` 2025-08-08 — Remove dependency on DDB on logdive condition
- `0d512c0a` 2025-08-12 — Context builder configuration CR
- `8d0ed895` 2025-08-13 — Move context builder configuration to prompt configuration
- `56e2fc0a` 2025-06-13 — Increase token budget on LLM workflows
- `fcf506df` 2025-11-10 — Disable on bedrock calls with prompt items
- `c56e8483` 2025-11-27 — Fallback to claude 4 model when input is too long

**Sub-themes:** Summary parsing, Slack channel integration, SLA metrics, alarming (COE-385001), Maxis API fallback, model selection/fallback

---

## 2. Rate Limiter & Bedrock Quota Management

**Date range:** May 2025 – March 2026 (11 months)
**Approximate commits:** ~45

**Description:** Implementation of a Redis-based global rate limiting system for Celery tasks and Bedrock API calls. Evolved from basic rate limiting to round-robin scheduling across multiple AWS service quota accounts.

**Key commits:**
- `85319948` 2025-05-19 — Global rate limit for celery tasks
- `c4690163` 2025-06-02 — Add bedrock task and ratelimiting with usage
- `9d12eef5` 2025-06-03 — Separate bedrock token usage and rpm usage
- `b8939d87` 2025-06-05 — Fix rate limiter
- `3f2e5c26` 2025-06-05 — Rate limiter improvements and bedrock cloudwatch metrics
- `138cade6` 2025-06-06 — Prevent rate limit ttl from being reset
- `f40a6e38` 2025-06-13 — Reschedule task when rate limit hits
- `ad853a4c` 2025-07-31 — Improve rate limiter
- `2d553b8f` 2025-07-31 — Fix rate limiter
- `12b716a8` 2025-10-24 — Round robin scheduling on service quota accounts
- `2dc67f18` 2025-10-28 — Enable bedrock round robin on multiple workflows
- `df8b3585` 2025-10-28 — Put default account tag dimension on bedrock token usage metric
- `43c6011e` 2025-11-10 — Enable round robin by default
- `027759ea` 2025-09-16 — Disable bedrock rate limit
- `29bee00c` 2025-12-22 — Set tps to 1 on polymer get cr details
- `ca615798` 2025-12-22 — Reduce max retries on throttling exceptions
- `950714e3` 2026-03-02 — Disable rate limiting for polymer_client
- `4df30497` 2026-03-02 — Add tests for polymer client rate limiting disabled
- `367cbc80` 2025-07-17 — Update limit quota for bedrock claude 3.7

**CDK commits:**
- `f397b33` 2025-09-23 — Separate tenant quota stack
- `29b391a` 2025-09-23 — Create tenant service quota accounts
- `0d4c35b` 2025-09-24 — Add service quota accounts on transduction test
- `9616d20` 2025-10-28 — Service quota accounts enabled on cloudsec

---

## 3. Q&A Workflow Migration

**Date range:** February 2026 – March 2026 (2 months)
**Approximate commits:** ~12

**Description:** Migration of the Q&A (Question & Answer) workflow to the new Transduction V2 infrastructure, including deduplication, round-robin support, and handling of edge cases.

**Key commits:**
- `42eeeb49` 2026-02-18 — Fix migration gap on q&a workflow
- `6fa9b62b` 2026-02-18 — Filter only custom thread messages created on new infra
- `d6a01eca` 2026-02-20 — Revert "q_anda: complete migration"
- `0105191d` 2026-02-24 — Reapply "q_anda: complete migration"
- `5878c4c7` 2026-02-25 — Fix N/A value Q&A response override
- `1c8cf07f` 2025-12-02 — Enable round robin on Q&A
- `f9603986` 2025-08-07 — Parse boolean attributes from Q&A before updating sauron
- `c1a475b1` 2025-10-03 — Use optional sauron action items fetcher on question section
- `d80ab42` 2026-03-12 — Add QAndADDBReadOnlyRole for cloudsec prod Q&A DDB read access
- `cb431bc` 2026-03-13 — Restrict QAndADDBReadOnlyRole to AWS partition

---

## 4. Epoxy Engage Migration

**Date range:** February 2025 – April 2025 (3 months)
**Approximate commits:** ~8

**Description:** Migration from the deprecated Epoxy Ticketing (Glass) API to the new Epoxy Engage client for ticket creation workflows.

**Key commits:**
- `772867a4` 2025-02-26 — Add Epoxy engage client with replacement for glass API routes
- `2b4246a3` 2025-02-26 — Revert (then re-add)
- `82c5f474` 2025-03-05 — Add epoxy engage client
- `d3a36d21` 2025-04-03 — Use epoxy engage client on wrong team automation workflow
- `6e220b56` 2025-04-10 — Use epoxy engage to create tickets in cloudops pred automation and log dive automation
- `d1390bda` 2025-04-08 — Remove get cti in resolver group handler
- `2a507a3f` 2025-04-04 — Cleanup try catch on create t corp ticket lambda

---

## 5. Autoclose Sev3 Workflow

**Date range:** May 2025 – November 2025 (7 months)
**Approximate commits:** ~12

**Description:** Implementation and multi-tenant rollout of an automated workflow to close Severity-3 Saurons that meet certain criteria.

**Key commits:**
- `bf11bf64` 2025-05-06 — Implement autoclose sev3 workflow on transduction
- `d1262b09` 2025-07-04 — Fix autoclose sev3 workflow
- `276b6263` 2025-08-20 — Fix autoclose workflow
- `1a02956f` 2025-11-24 — Add metrics to autoclose sev3 workflow
- `ef781436` 2025-11-25 — Fix metrics on autoclose workflow
- `b5f44bb` 2025-05-06 — Provide read access to secrets manager to the worker (CDK)
- `7bfbe3b` 2025-08-27 — Enable autoclose on SMGS beta (CDK)
- `c3ff0ba` 2025-08-29 — Enable autoclose workflow on smgs prod (CDK)

---

## 6. CloudSec Tenant V2 Onboarding

**Date range:** August 2025 – December 2025 (5 months)
**Approximate commits:** ~20

**Description:** Migration of the CloudSec tenant (largest tenant) from Transduction V1 to V2 infrastructure, including LLM workflows, Slack channels, permissions, and pipeline hardening.

**Key commits:**
- `ffa04cef` 2025-08-14 — Enable slack channels on transduction v2
- `52b785c` 2025-08-14 — Enable llm workflows on cloudsec beta (CDK)
- `bb446e5` 2025-08-14 — Slack managed channels and enable LLM summary on cloudsec beta (CDK)
- `69ad1fa` 2025-08-08 — Add trust policy to cloudsec tenant (CDK)
- `63aaa63` 2025-08-18 — Fix permissions on worker and oncall roles (CDK)
- `5ebb3b5` 2025-08-19 — Fix access to sauron channels role (CDK)
- `ae59894` 2025-09-03 — Re-enable llm summary workflow on cloudsec beta (CDK)
- `e055947` 2025-11-17 — Enable LLM summary on cloudsec (CDK)
- `5e21daa3` 2025-12-01 — Disable fedramp workflow on transduction v2
- `101c0704` 2025-10-08 — Avoid writing summary only on cloudsec tenant in prod

---

## 7. Concurrency Control & Distributed Locking

**Date range:** August 2025 (concentrated)
**Approximate commits:** ~8

**Description:** Implementation of a distributed locking mechanism for Celery tasks using Redis, with blocking and non-blocking modes.

**Key commits:**
- `a38ca6da` 2025-08-05 — Implement blocking and non blocking mode for concurrency decorator
- `b2c9a22a` 2025-08-04 — Limit concurrency on llm summary task
- `1f0370a7` 2025-08-06 — Unit test lock managers and revert unnecessary changes
- `2cf6927d` 2025-12-17 — Update lock manager tests
- `a61fcc1b` 2025-12-17 — Remove unit tests on lock manager
- `027871b8` 2025-12-17 — Remove python-lupa dependency

---

## 8. Boto3 Client Refactoring & Monitoring Hooks

**Date range:** October – November 2025 (2 months)
**Approximate commits:** ~10

**Description:** Refactoring of boto3 client management into mixins with monitoring hooks for error tracking and metrics emission.

**Key commits:**
- `95bf125b` 2025-10-31 — Move boto3 clients to base task and add monitoring hook
- `abf78fa9` 2025-10-31 — Add aftercall error hook for extended quota boto3 clients
- `14c1366d` 2025-11-03 — Move bedrock client to separate mixin
- `dbc8421c` 2025-11-03 — Refactor bedrock mixin to have single method for registering hooks
- `629f04d2` 2025-11-03 — Move clients hook setup to separate file
- `7a96ac29` 2025-11-04 — Format and typing
- `b972182b` 2025-09-11 — Emit usage metric after boto3 call
- `1a25d17b` 2025-09-11 — Emit usage metric only after boto3 call

---

## 9. SQS Fair Queues

**Date range:** March 2026 (concentrated)
**Approximate commits:** ~8

**Description:** Implementation of SQS Fair Queues (FIFO with message group IDs) to ensure equitable task distribution across tenants/workflows.

**Key commits:**
- `68922a08` 2026-03-02 — Enable SQS Fair Queues for workflow task distribution
- `ec4a7b80` 2026-03-03 — Use workflow_name for MessageGroupId
- `da0506c0` 2026-03-03 — Simplify: use self.workflow_name directly for MessageGroupId
- `b29215b7` 2026-03-03 — Message group id truncation
- `93f9e475` 2026-03-10 — Monkey patch sqs put sqs method

---

## 10. Embargo Workflows

**Date range:** July 2025 (concentrated)
**Approximate commits:** ~7

**Description:** Migration and implementation of embargo notification and early alert workflows on the V2 platform.

**Key commits:**
- `ca302315` 2025-07-25 — Use celery task to update sauron on embargo early alert workflow
- `5c75f489` 2025-07-24 — Fix sauron call in embargo_early_alert workflow
- `a02eaeaf` 2025-07-23 — Update searchembargo to use sauron search task
- `fd5ac617` 2025-07-25 — Remove direct sauron client calls from ingestion tasks
- `c81b5f1` 2025-07-24 — Add embargo_early_alert workflow config and enable on cloudsec tenant (CDK)
- `7e3a727` 2025-07-24 — Enable embargo_notify_lifts on cloudsec tenant (CDK)

---

## 11. LLM Attribute Extraction

**Date range:** June 2025 (concentrated)
**Approximate commits:** ~8

**Description:** LLM-based extraction of structured attributes (dates, booleans, custom types) from security incident data, with validation and Sauron updates.

**Key commits:**
- `d08649bd` 2025-06-18 — Attribute extraction timestamp
- `e539f24c` 2025-06-18 — Handle timestamps on attribute extraction
- `a6125354` 2025-06-16 — Handle attributes without actions
- `f045f4fe` 2025-06-16 — Include custom attributes from LLM only if format is valid
- `ede4955` 2025-08-06 — Use log_dive_exists as a sauron team attribute (SauronLlmAttributesConfiguration)
- `21db7d4` 2025-06-18 — Fix incorrect type on custom attributes (SauronLlmAttributesConfiguration)
- `dbef932` 2025-06-16 — Revert "fix: remove date questions" (SauronLlmAttributesConfiguration)

---

## 12. Workflow Deduplication

**Date range:** January 2026 (concentrated)
**Approximate commits:** ~4

**Description:** Implementation of a deduplication mechanism at the workflow decorator level to prevent duplicate task executions.

**Key commits:**
- `2292af17` 2026-01-09 — Move deduplication mechanism to workflow decorator
- `031eaad` 2026-02-24 — Fix(test): Use unique dedup ID per step in llm_q_and_a related items test

---

## 13. Enriched Involved-Services Workflows

**Date range:** February 2026 (concentrated)
**Approximate commits:** ~5

**Description:** Implementation of workflows that enrich Sauron incidents with involved AWS service information.

**Key commits:**
- `e4bfc7bf` 2026-02-12 — Implement Transduction V2 involved-services enrichment workflows
- `a8b904e0` 2026-02-12 — Improvements on enriched sauron services workflows
- `c68bbc3` 2026-02-12 — Enable enriched sauron services on cloudsec tenant (CDK)
- `e6b4157` 2026-02-12 — Enable enriched sauron services workflow on pipeline test (CDK)

---

## 14. Caching Refactoring

**Date range:** March 2026 (concentrated)
**Approximate commits:** ~8

**Description:** Refactoring of caching mechanisms to reduce redundant API calls, including cache isolation across clients and STS client caching fixes.

**Key commits:**
- `2e53c609` 2026-03-03 — Cache get_sauron_team_configuration
- `3f804a4b` 2026-03-06 — Isolate caches across multiple clients
- `f4e45693` 2026-03-06 — Fix cache mechanism
- `64cdf406` 2026-03-05 — Generalize boto3 client method
- `9b5238c0` 2026-03-18 — Remove caching on sts client

---

## 15. LLM Comments/Triggers Workflow

**Date range:** February 2026 (concentrated)
**Approximate commits:** ~6

**Description:** Triggering LLM workflows based on Sauron comments and action item updates, with employee filtering.

**Key commits:**
- `a8de390f` 2026-02-04 — Trigger LLM workflows on comments and action item updates
- `d8bf7d54` 2026-02-05 — Disable start_sauron_comments_llm_workflow
- `b396dcd6` 2026-02-05 — Remove workflow
- `905905b9` 2026-02-06 — Re-enable start_sauron_comments_llm_workflow with employee filter
- `e00b806c` 2026-02-06 — Refactor: inline filtering logic into main workflow function
- `3fe8ccb2` 2026-02-06 — Log thread_name and user_type values in skip message

---

## 16. CDK Infrastructure & Pipeline Hardening

**Date range:** January 2026 – March 2026 (3 months)
**Approximate commits:** ~15

**Description:** Infrastructure improvements including pipeline alarm blockers, approval steps, ECS capacity management, and stack migrations.

**Key commits:**
- `9b50770` 2026-02-18 — Add pipeline alarm blockers to gate prod promotion
- `48b2c6e` 2026-02-23 — Replace alarm blockers with approval steps
- `8b24358` 2026-02-26 — Fix CFN cross stack reference removal for ESC partition only
- `3491ad2` 2026-03-20 — Reduce ECS max capacity from 65 to 30
- `b8b6117` 2026-01-14 — Split OnCall role inline policy into managed policies
- `152977a` 2026-01-15 — Fix: add suffix to EventBridge rule names to resolve stack migration conflicts
- `46f3f19` 2026-01-15 — Fix: add suffix to EventBridge rule names to avoid conflict during stack migration
- `b5b2231` 2026-01-14 — Revert "refactor(lambda): convert all Lambda functions to Docker container images"

---

## 17. Sortify Workflow Improvements

**Date range:** July – October 2025 (scattered)
**Approximate commits:** ~5

**Description:** Improvements to the Sortify workflow including Sauron priority changes and search query fixes.

**Key commits:**
- `0dbaf008` 2025-05-02 — Exclude problematic sauron from sortify sauron search query
- `6586aa1d` 2025-10-08 — Change sauron priority to medium
- `b93d10ed` 2025-09-01 — Use SortifySettingsRepository in sortify_process_single_sauron

---

## Summary Table

| # | Project | Date Range | ~Commits | Repos |
|---|---------|-----------|----------|-------|
| 1 | LLM Summary Feature | May 2025 – May 2026 | 75 | Lambda, CDK, Tests |
| 2 | Rate Limiter & Bedrock Quota | May 2025 – Mar 2026 | 45 | Lambda, CDK |
| 3 | Q&A Workflow Migration | Aug 2025 – Mar 2026 | 12 | Lambda, CDK |
| 4 | Epoxy Engage Migration | Feb – Apr 2025 | 8 | Lambda |
| 5 | Autoclose Sev3 Workflow | May – Nov 2025 | 12 | Lambda, CDK |
| 6 | CloudSec Tenant V2 Onboarding | Aug – Dec 2025 | 20 | Lambda, CDK |
| 7 | Concurrency Control & Locking | Aug – Dec 2025 | 8 | Lambda |
| 8 | Boto3 Client Refactoring | Sep – Nov 2025 | 10 | Lambda |
| 9 | SQS Fair Queues | Mar 2026 | 8 | Lambda |
| 10 | Embargo Workflows | Jul 2025 | 7 | Lambda, CDK |
| 11 | LLM Attribute Extraction | Jun 2025 | 8 | Lambda, SauronLlmConfig |
| 12 | Workflow Deduplication | Jan 2026 | 4 | Lambda, Tests |
| 13 | Enriched Involved-Services | Feb 2026 | 5 | Lambda, CDK |
| 14 | Caching Refactoring | Mar 2026 | 8 | Lambda |
| 15 | LLM Comments/Triggers | Feb 2026 | 6 | Lambda |
| 16 | CDK Infrastructure & Pipeline | Jan – Mar 2026 | 15 | CDK |
| 17 | Sortify Improvements | May – Oct 2025 | 5 | Lambda |

---

*Note: Some commits belong to multiple projects (e.g., rate limiter commits that also serve the LLM Summary feature). The total exceeds 303 because of this overlap.*
