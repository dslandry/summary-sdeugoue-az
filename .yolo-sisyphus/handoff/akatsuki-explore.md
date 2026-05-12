# Akatsuki Analysis Workflow — Deep Dive

## Goal

Orchestrated, multi-agent security risk analysis pipeline that ensures **temporal consistency** — all agents analyze the same Sauron data snapshot within a single execution. Produces a unified markdown report with overall confidence scoring and cross-agent consistency validation.

## Trigger

- Event type: `llm_trigger` (in `events.yaml`)
- Workflow name: `akatsuki_analysis`
- CDK enum: `AKATSUKI_RISK_ANALYSIS = 'akatsuki_analysis'` (in `workflows.ts`)
- Deduplication window: 900 seconds
- Concurrency: `SKIP` mode (only one execution per deduplication_id at a time)

## Tenants

No tenant-specific config files found in `TransductionWorkflowsCDK/lib/config/tenants/`. The workflow uses `self.tenant` from the task context (team_id, name) and loads per-tenant quantum states config via `QUANTUM_STATES_CONFIGURATIONS[task.tenant.name]`.

## Architecture — Sequential Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│  akatsuki_analysis (orchestrator)                                    │
│                                                                      │
│  1. Fetch sauron_data (single snapshot)                             │
│  2. Instantiate all agents (DRYRUN mode by default)                 │
│  3. additional_extraction() for each agent → populate SharedContext │
│  4. _adjust_mode() for each agent → downgrade mode if needed        │
│  5. Sequential execution: process() each agent                      │
│  6. Cross-agent validation (validate_overall_consistency)           │
│  7. Format unified report                                           │
│  8. If overall validation != FAIL → apply_changes() per agent       │
│  9. Write report to Sauron custom thread                            │
│  10. Emit metrics                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Agent Execution Order (fixed)

```python
AGENTS_TO_RUN_ORDERED = [QuantumStatesAgent, ArimaAgent, GatekeeperAgent]
```

## Sub-Agents

### 1. Quantum States Agent (`quantum_states_agent.py`)

**Purpose:** Recommend the next oncall lifecycle state for a Sauron issue.

**Key behaviors:**
- Retrieves historical `QuantumStatesAnalysisContext` from DynamoDB
- Runs dual-path LLM analysis (`analyze_quantum_state_dual_path`)
- Determines progressive state transitions (avoids skipping states)
- **Abort threshold:** confidence ≤ 3 → aborts entire chain (downstream agents skipped)
- **Low confidence threshold:** confidence ≤ 6 with persistent issues after retry → also aborts
- Injects `suggested_next_state` and `quantum_states_confidence` into sauron_data for downstream agents
- Mode downgrade: NORMAL → ATTRIBUTE_ONLY when oncallState is None/dropped; SKIP if disabled by tag

**Validation checks:**
- High confidence (≥7) must produce "Perfect Match" or "High Priority Mismatch"
- Rationale must be ≥20 chars
- Must produce a recommended state

**apply_changes:** Progressive state transition via `state_transition_process`, tags, stores analysis context in DynamoDB.

### 2. ARIMA Agent (`arima_agent.py`)

**Purpose:** Compute dynamic risk score using a structured risk factor model.

**Key behaviors:**
- Fetches team info, Sauron tickets, and ontology mapping (shared via SharedContext)
- Calls `arima_assess_sauron` LLM analysis
- Computes dynamic risk: `min(base * (0.7*CIF + 0.3*CIF*UF), base, 5.0)`
- Injects `dynamicRiskScore`, `baseRiskScore`, `controlImplementationFactor`, `uncertaintyFactor` into sauron_data

**Validation checks:**
- CIF must be in {1.0, 0.6, 0.3, 0.1} and between 0-1
- UF must be between 0-1
- CIF consistency with recommended state (triage/scoping → CIF should be ~1.0)
- Base risk score must match average of 7 risk factors (±0.1 tolerance)

**Risk factors (7 dimensions, 0-5 scale):** customer_impact, business_impact, attack_feasibility, detection_difficulty, response_complexity, customer_visibility, data_sensitivity

**apply_changes:** Writes custom fields/number fields + tags + audit record.

### 3. GateKeeper Agent (`gatekeeper_agent.py`)

**Purpose:** Determine if a Sauron issue can be dropped from oncall rotation or closed.

