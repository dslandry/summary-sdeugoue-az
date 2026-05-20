# Security Incident Reproduction Bot - Design Doc

## Overview

Automated system that reads AWS security incidents from Sauron, determines reproducibility, generates reproduction code, and executes validation tests. Supports continuous monitoring to detect when issues are fixed.

## SCOPE (WORK IN PROGRESS)

**Scope**: AWS platform security incidents

✅ In scope (reproducible):

- Clear, documented root cause
- Involves AWS API behavior or service configuration
- Can be isolated to specific AWS resources/settings
- Validatable through observable AWS API responses
- Resources can be created/configured via boto3
- Examples: S3 bucket policy misconfigurations, IAM trust policy issues, security group misconfigs

❌ Out of scope (not reproducible):

- Unclear or speculative root cause
- Requires internal AWS systems (internal DBs, backend services)
- Depends on timing, race conditions, non-deterministic behavior
- Physical infrastructure or hardware issues
- Customer-specific data not generalizable
- Requires internal AWS monitoring tools
- Requires local environment setup (packages, local servers)
- Client-side code/tool vulnerabilities (e.g., MCP server bugs)
- Non-AWS / third-party system interactions

Risk tiers for in-scope issues:

- **Low**: Read-only operations, isolated resources, minimal cost
- **Medium**: Creates resources with potential cost, limited blast radius
- **High**: Involves IAM, cross-account access, security-sensitive operations (requires manual approval)

## Business Requirements

CloudSec currently reproduces only 3.6% of security issues (430 out of 11,814 cases) before engaging service teams. This low reproduction rate delays security response as engineers spend time on back-and-forth communication instead of fixing vulnerabilities, increases risk exposure by leaving unvalidated issues unresolved, and creates builder trust erosion that makes future critical escalations less effective. Analysis reveals that 23.5% of security issues (2,771 cases) are technically reproducible - representing a 6.5x improvement opportunity over current capabilities. The system aims to increase reproduction rate from 3.6% to 23.5%.

### Key Capabilities:

- As a security engineer, I want to independently validate security issues without builder dependency so that I can reduce unnecessary service team interruptions
- As a security engineer, I want automated documentation and evidence collection so that I can eliminate manual reproduction overhead
- As a security engineer, I want automated fix verification across the deployment lifecycle so that I can confirm fixes without manual re-testing: fix validation runs when CR is created, pipeline tracker monitors when merged, and reproduction bot validates once deployed to production
- As a service team builder, I want a complete reproduction report with test procedures and evidence so that I can quickly understand and fix the issue without manual investigation
- As a security manager, I want a dashboard to measure automation effectiveness so that I can track validation coverage and identify improvement opportunities
- As a security leader, I want visibility into unfixed issues so that I can prioritize security response and track remediation progress
- As a security engineer, I want failure detection and recovery workflows so that I can maintain incident response effectiveness when automation encounters limitations
- (our fix factors in guardrails)
- Extract technical details about reproduced stack for issue clustering/pattern.

### Success Metrics

- Reproducibility detection accuracy
- Successful definition creation rate (target: 80% of reproducible issue)
- Time to working definition (target: <30min)
- Time to detect fix (continuous monitoring)

## System Architecture

![System Architecture Diagram](images/security-incident-reproduction-bot-design-doc-p3.png)

```
┌──────────────────────────────────────┐
│ Transduction Service (Main Account)  │
│                                      │
│  Sauron → Feasibility Analyzer       │
│           ↓                          │
│        Strategy Planner              │
│           ↓                          │
│        Code Generator ←───────┐      │
│           ↓                   │      │
│        Orchestrator           │      │
│           ↓                   │      │
└───────────┼───────────────────┼──────┘
            │ AssumeRole        │
            ↓                   │ Feedback
┌──────────────────────────────┐│
│ Sandbox Account (Isolated)   ││
│                              ││
│  → Executor ──────────────────┘
│     ↓                        │
│  → Cleanup                   │
└──────────────────────────────┘
```

Feedback Loop: max 3 retries on execution failure
Execution Model: Sequential (single sandbox, Redis lock)

## Components

### 1. FEASIBILITY ANALYZER

Determines if incident can be reproduced programmatically.

**Criteria**: Clear root cause, AWS API behavior, isolated configuration, not internal-only

