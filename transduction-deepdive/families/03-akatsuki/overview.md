# Akatsuki Family — Overview

## Summary

Multi-agent sequential pipeline for security risk analysis. Three LLM agents (QuantumStates → ARIMA → GateKeeper) analyze Sauron issues against a single temporal snapshot, producing a unified markdown report with confidence scoring and cross-agent consistency validation.

**Trigger:** `llm_trigger` event | **Dedup:** 900s | **Concurrency:** SKIP

## Pipeline Architecture

```
llm_trigger event
    |
    v
akatsuki_analysis (orchestrator)
    |
    v (sequential, shared context)
+--Agent 1: QuantumStates--+
| Can ABORT entire pipeline |
| Extracts additional context|
+---------------------------+
    |
    v
+--Agent 2: Arima-----------+
| Time-series risk scoring   |
| Produces dynamic risk score|
+---------------------------+
    |
    v
+--Agent 3: Gatekeeper------+
| Final validation gate      |
+---------------------------+
    |
    v
Consistency Validation
    |
    v
Output: Markdown report + Sauron custom thread
(If validation FAILS: skip Sauron updates, still write report)
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Sequential execution | Agents depend on upstream context injection |
| Abort on QS confidence ≤ 3 | Downstream results would be unreliable |
| Overall confidence = min(agents) | Conservative — weakest link determines reliability |
| DRYRUN default mode | Safe by default; explicit opt-in for writes |
| Report always written | Visibility even on failure (Sauron updates skipped) |

## Metrics (30-day, us-east-1)

| Metric | Value |
|--------|-------|
| Total task invocations (15 tenants) | 352,104 |
| Top tenant: aws-infrasec | 91,010 |
| Cloudsec: completed pipelines | 13 |
| Cloudsec: needs_revision cycles | 2,089 |
| Cloudsec: agent_failure | 1 |
| Avg pipeline time | ~110s |

**⚠️ Observation:** 2,089 revision cycles vs 13 passes — validation loop dominates execution. Only cloudsec emits WorkflowActions metrics; other tenants may track outcomes differently.

## Modes

| Mode | Level | Behavior |
|------|-------|----------|
| NORMAL | 3 | Full read + write |
| ATTRIBUTE_ONLY | 2 | Write attributes only (no state transitions) |
| DRYRUN | 1 | Analysis only, no writes (default) |
| SKIP | 0 | Don't run |
