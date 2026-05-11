# Project: Pipeline Unblock & Maintenance

## Overview
| | |
|---|---|
| **Timeline** | February 2026 |
| **Role** | On-call / operational support |
| **Scope** | Unblock the AWSSECKamerad deployment pipeline |
| **Ticket** | OpRes-EMEA-154 |
| **Packages** | AWSSECKameradCDK |

---

## Goal

Unblock the AWSSECKamerad deployment pipeline which was stuck, preventing any new code from reaching production. A blocked pipeline means no bug fixes, no security patches, and no new features can ship — a critical operational issue for a security-sensitive service.

---

## What Was Done

1. **Diagnosed the pipeline failure**: Identified the root cause of the pipeline blockage (build/deployment failure in one of the stages)
2. **Applied fix**: Resolved the blocking issue to restore pipeline flow
3. **Verified deployment**: Confirmed the pipeline progressed through all stages (beta → prod → china → govcloud → eusc) successfully
4. **CDK library upgrade**: As part of the unblock, upgraded `aws-cdk-lib` to resolve compatibility issues that were contributing to build failures

---

## Technical Context

The Kamerad pipeline deploys across 5 partitions in sequence with bake times and alarm checks between each stage. A failure in any stage blocks all subsequent deployments. The pipeline is self-mutating (CDK Pipelines), meaning pipeline infrastructure changes also flow through the same pipeline — creating a chicken-and-egg problem when the pipeline itself is broken.

---

## Impact & Results

- **Restored deployment capability** — team could ship code again
- **Unblocked other team members** — multiple pending CRs were waiting for pipeline to be green
- **Reduced MTTR** — quick diagnosis and fix minimized the window where the team couldn't deploy

---

## Interview Talking Points

1. **Operational ownership**: Taking responsibility for pipeline health as part of on-call duties
2. **Self-mutating pipelines**: Understanding the complexity of CDK Pipelines where the pipeline deploys itself
3. **Blast radius awareness**: A blocked pipeline affects the entire team and all partitions
