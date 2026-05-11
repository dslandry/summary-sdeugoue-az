# Gruinard-Related Tickets — January to June 2025

> **Period**: 2025-01-01 to 2025-06-30
> **Source**: tickets-context/2025-01.md through 2025-06.md
> **Filter**: Gruinard-related tickets only

---

## Summary

Only **1 Gruinard-related ticket** was found in the Jan–Jun 2025 period. Gruinard work ramped up significantly starting in 2026 (with tickets for internet connectivity, auto-detonation bugfix, Assembly Line integration, sandbox design, and operational metrics appearing in Jan–Apr 2026).

---

## Gruinard Metrics Automation

### OpRes-EMEA-175: [Gruinard][ticket-type-other]: Automate Gruinard metrics

| Field | Value |
|-------|-------|
| **ID** | OpRes-EMEA-175 |
| **Status** | Closed |
| **Created** | 2025-06-04 |
| **Resolved** | 2026-03-25 |
| **Assignee** | sdeugoue |
| **Creator** | River (on behalf of hbevans) |
| **Room** | Gruinard (under ORD) |
| **RICE Score** | 2.50 (Quick Win) |
| **Planning Estimate** | 10 |
| **Actual Effort** | 6 hours |
| **Tags** | Gruinard, WBR, ord-portal-river |

**Description**: Gruinard metrics required a manual run of a metrics Automated Runbook (AR) each month to send metrics to ORD Metrics Central (OMC). This consumed developer time and could be automated.

**User Story**: Automatic running of the AR at the end of each month to push that month's metrics to OMC.

**Acceptance Criteria**: Engineer action no longer required to update the Gruinard metrics.

**Work Done**:
- 2025-06-04: Ticket created by River workflow on behalf of hbevans. Need-by date: 2025-07-02 (1 week before next MBR).
- 2026-02-18: RICE scoring performed — classified as QUICK WIN.
- 2026-03-24: CR-262435172 published — Onboard Gruinard as new ORDMetrics tenant to automate daily publishing of `time_saved` metrics. Replaces manual monthly `metrics_notebook.py` workflow. Introduces new `GruinardTableStack` with Athena view, static lookup table mapping metrics to minutes saved, and `TimeSavedPublisherLambda` for daily publishing.
- 2026-03-24: CR-262434701 published — Emit `UnzipCount` and `CleanSweepSampleCount` EMF metrics in Gruinard Lambdas, add CloudWatch OAM Link for streaming to ORDMetrics sink.
- 2026-03-25: Metrics for Jan–March 2026 backfilled on TPM helper. Task completed and closed.

**Linked CRs**:
- CR-262435172 (ORDMetrics tenant onboarding, GruinardTableStack, TimeSavedPublisherLambda)
- CR-262434701 (EMF metrics emission, CloudWatch OAM Link)

**Resolution & Impact**:
- Eliminated monthly manual metrics task (~1 engineer-hour/month saved).
- Gruinard metrics now publish daily automatically to ORD Metrics Central.
- Backfilled historical metrics for Jan–Mar 2026.

---

## Notes

- **No Gruinard tickets exist in Jan–May 2025** (2025-01.md through 2025-05.md).
- OpRes-EMEA-175 was created in June 2025 but actual implementation work occurred in Feb–Mar 2026.
- Additional Gruinard tickets (internet connectivity, auto-detonation, Assembly Line integration, sandbox design, Page0 metrics) appear in 2026 context files and are outside this report's scope.
