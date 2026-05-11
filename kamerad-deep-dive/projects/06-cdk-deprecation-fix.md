# Project: CDK DnsValidatedCertificate Deprecation Fix

## Overview
| | |
|---|---|
| **Timeline** | February 2025 |
| **Role** | Sole implementer |
| **Scope** | Replace deprecated CDK construct across multiple stacks |
| **Commits** | 1 (25937ef) |
| **Packages** | AWSSECKameradCDK |

---

## Goal

Replace the deprecated `DnsValidatedCertificate` CDK construct with the newer `Certificate` construct across all Kamerad infrastructure stacks. The deprecated construct was scheduled for removal in upcoming CDK versions and used a custom resource (Lambda) for DNS validation that was fragile and had known issues with cross-region certificate creation.

---

## What Was Done

1. **Identified all usages**: Found `DnsValidatedCertificate` in multiple stacks (Frontend, Infrastructure, GovCloud)
2. **Migrated to `Certificate`**: Replaced with the native `Certificate` construct that uses ACM's built-in DNS validation
3. **Handled cross-stack references**: Ensured certificate ARNs were still properly passed between stacks (e.g., Infrastructure → Frontend for CloudFront)
4. **Tested deployment**: Verified certificates were still properly provisioned and validated via Route53 DNS records

---

## Technical Context

`DnsValidatedCertificate` was a CDK L3 construct that:
- Created a Lambda-backed custom resource to add DNS validation records
- Had known issues with timeouts, cross-region failures, and orphaned resources on stack deletion
- Was deprecated in CDK v2.51.0 in favor of the native `Certificate` construct with `validation: CertificateValidation.fromDns(hostedZone)`

The migration required careful handling because:
- Certificates are used by CloudFront (must be in us-east-1) while stacks deploy in us-west-2
- Replacing a certificate in-place would cause CloudFront to temporarily lose HTTPS
- The GovCloud stack has a different DNS pattern (cross-partition delegation)

---

## Impact & Results

- **Eliminated deprecated construct** — no longer at risk of breaking on CDK upgrades
- **Improved reliability** — native ACM DNS validation is more reliable than the Lambda-backed custom resource
- **Reduced Lambda count** — removed the custom resource Lambda that was only used for certificate validation
- **Future-proofed** — compatible with all future CDK versions

---

## Tradeoffs & Alternatives Considered

**Decision**: Replace certificates in-place (same logical resource) vs. blue/green certificate rotation  
**Alternative**: Create new certificates alongside old ones, switch CloudFront to new certs, then delete old ones  
**Reasoning**: Blue/green adds significant complexity (two certs active simultaneously, coordinated switchover, cleanup). In-place replacement works because ACM validates the new certificate via DNS before the old one expires — no gap in HTTPS coverage  
**Accepted downside**: Brief period during deployment where the certificate is in "pending validation" state. CloudFront continues serving with the existing cert until the new one validates (typically <5 minutes with Route53)

---

**Decision**: Migrated all stacks in one CR vs. one stack at a time  
**Alternative**: Separate CRs per stack (Frontend cert, Infrastructure cert, GovCloud cert)  
**Reasoning**: All stacks use the same deprecated construct with the same pattern. Splitting into 3 CRs means 3 pipeline runs (6+ hours total) for what is mechanically the same change. One CR keeps the migration atomic and reviewable as a unit  
**Accepted downside**: If one stack's cert fails to validate, the entire CR blocks. Mitigated by testing in beta first where all three stacks deploy

---

**Decision**: Migrated proactively (before CDK forced removal) vs. waiting until the deprecation became a build error  
**Alternative**: Wait until CDK removes the construct, then fix under time pressure  
**Reasoning**: Proactive migration allows choosing the timing (low-traffic period, full team available for review). Reactive migration happens under pressure with less testing time  
**Accepted downside**: Doing work that isn't immediately necessary — opportunity cost of other features/fixes. Justified because certificate issues in production cause immediate customer-visible HTTPS failures

---

## Interview Talking Points

1. **Proactive tech debt reduction**: Addressed deprecation before it became a forced migration under time pressure
2. **Infrastructure-as-code expertise**: Understanding CDK construct levels (L1/L2/L3) and migration patterns
3. **Risk management**: Certificate replacement in production requires careful planning to avoid HTTPS downtime
