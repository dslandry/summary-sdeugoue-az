# Mitra Triage Workflow — Deep Dive

## Goal
Automated security incident triage: answers dynamic triage questions about Sauron security incidents using an LLM agent with tool-calling capabilities. Part of the CLEW (Contextual Learning & Enrichment Workflow) system.

## Trigger
- **mitra_triage** (orchestrator): Triggered by `llm_workflow_event` (same event bus as llm_q_and_a, llm_summary, dqe_question_generator, etc.)
- **mitra_triage_question** (per-question worker): Triggered by `dqe_unanswered_questions` event (shared with `dqe_context_answerer`)

## Architecture: Fan-out Pattern

### mitra_triage (Orchestrator)
1. Receives `LLMWorkflowEvent` with `sauron_id` + `sauron_alias`
2. Calls `fetch_triage_context(sauron_id)` → fetches Sauron data, extracts all unanswered questions
3. Fans out: emits one `DQEUnansweredQuestionEvent` per unanswered question via `.delay()` (async task dispatch)
4. Emits metrics: `MitraFanoutExecution`, `MitraQuestionsDispatched`, `MitraFanoutDuration`
5. Concurrency: `lock_task` with `WAIT_IF_FIRST` keyed on `sauron_id`

### mitra_triage_question (Per-Question Worker)
1. Receives `DQEUnansweredQuestionEvent` with `sauron_id`, `sauron_alias`, `action_item_id`
2. **Guard checks**: already triaged? already closed? can't parse question? → `Skipped`
3. **Context assembly**:
   - Fetches Sauron data, ticket updates, team info
   - Builds prompt items via `sauron_context_prompt_items_producer`
   - Loads prior audit trail (if retrying) — up to 15K chars of previous investigation
4. **Agent creation** (Strands framework):
   - Model: `us.anthropic.claude-sonnet-4-6` (Claude Sonnet 4)
   - Max tokens: 8192, thinking budget: 10000 tokens
   - Extended thinking enabled (`interleaved-thinking-2025-05-14`)
   - Structured output: `LLMAnswer` (answer, explanation, sources, confidence, missing_info)
   - Tools: 25 tools from `MitraTools`
   - Hooks: `MitraAuditHook` for recording tool calls
   - Prompt caching enabled (`cache_tools="default"`, `cache_prompt="default"`)
   - Quota management: `extended_quota_manager` with sticky key per sauron
5. **Answer processing**:
   - If answer produced → `store_and_mark_triaged` (sets `mitra_bot_triaged=True` custom field, upserts CLEW answer)
   - Emits `dqe_answers_ready` event → triggers downstream `dqe_judge` workflow
6. **Audit trail** (fire-and-forget):
   - Writes termination message + per-tool-call messages to Sauron custom thread `MITRA_AUDIT`
   - Each tool call gets: tool_signature, audit_status, audit_title, audit_summary, audit_source
   - Signatures are redacted for sensitive params (passwords, tokens, keys)
7. Concurrency: `lock_task` with `WAIT_IF_FIRST` keyed on `action_item_id`

## Tools Available (25 total, grouped)

### Enrichment (8)
| Tool | Source | Purpose |
|------|--------|---------|
| `enrich_access_key` | polymer | Access key status, owner, account |
| `enrich_ip_address` | polymer | IP ownership, geolocation, ASN, threat intel |
| `enrich_aws_account` | polymer | Isengard account details |
| `enrich_s3_bucket` | polymer | Bucket config, owner |
| `find_accounts_by_user` | polymer | All accounts owned by user (blast radius) |
| `enrich_employee` | polymer | Employee profile (PII-safe audit) |
| `lookup_principal_by_access_key` | polymer | Resolve access key → principal |
| `check_bug_bounty_researcher` | polymer | Bug bounty researcher check |

### Investigation (7)
| Tool | Source | Purpose |
|------|--------|---------|
| `get_instance_state` | polymer | EC2 instance state |
| `get_instance_profile` | polymer | IAM instance profile/role |
| `get_employee_management_chain` | polymer | Management chain for escalation |
| `get_named_policies_in_context` | polymer | IAM policies on principal |
| `get_principal_by_arn` | polymer | Resolve ARN → principal |
| `get_host_details` | polymer | Host details by hostname |
| `is_member_of` | polymer | Group membership check (ant/ldap/posix/team) |

