# Vulnerability Management Workflows — Deep Dive

## Overview

7 workflows spanning CVE enrichment, threat classification, VAPT determination, and severity downgrade automation.

---

## 1. `enrich_sauron_cve`

- **Goal**: Extract CVE IDs from SIM/TT tickets linked to a Sauron issue and enrich the Sauron's custom fields + worklog with CVE metadata.
- **Triggers**: `sauron_created`, `sauron_related_items_updated`, `sauron_primary_item_updated`
- **Core Logic**:
  1. Checks if the change involves a SIM or TT item (primary or related).
  2. Extracts previously known CVEs from Sauron custom fields.
  3. Fetches ticket content via Tickety, runs regex CVE extraction (`search_ticket_for_cve`).
  4. Updates Sauron custom fields with new CVE IDs and updates worklog via `CveWorklogEntryUpdaterService`.
  5. Persists CVE↔Sauron mapping in DynamoDB (`CveMappingRepository`).
- **Tenants**: Runs on any tenant that subscribes to the triggering events (general CloudSec tenants).
- **Infra**: DynamoDB tables `cve-mappings`, `cve-enrichment-data`, `cve-registry`.

---

## 2. `broadcast_cve_update_to_saurons`

- **Goal**: When CVE metadata changes (e.g., AVM assessment update), propagate the update to ALL Sauron issues linked to that CVE.
- **Trigger**: `cve_updated` (custom event from CVE metadata pipeline)
- **Core Logic**:
  1. Receives `CveUpdateEvent` with a `cve_id`.
  2. Queries `CveMappingRepository` for all Sauron aliases linked to that CVE.
  3. Uses a Celery `chord` (parallel group + callback) to update each Sauron's worklog with latest CVE metadata.
  4. Callback emits metrics on success count; error handler logs partial completions.
- **Tenants**: Cross-tenant — operates on any Sauron that has a CVE mapping regardless of tenant.
- **Pattern**: Fan-out via Celery chord for parallel processing.

---

## 3. `suggest_team_for_cve`

- **Goal**: When a CVE-related Sauron is categorized, identify which AWS service teams should be engaged for remediation.
- **Triggers**: `sauron_oncall_categories_updated`, `sauron_tags_updated`
- **Core Logic**:
  1. Checks if oncall category is "Software - Known/Published CVE" or "Embargo - External - Software", or tag `SecInsights_CloudSec_eventloop_3PCVE`.
  2. Idempotency: skips if `WORKFLOW_TAG` ("transduction cve engagement") already present.
  3. Fetches ticket content via Tickety, extracts CVE IDs via regex.
  4. Calls `get_suggested_teams_to_engage` (likely queries AVM/CVE DB for affected packages → owning teams).
  5. Generates a human-readable suggestion message and writes to Sauron worklog.
  6. Tags the Sauron with `WORKFLOW_TAG` to prevent re-runs.
- **Tenants**: CloudSec tenants handling CVE triage.

---

## 4. `star_classification_sauron`

- **Goal**: Classify Sauron issues using SMGS (Security Metrics & Grading System) cross-wires to determine STAR (Security Threat Assessment Rating).
- **Trigger**: `sauron_created`, `sauron_tags_updated`
- **Core Logic**:
  1. Checks if already classified (tags `TAG_SMGS_HIGH_CONFIDENCE` or `TAG_SMGS_MEDIUM_CONFIDENCE`).
  2. Extracts text from Sauron data.
  3. Calls `process_star_classification` which likely invokes an ML/LLM model for classification.
  4. Tags Sauron with confidence-level classification result.
- **Tenants**: General — any tenant subscribing to sauron_created/tags_updated.
- **Deduplication**: Uses `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS`.

---

## 5. `star_classification_outbound`

- **Goal**: Same STAR classification but triggered by outbound ticket events (tickets created/modified outside Sauron).
- **Trigger**: `outbound_ticket_modified`
- **Core Logic**:
  1. Extracts ticket ID from `OutboundTicketEventMessage`.
  2. Looks up the Sauron linked to that ticket via `get_sauron_from_primary_item`.
  3. Checks if already classified (same tag check as sauron variant).
  4. Extracts text and runs `process_star_classification`.
- **Tenants**: Same as star_classification_sauron.
- **Shared**: Both star workflows use `forced_workflow_name=STAR_WORKFLOW_NAME` for unified metrics/dedup.

