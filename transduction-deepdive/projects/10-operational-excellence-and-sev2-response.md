# Operational Excellence & SEV-2 Incident Response

## Overview
- Duration: Throughout tenure (Feb 2025 – May 2026)
- Role: On-call responder and systemic fixer
- Scope: 7 SEV-2 incidents resolved + systemic improvements after each

## Goal
Respond to production incidents rapidly, identify root causes, implement fixes, and make systemic improvements to prevent recurrence. Every SEV-2 response resulted in a permanent platform improvement.

## Problem Statement
Transduction processes security events for 25 teams in real-time. Production incidents (SEV-2) mean security events are not being processed, which directly impacts AWS's ability to respond to security threats. Fast resolution is critical, but more importantly, preventing recurrence through systemic fixes.

## SEV-2 Incidents Resolved

### 1. ExpiredToken in Slack Client (Mar 2026)
- **Symptom**: LLM summaries failing to post to Slack
- **Root cause**: STS credentials expiring during long-running Celery tasks
- **Fix**: Refreshed credentials before Slack API calls
- **Systemic improvement**: Added credential refresh pattern to all long-running tasks

### 2. Empty LLM Summary Sections (Apr 2026)
- **Symptom**: Summaries generated with 0 sections (useless output)
- **Root cause**: Prompt/model interaction producing empty structured output
- **Fix**: Added SummarySectionCount metric + composite alarm at SEV2.5 severity
- **Systemic improvement**: Quality monitoring for all LLM outputs

### 3. DLQ Backlog Accumulation (Multiple incidents)
- **Symptom**: Dead letter queues growing, workflows not processing
- **Root cause**: Various (throttling, permission errors, configuration drift)
- **Fix**: Case-by-case resolution + scan-queue Lambda for automated replay
- **Systemic improvement**: DLQ monitoring alarms per workflow

### 4. Rate Limiting Failures (Jun 2025)
- **Symptom**: Workflows failing with throttling exceptions
- **Root cause**: Rate limiter TTL being reset on every check (window never expired)
- **Fix**: Fixed TTL logic to only set on first access
- **Systemic improvement**: Built comprehensive rate limiting system (became its own project)

### 5. Q&A Workflow Migration Issues (Feb 2026)
- **Symptom**: Q&A responses overriding valid data with N/A
- **Root cause**: Migration gap — new infra processing old messages
- **Fix**: Filter to only process custom thread messages created on new infra
- **Systemic improvement**: Added migration validation pattern (revert → fix → reapply)

### 6. Pipeline Blocked (Multiple)
- **Symptom**: Deployment pipeline stuck, blocking all changes
- **Root cause**: Cross-stack reference issues, EventBridge rule conflicts
- **Fix**: Stack migration fixes with suffix naming
- **Systemic improvement**: Pipeline approval steps (separate project)

### 7. Bedrock Quota Exhaustion (Sep 2025)
- **Symptom**: All LLM workflows failing simultaneously
- **Root cause**: Single account quota exhausted by burst traffic
- **Fix**: Immediate — disabled rate limit temporarily; Long-term — round-robin scheduling
- **Systemic improvement**: Multi-account quota management (became its own project)

## Pattern: Every Incident → Systemic Improvement

The consistent approach across all incidents:
1. **Detect** — Alarms fire or users report
2. **Mitigate** — Immediate fix to restore service (minutes)
3. **Root cause** — Identify why it happened
4. **Systemic fix** — Implement permanent solution that prevents recurrence
5. **Monitor** — Add alarms/metrics to catch similar issues earlier

## Impact/Results
- 7 SEV-2 incidents resolved with permanent fixes
- Each incident led to a platform-wide improvement (not just a point fix)
- Multiple incidents spawned their own projects (rate limiting, pipeline hardening, fair queues)
- Reduced incident recurrence rate — same root cause never caused a second SEV-2
- Built culture of "fix the system, not just the symptom"

## Collaborators
- Team: AWS Security Operational Research (OpRes EMEA)
- On-call rotation shared with team members

---

## Technical Tradeoffs & Decisions

### 1. Systemic Fix vs Point Fix
- **Chose:** Every SEV-2 gets a systemic improvement (new system/pattern), not just a bug fix
- **Over:** Quick patch to restore service and move on
- **Why:** Point fixes address symptoms. The same root cause will manifest differently next time. Systemic fixes (rate limiting system, pipeline gates, fair queues) prevent entire classes of failures.
- **Tradeoff:** Longer time-to-close on the incident ticket (days/weeks for systemic fix vs hours for point fix). Mitigated by implementing immediate mitigation first, then systemic fix as follow-up.

### 2. Immediate Mitigation + Proper Fix (Two-Phase Response)
- **Chose:** Phase 1: restore service immediately (even with workaround). Phase 2: proper fix with tests.
- **Over:** Single-phase: implement proper fix under pressure
- **Why:** Production is down. Users are affected. Speed of mitigation matters more than elegance. But shipping a workaround as the permanent fix creates tech debt.
- **Tradeoff:** Workaround code exists temporarily in production (e.g., "disable rate limit" as mitigation for quota exhaustion). Must be disciplined about Phase 2 follow-through.

### 3. Composite Alarms at SEV2.5 vs SEV2
- **Chose:** SEV2.5 severity for LLM quality degradation alarms
- **Over:** Full SEV2 (pages on-call immediately) or SEV3 (ticket only)
- **Why:** Empty LLM summaries are bad (users see useless output) but not security-critical (no events are lost). SEV2.5 creates a high-priority ticket without paging at 3am.
- **Tradeoff:** Slower response time than SEV2 page. Acceptable because the failure mode is quality degradation, not data loss.

### 4. Credential Refresh Pattern vs Short-Lived Workers
- **Chose:** Refresh STS credentials before each API call in long-running tasks
- **Over:** Killing and restarting workers frequently to get fresh credentials
- **Why:** Worker restart is expensive (ECS task startup ~30s, Celery worker registration ~10s). Long-running tasks (LLM summary can take 2+ minutes) need credentials that outlast the task.
- **Tradeoff:** Additional STS API call overhead per task. Mitigated by caching credentials with TTL-aware expiry (refresh only when within 5 minutes of expiry).

### 5. Revert-Fix-Reapply vs Hotfix Forward
- **Chose:** Revert broken change, fix properly, then reapply (Q&A migration)
- **Over:** Hotfix on top of broken deployment
- **Why:** Revert immediately restores known-good state. Fixing forward under pressure leads to cascading bugs. Clean revert gives time to understand the root cause properly.
- **Tradeoff:** Temporary feature regression (Q&A workflow disabled during revert period). Acceptable for a non-critical workflow vs risking further production issues.