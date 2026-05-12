# Sortify & ARIMA Workflows — Deep Dive

## 1. Sortify Workflow

### Goal
Compute and maintain prioritization scores for Sauron security issues to help oncall teams triage and prioritize work. Produces three scores: **Level of Effort**, **Operational Health Score**, and **Prioritization Score** (a weighted composite of the others).

### Trigger
- **Scheduled** (`sortify_schedule`): Runs on a schedule via `@scheduled_workflow`. Queries all open Sauron issues (scoped to `ONCALL`, `ALL`, or `INTEG`) and fans out scoring to individual tasks via Celery `group`.
- **Event-driven** (`update_prioritization_score`): Triggered by `sauron_updated` event (defined in `events.yaml`). Reacts when a Sauron issue is updated with tags from sortify or ARIMA workflows, then recalculates the Prioritization Score only.

### Core Logic

#### Schedule Path (`schedule.py`)
1. Query Sauron service for open issues matching scope (oncall/all/integ).
2. Build `SortifyContext` (current oncall zone, triage question count, team members).
3. Fan out `sortify_process_single_sauron` as a Celery group for parallel processing.
4. Each task computes `LEVEL_OF_EFFORT` + `OPERATIONAL_HEALTH_SCORE`.

#### Event Path (`events.py`)
1. Triggered on `sauron_updated` event.
2. Checks if the update added a `sortify` or `arima` tag (i.e., a source score was just computed).
3. Checks if the changed fields include source scores used by prioritization.
4. If both pass, recalculates `PRIORITIZATION_SCORE` only.

#### Processing (`utils.py`)
- `sortify_process_single_sauron`: Loads settings from DynamoDB, runs computation functions, applies updates.
- `run_computation_functions`: Iterates score names, calls the matching function from `SCORE_FN` map.
- `apply_updates`: Writes audit records to DynamoDB (`SORTIFY_AUDIT_DDB`) and updates Sauron custom number fields + tags.

### Scoring Mechanics

#### Level of Effort (`calculate_level_of_effort`)
Weighted sum of quantitative indicators:
| Indicator | Description |
|-----------|-------------|
| `createdDays` | Days since sauron creation |
| `countTasks` | Number of internal tasks |
| `countActionItems` | Number of action items |
| `countActionItemEcdChanges` | ECD history changes |
| `countRelatedItems` | Related items count |
| `countShiftsWorked` | Oncall shifts worked |
| `leadershipTask` | Leadership task count |
| `leadershipNoteExists` | Has leadership notes |
| `oncallEmbargoLift` | Has embargo lift date |
| `pcThreadExists` | Has P&C thread |
| `wsmReportMetadataStatus` | WSM status != Imported |
| `CTA,*` | Custom Team Attributes (dynamic) |

Formula: `raw_score = Σ(indicator_value × weightage)` → `final_score = calculate_final_score(raw_score, settings)` (capped by min/max from settings).

#### Operational Health Score (`calculate_operational_health_score`)
Boolean indicators (true/false) × weightage. Extensive list (~30+ indicators) including:
- Ticket age thresholds (`ticketOlderThanXDays`, `sauronAgeLessThanXHours`)
- Stale activity (`lastOncallActivityOlderThanXDays`, `noOncallActivityForMultipleShifts`)
- Action item health (`anyActionItemPastEcd`, `actionItemEcdHistory`)
- Task health (`oncallButNoTasks`, `hasStaleTasks`, `anyTaskPastEcd`)
- Triage completeness (`unansweredTriageQuestion`)
- Embargo/priority (`oncallEmbargoLiftInLessThanXDays`, `insufficientResponsibleZonesForP0`)
- Outgoing ticket staleness (`staleOutgoingTicket`)
- Missing metadata (`missingSource`, `missingOncallCategory`, `missingNextAssigneeInResponsibleZone`)
- Dynamic prefix-based indicators (`currentOncallState:*`, `currentSeverity:*`, `currentTags:*`, etc.)

Formula: `raw_score = Σ(bool_indicator × weightage)` → `final_score` → `normalized_score` (additional normalization step).

Also generates **worklog guidance** — human-readable remediation suggestions per flagged indicator.

