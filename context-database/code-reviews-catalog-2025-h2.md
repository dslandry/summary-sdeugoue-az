# Code Reviews Catalog — July to December 2025

**Author:** Serge Deugoue (sdeugoue)
**Period:** 2025-07 to 2025-12
**Total CRs in this period:** ~106 shipped

---

## 1. Epoxy Migration CRs

*(Epoxy migration completed in H1 2025)*

---

## 2. LLM Summary / Bedrock CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-205757981 | LLM Summary: Helper configurability | Jul 2025 | Per-tenant prompt customization (271 changes) | Configurable prompt personas per tenant |
| CR-205921277 | Prompt config: Raise Error when mapping created but module missing | Jul 2025 | Validation for misconfigured tenants | Fail-fast on missing prompt config modules |
| CR-204270944 | LLM Summary transduction workflows migration | Jul 2025 | Core LLM summary implementation (1,130+ changes), integration tests | Celery task with configurable prompt personas |
| CR-206353054 | Enable LLM summary on transduction test tenant | Jul 2025 | First tenant enablement | Test tenant validation before production |
| CR-206359803 | Fix autoclose sev3 workflow | Jul 2025 | Bug fix for autoclose workflow | — |
| CR-211553386 | Update bedrock token usage calculations | Jul 2025 | Correct token calc: input + output + cache_write + (cache_read/10) | Token counting includes prompt caching tokens |
| CR-211573387 | Remove worklog update from llm summary | Jul 2025 | Cleanup of unnecessary worklog update | — |
| CR-211299988 | Handle unauthorized tickets on llm summary workflow | Jul 2025 | Error handling for unauthorized ticket access | Graceful handling instead of failure |
| CR-213679166 | Use sauron attributes to fetch log dive exist condition | Aug 2025 | Removed DDB dependency, reads from customFields directly | Eliminated unnecessary database queries |
| CR-213751439 | Overwrite transduction v1 LLM summary | Aug 2025 | Cross-account role assumption, author-agnostic comment search | V2 assumes V1 role to overwrite legacy summaries |
| CR-214476898 | Move context builder config to prompt configuration | Aug 2025 | Refactoring (287 changes) | Centralized configuration |
| CR-214691519 | Fix hard coded account on legacy overwrite | Aug 2025 | Bug fix for hardcoded account ID | — |
| CR-214735400 | Enable slack channels on transduction v2 | Aug 2025 | Slack integration for summary notifications (290 changes) | — |
| CR-214961628 | Enable llm workflows on cloudsec beta | Aug 2025 | Beta enablement for CloudSec tenant | — |
| CR-215999401 | Push cloudwatch metrics on LLM summary | Aug 2025 | SLA metrics, per-persona timing (185 changes) | — |
| CR-225119337 | Push LLM summary SLA metrics, disable sauron update in prod | Oct 2025 | Write-only metrics mode for safe validation | Metrics-only mode before enabling mutations |
| CR-225304911 | Use custom parser on transduction v2 llm summary | Oct 2025 | Custom summary parser for structured personas | — |
| CR-225332632 | Use Summary parser only on structured personas | Oct 2025 | Parser only when persona is structured (128 changes) | — |
| CR-225561781 | Use optional sauron action items fetcher | Oct 2025 | Optional fetcher on question section compute | — |
| CR-226374232 | Use custom metrics logger | Oct 2025 | Custom metrics logger (138 changes) | — |
| CR-226569018 | Avoid writing summary only on cloudsec tenant in prod | Oct 2025 | Safe production rollout (92 changes) | Write-only metrics, no mutations in prod |
| CR-226647759 | Format + Change sauron priority to medium | Oct 2025 | Priority change | — |
| CR-232184816 | Log sauron alias on llm summary start | Nov 2025 | Logging improvement | — |
| CR-235446675 | Enable LLM summary on cloudsec | Nov 2025 | Production enablement (metrics-only initially) | No mutative actions; only SLA metrics collected |
| CR-235914774 | Introduce 5 min delay on llm workflow trigger delivery | Nov 2025 | Event coalescing mechanism (300s countdown) | Prevent missed sauron update events |
| CR-236136853 | Revert 5 min delay | Nov 2025 | Reverted due to issues | — |
| CR-237662337 | Fallback to claude 4 model when input is too long | Nov 2025 | Claude 4 fallback for large inputs (1M context) | SEV-2 response: model selection not working for large inputs |

