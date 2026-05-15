# Code Reviews Catalog — January to May 2026

**Author:** Serge Deugoue (sdeugoue)
**Period:** 2026-01 to 2026-05
**Total CRs in this period:** ~59 shipped + 3 open/pending

---

## 1. Epoxy Migration CRs

*(Completed in 2025)*

---

## 2. LLM Summary / Bedrock CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-236176537 | Add dedup logic to workflow decorator | Jan 2026 | Redis-based deduplication (773-line change), 21 revisions | Deduplication at decorator level for all workflows |
| CR-247794934 | Fix model selection to consider usecase_prompt | Jan 2026 | Fixed token counting for usecase_prompt parameter | SEV-2 V2059498983: model selection didn't account for usecase_prompt |
| CR-246913129 | Truncate ARIMA base_rationale | Jan 2026 | Pydantic field validator to truncate at 1024 chars | SEV-2 V2070140132: Claude 4 doesn't respect field size constraints |
| CR-247073340 | Fix sev2_downgrade: improve LLM prompt for JSON-only output | Jan 2026 | Prompt engineering for JSON-only output (242 changes) | — |
| CR-247112664 | Fix taskification workflow model selection for large content | Jan 2026 | Dynamic model selection for large content | — |
| CR-249872559 | Trigger LLM workflows on comments and action items | Feb 2026 | New workflows: start_sauron_comments_llm, start_sauron_actionitems_llm (309 changes) | Replicates FIFO queue behavior for comment/action item events |
| CR-252059646 | Disable start_sauron_comments_llm_workflow | Feb 2026 | Temporary disable to unblock pipeline (throttling) | — |
| CR-252250906 | Re-enable start_sauron_comments_llm_workflow with employee filter | Feb 2026 | Re-enabled with employee filter to prevent bot-triggered throttling | Filter bot events to prevent cascading triggers |
| CR-260646117 | Fix ExpiredToken error in Slack client | Mar 2026 | Moved get_slack_channels_client inside persona loop | Token expiration during long-running multi-persona workflows |
| CR-260599560 | Fix ExpiredToken error in Slack client (test) | Mar 2026 | Integration test for LLM summary with slack channel | — |
| CR-266129285 | Add CloudWatch alarm on LLM summary section count | Apr 2026 | Composite alarm for 0-section summaries (COE-385001 AI#7) | Per-tenant child alarms + parent composite; TreatMissingData: NOT_BREACHING |
| CR-266410613 | Upgrade empty sections alarm severity to SEV2.5 | Apr 2026 | Severity upgrade from SEV3 to SEV2.5 | — |
| CR-265895856 | Add canonical log line to LLM summary workflow | Apr 2026 | PENDING — structured observability event per workflow run | LLMSummaryObservabilityEvent with identity, timing, per-persona details |

---

## 3. Rate Limiting CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-257504614 | Disable rate limiting for polymer_client | Mar 2026 | Disabled rate limiting on polymer client | — |
| CR-260897920 | Add MAPS throttling retry support | Mar 2026 | Added MAPS-specific throttling retry in retry registry | defaultdict pattern for retry limits |

---

## 4. Kamerad CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-256689172 | Add instance type restrictions on ESC partition | Feb 2026 | Frontend instance restrictions for aws-eusc partition (92 changes) | Partition-aware UI restrictions |
| CR-253788310 | Update Python-pydantic to 2.x for FastAPI compatibility | Feb 2026 | Dependency upgrade for AWSSECKameradLambda | — |

---

## 5. Gruinard CRs

### Metrics Automation (OpRes-EMEA-175)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-259737413 | Fix MalformedQueryException in dashboard widgets | Mar 2026 | Monitoring fix for automation metadata dashboard | — |
| CR-260023063 | Bump DLQ alarm severity to SEV2.5 | Mar 2026 | Alarm severity upgrade for prod stage | — |
| CR-262434701 | Automate Gruinard time_saved metrics via ORDMetrics | Mar 2026 | EMF metrics (UnzipCount, CleanSweepSampleCount), OAM Links | EMF metrics for automated daily publishing; OAM for cross-account streaming |
| CR-262435172 | Onboard Gruinard to ORDMetrics | Mar 2026 | Athena view, static lookup table, TimeSavedPublisherLambda (148 changes) | Static lookup: UnzipCount=12min, CleanSweepSampleCount=6min per occurrence |
| CR-262485660 | Provide OAM sink access to gruinard accounts | Mar 2026 | Cross-account metric streaming for gamma and prod | — |
| CR-268890667 | Add VTDownload and AL4Download EMF metrics | Apr 2026 | Additional EMF metrics for download operations | — |

### Assembly Line Feature (OpRes-EMEA-186)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-264563413 | Add Assembly Line (AL4) as sample source | Apr 2026 | Search/download handlers using ByteBox client, CDK infra, React UI | Same UX pattern as existing VirusTotal integration |

### Sandbox Connectivity (OpRes-EMEA-137)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-266430198 | Gruinard Sandbox Connectivity | Apr 2026 | OPEN — Squid HTTP proxy, security-hardened EC2, DNS query logging | Defense-in-depth: permissions boundary, DNS logging, proxy access logging |
| CR-266997215 | Sandbox CDK Permissions + Log Groups | Apr 2026 | OPEN — SSM permissions, CloudWatch log groups, permissions boundary | 10-year log retention; SourceAccount condition on resource policies |

---

## 6. Transduction V2 Migration CRs

### Enriched Involved Services (Feb 2026)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-252242545 | Implement enriched sauron services workflow | Feb 2026 | Auto-enriches Sauron issues with involved services based on resolver groups (610 changes) | Tenant-specific service mappings; set operations for deduplication |
| CR-253535822 | Improvements on enriched sauron services | Feb 2026 | Refinements and cloudsec enablement | — |
| CR-253637539 | Disable enriched involved services workflow | Feb 2026 | Temporary disable (79 changes) | — |

### Q&A Migration (Feb 2026)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-254673752 | Q&A: complete migration | Feb 2026 | Migration to V2 with comment filtering (182 changes) | Filter only custom thread messages created on new infra |
| CR-255358074 | Revert Q&A migration | Feb 2026 | Reverted due to issues | — |
| CR-256155631 | Reapply Q&A migration | Feb 2026 | Re-applied after fix | — |
| CR-256425357 | Fix N/A value Q&A response override | Feb 2026 | Fixed override logic (256 changes) | — |
| CR-256179854 | Fix test: Use unique dedup ID per step in llm_q_and_a test | Feb 2026 | Test fix for deduplication | — |

---

## 7. Operational Fixes / SEV-2 Response CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-246913129 | Truncate ARIMA base_rationale | Jan 2026 | SEV-2 V2070140132: task failure rate above SLA | Pydantic validator truncation as lesser evil |
| CR-247794934 | Fix model selection to consider usecase_prompt | Jan 2026 | SEV-2 V2059498983: ARIMA task failed — context limit exceeded | Added usecase_prompt to token counting |
| CR-247139303 | Early return on akid enrichment workflow | Jan 2026 | Workflow optimization (133 changes) | — |
| CR-258215421 | Revert CTA deletion mechanism | Mar 2026 | Reverted problematic CTA deletion | — |
| CR-260600480 | Add botocore.ReadTimeoutError and ConnectTimeoutError to retry limits | Mar 2026 | Retry support for timeout errors | — |
| CR-260878889 | Use RIPHelperLocal in region_to_partition | Mar 2026 | Handle unknown partitions (46 changes) | — |
| CR-262472179 | Specify metapackage in RIPHelperLocal | Mar 2026 | Fixed non-deterministic region resolution | Explicit metapackage='RIPDataAllSQLite-1.0' |
| CR-272531561 | Add preDraft to MapsState enum | May 2026 | OPEN — SEV-2 V2188215578: new 'preDraft' state not in enum | — |

---

## 8. Infrastructure / CDK CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-247335410 | Split OnCall role inline policy into managed policies | Jan 2026 | 4 semantic policy groups (Compute, Messaging, Data, Infrastructure) | Avoid 10240 char inline policy limit |
| CR-247400783 | Revert Docker Lambda conversion | Jan 2026 | Restored zip-based Lambda deployment (211 changes) | Docker conversion caused Redis connectivity issues |
| CR-247540757 | Add suffix to EventBridge rule names (stack migration) | Jan 2026 | Avoid conflict during stack migration | — |
| CR-247542707 | Add suffix to EventBridge rule names (stack migration) | Jan 2026 | Resolve stack migration conflicts | — |
| CR-247785452 | Fix lambda suffix on replay script | Jan 2026 | Script fix | — |
| CR-254586093 | Add pipeline alarm blockers | Feb 2026 | Gate prod promotion with alarm checks | — |
| CR-255097863 | Use approval step instead of alarm blockers | Feb 2026 | Replaced alarm blockers with approval steps (61 changes) | Approval steps more reliable than alarm blockers |
| CR-256397973 | Add partition condition for Ingestion Lambda DLQ check | Feb 2026 | Partition-aware approval step | — |
| CR-256665078 | Fix CFN cross stack reference removal for ESC partition | Feb 2026 | ESC-specific fix | — |
| CR-256877686 | Remove temporary value on ESC | Feb 2026 | Cleanup | — |
| CR-259061217 | Update personal stacks broker | Mar 2026 | Personal stack fix | — |
| CR-259308735 | Add latency widgets to tenant dashboard | Mar 2026 | Dashboard improvement (55 changes) | — |
| CR-259334482 | Add QAndADDBReadOnlyRole for cloudsec prod | Mar 2026 | Cross-account DDB read access (97 changes) | Trust policy survives role recreation |
| CR-261592592 | Remove aws-it-security tenant to unblock prod | Mar 2026 | Tenant removal/rename to unblock deployments | — |
| CR-261597289 | Reduce ECS PROD max capacity to 30 | Mar 2026 | IP exhaustion mitigation (V2146072509) | Temporary: 65→30 until subnet capacity resolved |
| CR-261132274 | Remove caching on sts client | Mar 2026 | Fixed credential expiration issues | STS caching caused expired credentials |
| CR-268661583 | Migrate CloudFront Signer to V2 API + EXTERNAL_JS | Apr 2026 | Auth hardening (P376880545) | V2 properties after ...signerOptions spread to prevent override |

---

## 9. Other CRs

### SQS Fair Queues (Mar 2026)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-257529480 | Enable SQS Fair Queues for workflow task distribution | Mar 2026 | MessageGroupId based on workflow name, monkey-patch mechanism (210+ changes) | Fair distribution across workflow types |
| CR-259075773 | Fix Fair Queue Mechanism | Mar 2026 | Monkey patch SQS put method (150 changes) | — |

### Caching Refactoring (Mar 2026)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-257708051 | Cache get team configuration on sauron client | Mar 2026 | Caching with cache isolation, generalized boto3 client caching (286-line refactor) | Cache isolation across multiple clients; generalized caching method |

### Tenant Configuration (Feb 2026)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-253308207 | Load AWS credentials on personal stage | Feb 2026 | Script update for personal stage credentials |
| CR-254395458 | Disable SIM ingestion on corpsec tenant | Feb 2026 | Tenant configuration |
| CR-256410447 | Onboard assets tenant | Feb 2026 | New tenant onboarding |

### Deduplication (Jan 2026)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-242989449 | Re-enable link pace to sauron workflow | Jan 2026 | Workflow re-enablement | — |

### BrazilWorkspaceManagerCli (Apr 2026)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| *(No CR — direct commits)* | BrazilWorkspaceManagerCli initial commit | Apr 2026 | New CLI tool for managing Brazil workspaces (446 files) |

---

## Summary Statistics

| Category | Shipped | Open/Pending |
|----------|---------|--------------|
| LLM Summary / Bedrock | 12 | 1 |
| Rate Limiting | 2 | 0 |
| Kamerad | 2 | 0 |
| Gruinard (Metrics + AL4 + Sandbox) | 7 | 2 |
| Transduction V2 / Enriched Services | 3 | 0 |
| Q&A Migration | 5 | 0 |
| Operational Fixes / SEV-2 | 7 | 1 |
| Infrastructure / CDK | 17 | 0 |
| SQS Fair Queues | 2 | 0 |
| Caching | 1 | 0 |
| Other (Tenant config, tools) | 4 | 0 |
| **Total** | **~59** | **3** |
