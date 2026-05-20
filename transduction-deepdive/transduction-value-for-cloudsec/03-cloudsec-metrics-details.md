> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# CloudSec Metrics & Tools Details

## Pages Attempted (8 total)

### Pages Returning 404 (Not Found):
1. /AWS_IT_Security/Operations/CloudSec/Metrics/MTTR/
2. /AWS_IT_Security/Operations/CloudSec/Metrics/Backlog/
3. /AWS_IT_Security/Operations/CloudSec/Metrics/Throughput/
4. /AWS_IT_Security/Operations/CloudSec/Metrics/Quality/
5. /AWS_IT_Security/Operations/CloudSec/Sauron/
6. /AWS_IT_Security/Operations/CloudSec/Automation/
7. /AWS_IT_Security/Operations/CloudSec/KPIs/

### Pages Successfully Retrieved:
- /AWS_IT_Security/Operations/CloudSec/Tools/ ✅

---

## CloudSec Tools (Full Content)

**Primary Owner:** aws-secops-cloudsec (POSIX)  
**Last Modified:** ~1 year ago by awstomc

### Tools Table

| Tool | Category | Type | When to Use | Endpoint |
|------|----------|------|-------------|----------|
| SNMFinder | Cloud Resource Attributes | Console | Lookup S3 bucket attributes | https://s3prod-finder.amazon.com/snmFinder/snmFinder |
| ARF | Logdive | Programmatic | Analyze EC2 & EBS snapshots | [ARF Wiki](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Tools/ARF) |
| EBS Snapshot Automation | Logdive | Programmatic/Console | Capture EBS Snapshots in Isengard Accounts | [EBS Snapshot Automation Wiki](https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Tools/EBS_Snapshot_Automation/) |
| Kamerad | Logdive | Console | Splunk frontend to query logs | https://kameradv2.cse.security.aws.dev/ |
| Admiral | Cloud Resource Attributes | Console | Lookup EC2 instance attributes | https://admiral-iad.ec2.amazon.com/ |
| IAM Tools | Cloud Resource Attributes | Console | Lookup IAM user, role, and key attributes | https://iam-tools.amazon.com/search |
| Polymer Client for AskEC2 | Cloud Resource Attributes | Programmatic | Lookup EC2 instance attributes | — |
| Polymer Client | Cloud Resource Attributes | Programmatic | Lookup S3 bucket attributes | — |
| IQ | Cloud Resource Attributes | Console | Lookup IP or domain attributes | https://prod.iq.security.aws.dev/# |
| IP Tool | Cloud Resource Attributes | Console | Lookup IP or domain attributes | https://ip-tool.security.aws.dev/ |
| Dogfish | Cloud Resource Attributes | Console | Lookup IP attributes | https://dogfish.amazon.com/ |
| Quarry | Logdive | Console | Procure logs stored in Basin | https://web.secops.quarry.security.aws.dev/#/ |
| Agamotto | Logdive | Console | Lookup GuardDuty logs | https://prod.agamotto.security.aws.a2z.com/ |
| Hawkeye | Logdive | Console | Lookup Hawkeye summary logs | Minerva in Isengard |
| SAS | Code Pipeline Risk Mitigation | Console | Lookup/create campaigns to mitigate code pipeline risks at scale | https://sas.corp.amazon.com/ |
| Twinbuster | SecOps | Programmatic | — | Wiki |
| Shadowtrooper | Cloud Resource Risk Mitigation | Programmatic | — | Wiki |
| RIP | Cloud Region Attributes | Console | Lookup AWS region and partition attributes | https://regions.aws.dev/ |
| T.Corp | SecOps | Console | Ticketing | https://t.corp.amazon.com/ |
| Sauron | SecOps | Console | SIEM | https://sauron.security.aws.dev/ |
| **Transduction** | Cloud Resource Attributes | Console | **Bulk lookup EC2 Instance, Isengard account attributes** | **https://transduction.opres.a2z.com** |

### Tool Categories Summary

- **Cloud Resource Attributes**: SNMFinder, Admiral, IAM Tools, Polymer Client(s), IQ, IP Tool, Dogfish, Transduction
- **Logdive**: ARF, EBS Snapshot Automation, Kamerad, Quarry, Agamotto, Hawkeye
- **SecOps**: Twinbuster, T.Corp, Sauron
- **Cloud Resource Risk Mitigation**: Shadowtrooper
- **Code Pipeline Risk Mitigation**: SAS
- **Cloud Region Attributes**: RIP

### Periph - Tool Discovery Platform

[Periph](https://periph.opres.a2z.com/tools) contains a list of tools with quick pointers to:
- Related wiki page
- Who maintains it
- Quick description of what it can be used for

Think of it as shared bookmarks, easy to search, with all of CloudSec as potential contributors. Periph is AWS SecOps' attempt to reduce dependency on tribal knowledge.

[Periph wiki page](https://w.amazon.com/bin/view/AWS_IT_Security/Products/Periph/UserGuide/)

### Key Insight: Transduction's Role

Transduction is listed as a **Cloud Resource Attributes** tool for **bulk lookup of EC2 Instance and Isengard account attributes**. It sits alongside tools like Admiral (single EC2 lookup) and IAM Tools, but is differentiated by its **bulk** capability. This positions it as a productivity multiplier for CloudSec analysts who need to investigate multiple resources simultaneously.

### Runbook References (via Sauron)
- ARF Runbook: https://sauron.security.aws.dev/runbooks/runbook/6696c72e6462682bf3dceb30
- EBS Snapshot Automation Runbook: https://sauron.security.aws.dev/runbooks/runbook/66f4093231347b5637a720f5

---

## Notes

- The Metrics sub-pages (MTTR, Backlog, Throughput, Quality) do not exist as separate wiki pages. Metrics may be tracked in a different system (possibly Sauron dashboards or internal reporting tools).
- The KPIs page does not exist separately either.
- Sauron and Automation pages under CloudSec also don't exist as standalone wiki pages, though Sauron itself is referenced as the SIEM tool at https://sauron.security.aws.dev/.
