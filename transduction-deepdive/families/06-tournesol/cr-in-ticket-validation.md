# cr_in_ticket_validation — Multi-CR Validation from Ticket Comments

## Identity
| Field | Value |
|-------|-------|
| Workflow | `cr_in_ticket_validation` |
| Role | Validate CRs mentioned in outbound ticket comments against the security issue |
| Trigger | `outbound_ticket_modified` event |
| Concurrency | `@lock_task(ConcurrencyMode.WAIT)` — serialized per ticket_id |
| Failure routing | OPRES team, SEV-3 |

## Trigger Conditions
- Tag `CR_VALIDATION_TAG` added to ticket → always process
- Correspondence updated → only if last comment contains a CR

## Logic Flow
```
outbound_ticket_modified received
  │
  ├─ Check trigger conditions (tag or CR in comment)
  │
  ├─ Fetch ticket description + comments via Tickety API
  │
  ├─ extract_cr_ids_from_comments() — regex extraction from all comments
  │
  ├─ fetch_cr_contents() — diffs for each CR via Polymer
  │
  ├─ extract_ticket_conversation() — human authors only, last N comments
  │
  ├─ analyze_security_fixes() — single LLM call analyzing ALL CRs together
  │
  ├─ Confidence check:
  │     └─ If understanding_confidence < MIN → post warning, skip
  │
  ├─ generate_comprehensive_report() — format validation results
  │
  ├─ Post report as ticket comment (WORKLOG thread)
  │     └─ Optionally upload as attachment for long reports
  │
  └─ grant_ticket_permissions() → VOF_RESOLVER_GROUP gets FULL_ACCESS
```

## Key Design Choices
- Lock-based concurrency (WAIT mode) prevents race conditions on same ticket
- Analyzes ALL CRs in single LLM call — better holistic understanding than per-CR
- Confidence threshold gates output — avoids posting low-quality analysis
- Posts to WORKLOG thread (not correspondence) — doesn't notify service team
- Grants VOF resolver group access for follow-up review

## Metrics (30d)
| Metric | Value |
|--------|-------|
| cr_in_ticket_validation | 0 (metric exists, no datapoints in 30d) |
| fix_validation_pipeline_tracker | ~400 (201 cloudsec + 199 ord) |

## Key Files
```
workflows/fix_validation/cr_in_ticket_validation/workflow.py
```
