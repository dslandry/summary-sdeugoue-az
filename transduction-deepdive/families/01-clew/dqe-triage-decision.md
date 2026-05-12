# DQE Triage Decision

## Purpose
Auto-recommend a triage action for Sauron security issues in "Triage" state — keep, drop, downgrade, or redirect to another team.

## Trigger
Chained from **DQE Judge** via `triage_decision.delay(llm_event=...)`. Not event-driven — direct Celery invocation.

## Core Logic

```
Invoked with llm_event (sauron_id)
  → Precondition check: Sauron not closed AND oncallState == "Triage"
      (skip → Skipped if not met)
  → lock_task(WAIT_IF_FIRST) on sauron_id
  → Run analyzers:
      1. WatchWood: read WATCHWOOD_EXPECTED_BEHAVIOR_CUSTOM_FIELD
      2. ARIMA: read customNumberFields.baseRiskScore
      3. Redirect LLM: Claude Sonnet 4.6 + extended thinking
  → Consolidate via decision cascade:
      PENDING → REDIRECT → DROP_AND_CLOSE → DOWNGRADE → KEEP_ON_BOARD
  → Write JSON comment to Sauron "CLEW" thread (unless dry_run=True)
```

## Decision Cascade (`_consolidate`)

| Priority | Decision | Condition |
|----------|----------|-----------|
| 1 | **PENDING** | WatchWood or ARIMA analyzer still pending |
| 2 | **REDIRECT** | Redirect LLM says YES → route to target team |
| 3 | **PENDING** | Redirect analyzer pending (missing triage questions) |
| 4 | **DROP_AND_CLOSE** | WatchWood = "Expected behavior" AND all external AIs complete |
| 5 | **DOWNGRADE** | ARIMA base score < 2.0 → suggest severity 3 |
| 6 | **KEEP_ON_BOARD** | Fallback — no criteria met |

## Analyzers

| Analyzer | Source | States |
|----------|--------|--------|
| WatchWood | Sauron custom field | READY / PENDING / NOT_APPLICABLE |
| ARIMA Base Score | `customNumberFields.baseRiskScore` | READY / PENDING |
| Redirect Decision | LLM (Claude Sonnet 4.6, Bedrock) | READY / PENDING |

## Redirect Targets (LLM-determined)
- **CorpSec** — corporate network / employee-facing infra (phishing, device theft)
- **SMGS** — customer-facing employee data handling issues
- **Zipline** — customer account security events with customer-side root cause

## Event Flow
| Direction | Workflow | Mechanism |
|-----------|----------|-----------|
| Upstream → | `dqe_judge` | `.delay()` invocation |
| Output → | Sauron | JSON comment on "CLEW" thread |

## Tenants (1/25)
`cloudsec`

## Metrics (30d)
- **1,258,953** succeeded, **56** failed (0.004% failure rate)
- Namespace: `CeleryMetrics` (task-level)
- ⚠️ No `Transduction/WorkflowActions` metrics found

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Dry-run support | `dry_run=True` skips Sauron write for safe testing |
| LLM failure → PENDING | Graceful degradation, not hard failure |
| `lock_task(WAIT_IF_FIRST)` | Prevents duplicate parallel decisions per sauron_id |
| Dedup window | Standard `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` |
| LLM for redirect only | WatchWood/ARIMA are deterministic signal reads |
| Pydantic validators | Enforce invariants (redirect_team required when verdict=YES) |
| Failure routing | SEV-3 to PLATFORM_SDE builder team |

## Key Files
- `dqe/triage_decision/workflow.py` — main workflow
- `dqe/triage_decision/analyzers/` — WatchWood, ARIMA, Redirect
- `TransductionWorkflowsCDK/lib/config/tenants.ts` — tenant enablement
