# Resolved Tickets — sdeugoue (Jan 2025 – May 2026) — Part 1

> Themes 1-4: Transduction Migration, LLM Summary, Rate Limiting, Epoxy Migration
> See tickets-resolved-part2.md for themes 5-8

---

## 1. Transduction Platform Migration (V1 → V2)

### TransductionWorkflows-70: Onboard CloudSec Tenant to TransductionWorkflows
- **Root cause**: Legacy v1 platform depended on components (Epoxy Engage) being sunset by year-end 2025.
- **Solution**: Migrated all CloudSec LLM workflows to v2 via 14+ subtasks. Ran "silently" first to validate SLAs (MCM-134637555), then enabled production writes.
- **Impact**: V2 latency <100s vs V1 300-500s. Migration completed 2025-12-15.
- **Related CRs**: CR-213223112, CR-213679166, CR-213751439, CR-214476898, CR-214735400, CR-219164389, CR-225119337, CR-225561781

### transduction-1972: Move is_log_dive to sauron attribute instead of DDB
- **Root cause**: LLM summary depended on DynamoDB for is_log_dive_exist, inconsistent with v2 architecture.
- **Solution**: Added Sauron team attribute config. Simplified retrieval to read directly from sauron customFields.
- **Impact**: Eliminated DDB dependency. Resolved 2025-08-11.
- **Related CRs**: CR-213223112, CR-213679166

### transduction-1976: Create mechanism to overwrite v1 LLM summary
- **Root cause**: Two IAM roles (v1/v2) updating same Sauron custom thread would cause permission conflicts.
- **Solution**: V2 assumes v1 role, deletes comment, creates new with v2 role. Author-agnostic comment search.
- **Impact**: Seamless migration without breaking summaries. Resolved 2025-08-12.
- **Related CRs**: CR-213751439

### transduction-1985: Move context builder config to prompt configuration
- **Root cause**: Config scattered across workflow handlers, blocking multi-tenant support.
- **Solution**: Created ContextBuilderConfig class centralizing options per persona/tenant.
- **Impact**: Clean multi-tenant prompt configuration. Resolved 2025-08-13.
- **Related CRs**: CR-214476898

### transduction-1984: Enable context fetching from managed slack channels on v2
- **Root cause**: V2 lacked Slack channel context fetching that v1 used for summaries.
- **Solution**: Created TransductionV2SauronChannelsSlackClient with Secrets Manager configs. Cross-account IAM access.
- **Impact**: Slack context available in v2 summaries. Resolved 2025-08-14.
- **Related CRs**: CR-214735400

### transduction-1978: Fallback on Maxis API for related items
- **Root cause**: Tickety sometimes fails to retrieve issue data linked to Saurons.
- **Solution**: Created MaxisIssueFetcher protocol with fallback. Added SIM client for AWS partitions.
- **Impact**: Reliable ticket data retrieval. Resolved 2025-09-12.
- **Related CRs**: CR-219164389

### TransductionWorkflows-150: Dynamic Question Engine (DQE) Migration
- **Root cause**: DQE workflow on v1 needed migration with unified event trigger system.
- **Solution**: Unified LLM event trigger, event filtering per workflow, summary refresh, CloudSec config, integration testing.
- **Impact**: All LLM workflows properly filter events. Resolved 2025-11-12.

### TransductionWorkflows-84: Compare and validate SLA metrics on v1 and v2
- **Root cause**: Needed validation that v2 meets/exceeds v1 performance before cutover.
- **Solution**: Compared LLM summary execution latency via CloudWatch dashboards.
- **Impact**: V1: 300-500s. V2: <100s. 3-5x improvement confirmed. Resolved 2025-12-15.

### OpRes-16710: Create metrics on Transduction v2 infrastructure
- **Root cause**: No monitoring parity between v1 and v2 during migration.
- **Solution**: Implemented SummaryGenerationDuration and SummaryNotGenerated metrics with AWS embedded metrics logger.
- **Impact**: Side-by-side monitoring enabled. Resolved 2025-10-01.
- **Related CRs**: CR-225119337

### OpRes-16755: Fix Sauron Action Items Fetcher Integration
- **Root cause**: New boto3 Sauron client from CR-225344928 incompatible with v2.
- **Solution**: Made SauronActionItemsFetcher optional with fallback mechanism.
- **Impact**: Integration tests passing. Resolved 2025-10-06.
- **Related CRs**: CR-225561781

### transduction-2013: Draft MCM for LLM summary migration
- **Root cause**: Needed formal change management plan for production migration.
- **Solution**: Drafted MCM-134637555 with pre-flight validation and SLA definitions.
- **Impact**: Structured migration approach approved. Resolved 2025-09-26.

### D280255785: Maxis API Onboarding
- **Root cause**: Transduction needed programmatic access to Taskei issues linked to Saurons.
- **Solution**: Onboarded 4 accounts with public folder access after security review.
- **Impact**: Enabled Maxis fallback for ticket retrieval. Resolved 2025-09-03.

---

## 2. LLM Summary Feature & Multitenancy

### D252109371: LLM Summary Milestone 1 - Multitenancy
- **Root cause**: LLM summary was single-tenant (CloudSec only), needed expansion to CloudOps, CorpSec, ORD.
- **Solution**: Documented onboarding steps. Built prompt configs per customer.
- **Impact**: Multi-tenant architecture established. Resolved 2025-08-14.

