# mitra_triage_question — AI Investigation Agent

## Identity
| Field | Value |
|-------|-------|
| Workflow | `MITRA_TRIAGE_QUESTION` |
| Role | Autonomous agent that investigates and answers a single triage question |
| Trigger | `.delay()` from `mitra_triage` + `dqe_unanswered_questions` event |
| Model | `us.anthropic.claude-sonnet-4-6` (Claude Sonnet 4) |
| Thinking | 10,000 token budget (extended, interleaved) |
| Failure routing | `BuilderTeam.OPRES`, `SEV_2_5` |

## Trigger Payload
`DQEUnansweredQuestionEvent`: `sauron_id`, `sauron_alias`, `action_item_id`

## Logic Flow
```
DQEUnansweredQuestionEvent received
  │
  ├─ Guard checks: already triaged? closed? unparseable? → Skip
  ├─ lock_task(action_item_id, WAIT_IF_FIRST)
  │
  ├─ Context assembly
  │     ├─ Sauron data + ticket updates + team info
  │     ├─ sauron_context_prompt_items_producer
  │     └─ Load prior audit trail (retry: up to 15K chars)
  │
  ├─ Strands Agent invocation
  │     ├─ 25 tools (MitraTools) + prompt caching
  │     ├─ MitraAuditHook records each tool call
  │     └─ Quota: extended_quota_manager (sticky key per sauron)
  │
  ├─ Structured output → LLMAnswer
  │     └─ answer, explanation, sources, confidence, missing_info
  │
  ├─ store_and_mark_triaged()
  │     ├─ Set mitra_bot_triaged=True custom field
  │     └─ Upsert CLEW answer
  │
  ├─ Emit dqe_answers_ready → triggers dqe_judge
  │
  └─ Audit trail (fire-and-forget)
        ├─ Termination message to MITRA_AUDIT thread
        └─ Per-tool-call: signature, status, title, summary, source
```

## Tools (25 across 5 categories)

| Category | Count | Tools |
|----------|-------|-------|
| **Enrichment** | 8 | enrich_access_key, enrich_ip_address, enrich_aws_account, enrich_s3_bucket, find_accounts_by_user, enrich_employee, lookup_principal_by_access_key, check_bug_bounty_researcher |
| **Investigation** | 7 | get_instance_state, get_instance_profile, get_employee_management_chain, get_named_policies_in_context, get_principal_by_arn, get_host_details, is_member_of |
| **Code** | 1 | get_code_from_gitfarm |
| **Deployment** | 6 | get_pipelines_for_package, get_pipeline_info, get_package_commit_history, get_package_config, get_package_details, get_package_versions |
| **Veritas Graph** | 3 | get_code_packages_for_account, get_version_set_for_package, get_account_owners |

## Design Decisions
- **Per-question locking** — `action_item_id` key prevents duplicate investigation
- **Prior audit loading** — on retry, agent sees previous work (up to 15K chars) to avoid repetition
- **Result caching** — `MitraTools._cache` deduplicates API calls within one question
- **PII safety** — audit summaries exclude PII; sensitive params redacted in signatures
- **Graceful degradation** — tool failures return error envelopes (not exceptions)

## Metrics (30d)
| Metric | Value |
|--------|-------|
| Succeeded | 210,143 |
| Failed | 369 (0.18%) |
| Throughput | ~968/day (CW) |

## Key Files
```
mitra/
├── mitra_triage.py      # Workflow entry point (both workflows)
├── orchestrator.py      # Agent creation + answer_question()
├── storage.py           # is_already_triaged(), store_and_mark_triaged()
└── lib/
    ├── tools.py         # MitraTools (25 tools + cache)
    ├── audit_hook.py    # MitraAuditHook (Strands hook)
    ├── prompts.py       # TRIAGE_BOT_SYSTEM_PROMPT
    └── constants.py     # Model ID, token limits
```

## Upstream / Downstream
- **Upstream**: [`mitra_triage`](./mitra-triage.md) (fan-out dispatch)
- **Downstream**: `dqe_judge` (answer quality evaluation via `dqe_answers_ready`)
