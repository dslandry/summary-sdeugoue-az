# arf_analysis_bot — Forensic Scan Analysis

## Identity
| Field | Value |
|-------|-------|
| Workflow | `arf_analysis_bot` |
| Role | Analyze ARF forensic scan results and post structured findings |
| Trigger | `sauron_attachments_updated` |
| Model | Bedrock Claude |
| Failure routing | `BuilderTeam`, CorpSec/CloudSec |

## Logic Flow
```
sauron_attachments_updated event
  │
  ├─ Detect new attachments matching ARF tool patterns:
  │     ├─ wolverine_report
  │     ├─ clamav_scan
  │     └─ yara_report
  │
  ├─ Group attachments by snapshot + partition
  │
  ├─ Download file content (max 50K chars per file)
  │
  ├─ Fetch primary ticket for context
  │
  ├─ Invoke Bedrock with system prompt:
  │     ├─ Defanged IOCs required
  │     ├─ ISO timestamps enforced
  │     └─ No subjective language allowed
  │
  ├─ Post structured analysis to Sauron worklog
  │
  ├─ Tag with arf_analysis_bot
  │
  └─ Return WorkflowResult.Success
```

## Supported Scan Types
| Tool | Purpose |
|------|---------|
| ClamAV | Antivirus signature detection |
| YARA | Rule-based malware pattern matching |
| Wolverine | Amazon internal forensic scanner |

## Key Behavior
- Processes EBS snapshot forensic scan attachments
- Strict output formatting: defanged IOCs, ISO timestamps, no subjective language
- Groups results by snapshot+partition for coherent analysis
- 50K char limit per file prevents token overflow

## Concurrency & Idempotency
- `@lock_task` with `ConcurrencyMode.SKIP`
- Tag-based: skips if `arf_analysis_bot` tag already present

## Metrics (30d)
| Metric | Value |
|--------|-------|
| task-succeeded (cloudsec) | — (not separately tracked) |

## Tenants
- CorpSec / CloudSec
