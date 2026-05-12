# Compliance & Governance Workflows — Deep Dive

## 1. FedRAMP Compliance Workflow (`fedramp_compliance_workflow`)

| Aspect | Detail |
|--------|--------|
| **Goal** | Assess Sauron security issues for FedRAMP compliance impact using LLM agents (assessment agent → validation → writer agent → CAR detection). |
| **Trigger** | `llm_trigger` (LLMWorkflowEvent) |
| **Core Logic** | 1. Fetches Sauron ticket updates & team members. 2. Calls `ComplianceProcessor.generate_prompt()` → `call_regime_assessment_agent()`. 3. Validates LLM output (raises `HallucinationError` if regions are inaccurate). 4. Calls writer agent to produce human-readable summary. 5. Calls CAR detection agent for ground-truth recall/precision. 6. Builds compliance record & Sauron task. |
| **Lib** | `compliance/lib/` — `base.py` (ComplianceProcessor), `fedramp_processor.py`, `mapping.py`, `models.py`, `fedramp/prompt.py`, `fedramp/tools.py`, `fedramp/exceptions.py` |
| **Tenants** | Registered as `FEDRAMP_COMPLIANCE_WORKFLOW` in workflows.ts. Failure routing → BuilderTeam.RADAR (SEV-2.5). Max 10 retries, 60s delay. |

---

## 2. NIS2 One-Click (`nis2_one_click`)

| Aspect | Detail |
|--------|--------|
| **Goal** | Generate quicklinks for SecOps staff to create outbound tickets to service teams from inbound NIS2 (EU directive) incidents. |
| **Trigger** | `sauron_tags_updated` (activates when tags include `NIS2` or `ROC_Escalation`) |
| **Core Logic** | 1. Checks for `READY_TAGS` (NIS2, ROC_Escalation) and absence of `COMPLETED_TAG`. 2. Extracts Sauron case details (source, category, state, related items). 3. Builds a pre-filled ticket URL using `OUTBOUND_TICKET_TEMPLATE` with placeholders for manual completion. 4. Routes to ROC CTI (`AWS Security Assurance/ROC-Obligations/Incident Reporting-Security`), resolver group `AWS RegOps-Operations`, assignee `ROC-OnCall`. |
| **Tenants** | Registered as `NIS2_ONE_CLICK` in workflows.ts. |

---

## 3. AppSec One-Click (`appsec_one_click`)

| Aspect | Detail |
|--------|--------|
| **Goal** | Generate quicklinks for SecOps staff to create outbound tickets from inbound AppSec Sev2 incidents. Migrated from an automated runbook. |
| **Trigger** | `sauron_created` |
| **Core Logic** | 1. Skips if already tagged with `opres_sea_1_click`. 2. Retrieves inbound ticket from `primaryItem`. 3. Extracts CTI from ticket description via `extract_cti_from_description()`. 4. Validates CTI well-formedness; posts warning to ticket if invalid. 5. Resolves resolver group for extracted CTI. 6. Generates pre-filled ticket creation URL. 7. Tags Sauron case as processed. |
| **Tenants** | Registered as `APPSEC_ONE_CLICK` in workflows.ts. Resolver group: `AWS SecOps Evaluation`. |

---

## 4. Bug Bounty Automation (`bug_bounty_automation`)

| Aspect | Detail |
|--------|--------|
| **Goal** | Automatically create Action Items for fix validation on Sauron issues sourced from the Bug Bounty program, routing to Bug Bounty team (not VAPT). |
| **Trigger** | `sauron_created`, `sauron_source_updated` |
| **Core Logic** | 1. Checks if Source == "Bug Bounty" and tag `bug_bounty_automation` not already present. 2. Searches existing action items to avoid duplicates. 3. Creates Action Item with title `[Bug Bounty] Fix Validation Required - {alias}`, EDD = 7 days, Sev3. 4. Assigns to issue requestor. 5. Grants read permission to Bug Bounty team. 6. Tags Sauron case. |
| **Tenants** | Registered as `BUG_BOUNTY_AUTOMATION` in workflows.ts. Uses `ConcurrencyMode.WAIT` lock on sauron_id. |

---

## 5. Automated Quality Review (`automated_quality_review`)

| Aspect | Detail |
|--------|--------|
| **Goal** | LLM-powered quality review of Sauron case handling — assesses whether the case was handled per runbook procedures and posts structured feedback. |
| **Trigger** | `sauron_tags_updated` (activated by `CQR_TRIGGER_TAG`) |
| **Core Logic** | 1. Fetches Sauron case data, worklogs (human-authored only), and custom fields. 2. Searches & caches team runbooks (TTL-based cache, max chars limit). 3. Builds prompt from `CQR_SYSTEM_PROMPT` + `CQR_USER_PROMPT_TEMPLATE` with case context. 4. Calls Bedrock (structured output) → `CQRAssessment` model. 5. Writes assessment to Sauron custom thread (`CQR_CUSTOM_THREAD_NAME`). 6. Updates custom fields (reviewed_by, site_reviewed, review_source). 7. Tags case with `CQR_WORKFLOW_TAG`. |
| **Tenants** | Registered as `AUTOMATED_QUALITY_REVIEW` in workflows.ts. Failure routing → BuilderTeam.CORPSEC (SEV-3). CorpSec team (`CORPSEC_TEAM_ID`). |

---

## Summary Table

| Workflow | Trigger Event | LLM? | Action Type |
|----------|--------------|-------|-------------|
| FedRAMP Compliance | `llm_trigger` | ✅ Multi-agent (assessment + writer + CAR) | Compliance record + Sauron task |
| NIS2 One-Click | `sauron_tags_updated` | ❌ | Quicklink generation |
| AppSec One-Click | `sauron_created` | ❌ | Quicklink generation |
| Bug Bounty Automation | `sauron_created`, `sauron_source_updated` | ❌ | Action Item creation |
| Automated Quality Review | `sauron_tags_updated` | ✅ Bedrock structured | Custom thread assessment |

## Shared Patterns
- All use `@workflow` decorator with optional `@lock_task` for concurrency control.
- Return `WorkflowResult` (Success/Skipped).
- Registered in `events.yaml` for event routing and `workflows.ts` for CDK deployment.
- Idempotency via tags (check-before-act pattern).
