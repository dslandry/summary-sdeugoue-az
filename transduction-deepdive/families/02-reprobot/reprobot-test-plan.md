# reprobot_test_plan

## Goal

Assess feasibility of reproducing a security vulnerability and generate a test plan. This is the entry point and highest-volume stage of the Reprobot pipeline — it filters ~6,300 cases/day down to ~19 that proceed to code generation.

## Trigger Mechanism

- Event: `llm_trigger` in `events.yaml`
- Workflow name: `reprobot_test_plan`
- Entry: `reprobot_test_plan()` decorated with `@workflow`
- Concurrency: `@lock_task(ConcurrencyMode.SKIP)` with `deduplication_id`

## Core Business Logic

### 1. Feasibility Check
1. Read `is_reproducible` attribute from Sauron Q&A (pre-computed by upstream LLM workflow)
2. Parse `FeasibilityData`: reproducible flag, confidence, complexity, risk_level, affected_services, estimated_resources
3. **Source classification gate**: `detect_non_reproducible_source()` blocks ASEM, Embargo, detection alerts deterministically
4. Emit `METRIC_FEASIBILITY_COMPLETED`

### 2. Test Plan Generation
1. Call `generate_test_plan(sauron_id, definition_id, feasibility, sauron, human_input)`
2. Validate output — check if `Feasibility.AUTOMATABLE`
3. If not automatable → skip with status push + analyzer output
4. If automatable → dispatch `reprobot_code_generation.delay()`
5. Emit metrics: iteration count, generation time, time-from-sauron-creation

### Idempotency
- `_has_active_definition()` check — skips if definition already exists (unless `force=True`)
- Approval task creation is idempotent (checks for existing open task with same tag)

## Tenants Enabled

Enabled via `reprobotSandboxAccount: true`. Processes cases for all tenants with reprobot enabled.

## Design Choices & Tradeoffs

| Decision | Rationale |
|----------|-----------|
| Deterministic source blocking | ASEM/Embargo/detection alerts can never be reproduced — skip early |
| Upstream dependency on Q&A | Leverages existing `is_reproducible` assessment; avoids duplicate LLM calls |
| Feasibility as separate stage | Cheap filter before expensive code generation |
| Deduplication via lock_task | Prevents parallel runs for same case |
| Force flag override | Allows manual re-processing when needed |
| Metrics at every sub-step | Enables funnel analysis (feasibility → test plan → code gen) |

## Production Impact & Metrics

| Period | Succeeded | Failed | Fail Rate |
|--------|-----------|--------|-----------|
| 30-day | 189,481 | 0 | 0% |
| 7-day | 52,232 | 0 | 0% |
| Daily avg | ~6,300 | 0 | 0% |

**Funnel**: 189K test plans → 570 code generations (0.3% proceed). The vast majority are filtered at feasibility.

## Code References

- Entry: `reprobot_workflow.py` → `reprobot_test_plan()`
- Feasibility: `detect_non_reproducible_source()`, `FeasibilityData` model
- Test plan: `generate_test_plan()`
- Dispatch: `reprobot_code_generation.delay()`
- Models: `ReprobotStatus`, `PipelineStage`, `TestPlan`
