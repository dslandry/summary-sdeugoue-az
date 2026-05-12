# fedramp_compliance_workflow — FedRAMP Compliance Assessment

## Identity
| Field | Value |
|-------|-------|
| Workflow | `fedramp_compliance_workflow` |
| Role | Assess Sauron security issues for FedRAMP compliance impact using multi-agent LLM pipeline |
| Trigger | `llm_trigger` (LLMWorkflowEvent) |
| Model | Multi-agent: assessment agent → writer agent → CAR detection agent |
| Failure routing | BuilderTeam.RADAR (SEV-2.5) |

## Logic Flow
```
llm_trigger (LLMWorkflowEvent)
  │
  ├─ Fetch Sauron ticket updates & team members
  │
  ├─ ComplianceProcessor.generate_prompt()
  │
  ├─ call_regime_assessment_agent()
  │     └─ Validates output (raises HallucinationError if regions inaccurate)
  │
  ├─ call_writer_agent()
  │     └─ Produces human-readable compliance summary
  │
  ├─ call_car_detection_agent()
  │     └─ Ground-truth recall/precision check
  │
  ├─ Build compliance record & Sauron task
  │
  └─ Return WorkflowResult.Success
```

## Key Behavior
- Three-stage LLM pipeline with validation between stages
- Hallucination detection on region accuracy (raises `HallucinationError`)
- Max 10 retries with 60s delay between attempts
- Dedicated library: `compliance/lib/` (base, fedramp_processor, mapping, models, prompt, tools, exceptions)

## Infrastructure
- **Lib:** `compliance/lib/base.py` (ComplianceProcessor), `fedramp/prompt.py`, `fedramp/tools.py`
- **Models:** `compliance/lib/models.py` for structured output schemas

## Concurrency & Idempotency
- `@lock_task(ConcurrencyMode.SKIP)` — skips if already running for same case
- Max 10 retries, 60s delay

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | 8 |
| task-failed (cloudsec) | 29 |
| Failure rate | 78% ⚠️ |

**Investigation needed:** High failure rate likely due to LLM hallucination errors or upstream data issues.

## Tenants
- CloudSec (primary)
