# Project: Assembly Line (AL4) Sample Source Integration

## Overview

| Field | Value |
|-------|-------|
| Timeline | April 2026 (2 weeks) |
| Ticket | OpRes-EMEA-186 |
| Status | Shipped ✅ |
| CRs | CR-264563413, CR-268890667 |
| Packages Modified | AWS_Gruinard, AWS_GruinardCDK, AWS_Gruinard_Frontend |

---

## Goal

Add Assembly Line 4 (AL4) — an internal malware analysis platform — as a third-tier sample source in Gruinard's search workflow. When a security engineer searches for a malware sample by SHA256 and it doesn't exist locally or in VirusTotal, Gruinard should automatically check AL4 and offer to pull the sample into Gruinard for analysis.

---

## Situation (STAR)

Gruinard is the primary malware sample repository for AWS Security. Engineers frequently need samples that exist in other internal systems (like Assembly Line) but aren't yet in Gruinard. Previously, they had to manually log into AL4, download the sample, and re-upload it to Gruinard — a multi-step process that broke their workflow and wasted ~5 hours/month across 20+ CorpSec engineers.

The search workflow already had a two-tier fallback: local Gruinard → VirusTotal. Adding AL4 as a third tier was the natural extension.

---

## What I Did

### 1. Backend — AL4 API Integration (AWS_Gruinard)

Built two new Lambda handlers:
- **`assemblyline-check`** — Queries AL4's API by SHA256 to check if a sample exists and retrieve metadata
- **`assemblyline-download`** — Downloads the sample binary from AL4 via ByteBox (secure storage), then ingests it into Gruinard's S3 pipeline

Implemented the `bytebox_client` integration for secure file transfer between AL4's storage and Gruinard's ingestion pipeline.

### 2. Infrastructure — CDK (AWS_GruinardCDK)

Added to the Analysis stack:
- Two new Lambda functions with appropriate IAM roles
- API Gateway routes: `GET /assemblyline/check/{sha256}` and `GET /assemblyline/download/{sha256}`
- IAM permissions for cross-service ByteBox access
- Environment variables for AL4 endpoint configuration

### 3. Frontend — Search UX (AWS_Gruinard_Frontend)

Extended the React search component to add AL4 as "Step 3" in the sample source cascade:
1. Search Gruinard local → found? Done.
2. Not found → check VirusTotal → found? Offer download.
3. Not found → check Assembly Line → found? Offer download.

Added UI elements showing AL4 availability status and a one-click "Pull from AL4" button.

### 4. Metrics — ORDMetrics Integration

Added `AL4Download` EMF metric (alongside existing `VTDownload`) to track how often engineers pull samples from AL4. This feeds into the automated ORDMetrics pipeline for time-saved reporting.

---

## Architecture

```
Engineer searches SHA256 in Gruinard UI
    │
    ├─ Step 1: Query Gruinard metadata DDB
    │   └─ Found? → Return sample
    │
    ├─ Step 2: Query VirusTotal API
    │   └─ Found? → Offer download → Ingest via S3 pipeline
    │
    └─ Step 3: Query Assembly Line (AL4) API
        └─ Found? → Offer download → ByteBox transfer → Ingest via S3 pipeline

New API Routes:
  GET /assemblyline/check/{sha256}  → Lambda → AL4 API
  GET /assemblyline/download/{sha256} → Lambda → ByteBox → S3 raw bucket → Ingest pipeline
```

---

## Impact & Results

| Metric | Value |
|--------|-------|
| Engineers served | 20+ CorpSec analysts |
| Time saved | ~5 hours/month (estimated) |
| Manual steps eliminated | 4-step manual download → 1-click |
| New samples accessible | Entire AL4 corpus (~millions of samples) |
| Metrics tracked | AL4Download count → ORDMetrics |

- Unified sample access: engineers no longer need to context-switch between platforms
- Deduplication built-in: SHA256-based, so re-pulling an existing sample is a no-op
- Extensible pattern: same architecture can add future sources (Recorded Future, etc.)

---

## Technical Decisions & Trade-offs

1. **ByteBox for file transfer** — Used the existing internal secure storage service rather than direct S3-to-S3 copy. ByteBox handles encryption, access control, and audit logging. Trade-off: slightly higher latency but better security posture.

2. **Lazy pull (on-demand) over scheduled sync** — Chose to pull samples only when an engineer searches for them, rather than bulk-syncing AL4's entire corpus. Trade-off: first access is slower (~5s), but avoids storing millions of potentially unneeded samples and associated costs.

3. **Three-tier cascade in frontend** — Sequential checks (local → VT → AL4) rather than parallel. Trade-off: slightly slower for samples only in AL4, but simpler UX (shows results progressively) and avoids unnecessary API calls to external services.

4. **Shared ingestion pipeline** — AL4 downloads feed into the same S3 raw bucket → ingest Lambda → metadata DDB pipeline as manual uploads. Ensures consistent metadata, deduplication, and audit trail without building a separate path.

---

## Full-Stack Delivery

This project demonstrates end-to-end ownership across the entire stack:

| Layer | What I Built |
|-------|-------------|
| Backend (Python) | 2 Lambda handlers, ByteBox client integration |
| Infrastructure (CDK/TypeScript) | Lambda definitions, API routes, IAM policies |
| Frontend (React) | Search cascade UI, AL4 status display, download button |
| Observability | EMF metrics for ORDMetrics tracking |

---

## Interview Talking Points

- **Full-stack delivery**: Single engineer shipping backend + infra + frontend + observability in one CR
- **Customer obsession**: Eliminated multi-step manual workflow for 20+ security analysts
- **System design**: Designed extensible cascade pattern that can accommodate future sources
- **Integration complexity**: Cross-service auth (ByteBox), API integration (AL4), existing pipeline reuse
- **Metrics-driven**: Instrumented from day one to measure adoption and time saved
