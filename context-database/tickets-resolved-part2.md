# Resolved Tickets — sdeugoue (Jan 2025 – May 2026) — Part 2

> Themes 5-8: Kamerad ESC, Gruinard, SEV-2 Incidents, Operational Improvements
> See tickets-resolved-part1.md for themes 1-4

---

## 5. Kamerad ESC Deployment

### D210196712 / Kamerad-118: Audit Codebase for multi-partition enabling
- **Root cause**: Kamerad needed ESC deployment but dependencies were unclear.
- **Solution**: Audited all dependencies. Created Quip doc. Identified 2 risky deps: Quarry (confirmed available) and ELBv2 (294 days late, workaround via ELBv1).
- **Impact**: Clear dependency map for ESC migration. Resolved 2025-03-13.

### OpRes-EMEA-57: Investigate Kamerad EUSC OpenSearch Lambda-Fault-Count-Warning
- **Root cause**: Lambda getting 502 Bad Gateway when indexing to OpenSearch in EUSC partition.
- **Solution**: Fixed as part of ESC partition expansion work.
- **Impact**: Kamerad EUSC OpenSearch indexing operational. Resolved 2026-01-19.

### OpRes-EMEA-119: Kamerad EUSC - UX Improvements
- **Root cause**: Users selecting wrong instance types (only c7i.4xlarge on ESC) and missing Quarry UI link.
- **Solution**: Enforced c7i.4xlarge as only option. Added Quarry ESC UI link.
- **Impact**: Improved EUSC user experience. Resolved 2026-03-06.
- **Related CRs**: CR-256689172

### OpRes-21137: Need S3 access to CN partition for Kamerad
- **Root cause**: Cloud Security Response team needed S3 upload access on Kamerad bucket in CN partition.
- **Solution**: Created S3Uploader role on Isengard for account 212320267879.
- **Impact**: CN partition file uploads enabled. Resolved 2026-03-10.

---

## 6. Gruinard Operations

### OpRes-EMEA-175: Automate Gruinard metrics
- **Root cause**: Monthly metrics required manual AR run consuming 1 hour/month developer time.
- **Solution**: Onboarded Gruinard as ORDMetrics tenant. Created GruinardTableStack with Athena view, lookup table, TimeSavedPublisherLambda. Added EMF metrics in Lambdas with CloudWatch OAM Link.
- **Impact**: Eliminated manual monthly task. Metrics auto-published daily. Resolved 2026-03-25.
- **Related CRs**: CR-262435172, CR-262434701

---

## 7. SEV-2 Incident Responses

### V1810417489, V1813170528 (Jun 2025) — Sauron Rate Limiting Cascade
- **Root cause**: Transduction workflows exceeded Sauron API rate limits causing cascading DLQ accumulation across ~15 workflows simultaneously.
- **Solution**: DLQ replay after throttling subsided. Global rate limiting (transduction-1722) already deployed prevented recurrence at same scale.
- **Impact**: ~15 DLQ alarms resolved. Led to further rate limiting improvements.

### V1879137848 (Jul 2025) — Rate Limiter Overflow
- **Root cause**: increment_by value (13211) exceeded max_requests configuration (6) in rate limiter.
- **Solution**: Rate limiter fixed, broadcast fixed, queue cleaned.
- **Impact**: Pipeline unblocked. Rate limiter configuration corrected.

### V1991787602, V2015876388 (Nov 2025) — Task Failures Rate Above SLA
- **Root cause**: Workflow task failure rate exceeded SLA thresholds in production.
- **Solution**: Platform stabilization and pipeline fixes (CR-237809272, CR-238604985).
- **Impact**: Task failure rates returned to within SLA.

### V2043753818 (Dec 2025) — Pipeline Blockage / Task Failures
- **Root cause**: AppConfig CDK deployment issues and Isengard account problems for EUSC.
- **Solution**: CR-241246597 fixed Isengard account issue. Pipeline unblocked after ORD-84050 resolved.
- **Impact**: Pipeline restored. Deployments resumed.

### V2059498983, V2070140132 (Jan 2026) — Bedrock Throttling / DLQ Accumulation
- **Root cause**: Bedrock API throttling during high-load period. ~30+ operational tickets in single oncall shift.
- **Solution**: DLQ redrives. Dedup mechanism (CR-236176537) deployed to reduce load.
- **Impact**: Workflows recovered. Dedup reduced future throttling incidents.

### V2146072509 (Mar 2026) — LLM Q&A ReadTimeoutError
- **Root cause**: botocore.exceptions.ReadTimeoutError not registered in RetryRegistry, causing immediate failure instead of retry.
- **Solution**: CR-260600480 registered botocore timeout exceptions with retry limit of 10.
- **Impact**: Q&A workflow resilient to transient Bedrock timeouts. DLQ cleared.

### V2188215578 (May 2026) — Transduction Still Uses Epoxy Ticketing
- **Root cause**: Legacy EpoxyTicketing code paths still present despite migration.
- **Solution**: CR-272226742 (delete SIM ingestion handler), CR-272486868 (remove Epoxy Ticketing lambdas), CR-272489969 (delete integration tests).
- **Impact**: Complete removal of EpoxyTicketing dependency. Confirmed no new Epoxy calls 2026-05-06.

---

## 8. Operational Improvements

### OpRes-14913: Handle Workflows using SIM events
- **Root cause**: Multiple workflows depended on deprecated SIM events instead of Tickety event stream.
- **Solution**: Migrated workflows to ticket events. Translated SIM folder concepts to resolver groups.
- **Impact**: Workflows independent of deprecated SIM events. Resolved 2025-05-16.
- **Related CRs**: CR-191869287