**Key behaviors:**
- Compiles sauron content with team member context
- Runs two LLM analyses: drop analysis and closure analysis
- Uses `dynamicRiskScore` and `baseRationale` from ARIMA (injected into sauron_data)
- Produces `is_droppable` and `is_closeable` boolean decisions + rationales

**Validation checks:**
- Hard fail: active embargo + droppable, or unaddressed leadership reviewNotes + droppable
- Soft issues: droppable in early states (triage/scoping/mitigation), high dynamic risk (>3.0) + droppable
- Missing recommendations

**apply_changes:** Writes droppable/closeable attributes + rationales. Custom thread updates in NORMAL mode. Drop execution (assignee, Slack notification) NOT yet implemented in Akatsuki (see TODO).

## Shared Context Pattern

```python
SharedContext = TypedDict:
    team_name: str
    team_members: set
    ontology: OntologyMappingInput | None
    sauron_tickets: list[dict]
    quantum_states_context: QuantumStatesAnalysisContext | None
```

Populated during `additional_extraction()` phase (before any agent runs). Agents reuse data already fetched by earlier agents (e.g., ARIMA reuses team_name/team_members if already populated).

## Base Agent Framework (`agent.py`)

**Lifecycle per agent:** `process()` drives:
1. `run(sauron_data)` — perform LLM analysis
2. `validate(sauron_data)` — check result quality
3. If FAIL → retry once with `validation_feedback`
4. `inject_context(sauron_data)` — write results into shared sauron_data dict

**Agent modes:**
- `NORMAL (3)` — full read+write
- `ATTRIBUTE_ONLY (2)` — write attributes only (no state transitions, no threads)
- `DRYRUN (1)` — analysis only, no writes (default)
- `SKIP (0)` — don't run at all

## Cross-Agent Validation (`validation_agent.py`)

Runs AFTER all agents complete. Checks:
- **Confidence gap:** |quantum_confidence - arima_confidence| > 4 → data inconsistency warning
- **State/droppability coherence:** active remediation + droppable → warning; closed + not droppable → warning
- **Triage/state consistency:** ARIMA says not triaged but state is beyond triage → inconsistency
- **Mitigation consistency:** ARIMA says mitigated but state is still in early phases → inconsistency

Result: PASS / NEEDS_REVISION (with issues) — never aborts, only adds caveats to report.

## Design Choices

| Decision | Rationale |
|----------|-----------|
| Single sauron_data fetch | Temporal consistency — all agents see same data version |
| Sequential (not parallel) execution | Agents depend on upstream context injection (QS→ARIMA→GK) |
| Retry once on FAIL | Balance between quality and latency; feedback-driven retry |
| Abort on low QS confidence (≤3) | Downstream agents would produce unreliable results |
| Overall confidence = min(agent confidences) | Conservative — weakest link determines report reliability |
| DRYRUN default mode | Safe by default; orchestrator must explicitly enable writes |
| Validation never aborts chain | Cross-agent validation is advisory, not blocking |
| Report always written | Even on overall FAIL, report is written for visibility (but Sauron updates skipped) |

## Report Structure

Written to Sauron custom thread `akatsuki_risk_analysis` with version field `1.0`:
- Header: alias, timestamp, overall confidence, agent summary, caveats, pipeline health
- Body: each agent's `format_section()` output
- Footer: validation summary with issues and recommendations

## Metrics Emitted

- `akatsuki_analysis_completed` (count)
- `akatsuki_pipeline_total_time_ms` (milliseconds)
- `akatsuki_validation_{pass|needs_revision|fail}` (count)
- `akatsuki_agent_failure` (count of failed agents)
- Per-agent metrics from their `apply_changes` (e.g., `ArimaAgenticAssessmentSuccess`, `gatekeeper_analysis_completed`)

## File Layout

```
akatsuki/
├── __init__.py
├── akatsuki_orchestrator.py    # Main workflow + _run_agents + _validate_and_create_report
├── models.py                   # SharedContext, AkatsukiReport, AkatsukiValidation, enums
├── report_formatter.py         # format_unified_report()
├── validation_agent.py         # validate_overall_consistency() cross-agent checks
└── agents/
    ├── __init__.py
    ├── agent.py                # AkatsukiAgent ABC + AgentMode enum
    ├── quantum_states_agent.py # State recommendation (abort gate)
    ├── arima_agent.py          # Dynamic risk scoring
    └── gatekeeper_agent.py     # Droppability/closeability analysis
```