---

## 6. `vapt_engagement_determination`

- **Goal**: Assess whether a Sauron security issue requires VAPT (Vulnerability Assessment & Penetration Testing) engagement for fix verification.
- **Triggers**: `sauron_created`, `sauron_related_items_updated`
- **Core Logic**:
  1. Evaluates 4 VAPT criteria: (a) AWS service involved, (b) externally exploitable, (c) testable vulnerability type, (d) deployable fix exists.
  2. Uses constants: `AWS_SERVICES`, `EXTERNAL_EXPLOIT_INDICATORS`, `TESTABLE_VULNERABILITY_TYPES`, `FIX_DEPLOYMENT_INDICATORS`.
  3. Checks for existing VAPT engagement to avoid duplicates (`VAPT_ENGAGEMENT_INDICATORS`).
  4. If criteria met → adds `vapt_required` tag to Sauron.
  5. Structured models: `VAPTAssessment`, `VAPTCriteria`, `VAPTEngagement`, `VAPTIndicators`.
- **Tenants**: Dedicated `vapt` tenant (team: `aws-vapt-team`, teamId: `amzn1.abacus.team.awp2kyp4bxjjan5j5kea`). Deployed in both beta and prod.
- **Failure Routing**: `SEV_2_5` to CloudSec builder team.

---

## 7. `sev2_downgrade_assessment`

- **Goal**: Automatically assess whether a Sev-2 ticket downgrade to Sev-3 is justified, using LLM evaluation.
- **Trigger**: `outbound_ticket_modified` (specifically when severity field is updated)
- **Core Logic**:
  1. Checks if `severity` is in `updated_fields`; skips otherwise.
  2. Validates ticket meets downgrade criteria (`_should_process_ticket_downgrade`).
  3. Fetches ticket data + comments via Tickety.
  4. Builds LLM prompt from `EVALUATION_PROMPT_TEMPLATE` with ticket context (comments, worklogs).
  5. Invokes Bedrock LLM (`invoke_bedrock`) with configured temperature/max_tokens.
  6. Parses response into `LLMEvaluationResult` → `DowngradeDecision`.
  7. Confidence thresholds: `APPROVE_CONFIDENCE_THRESHOLD` (auto-approve), `REVIEW_CONFIDENCE_THRESHOLD` (flag for human review).
  8. Writes decision to Sauron custom fields and creates a thread comment.
  9. Concurrency control: `@lock_task(ConcurrencyMode.WAIT)` keyed on ticket_id.
- **Tenants**: Tenants subscribing to `outbound_ticket_modified`.
- **Models**: `DowngradeAssessmentResult`, `DowngradeDecision`, `DowngradeWorkflowConfig`, `MandatoryCriteria`.

---

## Event → Workflow Mapping Summary

| Event | Workflows |
|-------|-----------|
| `sauron_created` | enrich_sauron_cve, star_classification_sauron, vapt_engagement_determination |
| `sauron_related_items_updated` | enrich_sauron_cve, vapt_engagement_determination |
| `sauron_primary_item_updated` | enrich_sauron_cve |
| `sauron_oncall_categories_updated` | suggest_team_for_cve |
| `sauron_tags_updated` | suggest_team_for_cve, star_classification_sauron |
| `cve_updated` | broadcast_cve_update_to_saurons |
| `outbound_ticket_modified` | sev2_downgrade_assessment, star_classification_outbound |

---

## Infrastructure (CDK)

- **DynamoDB Tables**: `cve-mappings` (per-tenant), `cve-enrichment-data`, `cve-registry` (shared)
- **Dedicated Tenant**: `vapt` with posixGroup `aws-vapt-team`
- **Queues**: CVE queue type defined in `queues.ts`
- **Datasource**: CVE datasource in `datasource-config.ts`

---

## Architectural Patterns

| Pattern | Used By |
|---------|---------|
| Celery chord (fan-out + callback) | broadcast_cve_update_to_saurons |
| LLM-based assessment (Bedrock) | sev2_downgrade_assessment |
| ML/classification model | star_classification_* |
| Idempotency via tags | suggest_team_for_cve, star_classification_* |
| Deduplication window | star_classification_*, vapt_engagement_determination |
| Concurrency lock | sev2_downgrade_assessment |
| DynamoDB mapping repository | enrich_sauron_cve, broadcast_cve_update_to_saurons |
