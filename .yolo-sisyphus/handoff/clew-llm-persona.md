# Deep Dive: `llm_summary_persona` Workflow & Persona Configuration System

## Goal

Generate per-persona LLM summaries for Sauron entities. An orchestrator (`llm_summary`) resolves which personas apply to a given Sauron, then fans out individual `llm_summary_persona` tasks — one per persona — via `.delay()`. Each persona task builds context, generates a summary, posts it to a custom thread, and optionally auto-updates the Sauron's summary field.

---

## How Personas Are Defined

### Enum-based Identity (`persona.py`)

- **`BasePersonaEnum(str, Enum)`** — base class for all persona name enums.
- **Per-tenant enums** define the allowed persona names:
  - `DefaultPersonaEnum`: `EXECUTIVE`, `DEFAULT`
  - `CloudsecPersonaEnum`: `DEFAULT`, `WSM_SERVICE_TEAM`, `WSM_ENGINEER`, `SERVICE_TEAM`, `MITRA_TRIAGE`
  - `EpoxyPersonaEnum`, `OrdPersonaEnum`, `CloudOpsPersonaEnum`, `CorpSecPersonaEnum`, `InfraSecPersonaEnum`, `SmgsEscalationsPersonaEnum` — all have `DEFAULT` only.
- **`Persona[E]`** — generic Pydantic model wrapping a `name: E`.
- **Concrete classes** like `CloudsecPersona(Persona[CloudsecPersonaEnum])` bind the enum.

### Sections & Prompts (`persona_prompt.py`)

- **`PersonaSections`** — the core config object binding a persona to its prompt:
  - `persona: Persona` — identity
  - `prompt_sections: list[SectionProtocol]` — ordered prompt sections
  - `context_builder_strategies: ContextBuilderStategies` — how to gather context (default + incremental)
  - `exclude_if: Callable[[Sauron], bool]` — conditional exclusion
  - `header_prompt: Optional[str]` — preamble before sections
  - `summary_variants: list[SummaryVariantConfig]` — named subsets of sections for variant outputs
  - `auto_update_config: AutoUpdateConfig` — controls auto-update to Sauron summary field
  - `summary_title: Optional[str]` — title for the generated summary
  - `content_quality_config` — quality guardrails
  - Internally builds a `SummarySchema` (from sections) and a `SummaryParser`.
  - `get_prompt(sauron_data)` → generates the structured prompt from the schema.

- **`PersonaCollection`** — ordered iterable of `PersonaSections`.

- **`SummaryVariantConfig`** — `name` + `sections_to_include` list; produces a filtered subset of the full summary.

### Resolution Flow

1. `TenantConfigLoader.get_config(team_id, LLM_SUMMARY)` → loads tenant prompt config.
2. `prompt_config.find_matching_rule(sauron)` → returns a `TemplateRule`.
3. `template_rule.get_personas(sauron)` → evaluates `exclude_if` and yields applicable `PersonaSections`.

---

## Context Builder Strategies (`context_builder_config.py`)

### `ContextBuilderConfig` (Pydantic model)

Controls what data is gathered for the LLM prompt. Key flags:

| Flag | Purpose |
|------|---------|
| `include_summary` | Include existing Sauron summary |
| `include_llm_summary` | Include previous LLM-generated summary |
| `filter_robot_worklogs` | Exclude bot worklogs |
| `include_related_items` | Related tickets/items |
| `include_related_code_reviews` | Code review context |
| `include_oncall_activities` | Oncall activity data |
| `include_slack` | Slack channel messages (requires secrets) |
| `include_tasks` | Task data |
| `include_dqe_questions` | DQE questions |
| `include_ontology` | Ontology mappings |
| `exclude_arima_ctas` | Filter ARIMA CTAs |
| `filter_bot_ticket_messages` | Filter bot messages from tickets |
| `include_generation_time` | Append generation timestamp |

### `ContextBuilderStategies`

Two strategies per persona:
- **`default`** — full context for first-time generation.
- **`incremental_changes`** — includes previous LLM summary (`include_llm_summary=True`), used when full-context generation fails and only recent ticket updates are available.