---

## 3. Rate Limiting CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-211998368 | Rate limiter improvements | Jul 2025 | Removed backoff/max retries, overflow scheduling | Overflow scheduling for future task execution |
| CR-212024987 | Fix rate limiter | Jul 2025 | Exception config fix | — |
| CR-209025334 | Fix bedrock limit quota on transductionWorkflows Beta | Jul 2025 | Updated limit quota for bedrock claude 3.7 | — |
| CR-221835120 | Disable bedrock rate limit | Sep 2025 | Temporarily disabled to maximize TPS | — |
| CR-241743914 | Remove python-lupa dependency | Dec 2025 | Removed lupa blocking pipeline, mock-based tests | Replaced Lua script tests with mock-based approach |
| CR-241942290 | Simplify Rate limiter + add tests with mocks | Dec 2025 | Removed basic rate limiter, forced linear, simplified decorator | Consolidated to single linear rate limiter implementation |
| CR-242730844 | Set TPS to 1 on Polymer GetCrDetails | Dec 2025 | Added Polymer rate limiting after SEV-2 throttling | SEV-2 V2043753818: TooManyRequestsException |
| CR-242769065 | Disable sticky key on maps prioritization workflow | Dec 2025 | Reduced ThrottlingException retry from 100→30 | — |

---

## 4. Kamerad CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-206393740 | Remove test prod account from pipeline | Jul 2025 | Pipeline cleanup | — |
| CR-206408872 | Move test build account to end of pipeline | Jul 2025 | Pipeline reorganization | — |
| CR-219637435 | Add ESC beta account on pipeline | Sep 2025 | Pipeline configuration (120 changes) | — |
| CR-220804224 | Remove beta-eusc stage from pipeline | Sep 2025 | Pipeline cleanup | — |
| CR-224610470 | Add Kamerad ESC beta account to DNS | Sep 2025 | DNS delegation for ESC beta | — |
| CR-227020456 | Upgrade aws cdk lib for ESC | Oct 2025 | CDK compatibility (87 changes) | — |
| CR-229354807 | Update PythonMidwayInterceptor for ESC | Oct 2025 | Dependency updates for EUSC partition | — |
| CR-229427432 | Add THF region to kamerad instance stack | Oct 2025 | Region support for eusc-de-east-1 | — |
| CR-229473252 | Partition expansion: EUSC - beta | Oct 2025 | Full beta deployment (107 files) | — |
| CR-229876114 | Enable Kamerad in prod on ESC partition | Oct 2025 | Production deployment, removed bake/alarm steps on THF | No baseline for new partition → skip bake/alarm |
| CR-230959831 | Use t3.small open search on eusc prod | Oct 2025 | Instance type (r6g.large not available in EUSC) | — |
| CR-232679145 | Fix kamerad instance start on eusc | Nov 2025 | cfn-init S3 endpoint bug workaround, ECR URL fix | Used AWS CLI for artifact download; manual domain suffix for eusc-de-east-1 |
| CR-233810482 | Prevent role creation without association list | Nov 2025 | Frontend validation fix (SEV-2 V1991787602) | — |
| CR-234534486 | Change opensearch instance on eusc | Nov 2025 | Instance configuration change | — |

---

## 5. Gruinard CRs

*(No Gruinard CRs in H2 2025)*

---

