# ReproBot: Schedule + Code Generation Deep Dive

## Goal — Scheduled Re-Verification

The `reprobot_execution_schedule` is a **daily scheduled scan** that finds all active reproduction definitions with generated code and re-executes them. This ensures vulnerabilities are continuously re-verified (still reproducible / now patched) without manual intervention.

## Schedule Frequency & Trigger

- Decorated with `@scheduled_workflow` (name: `reprobot_execution_schedule`)
- Runs **daily** (frequency configured externally via the scheduler infrastructure)
- Failure routing: OpRes team at SEV-3 severity
- Emits metrics: `METRIC_BATCH_COMPLETED` and `METRIC_BATCH_DISPATCHED_COUNT`

## Schedule Logic (Eligibility Filters)

1. Queries all `ACTIVE` definitions via a DDB GSI (`status-index`)
2. Filters to definitions in `EXECUTION` or `COMPLETED` pipeline stages
3. Skips definitions without a version snapshot that has a `cfn_template_ref`
4. Skips definitions with an execution already in `RUNNING` status
5. Dispatches `execute_reproduction.delay(sauron_id, definition_id, version)` for eligible ones

## Code Generation Logic (`generate_code`)

### Architecture: Dual-Agent Loop with Strands

| Component | Role |
|-----------|------|
| **Generation Agent** | Produces CFN template + checker script (model: `global.anthropic.claude-sonnet-4-6`) |
| **Validation Agent** | Reviews generated code for correctness |
| **CFN Validate** | AWS `validate_template` API call as hard gate |

### Iterative Refinement Loop

```
while iteration < max_ai_loop_iterations:
    1. Invoke generation agent → CloudFormationOutput(template, script)
    2. Validate CFN template via AWS API
       - If fails → synthetic CodeValidationReport, loop back
    3. Invoke validation agent → CodeValidationReport
       - If valid → break
       - If invalid → feed feedback back to generation agent, loop
```

- `max_ai_loop_iterations` sourced from Corgi config store
- Generation agent has access to `http_request` tool (Strands tools)
- Supports `human_input` for manual guidance and `previous_output` for iterative improvement
- Incorporates execution feedback from prior runs (deployment failures, checker results)

### Outputs (CloudFormationOutput)

| Field | Description |
|-------|-------------|
| `template` | CloudFormation YAML that provisions reproduction resources |
| `script` | Python checker script that validates the vulnerability against deployed resources |

### Artifact Storage

- Stored in S3: `{prefix}/{sauron_id}/{definition_id}/v{version}/template.yaml` and `code.py`
- References saved on `DefinitionVersionRecord` (`cfn_template_ref`, `code_ref`)

### Post-Generation State Machine

- **Success**: Stage → `CODE_GENERATION`, Status → `ACTIVE`, new version `ACTIVE`, previous version `DEPRECATED`
- **Failure**: Stage → `ERROR`, error message recorded, version still created (immutable audit trail)

## DynamoDB Models (Single-Table Design)

**Partition Key**: `sauron_id` | **Sort Key**: `record_type` (prefixed)

### DefinitionRecord (`DEF#{definition_id}`)

| Field | Type | Purpose |
|-------|------|---------|
| `sauron_id` | str | Sauron case identifier (PK) |
| `definition_id` | str | `def-{uuid12}` |
| `version` | int | Current version counter |
| `status` | Enum | `DRAFT` → `ACTIVE` → `DEPRECATED` |
| `current_stage` | PipelineStage | `FEASIBILITY` → `TEST_PLAN` → `CODE_GENERATION` → `EXECUTION` → `COMPLETED` |
| `feasibility_data` | FeasibilityData | Reproducibility assessment |
| `test_plan` | TestPlan | Steps, resources, validation criteria |
| `error_message` | str? | Last error |

### DefinitionVersionRecord (`DEF_VERSION#{definition_id}#v{00001}`)

| Field | Type | Purpose |
|-------|------|---------|
| `version` | int | Immutable version number |
| `generation_mode` | Enum | Currently only `CLOUDFORMATION` |
| `code_ref` | str | S3 URI to checker script |
| `cfn_template_ref` | str | S3 URI to CFN template |
| `status` | Enum | `DRAFT` / `ACTIVE` / `DEPRECATED` |
| `approval_status` | Enum | `WAITING_FOR_APPROVAL` / `APPROVED` / `NOT_REQUIRED` |

### ExecutionRecord (`EXEC#{definition_id}#{timestamp}`)

| Field | Type | Purpose |
|-------|------|---------|
| `execution_id` | str | `exec-{uuid12}` |
| `definition_version` | int | Which version was executed |
| `trigger` | Enum | `workflow` / `schedule` / `manual` |
| `status` | ExecutionStatus | `RUNNING` / `COMPLETED` / `FAILED` |
| `execution_result` | ExecutionResult | Checker outcome + errors |
| `evidence_refs` | dict | S3 URIs to evidence artifacts |
| `ttl` | int | DDB TTL (configurable days) |

## Key Design Choices

1. **Single-table DDB with sort-key prefixes** — All records (definitions, versions, executions) share one table, differentiated by SK prefix. Enables efficient queries per sauron_id.

2. **Immutable version snapshots** — Every code generation creates a new `DefinitionVersionRecord` regardless of success/failure. Provides full audit trail.

3. **Dual-agent validation** — Separates generation from validation to catch issues before deployment. CFN API validation acts as a hard structural gate before the AI reviewer.

4. **Feedback loop with execution results** — Previous execution failures (deployment errors, checker errors) are fed back into the next generation cycle, enabling self-healing code.

5. **Idempotent scheduling** — Schedule skips definitions with running executions, preventing duplicate concurrent runs.

6. **GSI for active definitions** — `status-index` GSI enables efficient cross-sauron queries for the scheduler without full table scans.

7. **S3 for large artifacts** — CFN templates and scripts stored in S3 with DDB holding only references. Avoids DDB item size limits.

8. **TTL on executions** — Execution records auto-expire, keeping the table lean while versions persist indefinitely.

9. **Approval gate on versions** — `ApprovalStatus` field supports human-in-the-loop before execution (though schedule currently checks stage, not approval).

10. **CheckerStatus taxonomy** — `VULNERABLE` / `SECURE` / `ERROR` / `INCONCLUSIVE` — distinguishes between "still exploitable", "patched", "test broke", and "can't determine".
