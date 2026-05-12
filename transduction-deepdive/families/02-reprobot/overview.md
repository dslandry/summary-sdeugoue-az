# Reprobot Family — Overview

## Summary

The Reprobot family automatically reproduces security vulnerabilities in isolated sandbox environments. It generates CloudFormation templates + checker scripts via LLM, deploys them safely, and validates whether a vulnerability is exploitable. The pipeline is fully automated with optional human-in-the-loop approval.

## Architecture

```
llm_trigger event
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  reprobot_test_plan (~6,300/day)                    │
│  LLM generates feasibility check + test plan        │
└─────────────────────────────────────────────────────┘
    │
    ▼ (if automatable)
┌─────────────────────────────────────────────────────┐
│  reprobot_code_generation (~19/day)                 │
│  Strands Agent: CFN template + checker script       │
│  Dual-agent loop: generator → validator → CFN API   │
└─────────────────────────────────────────────────────┘
    │                    ▲
    ▼                    │ (retry with error feedback)
┌─────────────────────────────────────────────────────┐
│  Safety Checks (5 layers)                           │
│  prompt → code validation → IAM Deny →             │
│  sandbox isolation → VPC placement                  │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  execute_reprobot / reprobot_execute_code (~14/day) │
│  Deploy to sandbox account, invoke checker Lambda   │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  Result: VULNERABLE │ SECURE │ INCONCLUSIVE │ ERROR │
└─────────────────────────────────────────────────────┘

Scheduled (daily):
┌─────────────────────────────────────────────────────┐
│  reprobot_execution_schedule                        │
│  Re-verifies all active definitions daily           │
└─────────────────────────────────────────────────────┘
```

## Production Metrics (cloudsec tenant)

| Workflow | 30d Total | 30d Fail Rate | 7d Total | 7d Fail Rate | ~Daily |
|----------|-----------|---------------|----------|--------------|--------|
| reprobot_test_plan | 189,481 | 0% | 52,232 | 0% | 6,300 |
| reprobot_code_generation | 570 | 0.2% | 206 | 0% | 19 |
| reprobot_execute_code | 413 | 0.5% | 221 | 0.5% | 14 |
| execute_reprobot | 52 | 5.8% | 27 | 3.7% | 2 |
| reprobot_execution_schedule | daily | — | daily | — | 1 |

## Tenants

Enabled via `reprobotSandboxAccount: true` in CDK TenantConfiguration. Each tenant gets a dedicated sandbox account: `reprobot-sandbox-{tenant}-{stage}`.

## Key Design Decisions

1. **5-layer safety**: Prompt instructions → deterministic code validation (safety.py) → IAM Deny policies → sandbox account isolation → VPC placement
2. **Dual-agent code generation**: Separate generator and validator agents with CFN API as hard gate
3. **Immutable version snapshots**: Every code gen creates a new DefinitionVersionRecord in DDB (full audit trail)
4. **Approval gate**: Configurable human-in-the-loop via `automatic_code_execution` flag
5. **Self-healing retry loop**: Execution errors fed back to code generation for LLM-guided fixes
6. **Single-table DDB**: PK=sauron_id, SK=prefixed record_type (DEF#, DEF_VERSION#, EXEC#)
7. **Two-stack architecture**: Resource stack (AI-generated, untrusted) + Runner stack (bundled, trusted)
8. **Always-cleanup**: Both stacks deleted in finally block regardless of outcome

## Key Observations

- **Massive funnel**: 189K test plans → 570 code generations → 413 executions. Most cases filtered at feasibility.
- **Near-zero failure**: Test plan and code gen are extremely reliable (0-0.2% failure).
- **execute_reprobot higher failure**: 5.8% failure rate expected — it's the integration point with real AWS infrastructure.
- **Self-healing works**: Retry loop with error feedback means transient deployment failures auto-recover.

## Files in This Family

| File | Covers |
|------|--------|
| [reprobot-workflow.md](reprobot-workflow.md) | reprobot_code_generation task |
| [execute-reprobot-workflow.md](execute-reprobot-workflow.md) | execute_reprobot + reprobot_execute_code |
| [reprobot-execution-schedule.md](reprobot-execution-schedule.md) | Daily re-verification schedule |
| [reprobot-test-plan.md](reprobot-test-plan.md) | reprobot_test_plan (feasibility + test plan gen) |