## 6. Transduction V2 Migration / CloudSec Onboarding CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-213223112 | Use log_dive_exists as sauron team attribute | Aug 2025 | Moved condition from DDB to Sauron CTA | Consistency: all data from Sauron directly |
| CR-213476863 | Parse boolean Q&A attributes | Aug 2025 | Boolean parsing for Q&A attributes | — |
| CR-213523819 | Create tenant oncall role and grant ddb access | Aug 2025 | OnCall IAM role with DDB read access | 60-minute federation timeout, minimal permissions |
| CR-214963872 | Grant read/write access to secrets to oncall role | Aug 2025 | Secrets access for oncall role | — |
| CR-214984788 | Revert "Grant read/write access to secrets to oncall role" | Aug 2025 | Reverted due to issues | — |
| CR-215070423 | Fix slack channels use and Secret access | Aug 2025 | Fixed permissions on worker and oncall roles | — |
| CR-215946550 | Fix import | Aug 2025 | Import fix (2 changes) | — |
| CR-215963011 | Fix access to sauron channels role | Aug 2025 | Role access fix | — |
| CR-217948760 | Disable llm summary on cloudsec beta | Aug 2025 | Temporary disable for debugging | — |

---

## 7. Operational Fixes / SEV-2 Response CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-209836263 | Increase evaluation period for ECS max capacity alarm | Jul 2025 | Alarm tuning | — |
| CR-210066680 | Provide appconfig permission to oncall role | Jul 2025 | AppConfig access for oncall | — |
| CR-211528792 | Fix on call role permissions | Jul 2025 | Permission fix | — |
| CR-211761492 | Fix app config policy on oncall role | Jul 2025 | Fixed missing appconfig: service prefix in ARN | — |
| CR-228587429 | Handle operation playbook events on sauron ingestion | Oct 2025 | Fetch operation playbooks on ingestion event | — |
| CR-228411333 | Remove circuit breaker on flower and metrics | Oct 2025 | Circuit breaker removal | — |
| CR-228130606 | Disable appsec one click workflow on transduction test tenant | Oct 2025 | Workflow disable | — |
| CR-238358397 | Increase soft time limit on task executions | Dec 2025 | 5 min → 15 min due to high bedrock latency | Temporary measure pending bedrock fix |
| CR-238394940 | Disable FedRAMP workflow on transduction v2 | Dec 2025 | Disabled broken workflow blocking pipeline | — |

---

## 8. Infrastructure / CDK CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-210716739 | Create service account secrets from CDK | Jul 2025 | CDK-managed secrets | — |
| CR-210737990 | Remove default secret value | Jul 2025 | Security improvement | — |
| CR-218664887 | Fix secret names | Sep 2025 | Secret name consistency | — |
| CR-218685975 | Add default value and remove v2 on metric name | Sep 2025 | Metric naming fix | — |
| CR-218693412 | Keep secret names consistent across all stages and partitions | Sep 2025 | Cross-partition consistency | — |
| CR-218739570 | Fix env vars | Sep 2025 | Environment variable fixes | — |
| CR-220581033 | Fix src imports | Sep 2025 | Import path fixes | — |
| CR-220863039 | Emit usage metric only after boto3 call | Sep 2025 | Metric timing fix | — |
| CR-220887336 | Remove boto3 push metric hook | Sep 2025 | Disabled metrics event handler | — |
| CR-220893533 | Push cloudwatch metrics after boto3 call | Sep 2025 | Re-enabled metrics with proper timing | Prevents pushing CW metrics when boto3 calls fail |

---

## 9. Other CRs

### Round-Robin Bedrock Scheduling (Sep-Nov 2025)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-223370699 | Create tenant service quota accounts | Sep 2025 | CDK for multiple Isengard accounts per tenant (655 changes) | Worker → Tenant Role → Multiple Service Quota Roles → Distributed Bedrock Quotas |
| CR-229659049 | Round robin scheduling on service quota accounts | Oct 2025 | ExtendedQuotaManager with Redis persistence, sticky sessions (404 changes) | Redis-based persistence for account rotation; sticky session support |
| CR-230936548 | Enable bedrock round robin on multiple workflows | Oct 2025 | Enabled on ir_agent, gatekeeper_of_mordor, task_suggestions | — |
| CR-230941719 | Service quota accounts enabled on cloudsec | Oct 2025 | Production enablement | — |
| CR-233836323 | Enable round robin by default | Nov 2025 | Default enablement (disabled on prompt caching calls) | Prompt caching incompatible with round-robin |
| CR-238623984 | Enable round robin on Q&A | Dec 2025 | Extended to Q&A workflow | — |