### transduction-1952: Fix LLM summary error on local development
- **Root cause**: is_log_dive_section_required required DDB access via Isengard role lacking permissions on cloud desktop.
- **Solution**: Added attribute_fetcher parameter to prompt/persona config, decoupling DDB dependency.
- **Impact**: Engineers can run LLM summary locally. Resolved 2025-08-31.
- **Related CRs**: CR-211776063

### OpRes-16590: Fix LLM summary workflow
- **Root cause**: Bug in LLM summary workflow.
- **Solution**: CR-221659255 published with fix.
- **Impact**: Workflow operational. Resolved 2025-09-19.
- **Related CRs**: CR-221659255

### TransductionWorkflows-83: Enable CloudSec summary in production (non-mutative)
- **Root cause**: Needed safe production validation before enabling full write access.
- **Solution**: Enabled in read-only mode in production.
- **Impact**: Production validation without data corruption risk. Resolved 2025-11-05.

### OpRes-16168: Enable Autoclose Sev3 Saurons for SGMS
- **Root cause**: SGMS tenant needed autoclose workflow on new infrastructure.
- **Solution**: Onboarded SGMS sauron tenant to autoclose workflow.
- **Impact**: SGMS Sev3 saurons auto-closed. Resolved 2025-09-05.

### OpRes-EMEA-117: Refine LLM Workflow Triggers
- **Root cause**: DQE/Summary triggered on all events instead of specific human-initiated ones.
- **Solution**: Replicated legacy event filtering (DQE on employee-updated action items, Summary on hover_and_comment).
- **Impact**: Reduced unnecessary LLM invocations. Resolved 2026-02-11.
- **Related CRs**: CR-249872559, CR-252059646, CR-252250906

### D395514874 / SECDEVOPS-16960: QA not always executing
- **Root cause**: N/A value handling logic overrode existing valid values.
- **Solution**: Modified logic to prevent overriding valid values while allowing N/A for empty fields.
- **Impact**: QA executes correctly for all values. Resolved 2026-03-02.
- **Related CRs**: CR-256425357

---

## 3. Rate Limiting & Throttling

### transduction-1722: Implement global rate limiting with Elasticache
- **Root cause**: Workflows overwhelmed Sauron API rate limits causing cascading DLQ accumulation.
- **Solution**: Global rate limit per task identifier per tenant using Elasticache.
- **Impact**: Prevented Sauron throttling cascades. Resolved 2025-05-19.
- **Related CRs**: CR-196274423

### transduction-1948: Fix token consumption calculation by rate limiter
- **Root cause**: Only counted input+output tokens, ignoring cache write/read tokens with Bedrock prompt caching.
- **Solution**: Corrected to use total_tokens field including cache tokens.
- **Impact**: Accurate rate limiting. Resolved 2025-07-31.
- **Related CRs**: CR-211553386

### D331078945: Decrease Sauron throttling by 50%
- **Root cause**: Redundant workflow executions on same events caused excessive API calls.
- **Solution**: Workflow deduplication (TaskDedupConfig, EventEmitter dedup check, @workflow decorator). 300s dedup window.
- **Impact**: Sauron throttling significantly reduced. 41 hours invested. Resolved 2026-01-09.
- **Related CRs**: CR-236176537

### D331078859: Create round robin mechanism to increase tokens
- **Root cause**: Single API key/role hitting token limits during high-load.
- **Solution**: Round robin mechanism across multiple token sources.
- **Impact**: Increased effective token throughput. Resolved 2025-11-05.

### V2139453187: llm_q_and_a ReadTimeoutError
- **Root cause**: botocore.exceptions.ReadTimeoutError not registered in RetryRegistry (only urllib3 version was).
- **Solution**: Registered botocore timeout exceptions with retry limit of 10.
- **Impact**: Q&A workflow resilient to Bedrock timeouts. Resolved 2026-03-16.
- **Related CRs**: CR-260600480

---

## 4. Epoxy Migration (Ticketing → Engage)

### D175265518 / transduction-1360: Migrate calls to EpoxyEngage
- **Root cause**: Glass API (EpoxyTicketing) on deprecation path for 2025.
- **Solution**: Migrated all API calls across 6 CRs. Tested wrong-team-automation and cloudops-pred-automation.
- **Impact**: No longer depends on deprecated Glass API. Resolved 2025-04-10.
- **Related CRs**: CR-180469572, CR-180668414, CR-181859554, CR-184458845, CR-184902220, CR-187664742

### TransductionWorkflows-33/34/35: EpoxyTicketing to EpoxyEngage (epic)
- **Root cause**: Legacy Glass API dependency needed removal.
- **Solution**: Identified affected routes. Consolidated under TransductionWorkflows-180.
- **Impact**: Migration plan tracked. Resolved 2025-11-12.

### TransductionWorkflows-5: Remove dependency to Epoxy Ticketing
- **Root cause**: TransductionWorkflows still had EpoxyTicketing references.
- **Solution**: Created workflow migration status report.
- **Impact**: Clear migration path documented. Resolved 2025-11-24.
