# ReproBot Workflow — Deep Dive

## Goal
Automatically reproduce security vulnerabilities in a sandbox environment to validate findings. The pipeline: feasibility check → test plan generation → code generation → execution → validation (VULNERABLE/SECURE/INCONCLUSIVE).

## Trigger
- Event: `llm_trigger` in `events.yaml`
- Workflow name: `reprobot_test_plan`
- Entry point: `reprobot_test_plan()` function decorated with `@workflow`

## Core Logic (Pipeline Stages)

### 1. Feasibility Check
- Reads `is_reproducible` attribute from Sauron Q&A (pre-computed by upstream LLM workflow)
- Parses `FeasibilityData` (reproducible flag, confidence, complexity, risk_level, affected_services, estimated_resources)
- **Source classification gate**: `detect_non_reproducible_source()` blocks ASEM, Embargo, detection alerts deterministically
- Emits `METRIC_FEASIBILITY_COMPLETED` metric

### 2. Test Plan Generation
- Calls `generate_test_plan(sauron_id, definition_id, feasibility, sauron, human_input)`
- Returns `TestPlan` + validation (checks if `Feasibility.AUTOMATABLE`)
- If not automatable → skip with status push + analyzer output
- Emits metrics: iteration count, generation time, time-from-sauron-creation

### 3. Code Generation (`reprobot_code_generation` @task)
- Calls `generate_code(sauron_id, definition_id, test_plan, prev_version, human_input)`
- Validates output; if invalid → error status + skip
- On success → dispatches `reprobot_execute_code.delay()`
- Supports iterative regeneration with `prev_version` feedback loop

### 4. Execution (`reprobot_execute_code` @task)
- **Approval gate**: If `corgi_config.automatic_code_execution` is False and not pre-approved → creates approval task, emits `PENDING_APPROVAL` state, returns
- Calls `execute_reproduction(sauron_id, definition_id, version, trigger)`
- Returns `ExecutionResult` with `checker_result` (VULNERABLE/SECURE/ERROR/INCONCLUSIVE)

### 5. Validation & Post-Processing
- On success (checker != ERROR):
  - Pushes final status, emits metrics, closes approval task
  - If VULNERABLE + config enabled → creates reverification task for post-mitigation re-run
- On failure:
  - If retries remaining → dispatches `reprobot_code_generation.delay()` with `prev_version` (feedback loop)
  - If max retries exceeded → error state, posts failure to approval task

## Concurrency & Idempotency
- `@lock_task(ConcurrencyMode.SKIP)` with `deduplication_id` — prevents parallel runs for same case
- `_has_active_definition()` check — skips if definition already exists (unless `force=True`)
- Approval task creation is idempotent (checks for existing open task with same tag)

## Tenants
- Configured via `TenantConfiguration.reprobotSandboxAccount: boolean` in CDK
- At least two tenants have it enabled (one with `posixGroups: ['aws-secops-cloudsec']`)
- Each tenant/stage gets a dedicated sandbox account: `reprobot-sandbox-{tenant}-{stage}`
- Settings loaded dynamically: `get_reprobot_settings(tenant_name, stage)`

## Design Choices
1. **Async task chaining**: Each stage is a separate `@task` dispatched via `.delay()` — enables independent retries and observability
2. **Corgi config gating**: Feature flags (`create_approval_task`, `automatic_code_execution`, `max_deployment_retries`, `create_reverification_task`) control behavior per environment
3. **DynamoDB + S3 persistence**: `ReproductionRepository` stores definitions, version snapshots, and code artifacts
4. **Dual observability**: Status pushed to Sauron custom fields AND CLEW analyzer output (for UI rendering)
5. **Human-in-the-loop**: Optional approval gate before execution; human_input parameter for guided regeneration
6. **Iterative code gen**: Failed executions feed back into code generation with previous version context

## Inter-Workflow Calls
- **Upstream**: Triggered by `llm_trigger` event (same as other LLM workflows like `llm_q_and_a`, `mitra_triage`)
- **Upstream dependency**: Requires `is_reproducible` attribute pre-populated by Q&A workflow
- **Internal async dispatch**:
  - `reprobot_test_plan` → `reprobot_code_generation.delay()`
  - `reprobot_code_generation` → `reprobot_execute_code.delay()`
  - `reprobot_execute_code` (on failure) → `reprobot_code_generation.delay()` (retry loop)
- **External integration**: `execute_reproduction()` calls sandbox execution infrastructure
- **Callback mechanism**: Emits `Callback(workflow_name="executeReprobot", ...)` for approval-triggered re-entry

## Key Models
- `ReprobotStatus`: Tracks pipeline progress (feasibility, test_plan, code_generated, executed, result, error)
- `PipelineStage`: FEASIBILITY → TEST_PLAN → CODE_GENERATION → EXECUTION → COMPLETED
- `ExecutionResult`: Contains status, checker_result (VULNERABLE/SECURE/ERROR/INCONCLUSIVE), error details
- `ApprovalStatus`: WAITING_FOR_APPROVAL / APPROVED / NOT_REQUIRED

## Failure Routing
- `BuilderTeam.OPRES` with `FailureSeverity.SEV_3`