### Concurrency Control (Aug 2025)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-212984067 | Create concurrency decorator | Aug 2025 | ConcurrencyMode enum, @lock_task decorator, blocking/non-blocking lock managers | BLOCKING waits for release; NON_BLOCKING fails fast |

### Autoclose SEV-3 Workflow (Jul-Sep 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-206359803 | Fix autoclose sev3 workflow | Jul 2025 | Bug fix |
| CR-216221347 | Fix autoclose workflow | Aug 2025 | Workflow fix + integration tests (141 changes) |
| CR-217675188 | Enable autoclose sev3 on SMGS tenant | Aug-Sep 2025 | SMGS beta enablement |
| CR-217877935 | Fix smgs team id on beta | Aug 2025 | Team ID fix |
| CR-217906647 | Disable autoclose on smgs | Aug 2025 | Temporary disable |
| CR-217921744 | Fix SMGS tenant team id on sauron | Aug 2025 | Team ID fix |
| CR-217953660 | Re-enable autoclose on smgs | Aug 2025 | Re-enabled after fix |
| CR-218106870 | Enable autoclose on smgs prod | Sep 2025 | SMGS prod enablement |
| CR-236989089 | Add metrics to autoclose sev3 workflow | Nov 2025 | CloudWatch metrics for workflow tracking |
| CR-237194923 | Fix metrics on autoclose workflow | Nov 2025 | Standardized metric emission with emit_workflow_action_metric |

### Embargo Workflows (Jul 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-210237786 | Use sauron search celery task on embargo_early_alert | Jul 2025 | Migrated to celery tasks |
| CR-210456060 | Fix sauron call in embargo_early_alert | Jul 2025 | Bug fix |
| CR-210470140 | Fix embargo_notify_lifts workflow | Jul 2025 | Bug fix |
| CR-210697972 | Use celery task to update sauron on embargo early alert | Jul 2025 | Celery migration |
| CR-219117774 | Handle resource not found exception on embargo notification | Sep 2025 | Error handling |

### Maxis API Integration (Sep 2025)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-219164389 | Onboard Maxis API and add fallback mechanism | Sep 2025 | MaxisIssueFetcher protocol, fallback when Tickety fails (771 changes) | Protocol-based design; automatic fallback |

### Boto3 Client Refactoring (Nov 2025)

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-231604946 | Boto3 client hooks refactor | Nov 2025 | Moved clients to base task, monitoring hooks, bedrock mixin (663 changes) | Separated concerns: base task, bedrock mixin, monitoring hooks |

### Ingestion & Misc (Jul-Dec 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-210535850 | Remove direct sauron client calls from ingestion tasks | Jul 2025 | Cleanup |
| CR-210451328 | Add missing enum value on tickety event | Jul 2025 | Enum fix |
| CR-210537199 | Add missing enum values to TicketEventActionAttribute | Jul 2025 | Enum fix |
| CR-218728390 | Use SortifySettingsRepository in sortify_process_single_sauron | Sep 2025 | Refactoring |
| CR-220607990 | Skip LLM summary tests on cloudsec momentarily | Sep 2025 | Test skip |
| CR-221659255 | Fix LLM summary workflow | Sep 2025 | Workflow fix (257 changes) |
| CR-222553742 | Filter primary items not existing on llm workflows | Sep 2025 | Null check for primaryItem |
| CR-217905313 | Provide a new name to new task killed alarm | Aug 2025 | Alarm naming |
| CR-217928701 | Remove dimension and change metric name on task killed | Aug 2025 | Metric fix |
| CR-239033406 | Extract ticket ID from link | Dec 2025 | URL parsing for ticket IDs |

---

## Summary Statistics

| Category | Count |
|----------|-------|
| LLM Summary / Bedrock | 27 |
| Rate Limiting | 8 |
| Kamerad ESC | 14 |
| Round-Robin Scheduling | 6 |
| CloudSec Onboarding | 9 |
| Autoclose Workflow | 10 |
| Embargo Workflows | 5 |
| Operational Fixes | 9 |
| Infrastructure / CDK | 10 |
| Other (Maxis, Boto3, Misc) | 8 |
| **Total** | **~106** |
