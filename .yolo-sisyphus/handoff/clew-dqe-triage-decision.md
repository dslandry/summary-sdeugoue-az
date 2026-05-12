# DQE Triage Decision Workflow (`clew_triage_decision`)

## Goal
Automatically recommend a triage action for Sauron security issues in "Triage" state — should the issue be kept, dropped, downgraded, or redirected to another team?

## Trigger
Called via `triage_decision.delay(llm_event=...)` from the **DQE Judge workflow** after it evaluates a question answer. Not event-driven from events.yaml — it's a chained workflow invocation.

## Preconditions (skip if not met → `Skipped`)
- Sauron is **not closed**
- Sauron `oncallState == "Triage"`

## Analyzers

| Analyzer | Source | States |
|----------|--------|--------|
| **WatchWood** | Sauron custom field `WATCHWOOD_EXPECTED_BEHAVIOR_CUSTOM_FIELD` | READY (Expected/Unexpected behavior), PENDING (field missing), NOT_APPLICABLE (non-support-escalation source) |
| **ARIMA Base Score** | Sauron `customNumberFields.baseRiskScore` | READY (score present), PENDING (missing) |
| **Redirect Decision** | LLM call (Claude Sonnet 4.6 via Bedrock) | READY (yes/no), PENDING (insufficient data) |

## Consolidation Logic (`_consolidate`)

Priority-ordered decision cascade:
1. **PENDING** — if WatchWood or ARIMA analyzers are still pending, wait
2. **REDIRECT** — LLM-based redirect analyzer says YES → redirect to target team
3. **PENDING** — redirect analyzer itself is pending (missing triage questions)
4. **DROP_AND_CLOSE** — WatchWood = "Expected behavior" AND all external action items complete
5. **DOWNGRADE** — ARIMA base score < 2.0 → suggest severity 3
6. **KEEP_ON_BOARD** — fallback, no criteria met

## Redirect Teams (LLM decides)
- **CorpSec** — corporate network / employee-facing infra incidents (phishing, device theft)
- **SMGS** — customer-facing SMGS employee data handling issues
- **Zipline** — customer account security events with customer-side root cause

## Output
Writes a structured JSON comment to Sauron custom thread "CLEW" with:
- `decision_type`: the recommendation enum value
- `decision_args`: JSON with redirect category if applicable

## Tenants
Enabled for **one team** (teamId: `amzn1.abacus.team.gwht7s3l3l4tdpitb44a`) — appears in two workflow lists in `tenants.ts`.

## Design Choices
- **Concurrency**: `lock_task` with `WAIT_IF_FIRST` on `sauron_id` — prevents duplicate parallel decisions
- **Deduplication**: standard window (`DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS`)
- **LLM for redirect only**: WatchWood and ARIMA are deterministic signal reads; only the redirect decision uses an LLM (Claude Sonnet 4.6 with extended thinking)
- **Graceful degradation**: LLM failure → PENDING (not a hard failure)
- **Dry-run support**: `dry_run=True` skips the Sauron write
- **Pydantic models with validators**: enforce invariants (e.g., redirect_team required when verdict=YES)
- **Failure routing**: SEV-3 to PLATFORM_SDE builder team
