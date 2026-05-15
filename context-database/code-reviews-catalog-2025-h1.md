# Code Reviews Catalog — January to June 2025

**Author:** Serge Deugoue (sdeugoue)
**Period:** 2025-01 to 2025-06
**Total CRs in this period:** ~56 (shipped) + 4 canceled

---

## 1. Epoxy Migration CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-180469572 | Add Epoxy engage client with replacement for glass API routes | Feb 2025 | Initial attempt to replace EpoxyTicketing with EpoxyEngage using boto3. CANCELED — needed rebase per reviewer feedback. | Refactored from raw requests+SigV4 to boto3 Session client |
| CR-180668414 | Add epoxy engage client | Mar 2025 | New EpoxyEngage boto3 client class (82 lines), unit tests, 10s timeout, 6 retries, eu-west-1 | Default to beta endpoint when STAGE env var not configured; boto3 Session client instead of raw requests |
| CR-181859554 | Update wrong team redirection workflow | Mar 2025 | Multi-package change to use EpoxyEngage in wrong team workflow. CANCELED — reviewer feedback on testing/structure. | Superseded by CR-184458845 |
| CR-184458845 | Update wrong team automation workflow to use epoxy engage | Apr 2025 | New handler with alias validation, fallback to old API, integration tests | Graceful fallback: try Engage → fall back to Ticketing for safe rollout |
| CR-187850929 | Cleanup wrong team automation workflow | Apr 2025 | Removed try/catch fallback (production validated), removed unused params | Fallback removed after production validation confirmed success |
| CR-188427992 | Cleanup unused lambdas and workflows | Apr 2025 | Removed epoxy-get-cti-in-rg lambda and OutreachKnownResearcher workflow (15+ months unused) | Infrastructure cleanup of dead code |
| CR-187664742 | Cloudops pred & Log dive automation → epoxy engage | Apr 2025 | Replaced EpoxyTicketing in 2 workflows, added typed client (mypy-boto3-epoxy-engage), new methods | Added update_ticket_by_id, add_correspondence_by_id, add_worklog_message_by_id methods |
| CR-189074139 | Use managed policy to access epoxy engage | Apr 2025 | Split inline policies into managed policies (exceeded 10240 char size limits) | Managed policies instead of inline to avoid IAM size limit |

---

## 2. LLM Summary / Bedrock CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-201969304 | Increase token budget on LLM workflows | Jun 2025 | Increased BEDROCK_DEFAULT_MAX_TOKENS_TO_SAMPLE from 1024 to 2048 | SEV-2 response: output was being truncated |
| CR-201540503 | Include custom attributes from LLM only if format is valid | Jun 2025 | Date format validation before sending to Sauron API | SEV-2 response: LLM output "N/A" for dates didn't match yyyy-mm-dd |
| CR-202549443 | Revert "fix: remove date questions" | Jun 2025 | Re-added date/timestamp questions to Sauron LLM config | Reverted premature removal |
| CR-202579005 | Handle attributes without actions | Jun 2025 | Handle case where LLM attributes have no associated actions | Error handling improvement |
| CR-202730882 | Wait for deployment date to be set before moving forward in llm test | Jun 2025 | Fixed integration test timing issue after CR-201540503 | Test reliability fix |
| CR-202794327 | Provide context on ticket for Q&A question | Jun 2025 | Added context to test ticket for Q&A question answering | Test fix for LLM accuracy |
| CR-202974350 | Fix incorrect type on custom attributes | Jun 2025 | Added timestamp type formatting, fixed CTA type mismatch | SEV-2 resolution: timestamps not handled properly |
| CR-203038925 | Attribute extraction timestamp | Jun 2025 | Additional timestamp handling improvements | Follow-up to CR-202974350 |

---

## 3. Rate Limiting CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-196274423 | Global rate limit for celery tasks | May 2025 | Redis-based rate limiter with Lua scripts (1930 changes), sauron_rate_limit decorator | Redis + Lua for atomic operations; per-task per-tenant rate limiting |
| CR-198219148 | Add bedrock task and ratelimiting with usage | May 2025 | Extended rate limit for dynamic usage (token-based), bedrock call task | Dynamic usage tracking for Bedrock token consumption |
| CR-199856893 | Separate bedrock token usage and rpm usage | Jun 2025 | Token/RPM separation in rate limiter | Separate tracking for tokens vs requests per minute |
| CR-200271658 | Fix Sauron and bedrock rate limit | Jun 2025 | Rate limiter bug fixes (409 changes) | Multiple bug fixes in rate limiting logic |
| CR-200319764 | Rate limiter improvements + fix bedrock CW metrics | Jun 2025 | Linear backoff with jitter, TTL reset fix | Formula: wait_time = base_wait_time * (1 + backoff_factor * retry_count) * (1 + jitter) |
| CR-200491001 | Prevent rate limit TTL from being reset | Jun 2025 | Bug fix: TTL was reset at each increment | Fixed TTL persistence across increments |
| CR-200595023 | Reschedule task when rate limit hits | Jun 2025 | Replaced time.sleep with Celery task rescheduling (307 changes) | Better worker utilization: tasks rescheduled instead of blocking |

---