**Output**:

```json
{
  "reproducible": bool,
  "confidence": float,
  "reasoning": str,
  "prerequisites": list[str]
}
```

### 2. STRATEGY PLANNER

Generates high-level pseudo-code reproduction plan.

**Output**:

```json
{
  "steps": [
    "1. Create S3 bucket with public access disabled",
    "2. Apply bucket policy with wildcard principal",
    "3. Attempt anonymous GetObject request",
    "4. Verify request succeeds (vulnerability confirmed)",
    "5. Delete bucket"
  ],
  "resources": ["s3:bucket"],
  "estimated_duration": "5min",
  "risk_level": "low"  # low/medium/high
}
```

Human-reviewable before code generation. Enables approval gate for high-risk reproductions.

### 3. CODE GENERATOR

Converts plan to executable Python code using boto3.

**Output**: Python script with:

- boto3 API calls for each plan step
- Error handling and validation
- Resource cleanup
- Execution ID tagging of resources

### 4. EXECUTOR/ORCHESTRATOR

Executes Python code in isolated sandbox account via Lambda (15min timeout).

**Environment**: Python 3.11+, no internet, restricted IAM

**Process**: Validate code → Execute → Capture results → Force cleanup → Verify clean

**Feedback Loop**: On failure, return exception to Code Generator (max 3 retries)

### 5. CLEANUP

Ensures sandbox is clean between executions.

**Strategy**: Tag resources with execution_id, delete by tag, pre/post verification, timeout-based force cleanup (30min max)

## Workflow

### PHASE 1: DEFINITION CREATION

```
1. Analyze feasibility
2. Generate strategy plan
3. Generate Python code (version 1)
4. Test in sandbox
   → Success: Mark "approved"
   → Failure: Regenerate code (version 2), retry up to 3x
   → Still failing: Flag for human review
```

### PHASE 2: CONTINUOUS MONITORING

```
1. EventBridge triggers every 6 hours
2. Load active definition
3. Execute in sandbox
4. Save execution record
5. If not_reproduced: Issue is fixed! → Notify team, deprecate definition
```

## Data Storage

**DynamoDB Tables:**

`reproduction-definitions` - Versioned plans and code

```json
{
  "definition_id": "def-456",  # PK
  "sauron_case_id": "SAURON-12345",  # GSI
  "version": 3,
  "feasibility": {...},
  "plan": {...},
  "generated_code": "s3://evidence/def-456/v3/code.py",
  "status": "active",  # draft/approved/active/deprecated
  "created_at": 1234567890,
  "created_by": "auto"  # auto/human
}
```

`reproduction-executions` - Execution history

```json
{
  "execution_id": "exec-123",  # PK
  "definition_id": "def-456",  # GSI
  "sauron_case_id": "SAURON-12345",  # GSI
  "scheduled": true,  # continuous monitoring vs one-off test
  "status": "reproduced",  # running/reproduced/not_reproduced/failed
  "error": null,
  "result": {...},
  "executed_at": 1234567890
}
```

**S3 Bucket**: `s3://reproduction-evidence/`

```
def-456/v1/plan.json, code.py
def-456/v2/plan.json, code.py
exec-123/execution.log, result.json
```

## Isolation & Safety

### Transduction (Main Account)

- Runs: Analyzer, Planner, Code Generator, Orchestrator
- Permissions: Read Sauron, AssumeRole to sandbox
- Safe: No risky operations

### Sandbox (Isolated Account)

- Runs: Executor only (Lambda)
- Permissions: Broad AWS permissions for reproduction
- Isolated: No VPC peering, SCPs prevent cross-account access
- Sequential: Redis lock prevents concurrent executions
- Monitored: CloudTrail, GuardDuty, cost alerts

### Code Safety

- Restricted imports and Lambda environment
- All resources tagged with execution_id
- Pre/post sandbox verification
- Timeout enforcement (15min Lambda, 30min total)

### Approval Gates

- High-risk plans require manual approval
- High-severity incidents require code review

---

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

pid's comment :

I buy the overall design
I think we can push further on :

- What are the capabilities that will help us reproduce exploitation.
- How we learn from the past : in this workflow we have one shot reproduction. but we know multiples services can be affected by the same set of issues.
