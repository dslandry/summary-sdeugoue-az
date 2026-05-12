# Tournesol & Fix Validation Workflows — Deep Dive

## Overview

The **Tournesol** family is an automated vulnerability remediation pipeline that:
1. Identifies code packages related to a Sauron security issue
2. Submits them to **SecureTrace** for origin/root-cause analysis
3. Generates repair instructions via LLM
4. Submits fixes to **Xmog** (automated code modification service)
5. Tracks the resulting CRs through merge/failure

The **Fix Validation** family validates whether CRs (human or auto-generated) actually fix the security issue.

---

## 1. tournesol_issue_introduction

| Attribute | Detail |
|-----------|--------|
| **File** | `workflows/tournesol/issue_introduction/tasks.py` |
| **Goal** | Identify code packages from ontology and submit them to SecureTrace for vulnerability origin analysis |
| **Trigger** | `ontology_mapping_sauron_updated` event (events.yaml) |
| **Forced workflow name** | `tournesol` |
| **Failure routing** | OPRES team, SEV-3 |

### Core Logic
1. Skip if Sauron is closed
2. `fetch_code_packages_from_ontology()` — extracts CODEPACKAGE entities from ontology mapping
3. `filter_eligible_code_packages()` — deduplication against DDB to avoid re-processing
4. Updates Sauron custom field `identified_code_packages`
5. `generate_issue_description()` — LLM call (Bedrock, temp=0, 2048 tokens) using sauron context to produce a concise technical summary
6. `submit_securetrace_requests()` — for each eligible package:
   - Assumes role for STS auth (SigV4)
   - Creates payload with detection_date, package_name, task_id (UUID)
   - Submits to SecureTrace API
   - Stores record in DDB (`{tenant}-securetrace-enrichment-ddb-{stage}`)
   - Emits metric `tournesol_issue_introduction.secure_trace_invocations`

### Design Choices
- Uses prompt caching (`cache_enabled`) for system prompt
- Each package gets its own SecureTrace task_id (fan-out)
- Failures per-package are stored in DDB with status "FAILED" but don't abort the workflow
- Deduplication prevents re-submitting packages already analyzed

---

## 2. tournesol_fix_creation (+ poller)

| Attribute | Detail |
|-----------|--------|
| **File** | `workflows/tournesol/fix_creation/tasks.py` |
| **Goal** | Generate LLM repair instructions and submit to Xmog for automated fix generation |
| **Trigger** | Called by `poll_securetrace_results` when SecureTrace returns high-confidence results |
| **Poller trigger** | Scheduled (via `@scheduled_workflow`) — polls SQS queue |
| **Forced workflow name** | `tournesol` |
| **Failure routing** | OPRES team, SEV-3 (fix_creation), SEV-2.5 (poller) |

### Core Logic — Poller (`poll_securetrace_results`)
1. Receives messages from SecureTrace SQS queue (batch of 10, 20s wait)
2. For each message:
   - Validates as `SecureTraceResponse`
   - If `found=True` with package_name and llm_rationale → stores in `sauron_custom_fields` dict
   - Calls `process_securetrace_response()` to update DDB
   - If `should_trigger_fix_creation()` → enqueues `tournesol_fix_creation.delay(task_id=...)`
   - Deletes message from SQS
3. Batch-updates Sauron custom fields (`secure_trace_root_cause-{package}`)
4. Creates code location tasks on Sauron via `create_code_location_task()`

### Core Logic — Fix Creation (`tournesol_fix_creation`)
1. Retrieves SecureTrace record from DDB by task_id
2. Checks if Sauron already has a fix (`sauron_has_fix_already`) → skip if yes
3. `build_fix_creation_context()` — assembles vulnerability context
4. `generate_repair_instructions()` — LLM call (Bedrock, temp=0, 4096 tokens) with:
   - System prompt: `REPAIR_INSTRUCTION_PROMPT`
   - User prompt: sauron context + securetrace context
   - Output: `RepairInstructionOutput` (repair_instructions, priority, estimated_complexity)
5. `extract_version_set_from_package()` — needed for Xmog workspace
6. `generate_workspace_identifier()` — `{tenant_name}-{task_id}`
7. `submit_to_xmog_and_track()` — submits workspace definition to Xmog API

### Design Choices
- Poller is scheduled (not event-driven) — decouples from SecureTrace response timing
- Uses `parse_llm_response_robust` for flexible JSON parsing
- Skips fix creation if Sauron already has a fix (idempotency)
- Metrics: `xmog_submission_success`, `xmog_submission_failed`, `llm_generation_failed`, `version_set_missing`

---

## 3. tournesol_fix_tracking

