# tournesol_fix_creation — LLM Repair Instructions & XMOG Submission

## Identity
| Field | Value |
|-------|-------|
| Workflow | `tournesol_fix_creation` |
| Role | Generate LLM repair instructions and submit to XMOG for automated fix generation |
| Trigger | Enqueued by `poll_securetrace_results` when SecureTrace returns high-confidence results |
| Poller trigger | Scheduled (`@scheduled_workflow`) — polls SQS queue |
| Forced workflow name | `tournesol` |
| Failure routing | OPRES team, SEV-3 (fix_creation), SEV-2.5 (poller) |

## Logic Flow — Poller (`poll_securetrace_results`)
```
Scheduled trigger
  │
  ├─ Receive messages from SecureTrace SQS (batch=10, wait=20s)
  │
  ├─ For each message:
  │     ├─ Validate as SecureTraceResponse
  │     ├─ If found=True with package_name + llm_rationale:
  │     │     └─ Store in sauron_custom_fields dict
  │     ├─ process_securetrace_response() → update DDB
  │     ├─ If should_trigger_fix_creation() → enqueue tournesol_fix_creation.delay(task_id=...)
  │     └─ Delete message from SQS
  │
  ├─ Batch-update Sauron custom fields (secure_trace_root_cause-{package})
  │
  └─ Create code location tasks on Sauron
```

## Logic Flow — Fix Creation (`tournesol_fix_creation`)
```
Enqueued with task_id
  │
  ├─ Retrieve SecureTrace record from DDB
  │
  ├─ Skip if sauron_has_fix_already
  │
  ├─ build_fix_creation_context()
  │
  ├─ generate_repair_instructions()
  │     └─ LLM (Bedrock, temp=0, 4096 tokens)
  │     └─ Output: RepairInstructionOutput (instructions, priority, complexity)
  │
  ├─ extract_version_set_from_package()
  │
  ├─ generate_workspace_identifier() → {tenant_name}-{task_id}
  │
  └─ submit_to_xmog_and_track()
```

## Key Design Choices
- Poller is scheduled (not event-driven) — decouples from SecureTrace timing
- Uses `parse_llm_response_robust` for flexible JSON parsing
- Skips if Sauron already has a fix (idempotency)

## Metrics (30d)
| Metric | Value |
|--------|-------|
| fix_creation succeeded | 390 (cloudsec only) |
| Emitted metrics | `xmog_submission_success`, `xmog_submission_failed`, `llm_generation_failed`, `version_set_missing` |

## Key Files
```
workflows/tournesol/fix_creation/tasks.py
```
