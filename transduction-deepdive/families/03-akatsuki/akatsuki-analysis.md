# Akatsuki Analysis — Workflow Deep Dive

## Trigger & Entry Point

- **Event:** `llm_trigger` → workflow `akatsuki_analysis`
- **Deduplication:** 900s window per `deduplication_id`
- **Concurrency:** SKIP (one execution at a time per dedup key)
- **Orchestrator:** `akatsuki_orchestrator.py` → `_run_agents()`

## Shared Context

```python
SharedContext = TypedDict:
    team_name: str
    team_members: set
    ontology: OntologyMappingInput | None
    sauron_tickets: list[dict]
    quantum_states_context: QuantumStatesAnalysisContext | None
```

Populated during `additional_extraction()` before any agent runs. Agents reuse data fetched by earlier agents.

## Agent 1: QuantumStates

**Purpose:** Recommend next oncall lifecycle state for a Sauron issue.

- Retrieves historical analysis context from DynamoDB
- Runs dual-path LLM analysis (`analyze_quantum_state_dual_path`)
- **Abort gate:** confidence ≤ 3 → aborts entire pipeline
- Low confidence (≤ 6) with persistent issues after retry → also aborts
- Injects `suggested_next_state` + `quantum_states_confidence` into shared data
- Mode downgrade: NORMAL → ATTRIBUTE_ONLY when oncallState is None/dropped

## Agent 2: ARIMA

**Purpose:** Compute dynamic risk score via structured risk factor model.

- 7 risk dimensions (0–5): customer_impact, business_impact, attack_feasibility, detection_difficulty, response_complexity, customer_visibility, data_sensitivity
- Formula: `min(base * (0.7*CIF + 0.3*CIF*UF), base, 5.0)`
- Validation: CIF ∈ {1.0, 0.6, 0.3, 0.1}, UF ∈ [0,1], base = avg(factors) ± 0.1
- Injects `dynamicRiskScore`, `baseRiskScore`, `controlImplementationFactor`, `uncertaintyFactor`

## Agent 3: GateKeeper

**Purpose:** Determine if issue can be dropped from oncall or closed.

- Compiles sauron content with team member context
- Two LLM analyses: drop analysis + closure analysis
- Uses ARIMA's `dynamicRiskScore` and `baseRationale`
- Hard fail: active embargo + droppable, or unaddressed leadership reviewNotes + droppable
- **TODO:** Drop execution (assignee assignment, Slack notification) not yet implemented

## Validation

**Per-agent:** validate() after run(); retry once with feedback on FAIL.

**Cross-agent (advisory):**
- Confidence gap: |QS - ARIMA| > 4 → data inconsistency warning
- State/droppability coherence checks
- Result: PASS / NEEDS_REVISION — never aborts, adds caveats to report

## Output

- Markdown report → Sauron custom thread `akatsuki_risk_analysis` (v1.0)
- If overall validation ≠ FAIL → `apply_changes()` per agent
- If FAIL → report still written, Sauron updates skipped

## File Layout

```
akatsuki/
├── akatsuki_orchestrator.py    # Main workflow + _run_agents
├── models.py                   # SharedContext, AkatsukiReport, enums
├── report_formatter.py         # format_unified_report()
├── validation_agent.py         # Cross-agent consistency checks
└── agents/
    ├── agent.py                # AkatsukiAgent ABC + AgentMode
    ├── quantum_states_agent.py # State recommendation (abort gate)
    ├── arima_agent.py          # Dynamic risk scoring
    └── gatekeeper_agent.py     # Droppability/closeability
```
