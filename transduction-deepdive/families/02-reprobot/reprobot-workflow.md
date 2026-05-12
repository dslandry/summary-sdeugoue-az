# reprobot_code_generation

## Goal

Generate CloudFormation templates and checker scripts that can reproduce a security vulnerability in a sandbox environment. Uses a dual-agent loop (generator + validator) with iterative refinement.

## Trigger Mechanism

- Dispatched via `reprobot_code_generation.delay()` from `reprobot_test_plan` after a successful, automatable test plan
- Also callable with `prev_version` parameter for retry-with-feedback after execution failures
- Decorated with `@task`

## Core Business Logic

1. Receive `sauron_id`, `definition_id`, `test_plan`, optional `prev_version` and `human_input`
2. **Generation Agent** (Strands, model: `global.anthropic.claude-sonnet-4-6`) produces `CloudFormationOutput`:
   - `template`: CFN YAML provisioning reproduction resources
   - `script`: Python checker script validating the vulnerability
3. **CFN API Validation**: Hard gate via AWS `validate_template` — if fails, synthetic error fed back to loop
4. **Validation Agent**: Reviews generated code for correctness → `CodeValidationReport`
5. Loop up to `max_ai_loop_iterations` (from Corgi config) until validation passes
6. **Safety checks** (`safety.py`): Deterministic validation of template + script
7. On success: store artifacts to S3, create `DefinitionVersionRecord`, deprecate previous version, dispatch `reprobot_execute_code.delay()`
8. On failure: set stage to ERROR, record error message

## Tenants Enabled

Enabled via `reprobotSandboxAccount: true` in CDK. Dedicated sandbox per tenant.

## Design Choices & Tradeoffs

| Decision | Rationale |
|----------|-----------|
| Dual-agent (generator + validator) | Catches issues before deployment; separation of concerns |
| CFN API as hard gate | Structural validation independent of AI judgment |
| Iterative loop with feedback | Self-correcting; LLM sees its own errors |
| Immutable version snapshots | Every generation (success or failure) creates a record — full audit trail |
| S3 for artifacts, DDB for references | Avoids DDB 400KB item limit; enables large templates |
| `human_input` parameter | Allows manual guidance for edge cases without code changes |
| Previous version context | Execution failures feed back into next generation cycle |

## Production Impact & Metrics

| Period | Succeeded | Failed | Fail Rate |
|--------|-----------|--------|-----------|
| 30-day | 569 | 1 | 0.2% |
| 7-day | 206 | 0 | 0% |
| Daily avg | ~19 | — | — |

## Code References

- Entry: `reprobot_workflow.py` → `reprobot_code_generation()` task
- Agent: `code_generation/` (generation + validation agents)
- Safety: `safety.py` → `validate_cfn_template()`, `validate_checker_script()`
- Storage: `ReproductionRepository` → S3 + DDB
- Models: `CloudFormationOutput`, `CodeValidationReport`, `DefinitionVersionRecord`
