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

## Interview Talking Points

1. **Proactive tech debt reduction**: Addressed deprecation before it became a forced migration under time pressure
2. **Infrastructure-as-code expertise**: Understanding CDK construct levels (L1/L2/L3) and migration patterns
3. **Risk management**: Certificate replacement in production requires careful planning to avoid HTTPS downtime
