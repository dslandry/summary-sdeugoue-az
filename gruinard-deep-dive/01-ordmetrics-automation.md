# Project: ORDMetrics Automation

## Overview

| Field | Value |
|-------|-------|
| Timeline | March 2026 (1 week implementation) |
| Ticket | OpRes-EMEA-175 |
| Status | Shipped ✅ |
| CRs | CR-262434701, CR-262435172, CR-262485660 |
| Packages Modified | AWS_Gruinard, AWS_GruinardCDK, ORDMetricsCDK |

---

## Goal

Gruinard's operational metrics (samples processed, time saved for engineers) were collected manually each month by running a metrics notebook script. This consumed ~1 engineer-hour/month and was error-prone. The goal was to fully automate daily metrics publishing to ORD Metrics Central (the team's centralized metrics platform) with zero ongoing human intervention.

---

## Situation (STAR)

Gruinard is a malware sample storage and analysis platform used by AWS Security engineers. Leadership needed monthly metrics on platform usage and time saved for WBR (Weekly Business Review) reporting. The existing process required an engineer to manually run `metrics_notebook.py` at month-end, compute time-saved figures, and push them to ORD Metrics Central. This was tedious, occasionally forgotten, and didn't provide real-time visibility.

---

## What I Did

### 1. Defined Metrics & Time-Saved Model

Identified two key automated metrics that represent engineer time savings:
- **UnzipCount** — each automated extraction saves ~12 minutes of manual work
- **CleanSweepSampleCount** — each auto-ingested sample saves ~6 minutes of manual triage

Created a static lookup table mapping each metric to its `minutes_saved` value.

### 2. Instrumented Lambda Handlers with EMF (Embedded Metric Format)

Added CloudWatch EMF metric emission directly in the Gruinard Lambda handlers:
- `UnzipCount` emitted during the unzip/extraction workflow
- `CleanSweepSampleCount` emitted during the CleanSweep ingestion pipeline

This gives real-time, per-invocation metric data without any batch processing.

### 3. Set Up Cross-Account Observability (OAM Link)

Created a CloudWatch OAM (Observability Access Manager) Link in the Gruinard CDK stack to stream metrics from Gruinard's prod account (729044788820) to the ORDMetrics sink account. This enables the centralized metrics platform to query Gruinard's CloudWatch metrics directly.

Also granted OAM sink access to both gamma (071635261348) and prod accounts.

### 4. Onboarded Gruinard as ORDMetrics Tenant

In the ORDMetricsCDK package, created:
- **GruinardTableStack** — Athena view over the streamed CloudWatch metrics
- **Static lookup table** — maps metric names to `minutes_saved` values
- **TimeSavedPublisherLambda** — runs daily, queries Athena for metric counts, multiplies by time-saved factors, and publishes aggregated `hours_saved` to ORD Metrics Central

### 5. Backfilled Historical Data

Backfilled metrics for January–March 2026 on the TPM helper to ensure continuity with the previous manual reporting.

---

## Architecture

```
Gruinard Lambdas (prod)
    │ emit EMF metrics
    ▼
CloudWatch Metrics (Gruinard account)
    │ OAM Link
    ▼
ORDMetrics Sink Account
    │ Athena view
    ▼
TimeSavedPublisherLambda (daily)
    │ query + compute
    ▼
ORD Metrics Central (hours_saved)
```

---

## Impact & Results

| Metric | Before | After |
|--------|--------|-------|
| Manual effort | ~1 hour/month | 0 (fully automated) |
| Reporting frequency | Monthly (batch) | Daily (real-time) |
| Data freshness | Up to 30 days stale | <24 hours |
| Reliability | Dependent on engineer remembering | Automated, no human intervention |

- Eliminated a recurring monthly toil task permanently
- Provided leadership with daily visibility into platform value (hours saved)
- Established a pattern for other teams to onboard to ORDMetrics

---

## Technical Decisions & Trade-offs

1. **EMF over custom metrics API** — EMF is zero-cost (no PutMetricData calls), emitted as structured logs that CloudWatch parses automatically. Trade-off: slightly less control over metric dimensions.

2. **OAM Link over cross-account role assumption** — OAM provides native CloudWatch metric sharing without building custom data pipelines. Simpler, AWS-managed, and auditable.

3. **Daily publishing cadence** — Chose daily over real-time to balance cost (Athena queries) with freshness requirements. Leadership only reviews metrics weekly.

4. **Static lookup table for time_saved** — Hardcoded minutes-per-action rather than measuring dynamically. Simpler to maintain; values validated with team leads.

---

## Interview Talking Points

- **Ownership**: Identified the toil, designed the solution end-to-end, shipped across 3 packages and 2 AWS accounts
- **Cross-team coordination**: Onboarded to ORDMetrics platform (owned by another team), set up cross-account access
- **Operational excellence**: Replaced manual process with automated, observable, zero-maintenance solution
- **Metrics-driven**: Quantified engineer time savings and made them visible to leadership daily
