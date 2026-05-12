# reprobot_execution_schedule

## Goal

Daily scheduled re-verification of all active reproduction definitions. Ensures vulnerabilities are continuously re-tested (still exploitable vs. now patched) without manual intervention.

## Trigger Mechanism

- Decorated with `@scheduled_workflow` (name: `reprobot_execution_schedule`)
- Runs **daily** via scheduler infrastructure
- Failure routing: `BuilderTeam.OPRES` at `FailureSeverity.SEV_3`

## Core Business Logic

1. Query all `ACTIVE` definitions via DDB GSI (`status-index`)
2. Filter to definitions in `EXECUTION` or `COMPLETED` pipeline stages
3. Skip definitions without a version snapshot that has `cfn_template_ref`
4. Skip definitions with an execution already in `RUNNING` status
5. For each eligible definition: dispatch `execute_reproduction.delay(sauron_id, definition_id, version, trigger="schedule")`
6. Emit metrics: `METRIC_BATCH_COMPLETED` and `METRIC_BATCH_DISPATCHED_COUNT`

### Eligibility Criteria Summary

| Check | Purpose |
|-------|---------|
| Status = ACTIVE | Only re-verify live definitions |
| Stage = EXECUTION or COMPLETED | Must have passed code generation |
| Has cfn_template_ref | Must have deployable code |
| No RUNNING execution | Prevents duplicate concurrent runs |

## Tenants Enabled

Enabled via `reprobotSandboxAccount: true`. Runs per-tenant with tenant-specific sandbox accounts.

## Design Choices & Tradeoffs

| Decision | Rationale |
|----------|-----------|
| Daily frequency | Balances freshness vs. cost (each run deploys real AWS resources) |
| GSI for active definitions | Efficient cross-sauron query without full table scan |
| Skip running executions | Idempotent — prevents duplicate concurrent runs |
| Trigger="schedule" on execution records | Distinguishes scheduled from workflow-triggered runs for metrics |
| Batch metrics | Operational visibility into schedule health |
| SEV-3 failure routing | Schedule failures are important but not immediately critical |

## Production Impact & Metrics

| Metric | Value |
|--------|-------|
| Frequency | Daily |
| Dispatches per run | Varies (all eligible active definitions) |
| Failure routing | SEV-3 to OpRes |

The schedule feeds into `execute_reproduction` which has its own metrics (411 succeeded / 2 failed in 30d).

## Code References

- Entry: `reprobot_workflow.py` → `reprobot_execution_schedule()`
- Query: `ReproductionRepository` → GSI query on `status-index`
- Dispatch target: `execute_reproduction.delay()`
- Models: `DefinitionRecord`, `DefinitionVersionRecord`, `ExecutionRecord`