| Attribute | Detail |
|-----------|--------|
| **File** | `workflows/tournesol/fix_tracking/tasks.py` |
| **Goal** | Track Xmog workspace lifecycle (CR produced, merged, failed) and update Sauron accordingly |
| **Triggers** | Three separate events from events.yaml: |
|  | `xmog_cr_produced` → `tournesol_fix_tracking` |
|  | `xmog_cr_merged` → `tournesol_fix_tracking_cr_merged` |
|  | `xmog_failure` → `tournesol_fix_tracking_xmog_failure` |
| **Forced workflow name** | `tournesol` |
| **Failure routing** | OPRES team, SEV-3 |

### Core Logic

#### CR Produced (`tournesol_fix_tracking`)
1. Updates tracking DDB table with state + CR ID
2. `handle_cr_produced()`:
   - Gets tracking record → gets Sauron
   - If Sauron doesn't already have a fix:
     - Writes achievement message to Sauron custom thread (`tournesol_fix_tracking`)
     - Adds CR as related item on Sauron
     - Creates action item: "Review LLM fix validation results" (severity = min(3, sauron_severity), stage=Mitigation, teamInternal=True)
   - Emits `tournesol_fix_tracking.cr_produced`

#### CR Merged (`tournesol_fix_tracking_cr_merged`)
1. Updates tracking table with state + CR ID
2. Deprecates workspace
3. Emits `tournesol_fix_tracking.cr_merged`

#### Xmog Failure (`tournesol_fix_tracking_xmog_failure`)
1. Updates tracking table
2. Deprecates workspace
3. `handle_xmog_permanent_failure()`:
   - Gets SecureTrace record for context
   - Writes failure message to Sauron custom thread
   - If no SecureTrace record, assumes handled by `ir_agent`
4. Emits `tournesol_fix_tracking.no_cr_produced`

### Design Choices
- Always deprecates workspace on terminal states (merged/failed) to clean up Xmog resources
- Uses custom thread for Sauron communication (not worklog) — keeps fix tracking messages grouped
- `TrackingRecordNotFoundError` raised if DDB record missing (signals data inconsistency)
- Suppresses notifications via `ADMIN_SUPPRESS_NOTIFICATIONS_MCM` custom field

---

## 4. cr_validation

| Attribute | Detail |
|-----------|--------|
| **File** | `workflows/fix_validation/cr_validation.py` |
| **Goal** | When a CR is added to a Sauron, use LLM to assess whether it fixes the security issue |
| **Trigger** | `sauron_related_items_updated` event (events.yaml) |
| **Workflow name** | `cr_validation` (no forced_workflow_name) |
| **Failure routing** | None specified (default) |

### Core Logic
1. `extract_cr_ids([sauron_change])` — extracts CR IDs from the audit trail change
2. For each CR:
   - `_get_cr_data()` — fetches CR status + diffs via polymer client
   - `generate_fix_validation_results()`:
     - Checks if action item already exists for this CR (dedup via `check_ai_exists_for_cr`)
     - `get_fix_validation_results()` — main LLM call:
       - Model: **Claude Sonnet 4.5** with thinking tokens (8148) and 16296 max tokens
       - Builds prompt with sauron context, ticket updates, and CR diffs
       - Parses response for `<analysis>` and `<analysis_result>` tags
       - Returns (analysis_text, boolean: fixes_issue?)
   - `get_cr_status_table()` — formats markdown table with merge status, LLM validation, human approval, override info
   - `create_task()` — creates Sauron action item with LLM analysis + status table
   - `sauron_update()` — adds workflow tags + worklog entry
3. Error handling:
   - `PromptInputTooLong` → logs to worklog, skips
   - `CRDetailsForbiddenAccessError` → logs access denied to worklog
   - `CRDetailsNotFound` → logs not found to worklog

### Design Choices
- Uses Claude Sonnet 4.5 with extended thinking (most powerful model in the codebase)
- Deduplication: won't re-analyze a CR if action item already exists
- Creates action items as `teamInternal=True` — not visible to service teams
- Tags: `ORD_CloudResponse_cr_validation_workflow`
- Handles private packages gracefully (access denied → worklog note)

---

## 5. cr_in_ticket_validation

| Attribute | Detail |
|-----------|--------|
| **File** | `workflows/fix_validation/cr_in_ticket_validation/workflow.py` |
| **Goal** | Validate CRs mentioned in outbound ticket comments against the security issue described in the ticket |
| **Trigger** | `outbound_ticket_modified` event (events.yaml) |
| **Workflow name** | `cr_in_ticket_validation` |
| **Failure routing** | OPRES team, SEV-3 |
| **Concurrency** | `@lock_task(ConcurrencyMode.WAIT)` — serialized per ticket_id |

