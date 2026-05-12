# Extract Action Items Workflows — Deep Dive

## Goal

Automatically extract action items from T.Corp ticket interactions and create them in Sauron (the security issue tracking system). Two complementary workflows cover different lifecycle moments:

1. **extract_action_items_from_comments** — ongoing extraction from new ticket comments
2. **extract_action_items_from_ticket_description** — one-time extraction when a Sauron is first created

---

## Triggers (from events.yaml)

| Workflow | Event | When |
|----------|-------|------|
| `extract_action_items_from_comments` | `ticket_comment_created` | A new comment is added to a T.Corp ticket |
| `extract_action_items_from_ticket_description` | `sauron_created` | A new Sauron issue is created |

---

## Core Logic

### extract_action_items_from_comments

**Two-Layer Qualification:**

1. **Layer A — Team Membership Check (mandatory first filter)**
   - Fetches team members for `self.tenant.team_id`
   - Filters comments to only those authored by team members
   - Rationale: "100% of action items are created by Sauron-owning team members. External users' comments are requests TO the team, not action items FROM the team."
   - Skips external/customer comments entirely

2. **Layer B — LLM Evaluation**
   - Loads tenant-specific config from S3 (subdirectory: `extract_action_items_from_comments`)
   - Provides ticket context (title, description, recent comments) to the LLM
   - Calls `extract_action_items_llm()` with team member comments
   - LLM returns structured `ActionItemCandidate` objects

**Additional Logic:**
- Searches Saurons by ticket aliases + team_id to find tracking Saurons
- Tracks `last_processed_timestamp` per Sauron to avoid reprocessing
- Only processes comments newer than the earliest last-processed timestamp across all tracking Saurons
- Creates action items in ALL Saurons tracking the ticket
- Emits `extracted_action_items_from_comment` metric

### extract_action_items_from_ticket_description

**Simpler flow (no Layer A needed — description is always from ticket creator):**

1. Extracts and validates ticket ID from Sauron's `primaryItem`
2. Checks `last_processed_timestamp` — skips if already processed (idempotency guard)
3. Fetches ticket description from Tickety API
4. Validates minimum description length (`config.description_min_length`, default 50 chars)
5. Wraps description as a `TextContent` with `source=CommentSource.TICKET_DESCRIPTION`
6. Calls same `extract_action_items_llm()` pipeline (subdirectory: `extract_action_items_from_description`)
7. Creates action items in the newly-created Sauron

---

## Tenants / Multi-Tenancy

- Both workflows are **multi-tenant** — they use `self.tenant.team_id` to:
  - Scope Sauron searches (`{"team": self.tenant.team_id}`)
  - Load team-specific LLM config (prompt templates, temperature, max_tokens, enabled flag)
  - Determine team membership for Layer A qualification
- Config is loaded per-tenant from S3 with separate subdirectories for each workflow variant
- Each tenant can independently enable/disable extraction and configure `use_change_approval`
- Team members for non-prod stages are loaded from local `tenant_config.json` files (with module-level caching)

---

## Design Choices

| Choice | Rationale |
|--------|-----------|
| Two-layer qualification | Reduces LLM calls by ~60-80% (Layer A filters cheaply before expensive Layer B) |
| Team-member-only filtering | External comments are requests, not action items — eliminates false positives |
| Separate workflows for comments vs description | Different LLM prompts optimized for conversational vs structured text |
| Separate config subdirectories | Allows independent prompt tuning per extraction mode |
| Timestamp-based deduplication | Prevents reprocessing on retries; tracks per-Sauron |
| Creates in ALL tracking Saurons | A ticket may be tracked by multiple Saurons (e.g., different teams) |
| `use_change_approval` config flag | Some teams require approval before action items are finalized |
| Idempotency guard on description workflow | `last_processed_timestamp` check prevents duplicate extraction on retries |
| Failure routing to SMGS_ESCALATIONS SEV-3 | Failures are non-critical but tracked for the escalations team |
| Description min length check | Avoids wasting LLM calls on trivially short descriptions |
| Module-level cache for team members | Avoids repeated S3 calls within same Lambda container invocation |

---

## Key Files

```
workers/workflows/extract_action_items/
├── workflow.py                                  # extract_action_items_from_comments
├── extract_action_items_from_ticket_description.py  # extract_action_items_from_ticket_description
├── llm_extractor.py                             # LLM invocation + config loading
├── qualification.py                             # Layer A: team membership filtering
├── sauron_integration.py                        # Create action items in Sauron
├── models.py                                    # TextContent, ActionItemCandidate, CommentSource
└── utils.py                                     # Conversation fetching, timestamp tracking, ticket context
```

---

## Data Flow Summary

```
ticket_comment_created
  → find Saurons tracking ticket (by alias + team_id)
  → get new comments since last_processed_timestamp
  → Layer A: filter to team member comments only
  → Layer B: LLM extracts action items (with ticket context)
  → create action items in all tracking Saurons
  → update last_processed_timestamp

sauron_created
  → extract ticket ID from primaryItem
  → check not already processed
  → fetch ticket description
  → validate min length
  → LLM extracts action items
  → create action items in new Sauron
  → update last_processed_timestamp
```
