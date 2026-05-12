# ReproBot Execution Deep Dive

## Goal
Execute AI-generated CloudFormation templates + checker scripts in a sandbox AWS account to validate whether a security vulnerability is reproducible. The system deploys infrastructure, runs a read-only checker Lambda, and reports VULNERABLE/NOT_VULNERABLE/ERROR.

## Trigger (Entry Points)

1. **`execute_reprobot_workflow`** — API-triggered Celery workflow (`@workflow` decorator). Dispatches to sub-steps based on `parameters.step`:
   - `test_plan` / `all` → `reprobot_test_plan()` (synchronous)
   - `generate_code` → `reprobot_code_generation()` (synchronous)
   - `execute_repro` → `reprobot_execute_code.delay()` (async via Celery)

2. **`reprobot_execute_code`** — Celery `@task`. Called via `.delay()` from:
   - The workflow API (step=execute_repro, with `approved=True`)
   - `reprobot_code_generation` after successful code gen (with `approved=False` unless auto-execution enabled)

3. **`execute_reproduction`** — Celery `@task` with `@lock_task(SKIP)` concurrency guard. The actual execution engine called by `reprobot_execute_code`.

## Core Logic Flow (execute_reproduction)

```
1. Load version record (CFN template + checker script) from DynamoDB/S3
2. Create execution record in DDB
3. Assume role into sandbox account (STS)
4. Deploy resource stack (CFN) — the infrastructure to test
5. Deploy runner stack (CFN) — Lambda with checker script in VPC
6. Invoke checker Lambda (synchronous RequestResponse)
7. Parse CheckerResult (status: VULNERABLE | NOT_VULNERABLE | ERROR)
8. Store evidence artifacts (checker_result.json, checker_logs.txt) to S3
9. Update execution record with result
10. Cleanup: delete both stacks (always, even on failure)
```

### CFN Deployment Details (`cfn.py`)
- Uses `deploy_cfn_stack()` with create-or-update semantics
- Handles ROLLBACK_COMPLETE/CREATE_FAILED by deleting and recreating
- Polls via CloudFormation waiters (configurable interval/max via settings)
- On timeout (still IN_PROGRESS), triggers deletion to prevent orphaned stacks
- Tags all stacks with `reprobot:sauron-id` and `reprobot:managed`
- Uses a dedicated `sandbox_cfn_exec_role_arn` (least-privilege execution role)
- VPC config injected from SSM parameter `/reprobot/sandbox/vpc-config`

### Runner Lambda
- Checker script packaged as a Lambda zip, uploaded to S3
- Deployed via `runner_template.yaml` (bundled) with VPC placement
- Stack outputs from resource stack passed as JSON parameter to Lambda env
- Invoked with `LogType="Tail"` to capture last 4KB of logs

## Safety Mechanisms (safety.py)

### Design Philosophy
> "Deterministic validation that backs up prompt-level instructions — cannot be bypassed by prompt injection."

### CFN Template Validation (`validate_cfn_template`)
| Check | Details |
|-------|---------|
| **Blocked resources** | CloudFront distributions (inherently public) |
| **Blocked permissions** | `cloudfront:CreateDistribution`, `cloudfront:UpdateDistribution`, `lambda:CreateFunctionUrlConfig` |
| **Public exposure** | Lambda URLs (AuthType=NONE), ALBs (internet-facing), API Gateway (non-PRIVATE), Security Groups (0.0.0.0/0 or ::/0 ingress) |
| **IAM overprivilege** | Wildcard principals (`*`), wildcard actions (`*`), blocked permissions in Allow statements |
| **Required properties** | S3 buckets must have full PublicAccessBlockConfiguration (all 4 flags true) |

### Checker Script Validation (`validate_checker_script`)
| Check | Details |
|-------|---------|
| **Forbidden imports** | `subprocess` |
| **Forbidden calls** | `os.system`, `os.popen`, `os.exec*`, `os.spawn*`, `eval()`, `exec()` |
| **External URLs** | Any non-AWS domain (not amazonaws.com, aws.dev, amazon.com, amazon.dev) |
| **Write operations** (warning) | `create_bucket`, `run_instances`, `create_function`, `create_stack`, `create_role`, `put_object` |

### Defense-in-Depth Layers
1. **Prompt instructions** — Tell AI not to create public resources
2. **Code-level safety** (`safety.py`) — Deterministic regex/YAML validation pre-deployment
3. **IAM-level enforcement** — `runner_template.yaml` has explicit Deny on write operations for checker Lambda role
4. **Sandbox isolation** — Separate AWS account via STS AssumeRole
5. **VPC placement** — Runner Lambda deployed in sandbox VPC with security group

### Architecture: Data-Driven Checks
- `CFN_RESOURCES_CUSTOM_CHECKS` registry with `@_register_check` decorator
- Each resource type has a dedicated validation function returning `list[SafetyViolation]`
- Raises `ValueError` on duplicate registration (prevents silent overwrites)
- `SafetyReport` model with `format()` method for AI feedback loop

## Retry Logic

```
reprobot_execute_code (attempt N)
  ├── execute_reproduction() → SUCCESS
  │     └── Done. Emit metrics, push status, create reverification task if VULNERABLE
  └── execute_reproduction() → FAILED (deployment or checker error)
        ├── attempt >= max_deployment_retries → Give up, emit error state
        └── attempt < max → reprobot_code_generation.delay(prev_version=V, attempt=N+1)
                              └── Regenerates code with failure feedback
                                    └── reprobot_execute_code.delay(attempt=N+1)
```

- **Max retries**: Configurable via `corgi_config.max_deployment_retries`
- **Feedback loop**: On failure, dispatches back to code generation with the execution error so the LLM can fix the template/script
- **Concurrency**: `@lock_task(ConcurrencyMode.SKIP)` on `execute_reproduction` prevents parallel runs for same definition_id

## Approval Gate

- Controlled by `corgi_config.automatic_code_execution`
- If not auto-approved: publishes `WAITING_FOR_APPROVAL` status, emits `PENDING_APPROVAL` analyzer state with callback info
- Callback re-invokes via `executeReprobot` workflow with `step=execute_repro` and `approved=True`

## Design Choices

1. **Two-stack architecture**: Resource stack (AI-generated) + Runner stack (bundled template) — separates untrusted from trusted infrastructure
2. **UUID suffix on stack names**: Prevents collisions across concurrent runs
3. **Always-cleanup in finally block**: Both stacks deleted regardless of outcome
4. **Evidence persistence**: Checker results and logs stored to S3 for audit trail
5. **Synchronous Lambda invocation**: `RequestResponse` ensures immediate result (no async polling needed)
6. **Metrics at every stage**: Deployment, execution, pipeline errors, time-to-code-gen all instrumented
7. **Structured error model**: `ExecutionError` with `FailureSource` enum enables targeted retry logic
8. **S3 bucket emptying before stack deletion**: `StackCleaner` handles non-empty buckets that would block CFN deletion