#### Prioritization Score (`calculate_prioritization_score`)
A **union/composite score** that combines other scores:
- Reads `settings.weightages` which maps source score field names → multipliers.
- For each source score: `contribution = source_score_value × multiplier`.
- `raw_score = Σ(contributions)` → `final_score = calculate_final_score(raw_score, settings, is_union_score=True)`.

This is why the event path exists: when ARIMA or Sortify updates a source score, the prioritization score must be recalculated.

#### Score Settings (DynamoDB-driven)
- Stored in `SORTIFY_SETTINGS_DDB` table, keyed by `score_name`.
- `SortifySettings` model: `score_name`, `score_variables` (thresholds), `weightages`, `min_score`, `max_score`.
- Fully configurable per tenant without code changes.

#### Update Destinations Logic
Each score computation returns `UpdateDestinations`:
- `sauron_score`: Whether to update the Sauron custom number field.
- `sauron_worklog`: Whether to post worklog guidance.
- `audit_ddb`: Whether to write audit trail to DynamoDB.

Determined by comparing current vs new scores and individual indicator changes.

### Tenants
- Tenant config directory not found at expected CDK path. Tenants are configured via:
  - DynamoDB settings table (per-tenant score settings).
  - `self.tenant.team_id` used to query Sauron issues.
  - Environment variables for DDB table names.

### Design Choices
1. **Fan-out parallelism**: Uses Celery `group` to process saurons in parallel.
2. **Separation of scheduled vs event scoring**: Schedule computes base scores; events reactively compute composite scores.
3. **DynamoDB-driven configuration**: All weightages, thresholds, and score variables are in DDB — no code deploys needed for tuning.
4. **Audit trail**: Every score computation is recorded with TTL (60 days) for debugging and trend analysis.
5. **Andon cord pattern**: Environment variable andons (`RISK_SCORE_ANDON`, etc.) can disable scoring without deployment.
6. **Idempotent updates**: `get_update_destinations` prevents unnecessary writes when scores haven't changed.
7. **Graceful error handling**: Per-sauron try/except prevents one failure from blocking batch processing.
8. **Tag-based coordination**: Sortify and ARIMA tag saurons after updates, enabling event-driven chaining.

---

## 2. ARIMA Workflow

### Goal
LLM-powered **risk assessment** for Sauron security issues. Uses Claude Sonnet to analyze issue context, tickets, ontology mappings, and produce structured risk scores with rationale.

### Trigger
- **Event-driven** (`llm_trigger` in `events.yaml`): Two variants registered:
  - `arima` — full assessment with ontology mapping.
  - `arima_no_ontology` — assessment without ontology (fallback when mapping unavailable).
- Triggered via `LLMWorkflowEvent` (contains `sauron_id`, `sauron_alias`, `deduplication_id`).

### Core Logic

#### Main Flow (`arima` workflow)
1. Fetch Sauron issue data from Sauron service.
2. Attempt to load ontology mapping (`get_latest_mapping`); gracefully handle `MappingNotFoundError`.
3. Call `arima_assess_sauron` — the LLM assessment task.
4. If successful: update Sauron fields + write audit record.
5. If failed: write `AnalyzerState.ERROR` output and skip.

#### `arima_no_ontology` variant
Same as above but skips ontology lookup entirely.

#### LLM Assessment (`arima_assess_sauron`)
1. Fetch related tickets via `get_sauron_tickets` (descriptions, human messages only, filtered by team).
2. Build prompts using `get_single_sauron_prompt` with:
   - Sauron data, tickets, `ARIMA_USECASE_PROMPT`, team info, ontology mappings, leadership notes.
3. Calculate thinking tokens based on sauron complexity.
4. Invoke Bedrock with **Claude Sonnet 4.6** (`BedrockModel.CLAUDE_SONNET_4_6`).
5. Parse response as `ArimaAssessmentOutputModel` (Pydantic validation).
6. Supports **validation feedback loop** — if previous attempt failed validation, feedback is appended to prompt.