### Core Logic
1. Checks trigger conditions:
   - Tag `CR_VALIDATION_TAG` added to ticket → always process
   - Correspondence updated → only if last comment contains a CR
2. Fetches ticket description + comments via Tickety API
3. `extract_cr_ids_from_comments()` — regex extraction of CR IDs from all comments
4. `fetch_cr_contents()` — fetches diffs for each CR via polymer client
5. `extract_ticket_conversation()` — builds conversation history (human authors only, last N comments)
6. `analyze_security_fixes()` — single LLM invocation analyzing ALL CRs together against the security issue
7. Confidence check: if `understanding_confidence < MIN_UNDERSTANDING_CONFIDENCE` → posts warning, skips
8. `generate_comprehensive_report()` — formats validation results
9. Posts report as ticket comment (WORKLOG thread) + optionally as attachment
10. `grant_ticket_permissions()` — grants `VOF_RESOLVER_GROUP` FULL_ACCESS to ticket

### Design Choices
- **Lock-based concurrency** — prevents race conditions on same ticket (WAIT mode = queue)
- Analyzes ALL CRs in a single LLM call (not per-CR) — better holistic understanding
- Confidence threshold gates output — avoids posting low-quality analysis
- Posts to WORKLOG thread (not correspondence) — doesn't notify service team directly
- Grants VOF resolver group access after posting (for follow-up review)
- Uploads report as attachment for long reports

---

## Tenants

| Workflow | Tenants |
|----------|---------|
| tournesol (issue_intro, fix_creation, fix_tracking) | `pipeline-test`, `ord` (tenants with `xmogConfig`) |
| cr_validation | All tenants (no forced_workflow_name, triggered by generic event) |
| cr_in_ticket_validation | All tenants with outbound tickets |

---

## Inter-Workflow Connections

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        TOURNESOL PIPELINE                                │
│                                                                         │
│  ontology_mapping_sauron_updated                                        │
│         │                                                               │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ issue_introduction   │──── submits to SecureTrace API                │
│  └──────────────────────┘                                               │
│         │                                                               │
│         │ (SecureTrace results arrive on SQS)                           │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ fix_creation (poller)│──── polls SQS, triggers fix_creation          │
│  └──────────────────────┘                                               │
│         │                                                               │
│         │ .delay(task_id=...)                                           │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ fix_creation         │──── generates repair instructions → Xmog      │
│  └──────────────────────┘                                               │
│         │                                                               │
│         │ (Xmog emits events)                                           │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ fix_tracking         │──── xmog_cr_produced / xmog_cr_merged /       │
│  │                      │     xmog_failure                              │
│  └──────────────────────┘                                               │
│         │                                                               │
│         │ (CR added to Sauron as related item)                          │
│         ▼                                                               │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                     FIX VALIDATION PIPELINE                              │
│                                                                         │
│  sauron_related_items_updated (CR added to Sauron)                      │
│         │                                                               │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ cr_validation        │──── LLM validates CR fixes the issue          │
│  └──────────────────────┘                                               │
│                                                                         │
│  outbound_ticket_modified (CR mentioned in ticket comment)              │
│         │                                                               │
│         ▼                                                               │
│  ┌──────────────────────┐                                               │
│  │ cr_in_ticket_valid.  │──── LLM validates CRs in ticket context       │
│  └──────────────────────┘                                               │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key Connection: Tournesol → Fix Validation
When `tournesol_fix_tracking` handles `xmog_cr_produced`, it adds the CR as a related item on Sauron. This triggers `sauron_related_items_updated`, which fires `cr_validation`. So **Tournesol-generated CRs are automatically validated by cr_validation**.

---

## Summary Table

| Workflow | Event Trigger | LLM Model | Key External Service | DDB Table |
|----------|--------------|-----------|---------------------|-----------|
| issue_introduction | ontology_mapping_sauron_updated | Bedrock (default) | SecureTrace API | `{tenant}-securetrace-enrichment-ddb-{stage}` |
| fix_creation (poller) | Scheduled | — | SQS (SecureTrace results) | same |
| fix_creation | Enqueued by poller | Bedrock (default) | Xmog API | xmog-tracking table |
| fix_tracking | xmog_cr_produced/merged/failure | — | Xmog (deprecate), Sauron | xmog-tracking table |
| cr_validation | sauron_related_items_updated | Claude Sonnet 4.5 (thinking) | Polymer (CR diffs) | — |
| cr_in_ticket_validation | outbound_ticket_modified | LLM (via analyze_security_fixes) | Tickety, Polymer | — |
