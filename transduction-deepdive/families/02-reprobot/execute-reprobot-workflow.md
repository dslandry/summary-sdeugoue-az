# execute_reprobot / reprobot_execute_code

## Goal

Deploy AI-generated CloudFormation templates + checker scripts into a sandbox AWS account, invoke the checker Lambda, and report whether the vulnerability is reproducible (VULNERABLE/SECURE/INCONCLUSIVE/ERROR).

## Trigger Mechanism

- **`execute_reprobot_workflow`**: API-triggered `@workflow`. Routes by `parameters.step` (test_plan/generate_code/execute_repro/all)
- **`reprobot_execute_code`**: `@task` dispatched via `.delay()` from code generation or approval callback
- **`execute_reproduction`**: `@task` with `@lock_task(ConcurrencyMode.SKIP)` — the actual execution engine

## Core Business Logic

1. Load version record (CFN template + checker script) from DDB/S3
2. **Approval gate**: If `automatic_code_execution=False` and not pre-approved → create approval task, emit PENDING_APPROVAL, return
3. Create execution record in DDB
4. Assume role into sandbox account (STS)
5. Deploy **resource stack** (AI-generated CFN — the infrastructure to test)
6. Deploy **runner stack** (bundled template — Lambda with checker script in VPC)
7. Invoke checker Lambda synchronously (`RequestResponse`, `LogType="Tail"`)
8. Parse `CheckerResult`: VULNERABLE | NOT_VULNERABLE | ERROR | INCONCLUSIVE
9. Store evidence (checker_result.json, checker_logs.txt) to S3
10. Update execution record with result
11. **Cleanup** (always, in finally): delete both stacks, empty S3 buckets first

### On Failure (retry loop)
- If `attempt < max_deployment_retries` → dispatch `reprobot_code_generation.delay(prev_version=V)` with error feedback
- If max retries exceeded → error state, close out

## Tenants Enabled

Enabled via `reprobotSandboxAccount: true`. Each tenant gets `reprobot-sandbox-{tenant}-{stage}` account.

## Design Choices & Tradeoffs

| Decision | Rationale |
|----------|-----------|
| Two-stack architecture | Separates untrusted (AI-generated) from trusted (runner) infrastructure |
| Always-cleanup in finally | Prevents orphaned stacks and cost leakage |
| UUID suffix on stack names | Prevents collisions across concurrent runs |
| Synchronous Lambda invocation | Immediate result, no async polling complexity |
| Evidence persistence to S3 | Full audit trail for security review |
| S3 bucket emptying before deletion | Non-empty buckets block CFN stack deletion |
| Concurrency guard (SKIP mode) | Prevents parallel runs for same definition_id |
| Configurable approval gate | Balances automation speed vs. human oversight |

## Production Impact & Metrics

| Task | Period | Succeeded | Failed | Fail Rate |
|------|--------|-----------|--------|-----------|
| reprobot_execute_code | 30-day | 411 | 2 | 0.5% |
| reprobot_execute_code | 7-day | 220 | 1 | 0.5% |
| execute_reprobot | 30-day | 49 | 3 | 5.8% |
| execute_reprobot | 7-day | 26 | 1 | 3.7% |

## Code References

- Entry: `reprobot_workflow.py` → `execute_reprobot_workflow()`, `reprobot_execute_code()`, `execute_reproduction()`
- CFN: `cfn.py` → `deploy_cfn_stack()`, stack waiters, cleanup
- Safety: `safety.py` → pre-deployment validation
- Models: `ExecutionRecord`, `ExecutionResult`, `CheckerResult`, `FailureSource`