### Code (1)
| Tool | Source | Purpose |
|------|--------|---------|
| `get_code_from_gitfarm` | polymer | Retrieve source from GitFarm |

### Deployment (6)
| Tool | Source | Purpose |
|------|--------|---------|
| `get_pipelines_for_package` | pipelines | Find pipelines for package |
| `get_pipeline_info` | pipelines | Pipeline structure/stages |
| `get_package_commit_history` | polymer | Recent commits |
| `get_package_config` | polymer | Brazil Config file |
| `get_package_details` | polymer | Package metadata/bindle |
| `get_package_versions` | polymer | Major versions |

### Veritas Graph (3)
| Tool | Source | Purpose |
|------|--------|---------|
| `get_code_packages_for_account` | veritas | Packages deployed to account |
| `get_version_set_for_package` | veritas | Version sets containing package |
| `get_account_owners` | veritas | Account → team/bindle ownership |

> Note: `explore_veritas_graph` (natural language graph exploration) is defined but **commented out** in `get_all_tools()` — still listed in TOOL_ADAPTERS though.

## Tenants
- CDK config at `TransductionWorkflowsCDK/lib/config/workflows.ts` registers `MITRA_TRIAGE` and `MITRA_TRIAGE_QUESTION` as workflow enum values
- No tenant-specific directory found (the `tenants/` dir doesn't exist in the checked-out workspace)
- Failure routing: `BuilderTeam.OPRES` with `SEV_2_5` severity

## Storage & State
- **storage.py**: `is_already_triaged()` checks `mitra_bot_triaged` custom field; `store_and_mark_triaged()` sets it + upserts CLEW answer
- **Idempotency**: `@lock_task` decorator + `is_already_triaged` guard prevent duplicate processing
- **Deduplication**: `DEFAULT_WORKFLOW_DEDUP_WINDOW_SECONDS` on both workflows

## Design Choices

1. **Fan-out pattern**: Orchestrator dispatches individual questions as separate tasks → parallel processing, independent retries, per-question locking
2. **Strands Agent framework**: Uses `strands` library with `BedrockModel`, structured output, tool-calling, hooks
3. **Extended thinking**: Enabled with 10K token budget — allows deeper reasoning for complex security questions
4. **Result caching**: `MitraTools._cache` deduplicates API calls within a single question (same IP looked up twice → one API call)
5. **Audit trail**: Full observability — every tool call recorded with status/summary/signature in Sauron custom threads; prior audit loaded on retry for continuity
6. **PII safety**: Audit summaries exclude PII (names, emails); sensitive params redacted in tool signatures
7. **Quota management**: `extended_quota_manager` with sticky key ensures consistent Bedrock session per sauron
8. **Graceful degradation**: Tool failures wrapped in error envelopes (not exceptions) so agent can reason about failures
9. **Prior investigation context**: On retry, loads previous audit trail (up to 15K chars) so agent doesn't repeat work
10. **Downstream chaining**: Successful answers emit `dqe_answers_ready` → triggers `dqe_judge` for quality evaluation

## Key Files
```
mitra/
├── mitra_triage.py      # Both workflow entry points + audit trail writing
├── orchestrator.py      # Agent creation + context building + answer_question()
├── context.py           # fetch_triage_context() — loads Sauron + unanswered questions
├── storage.py           # Triaged state management + CLEW answer upsert
└── lib/
    ├── constants.py     # Model ID, token limits
    ├── prompts.py       # TRIAGE_BOT_SYSTEM_PROMPT
    ├── tools.py         # MitraTools class (25 tools) + audit adapters
    ├── audit_hook.py    # MitraAuditHook (Strands hook for recording)
    ├── audit_builder.py # Build audit messages from hook data
    ├── audit_models.py  # ToolCallMessage, TerminationMessage pydantic models
    ├── audit_adapters.py# Base adapter ABC + error classification
    └── veritas_explorer.py # (unused) Natural language Veritas exploration
```
