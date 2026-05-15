# Pipelines and Dashboards

This document catalogs all pipelines, dashboards, and monitoring infrastructure referenced in the summary repository.

---

## Pipelines

### TransductionWorkflows

| Field | Value |
|-------|-------|
| Pipeline ID | 7445655 |
| URL (archived) | pipelines.amazon.com/pipelines/TransductionWorkflows |
| Purpose | Deploys TransductionLambda and TransductionWorkflowsCDK packages |
| Packages | TransductionLambda, TransductionWorkflowsCDK |
| Stages | Build → Beta → Gamma → Prod |
| Key branches | mainline, epoxy-ticketing-to-epoxy-engage-glass-api |

**Notable events:** Pipeline blocked alerts auto-cut tickets via Carnaval monitoring.

---

### TransductionExecutorOpres

| Field | Value |
|-------|-------|
| URL (archived) | pipelines.amazon.com/pipelines/TransductionExecutorOpres |
| Purpose | Deploys the Transduction executor component for OpRes |
| Monitoring | Carnaval monitor: TransductionExecutorOpres.Pipeline.Monitor |

**Notable events:** Was in ALERT state May 2026 (ticket V2203009036).

---

### AWSSECKamerad

| Field | Value |
|-------|-------|
| URL (archived) | pipelines.amazon.dev/pipelines-wip/AWSSECKamerad |
| Purpose | Deploys Kamerad CDK and Lambda packages |
| Packages | AWSSECKameradCDK, AWSSECKameradLambda |
| Pipeline Account | 344599881584 |
| Bake time | 10 min CloudWatch alarm check per stage |

**Deployment order:** beta-all (parallel) → prod → prod-china → prod-govcloud → beta-eusc → prod-eusc

---

### AWSSECKameradAccounts

| Field | Value |
|-------|-------|
| Pipeline ID | 4457276 |
| Purpose | Manages Kamerad account infrastructure |
| Account | 677899312053 |

---

### AWS-Gruinard

| Field | Value |
|-------|-------|
| Pipeline ID | 4872758 |
| URL (archived) | pipelines.amazon.com/pipelines/AWS-Gruinard |
| Purpose | Deploys Gruinard platform (malware analysis) |
| Packages | AWS_Gruinard, AWS_GruinardCDK |
| Version Set | AWS-Gruinard/development |

**Strategy:** Self-mutating CDK Pipeline with stages: Source → Synth → SelfMutate → GlobalDNS → Beta → Gamma → Prod

**Deployment:** Canary 10%/5min (CodeDeploy Lambda), auto-rollback if <95% success rate.

---

### Pipeline Change References (from commits)

These are package/branch combinations tracked through pipeline deployments:

- **PKG/TransductionLambda/mainline** — Multiple deployments tracked
- **PKG/AWSSECKameradCDK/update-certificate-creation** — Certificate update deployment
- **PKG/AWSSECKameradCDK/mainline** — Standard Kamerad deployments
- **PKG/TransductionLambda/epoxy-ticketing-to-epoxy-engage-glass-api** — Epoxy migration branch

---

## Dashboards

### AWSGruinard-Summary

| Field | Value |
|-------|-------|
| Service | Gruinard |
| Purpose | Operational health dashboard for the Gruinard malware analysis platform |

**Key metrics:**
- Lambda invocations (~62K/week)
- Analysis engine success rates
- S3 storage utilization

---

### Transduction Operational Metrics

| Field | Value |
|-------|-------|
| Service | Transduction |

**Key metrics tracked:**
- LLM token consumption per minute (was 1M TPM limit, scaled to 10M TPM via round-robin)
- Throttling events (reduced from ~300/min to near-zero)
- Workflow delivery time (reduced from 20min avg to 5min avg)
- Sev-2 tickets per week (eliminated throttling-related ones)
- Sauron API throttles (~10,000 daily before dedup proposal)
- Per-tenant workflow execution counts

---

### Build References

| Build ID | Context |
|----------|---------|
| build.amazon.com/7823762620 | TransductionLambda build (May 2026) |
| build.amazon.com/7823762729 | TransductionLambda build (May 2026) |
| build.amazon.com/7630402095 | Build reference (Dec 2025) |

---

## Monitoring & Alerting

### Carnaval Monitors

| Monitor | Purpose |
|---------|---------|
| TransductionExecutorOpres.Pipeline.Monitor | Alerts when pipeline is blocked |
| TransductionWorkflows pipeline monitor | Standard pipeline health |

---

### CloudWatch Alarms (Kamerad)

- **33 alarms total** across the service
- Bake time validation: 10 min check per deployment stage

---

### CloudWatch Alarms (Gruinard)

- Dashboard: AWSGruinard-Summary
- Canary deployment: auto-rollback if <95% success rate