#### Sauron Update (`arima_update_sauron`)
Updates Sauron with structured fields:
- **Custom Fields (text)**: `baseRationale`, `riskReductionRationale`, `issueTriagedRationale`, `issueMitigatedRationale`
- **Custom Number Fields**: `baseRiskScore`, `controlImplementationFactor`, `uncertaintyFactor`, `dynamicRiskScore`, `dynamicRiskScoreNormalized`
- **Tags**: Adds `arima` + global workflow tag.

#### Audit (`arima_save_audit`)
Writes to `SORTIFY_AUDIT_DDB` (shared table) with compound key `ARIMA#{write_time}`.

### Scoring Mechanics
LLM-generated scores (not rule-based like Sortify):
| Score | Description |
|-------|-------------|
| `baseRiskScore` | Inherent risk level of the issue |
| `controlImplementationFactor` | How well controls are implemented |
| `uncertaintyFactor` | Confidence/uncertainty in assessment |
| `dynamicRiskScore` | Composite dynamic risk |
| `dynamicRiskScoreNormalized` | Normalized version for cross-issue comparison |

The LLM also produces **rationale text** for each score dimension, enabling human review.

### Tenants
- Registered in `events.yaml` under `llm_trigger` event.
- Uses same tenant infrastructure as other workflows (`self.tenant`).
- Tenant-specific behavior via ontology mappings and team configuration.

### Design Choices
1. **Concurrency control**: `@lock_task(ConcurrencyMode.SKIP)` with deduplication — prevents parallel assessments of the same sauron.
2. **Deduplication window**: Uses `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` to avoid redundant processing.
3. **Graceful degradation**: `arima_no_ontology` variant ensures assessment proceeds even without ontology data.
4. **Structured LLM output**: Pydantic model validation ensures consistent output schema.
5. **Thinking tokens**: Dynamic calculation based on sauron complexity for better reasoning.
6. **Shared audit infrastructure**: Reuses Sortify's DDB audit table with `ARIMA#` prefix.
7. **Chaining with Sortify**: ARIMA tags trigger `update_prioritization_score` event → Sortify recalculates composite score.
8. **Analyzer state tracking**: Writes `AnalyzerState.READY` or `ERROR` for downstream consumers.
9. **Validation retry**: Supports feeding validation errors back into the prompt for self-correction.

---

## 3. Workflow Interaction Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    SCHEDULED TRIGGER                          │
│  sortify_schedule (cron)                                     │
│    → queries open saurons                                    │
│    → fans out sortify_process_single_sauron                  │
│      → calculates LEVEL_OF_EFFORT                            │
│      → calculates OPERATIONAL_HEALTH_SCORE                   │
│      → updates Sauron + adds "sortify" tag                   │
└──────────────────────────┬──────────────────────────────────┘
                           │ sauron_updated event (tag added)
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    EVENT TRIGGER                              │
│  update_prioritization_score                                 │
│    → checks if sortify/arima tag was added                   │
│    → checks if source scores changed                         │
│    → recalculates PRIORITIZATION_SCORE                       │
│    → updates Sauron                                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    LLM TRIGGER                                │
│  arima / arima_no_ontology                                   │
│    → LLM risk assessment (Claude Sonnet 4.6)                 │
│    → updates Sauron risk scores + adds "arima" tag           │
│    → triggers update_prioritization_score (via tag)          │
└─────────────────────────────────────────────────────────────┘
```

## 4. Key Files Reference

| File | Purpose |
|------|---------|
| `workers/workflows/sortify/schedule.py` | Scheduled batch scoring entry point |
| `workers/workflows/sortify/events.py` | Event-driven prioritization score update |
| `workers/workflows/sortify/utils.py` | Core processing, fan-out, update application |
| `workers/workflows/sortify/indicator_utils.py` | Helper tasks (tickets, redis, team members) |
| `lib/workflows/sortify/sortify_scoring.py` | All score calculation functions |
| `lib/workflows/sortify/sortify_constants.py` | Types, enums, env vars, templates |
| `lib/workflows/sortify/sortify_settings.py` | DynamoDB settings repository |
| `workers/workflows/arima/tasks.py` | ARIMA LLM workflow (assess, update, audit) |
| `configuration/events.yaml` | Event routing config |
