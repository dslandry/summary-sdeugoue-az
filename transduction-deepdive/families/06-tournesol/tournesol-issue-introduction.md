# tournesol_issue_introduction — Package Extraction & SecureTrace Submission

## Identity
| Field | Value |
|-------|-------|
| Workflow | `tournesol_issue_introduction` |
| Role | Identify code packages from ontology and submit to SecureTrace for vulnerability origin analysis |
| Trigger | `ontology_mapping_sauron_updated` event |
| Forced workflow name | `tournesol` |
| Failure routing | OPRES team, SEV-3 |

## Trigger Payload
- Sauron ontology mapping update (contains CODEPACKAGE entities)

## Logic Flow
```
ontology_mapping_sauron_updated received
  │
  ├─ Skip if Sauron is closed
  │
  ├─ fetch_code_packages_from_ontology()
  │     └─ Extract CODEPACKAGE entities from ontology mapping
  │
  ├─ filter_eligible_code_packages()
  │     └─ Dedup against DDB to avoid re-processing
  │
  ├─ Update Sauron custom field: identified_code_packages
  │
  ├─ generate_issue_description()
  │     └─ LLM call (Bedrock, temp=0, 2048 tokens)
  │     └─ Produces concise technical summary from Sauron context
  │
  ├─ submit_securetrace_requests() — per eligible package:
  │     ├─ Assume role for STS auth (SigV4)
  │     ├─ Create payload (detection_date, package_name, task_id=UUID)
  │     ├─ Submit to SecureTrace API
  │     ├─ Store record in DDB ({tenant}-securetrace-enrichment-ddb-{stage})
  │     └─ Emit metric: tournesol_issue_introduction.secure_trace_invocations
  │
  └─ Return
```

## Key Design Choices
- Uses prompt caching (`cache_enabled`) for system prompt
- Each package gets its own SecureTrace task_id (fan-out pattern)
- Per-package failures stored in DDB with status "FAILED" but don't abort workflow
- Deduplication prevents re-submitting packages already analyzed

## Metrics (30d)
| Metric | Value |
|--------|-------|
| cloudsec succeeded | 47,440 |
| ord succeeded | 58,947 |
| poller succeeded | 2,882 (cloudsec) |

## Key Files
```
workflows/tournesol/issue_introduction/tasks.py
```
