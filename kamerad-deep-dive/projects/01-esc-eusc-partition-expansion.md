# Project: Kamerad ESC/EUSC Partition Expansion

## Overview
| | |
|---|---|
| **Timeline** | June 2025 – February 2026 (~9 months) |
| **Role** | Lead engineer — full-stack implementation across 5 packages |
| **Scope** | Expand Kamerad (AWS Security IR platform) to the European Sovereign Cloud (EUSC) partition |
| **Tickets** | Kamerad-118, Kamerad-130, Kamerad-131, OpRes-EMEA-57, OpRes-EMEA-119 |
| **CRs** | CR-203264473, CR-203323159, CR-204281413, CR-256689172 |
| **Commits** | 22 of 28 total Kamerad commits |

---

## Goal

Enable Kamerad — a petabyte-scale managed Splunk platform serving 2,790 security investigation instances — to operate in the **European Sovereign Cloud (EUSC/ESC)** partition (`eusc-de-east-1`). This was a strategic initiative to support AWS Security Incident Response in EU-sovereign environments where data residency requirements prevent using commercial AWS regions.

The EUSC partition has significant service availability gaps compared to commercial AWS, requiring careful dependency auditing, architecture adaptation, and incremental rollout.

---

## What Was Done

### Phase 1: Dependency Audit & Planning (Feb–Mar 2025)
- Conducted a **full codebase audit** (Kamerad-118) to identify all AWS service dependencies and assess EUSC availability
- Investigated critical dependencies: ELB V2 availability (D212077194), Quarry/Basin data pipeline availability (D208534600)
- Produced a comprehensive Quip document mapping every service dependency to EUSC availability status
- Identified blockers and workarounds for missing services

### Phase 2: Account Provisioning (June 2025)
- Created new Isengard accounts for the ESC experiment in CN partition (used as deployment test bed)
- Fixed account name length constraints in Isengard (suffix too long for partition naming)
- Deployed Kamerad to CN test accounts with beta/prod subdomains to validate the multi-partition deployment pattern

### Phase 3: CDK Pipeline & Infrastructure (July–October 2025)
- Added ESC beta account to the deployment pipeline
- Configured partition-aware Lambda execution roles (ARN partition handling)
- Set up DNS using Transduction DNS account for ESC-experiment accounts
- Removed test accounts after validation, moved test build to end of pipeline
- Deployed full EUSC beta stage (`eda7d92` — "Partition expansion: EUSC - beta")
- Enabled EUSC prod deployment with reduced bake/alarm approval (new partition, no traffic yet)
- Configured OpenSearch with t3.small instance (cost-appropriate for initial low traffic)
- Upgraded aws-cdk-lib for EUSC region support

### Phase 4: Instance Stack Adaptation (October–November 2025)
- Added THF (EUSC) region to the per-instance Kamerad stack template
- Configured Docker registry URLs for EUSC partition (ECR endpoint differences)
- Fixed ECR URL construction for EUSC-specific endpoints
- Adapted Chronicle agent installation to use AWS CLI for file copy on EUSC (different S3 endpoint behavior)
- Removed unnecessary imports from instance stack

### Phase 5: Backend & Frontend (October 2025 – February 2026)
- Added new instance types available in EUSC to the Lambda backend
- Updated Python dependencies (MarkupSafe, MidwayInterceptor) for EUSC compatibility
- Added `aws-eusc` partition support in the React frontend with instance type restrictions (not all instance types available in EUSC)
- Implemented conditional UI logic to show only EUSC-available instance types when deploying in that partition

### Phase 6: Operational Fixes (January–March 2026)
- Fixed OpenSearch Lambda 502 error (OpRes-EMEA-57) — the `ddb_to_opensearch.py` handler failed in EUSC due to endpoint configuration differences
- Implemented UX improvements (OpRes-EMEA-119) — instance restriction messaging + Quarry UI link for EUSC users

---

## Technical Challenges

1. **Service availability gaps**: EUSC lacks many services available in commercial AWS. Required creative workarounds (e.g., different auth backend, no CloudFront signer, different ECR endpoints)
2. **Cross-partition DNS**: EUSC cannot use commercial Route53. Required setting up DNS delegation through a separate commercial account pattern
3. **Auth backend differences**: EUSC uses BINDLES auth (not BRASS_ONLY or DYNAMODB like other restricted partitions) — required testing the auth path end-to-end
4. **Instance type restrictions**: Not all EC2 instance types available in EUSC — required frontend and backend changes to enforce valid selections
5. **ECR endpoint format**: EUSC uses different ECR URL patterns than commercial/GovCloud/China — required instance stack template changes
6. **OpenSearch configuration**: Needed smaller instance types (t3.small) for cost efficiency in a new partition with low initial traffic

