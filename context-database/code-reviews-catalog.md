# Code Reviews Catalog — Complete Index

**Author:** Serge Deugoue (sdeugoue)
**Team:** AWS Security Operational Research (Transduction / OpRes EMEA)
**Tenure:** January 2025 – May 2026 (17 months)
**Total Code Reviews Shipped:** ~194
**Total Canceled:** ~7

---

## Files

- [code-reviews-catalog-2025-h1.md](./code-reviews-catalog-2025-h1.md) — Jan–Jun 2025 (~49 CRs)
- [code-reviews-catalog-2025-h2.md](./code-reviews-catalog-2025-h2.md) — Jul–Dec 2025 (~106 CRs)
- [code-reviews-catalog-2026.md](./code-reviews-catalog-2026.md) — Jan–May 2026 (~62 CRs)

---

## Project Themes Summary

| # | Project | Period | Key CRs | Impact |
|---|---------|--------|---------|--------|
| 1 | Epoxy Migration | Feb–Apr 2025 | 8 CRs (5 shipped, 3 canceled) | Migrated all workflows from sunsetting EpoxyTicketing to EpoxyEngage API |
| 2 | LLM Summary / Bedrock | May 2025–Apr 2026 | ~40 CRs | Full LLM summary feature: prompt personas, model selection, metrics, alarming |
| 3 | Rate Limiting | May–Dec 2025 | ~15 CRs | Redis-based global rate limiter with Lua scripts, linear backoff, Celery rescheduling |
| 4 | Kamerad ESC Partition | Jun 2025–Feb 2026 | ~18 CRs | Full EUSC partition expansion (beta + prod) with workarounds for new region |
| 5 | Gruinard / ORDMetrics | Mar–Apr 2026 | ~9 CRs | Metrics automation, Assembly Line feature, sandbox connectivity |
| 6 | Transduction V2 Migration | Aug 2025–Feb 2026 | ~15 CRs | CloudSec onboarding, enriched services, Q&A migration |
| 7 | Operational Fixes / SEV-2 | Throughout | ~15 CRs | 7 SEV-2 incidents resolved |
| 8 | Infrastructure / CDK | Throughout | ~30 CRs | IAM policies, pipelines, ECS capacity, auth hardening |
| 9 | Other | Throughout | ~44 CRs | Round-robin scheduling, concurrency control, SQS fair queues, caching, embargo workflows, autoclose, Maxis API |

---

## SEV-2 Incidents Resolved via CRs

| Date | Ticket | Issue | Resolution CR |
|------|--------|-------|---------------|
| Jun 2025 | V1810417489 | Sauron attributes DLQ — invalid date format | CR-201540503, CR-202974350 |
| Jun 2025 | V1813170528 | Oncall activity DLQ — LLM output truncated | CR-201969304 |
| Nov 2025 | V1991787602 | Kamerad THF DDB→OpenSearch Lambda fault | CR-233810482 |
| Nov 2025 | V2015876388 | LLM summary failed — context limit exceeded | CR-237662337 |
| Dec 2025 | V2043753818 | Pipeline CR tracker TooManyRequestsException | CR-242730844 |
| Jan 2026 | V2059498983 | ARIMA task failed — context limit exceeded | CR-247794934 |
| Jan 2026 | V2070140132 | Task failure rate above SLA | CR-246913129 |
| May 2026 | V2188215578 | Task ingest_maps failed — preDraft state | CR-272531561 (open) |

---

## Monthly CR Velocity

| Month | CRs Shipped |
|-------|-------------|
| Jan 2025 | 3 |
| Feb 2025 | 2 |
| Mar 2025 | 1 |
| Apr 2025 | 9 |
| May 2025 | 6 |
| Jun 2025 | 20 |
| Jul 2025 | 28 |
| Aug 2025 | 26 |
| Sep 2025 | 19 |
| Oct 2025 | 19 |
| Nov 2025 | 12 |
| Dec 2025 | 8 |
| Jan 2026 | 11 |
| Feb 2026 | 21 |
| Mar 2026 | 22 |
| Apr 2026 | 5 |
| May 2026 | 0 (1 open) |

---

## Repositories Contributed To (25+)

1. TransductionLambda (primary)
2. TransductionWorkflowsCDK
3. TransductionCDK
4. TransductionTests
5. TransductionAccountsCDK
6. TransductionGeneratedWorkflows
7. TransductionUtils
8. TransductionFrontendCDK
9. AWSSECKameradCDK
10. AWSSECKameradAccountsCDK
11. AWSSECKameradLambda
12. AWSSECKameradFrontend
13. AWSSEC_Kamerad
14. KameradESCTestCDK
15. SauronLlmAttributesConfiguration
16. ORDDNSInfraCDK
17. AWS_Gruinard
18. AWS_GruinardCDK
19. AWS_Gruinard_Frontend
20. AWS_Gruinard_SandboxCDK
21. ORDMetricsCDK
22. Python-mypy-boto3-epoxy-engage
23. AWSSEC_IR_Verdun_Vaux
24. BrazilWorkspaceManagerCli
25. BT101Sdeugoue / BT102 packages
