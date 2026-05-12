# Taskification Family — Overview

## Summary

The Taskification family automates the lifecycle of action items (tasks) on Sauron security issues. It covers **creation** (from runbooks, ticket comments, ticket descriptions, and leadership notes), **prioritization** (LLM-ranked by shift/timezone on assignee change), and **closure** (LLM evaluates completion on oncall activity). A supporting pair of workflows maintains a Bedrock Knowledge Base of runbook content for RAG retrieval.

## Architecture

```
                    TASK CREATION SOURCES
    +------------------+------------------+------------------+
    |                  |                  |                  |
sauron_created    ticket_comment    review_notes      runbook_*
    |                  |                  |                  |
    v                  v                  v                  v
task_suggestions  extract_from     tasks_from        update/delete
_from_runbooks    _comments        _leadership_note  _runbook_kb
    |                  |                                    |
    v                  v                                    v
evaluate_task_creation (creates action items)    Bedrock KB sync
    |                                                (S3 + vector)
    v
              TASK LIFECYCLE
    +------------------+------------------+
    |                                     |
sauron_assignee_updated          sauron_oncall_activity_updated
    |                                     |
    v                                     v
prioritize_tasks                 task_closure_by_taskification
(LLM ranks by shift/timezone)    (LLM evaluates completion)
```

## Metrics (30d)

| Workflow | Succeeded | Failed | Failure Rate |
|----------|-----------|--------|--------------|
| prioritize_tasks | 1,879,000 | 0 | 0% |
| task_closure_by_taskification | 383,000 | 49 | ~0% |
| task_suggestions_from_runbooks | 272,000 | 0 | 0% |
| evaluate_task_creation | 139,000 | 0 | 0% |
| extract_action_items_from_comments | ~50K (est) | - | - |
| tasks_from_leadership_note | 2,164 | 2 | 0.09% |
| update_runbook_knowledge_db | 24 | 0 | 0% |
| delete_runbook_knowledge_db | 0 | 0 | 0% |

## Tenants

| Tenant | Role |
|--------|------|
| **cloudsec** | Primary — highest volume for prioritize_tasks (1.51M), task_closure (210K) |
| **ord** | Secondary — dominates evaluate_task_creation (127K vs 12K cloudsec) |

Some workflows (prioritize_tasks) apply globally to all tenants processing sauron updates.

## Key Observations

1. **Zero failure rates** across most workflows — extremely stable family.
2. **prioritize_tasks is the highest-volume workflow** in the entire Transduction system (~1.9M/30d).
3. **Two-stage LLM pattern** is common: cheap filter/extraction → expensive generation/evaluation.
4. **Deduplication is critical** — rapid event bursts (assignee flips, multiple comments) are coalesced.
5. **All LLM calls use temperature=0** except task_suggestions_from_runbooks generation (temp=1 for creative suggestions).
6. **Runbook KB** enables RAG-based task suggestions — vector search + hybrid retrieval.
7. **evaluate_task_creation** is a shared downstream step for multiple creation sources.
8. **extract_action_items_from_comments** shows 0 in CeleryMetrics but is estimated at ~50K from workflow-level metrics.

## Workflows in This Family

| File | Workflow |
|------|----------|
| [task-suggestions-from-runbooks](task-suggestions-from-runbooks.md) | Runbook-matched task generation |
| [prioritize-tasks](prioritize-tasks.md) | LLM re-prioritization on assignee change |
| [task-closure-by-taskification](task-closure-by-taskification.md) | Auto-close completed tasks |
| [extract-action-items-from-comments](extract-action-items-from-comments.md) | Extract tasks from ticket comments |
| [extract-action-items-from-ticket-description](extract-action-items-from-ticket-description.md) | Extract tasks from ticket description |
| [tasks-from-leadership-note](tasks-from-leadership-note.md) | Create tasks from leadership review comments |
| [update-runbook-knowledge-db](update-runbook-knowledge-db.md) | Sync runbooks to Bedrock KB |
| [delete-runbook-knowledge-db](delete-runbook-knowledge-db.md) | Remove runbooks from Bedrock KB |