## 4. Kamerad CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-177699051 | Replace DnsValidatedCertificate with Certificate | Feb 2025 | Deprecated CDK construct replacement across frontend, infrastructure, service stacks | Certificate + CertificateValidation.fromDns() pattern |
| CR-203264473 | Create new CN isengard accounts | Jun 2025 | New beta/prod accounts in China partition for ESC experiment | Preparation for EUSC partition expansion |
| CR-203323159 | Reduce suffix name length on test CN accounts | Jun 2025 | Account name too long fix (changed "esc-experiment" → "-esc-exp") | Character limit workaround |
| CR-204281413 | Deploy kamerad to cn accounts for deployment test | Jun 2025 | Full stage configs for beta/prod ESC experiment | Test deployment in preparation for ESC migration |
| CR-205917076 | Use transduction dns account for dns config | Jul 2025 | DNS configuration for ESC experiment accounts | DNS delegation setup |
| CR-206341637 | Specify partition on lambda execution role | Jul 2025 | Partition-aware IAM for lambda execution role | Required for multi-partition support |

---

## 5. Gruinard CRs

*(No Gruinard CRs in H1 2025)*

---

## 6. Transduction V2 Migration CRs

*(V2 migration work began in H2 2025)*

---

## 7. Operational Fixes / SEV-2 Response CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-193491360 | Exclude problematic sauron from sortify sauron search query | May 2025 | Excluded problematic sauron from search query causing issues | Quick fix for alarm V1761473923 |
| CR-192819307 | Handle case when action item has no tags | Apr 2025 | Fixed None tags causing error in dynamic question engine | Used bool(item.get("tags")) pattern |
| CR-192836805 | Add retry/backoff on metrics extraction | Apr 2025 | Adaptive retry mode with max 3 attempts for CloudWatch throttling | SEV-2 response: boto3 adaptive retry mode |
| CR-201540503 | Include custom attributes from LLM only if format is valid | Jun 2025 | SEV-2 V1810417489: invalid date format from LLM | Date format validation before Sauron API call |
| CR-201969304 | Increase token budget on LLM workflows | Jun 2025 | SEV-2 V1813170528: LLM output truncated | Token budget 1024→2048 |
| CR-202974350 | Fix incorrect type on custom attributes | Jun 2025 | SEV-2 V1810417489: timestamps not handled properly | Added timestamp type to AttributeTypes enum |

---

## 8. Infrastructure / CDK CRs

| CR | Title | Month | Description | Design Decisions |
|----|-------|-------|-------------|-----------------|
| CR-189273011 | Remove unused workflows | May 2025 | Removed enrich_cves_from_tickets, rb-SauronAPI alarm, opres-sev2-helper | No successful runs in 2+ years |
| CR-192613058 | Add policy to dlq redrive role | Apr 2025 | Added enrich-sauron-reporter-director lambda to DLQ redrive role | DLQ replay enablement |
| CR-192617146 | Add policy to dlq redrive role (cloudsec) | Apr 2025 | Added cloudsec-taskification-ingestion-lambda to DLQ redrive role | DLQ replay enablement |
| CR-201774119 | Add role to redrive dlq | Jun 2025 | Added role for DLQ redrive operations | Operational access |
| CR-203004756 | Use transduction workflows service account in outbound topic ARN | Jun 2025 | Fixed outbound topic ARN to use correct service account | Configuration fix |

---

## 9. Other CRs

### Onboarding / Training (Jan 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-172337417 | [BT101] Implement subtract function | Jan 2025 | Builder Tools training exercise (Java calculator) |
| CR-172357639 | [BT101] Fix bug on pipeline integration testing | Jan 2025 | Builder Tools training — null check for divide operands |
| CR-173501395 | [BT102] Update table print dependencies | Jan 2025 | Builder Tools training — dependency version upgrade |
| CR-173501287 | [BT102] Update table print dependency | Jan 2025 | CANCELED — superseded by CR-173501395 |
| CR-173942186 | Update sauron when CR details are inaccessible | Jan-Feb 2025 | First production fix — private packages causing silent failures in fix validation workflow |

### Autoclose SEV-3 Workflow (May 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-191869287 | Implement autoclose sev3 workflow | May 2025 | Celery workflow task, secrets manager access for Slack webhook |
| CR-194877955 | Fix send slack messages from celery workers | May 2025 | SecretString extraction fix, is_prod() check |

### Test Maintenance (Jun 2025)

| CR | Title | Month | Description |
|----|-------|-------|-------------|
| CR-201721345 | Skipping cve tests temporarily | Jun 2025 | CVE tests failing on beta, blocking pipeline |
| CR-201769802 | Avoid updating next on call state when current state is dropped or empty | Jun 2025 | State machine fix for oncall workflow |

---

## Summary Statistics

| Category | Shipped | Canceled |
|----------|---------|----------|
| Epoxy Migration | 5 | 3 |
| LLM Summary / Bedrock | 8 | 0 |
| Rate Limiting | 7 | 0 |
| Kamerad | 6 | 0 |
| Operational Fixes | 6 | 0 |
| Infrastructure / CDK | 5 | 0 |
| Autoclose Workflow | 2 | 0 |
| Onboarding | 3 | 1 |
| Test/Other | 3 | 0 |
| **Total** | **45** | **4** |