---

## Impact & Results

- **Expanded Kamerad to a 5th AWS partition** — enabling AWS Security IR teams to investigate incidents in EU-sovereign environments
- **Zero-downtime deployment** — existing 2,790 instances in other partitions unaffected
- **Full feature parity** (with documented restrictions) — EUSC users get the same Splunk dashboards, lookups, and automation
- **Reusable pattern** — the partition expansion approach (audit → test in CN → deploy beta → prod) can be replicated for future partitions (ISO, ISO-B are already scaffolded in the codebase)
- **22 commits across 5 packages** — demonstrated full-stack ownership from account provisioning to frontend UX

---

## Tradeoffs & Alternatives Considered

**Decision**: Used CN partition as a test bed before deploying to actual EUSC  
**Alternative**: Deploy directly to EUSC beta (faster iteration)  
**Reasoning**: EUSC is a sovereign partition with stricter compliance requirements — a broken deployment there has higher political/compliance risk than in CN where we already operate  
**Accepted downside**: Slower iteration cycle (2 extra weeks) and maintaining temporary CN test accounts that were later removed

---

**Decision**: Maintained single codebase with partition conditionals vs. forking per partition  
**Alternative**: Separate branch/package per partition (simpler per-partition logic)  
**Reasoning**: Forking would create N copies of every bug fix and feature — unmaintainable with a small team (2-3 engineers). Conditionals add complexity but keep maintenance linear  
**Accepted downside**: Code complexity — partition-aware `if/else` blocks throughout CDK, Lambda, and Frontend. Risk of accidentally breaking one partition when modifying another

---

**Decision**: Deployed EUSC prod with reduced bake time and no alarm approval gates  
**Alternative**: Full bake time (10 min) + alarm gates like commercial prod  
**Reasoning**: Zero traffic in EUSC at launch — alarms would never fire, bake time would just slow iteration. No users to impact if something breaks  
**Accepted downside**: Less safety signal during initial deployments. Committed to adding full gates once EUSC has real traffic

---

**Decision**: t3.small OpenSearch instance for EUSC (vs. r6g.large in commercial prod)  
**Alternative**: Match commercial prod sizing from day one  
**Reasoning**: EUSC has near-zero traffic initially. r6g.large costs ~$150/month vs. ~$25 for t3.small. Can resize without downtime when traffic grows  
**Accepted downside**: Manual resize needed later; potential brief performance degradation during resize if traffic spikes unexpectedly

---

**Decision**: Sequential pipeline deployment (beta→prod→cn→gov→eusc) vs. parallel partition deploys  
**Alternative**: Deploy all partitions in parallel (faster total deploy time)  
**Reasoning**: Sequential allows catching issues in less-critical environments first. A bug in EUSC-specific code won't reach EUSC prod if it fails in beta  
**Accepted downside**: Total deployment time is ~2 hours vs. ~30 minutes. A fix for a EUSC-only bug still has to pass through all prior stages

---

## Technologies Used
- AWS CDK (TypeScript) — pipeline, infrastructure, instance stacks
- Python (FastAPI) — backend API, Lambda handlers
- React + Cloudscape — frontend UI
- Isengard — account vending
- OpenSearch, DynamoDB, S3, ECR, ALB, Route53
- Multi-partition deployment (commercial, GovCloud, China, EUSC)

---

## Interview Talking Points

1. **Scope & ownership**: Led a 9-month initiative touching 5 packages across the full stack — from AWS account creation to user-facing UI
2. **Dependency management**: Conducted thorough audit of 20+ AWS service dependencies against EUSC availability before writing any code
3. **Incremental rollout**: Used CN partition as a safe test bed before deploying to actual EUSC, reducing risk
4. **Operational excellence**: Proactively fixed issues (OpenSearch 502, UX gaps) as they emerged post-deployment
5. **Scale context**: This platform manages 1.6 PB of data across 2,790 instances — partition expansion had to be zero-risk to existing operations
