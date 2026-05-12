# IR Agent Family — Overview

## Summary

Single autonomous agent that executes incident response investigation tasks. A Strands Agent (Claude Sonnet 4.5) receives tasks from Sauron/Taskification, uses up to 8 tools to investigate, writes worklog entries back to action items, and flags unprocessable tasks for human review.

**Trigger:** `llm_ir_agent` event | **Dedup:** default window | **Concurrency:** SKIP

## Workflow Architecture

```
llm_trigger event
    |
    v
llm_ir_agent workflow
    |
    v
Fetch Sauron + Taskification tasks
    |
    v
Strands Agent (Claude Sonnet 4.5)
    |-- call_cloudhound (log analysis)
    |-- enrich_with_polymer (account/IP enrichment)
    |-- add_comment_on_ticket (write findings)
    |-- query_cloudwatch_logs (CW Insights)
    |-- query_cloudwatch_metrics (metrics)
    |-- list_cloudwatch_metric_dimensions (discovery)
    |-- get_code_from_gitfarm (source code)
    |-- create_code_fix_for_issue (auto-fix CR)
    |
    v
Write worklog entries to action items
Mark unprocessable tasks as need_a_human=true
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Per-tenant tool gating | Only expose tools relevant to tenant/stage (defense in depth) |
| Worklog-driven audit trail | Every tool call produces a worklog entry written to Sauron |
| `need_a_human=true` flag | Unprocessed tasks escalate to human responders |
| Idempotency guards | Tags prevent duplicate fix submissions; CloudHound reuses case IDs |
| Structured output (Pydantic) | Forces parseable `IRAgentOutput` with summary + worklog entries |
| Failure → SEV-3 PLATFORM_SDE | Automated escalation on workflow failure |

## Tenant Tool Configuration

| Tenant | Stage | Enabled Tools |
|--------|-------|---------------|
| `cloudsec` | beta | `call_cloudhound`, `enrich_with_polymer` |
| `ord` | prod | `get_code_from_gitfarm`, `create_code_fix_for_issue` |
| _(others)_ | — | No tools → agent execution skipped |

## Metrics (30-day, us-east-1)

| Metric | Value |
|--------|-------|
| Total task-sent (15 tenants) | 598,281 |
| Top tenant: aws-infrasec | 227,895 |
| ord success rate | 84.2% (84,189 / 99,981) |
| ord retried | 12,237 |
| ord failed | 3,608 |

**⚠️ Observation:** Only `ord` emits outcome metrics (succeeded/failed/retried). Other tenants emit task-sent/received/started but no outcomes — likely instrumentation gap.

## Comparison with Mitra

| Dimension | IR Agent | Mitra |
|-----------|----------|-------|
| Framework | Strands Agent | Strands Agent |
| Model | Claude Sonnet 4.5 | Claude Sonnet 4.5 |
| Purpose | Execute IR tasks (investigate + act) | Answer triage questions (analyze + report) |
| Architecture | Single agent, single invocation | Fan-out orchestrator → per-question agents |
| Tools | 8 external tools (CloudHound, Polymer, CW, GitFarm) | Internal context tools (Sauron, search) |
| Output | Worklog entries on action items | Answers posted to question threads |
| Human escalation | `need_a_human=true` flag | Confidence scoring |

## Workflows

| Workflow | Description |
|----------|-------------|
| [`llm_ir_agent`](./llm-ir-agent.md) | Core IR agent execution |