### OpRes-14912: Handle Unused workflows
- **Root cause**: Three workflows had no usage in 24 months.
- **Solution**: Removed unused workflows and triggers.
- **Impact**: Reduced maintenance burden. Resolved 2025-05-09.
- **Related CRs**: CR-189273011

### OpRes-14933: Migrate AutoClose Sev3 to TransductionWorkflows
- **Root cause**: AutoClose Sev3 on legacy infrastructure needed migration.
- **Solution**: Migrated to TransductionWorkflows with Tickety event triggers.
- **Impact**: Workflow operational on new platform. Resolved 2025-05-09.

### TransductionWorkflows-173: Workflows missing usage metrics - autoclose_sev3
- **Root cause**: No CloudWatch metrics tracking autoclose_sev3 executions.
- **Solution**: Added count metric emission after workflow completion.
- **Impact**: Workflow activity monitored. Resolved 2025-11-25.
- **Related CRs**: CR-236989089

### OpRes-EMEA-87: Remove Python-lupa dependency
- **Root cause**: Cython 3.2.1 upgrade broke Python-lupa-2.2 compatibility, blocking builds.
- **Solution**: Removed Python-lupa from Config, commented out rate limiter test files.
- **Impact**: Build unblocked. Resolved 2025-12-18.
- **Related CRs**: CR-241743914

### V1804900819: sauron-summary-generation DLQ — 'str' has no 'get'
- **Root cause**: Oncall activity redacted ("REMOVED BY TRANSDUCTION") but code parsed as dict.
- **Solution**: Added check on oncall activity value. Added get_updated_sauron() for fresh data.
- **Impact**: Summary generation resilient to redacted fields. Resolved 2025-06-12.
- **Related CRs**: CR-201355304, CR-201535157

### V1810624732: oncall-activity DLQ — LLM output parsing failure
- **Root cause**: LLM output missing expected tags (one-off format issue).
- **Solution**: Added retry mechanism (max 3 retries) for invalid LLM output format.
- **Impact**: Workflow resilient to occasional LLM format issues. Resolved 2025-06-12.
- **Related CRs**: CR-201727976

### V1804895024: wrong-team-automation InvalidInputException
- **Root cause**: Workflow set next oncall state when current state was empty or dropped.
- **Solution**: Only set next oncall state if current is neither empty nor dropped.
- **Impact**: No longer fails on edge case states. Resolved 2025-06-13.
- **Related CRs**: CR-201769802

### OpRes-15103: cloudhound-ticket-ingestion KeyError 'host_region'
- **Root cause**: ASEM events lack 'host_region' field. Missing effectiveCreateDate also caused failures.
- **Solution**: Added JSON event validation for required attributes. Handled missing fields.
- **Impact**: Ingestion handles diverse event formats. Resolved 2025-05-06.
- **Related CRs**: CR-193480043, CR-194030902

### OpRes-15106: sortify SAURON-339955 too large
- **Root cause**: Specific sauron too large for sortify processing.
- **Solution**: Excluded problematic sauron from search query.
- **Impact**: DLQ stopped growing. Resolved 2025-05-09.
- **Related CRs**: CR-193491360

### V2125684626 / OpRes-21055: process_attributes multiselect validation failure
- **Root cause**: Invalid JSON in multiselect field 'log_pull_tools_used'.
- **Solution**: Hot fix CR-258215421. Long-term multiselect support via CR-258436047.
- **Impact**: Attribute processing handles multiselect correctly. Resolved 2026-03-06.
- **Related CRs**: CR-258215421, CR-258436047

### D182828348 / transduction-1396: Fix validation - private packages silent failure
- **Root cause**: Validation workflow silently failed on private packages.
- **Solution**: Fixed error handling for private packages.
- **Impact**: Validation failures properly reported. Resolved 2025-01-31.
- **Related CRs**: CR-173942186

### D240659190: Migrate CloudHound ingestion to transduction workflows
- **Root cause**: CloudHound ingestion depended on deprecated SIM events.
- **Solution**: Migrated to Tickety event stream on TransductionWorkflows.
- **Impact**: Modern event infrastructure. Resolved 2026-03-09.

### V2016123959: Task link_pace_to_sauron failed
- **Root cause**: Workflow tried to update sauron without permissions (NotAllowedException).
- **Solution**: Added logging and handled NotAllowedException gracefully.
- **Impact**: NotAllowedException no longer reaches DLQ. Resolved 2025-12-12.
- **Related CRs**: CR-240046951

### OpRes-17466: Ensure tasks not executed beyond scheduled frequency during throttling
- **Root cause**: gatekeeper_of_mordor executed 111 times instead of scheduled 4 during Bedrock throttling.
- **Solution**: Lock.SKIP, Lock.WAIT, and deduplication in @lock/@workflow annotations.
- **Impact**: Scheduled workflows execute at correct frequency. Resolved 2026-03-05.

---

## Summary Statistics

| Metric | Value |
|--------|-------|
| Total resolved tickets | ~60+ |
| Major projects completed | V1→V2 migration, Epoxy migration, Rate limiting, Kamerad ESC |
| SEV-2 incidents resolved | 11 (Jun 2025 – May 2026) |
| Code Reviews published | 40+ CRs |
| Key performance gain | LLM summary latency 3-5x improvement (300-500s → <100s) |
| Key reliability gain | Sauron throttling significantly reduced via dedup + rate limiting |
| Key deprecation | EpoxyTicketing fully removed (May 2026) |