### Default Strategies

```python
DEFAULT_CONTEXT_BUILDER_STRATEGIES = ContextBuilderStategies(
    default=ContextBuilderConfig(include_summary=False, exclude_arima_ctas=True),
    incremental_changes=ContextBuilderConfig(include_llm_summary=True, exclude_arima_ctas=True),
)
```

### Prompt Assembly (`prompt_builder.py`)

`get_user_prompt_with_cache()`:
1. Loads `SauronContext` (sauron data, tickets, ontology, slack).
2. Generates `PromptItem` list from context.
3. Appends hallucination context (if any).
4. Appends the usecase prompt (persona-specific structured prompt).
5. Returns system prompt (JSON sauron system prompt with team info + discouraged words) + context items.

---

## How Output Is Posted

### Custom Thread with Tagged Comments (`persona_helpers.py`)

- Summaries are posted to a **custom thread** named `LLM_SUMMARY_THREAD_NAME` on the Sauron entity.
- Each comment is tagged with:
  - `CacheableCustomField.LLM_SUMMARY_PERSONA` → persona/variant name
  - `summary_generation_timestamp`
  - `source_event_timestamp`
  - `custom_thread_replies_count`
- **`_post_variant_to_thread()`** handles:
  1. Content processing (markdown line breaks, discouraged words filtering).
  2. Appends generation timestamp if configured.
  3. Calls `write_sauron_custom_thread_message()` with the custom field key/value for tagging.
- **Variant posting**: Default summary + each `SummaryVariantConfig` variant gets its own tagged comment.
- **Purge**: `_purge_persona_comment()` finds and discards all comments matching the persona tag.
- **Disable**: `_mark_persona_comment_disabled()` sets `llm_summary_status=disabled` on matching comments.

### Retrieval of Previous Comments

`fetch_comments_from_all_variants()` loads all existing comments for the persona (including variants) from the custom thread — used for incremental context and deduplication.

---

## Auto-Update Mechanism

### `auto_update_sauron_summary_if_enabled()`

1. Checks `persona.auto_update_config.is_enabled()`.
2. Checks `should_auto_update_summary(sauron, auto_update_config)` — evaluates Sauron state against config rules.
3. If both pass: formats the default summary output and writes it directly to the Sauron's `summary` field via `update_sauron()`.

### Smart Merge (`run_smart_merge_if_needed`)

Before generation, if auto-update is enabled and conditions are met:
- Calls `execute_smart_merging_workflow()` — merges existing thread comments into a coherent state.
- Ensures the Sauron summary field stays consistent with the latest persona output.

---

## Design Choices

1. **Fan-out architecture**: Orchestrator resolves personas, then dispatches independent per-persona tasks. This enables:
   - Independent retries per persona.
   - Different time limits (30min soft / 30min hard per persona).
   - Parallel execution across personas.

2. **Concurrency control**: `@lock_task` with `ConcurrencyMode.WAIT_IF_FIRST` keyed on `(sauron_id, persona_name)` prevents duplicate concurrent executions.

3. **Two-pass generation**: If full-context generation fails (returns no output), falls back to incremental generation using only ticket updates since the last summary timestamp.

4. **Variant system**: A single persona can produce multiple output variants (subsets of sections), each posted as a separate tagged comment. Enables different views (e.g., executive vs. detailed) from one persona config.

5. **Disable/Purge controls**: Custom fields on the Sauron (`llm_summary_disabled`, `llm_summary_purge`) allow operators to disable or purge summaries without code changes.

6. **Tenant isolation**: Persona enums and configs are per-tenant. `TenantConfigLoader` resolves the right config based on `team_id`.

7. **Dry-run support**: `build_persona_context()` accepts pre-resolved `sauron` and `persona` params + custom `thread_name` for testing without side effects on production threads.

8. **Graceful degradation**: Team config fetch failures default `team_members` to `[]` rather than failing the pipeline.

9. **Metrics-rich**: Every stage emits CloudWatch metrics — generation duration, disabled/purged counts, variant lengths, per-persona dimensions.

10. **Content quality**: Discouraged words filtering and content quality config are applied at both the generation and posting stages.
