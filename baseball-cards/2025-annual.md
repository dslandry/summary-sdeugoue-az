# Serge Deugoue — 2025 Annual Baseball Card

**Role:** Software Dev Engineer I, L4
**Manager:** pid@
**Time at Amazon:** Over 1 year
**Time in Current Level:** Over 1 year

---

## Key Deliverables

### Kamerad Log Dive Capabilities Available on ESC

Kamerad is a critical log analysis tool used by AWS Security incident responders to conduct security investigations. While fully operational on the commercial partition, its absence on ESC meant engineers were performing log dives at reduced efficiency—breaking AWS's commitment to security parity across partitions. I delivered the complete ESC migration by implementing ESC-compatible alternatives, including replacing CloudFront with an API Gateway + Lambda architecture and implementing admin user credentials as a Federate substitute. Through comprehensive infrastructure and code audits, I identified and resolved partition-specific hardcoded values, manual deployment bottlenecks, and automation opportunities that streamlined the process. The solution was validated during game days, where madhuanb@ from CloudSec confirmed satisfaction with Kamerad's log dive capabilities on ESC.

### Scaling of Transduction LLM Workflows Through Multi Account Load Distribution

Our LLM workflows were constrained by a 1 million tokens per minute limit on AWS Bedrock, causing approximately 300 throttles per minute, 20-minute average workflow delays, and roughly 5 Sev2 tickets per week for oncall engineers. I implemented a round-robin mechanism that distributes load across multiple AWS accounts, increasing total throughput to 10 million tokens per minute. The results were significant: average delivery time dropped from 20 to 5 minutes, throttling events reduced to near-zero, and Sev2 tickets related to throttling were eliminated.

### Sauron LLM Summary Multitenancy

I designed and implemented a comprehensive migration strategy for the Sauron Summary workflow, which leverages LLMs to enhance security team efficiency during issue triage, transitioning it from Transduction V1 to V2 while ensuring seamless operation and system reliability. I developed robust multitenancy capabilities to support scalable deployment across multiple security teams and organizational units. This feature has been onboarded on 7 sauron tenants.

---

## Top Superpowers

### Bias for Action

Resolved 182 Sev2 issues with a median time to resolution of 18 hours, which is on par with the team's median time to resolution of Sev2 tickets. This demonstrates consistent rapid response and problem-solving under pressure to maintain system reliability and customer experience.

### Dive Deep

Upon identifying recurring Sauron throttling issues—approximately 10,000 daily throttles—I conducted an in-depth investigation to determine the root cause. Based on my analysis, I designed and proposed a deduplication mechanism with the potential to reduce Sauron API calls by 20%. This proposal is currently pending implementation.

### Ownership

Recognizing significant ambiguity regarding workflow state across legacy and new infrastructure, I authored a comprehensive document mapping the current landscape. This document became the foundation for the team's migration plan to transition all workflows to Transduction V2 by 2025, providing clarity for 12 engineers.

---

## Top Growth Ideas

### Task Prioritization

During periods of elevated workload, I have identified opportunities to improve my ability to accurately estimate task effort and prioritize competing demands effectively. Developing stronger frameworks for workload assessment and prioritization remains an area of focus for my continued growth.

### Effective Communication

I have identified opportunities to enhance my communication effectiveness, particularly in technical discussions and incorporating feedback from cross-functional partners. My on-call responsibilities on the ASSETS rotation have provided valuable opportunities to strengthen these skills through regular collaboration with multiple teams.

---

## Mentors
*(None listed)*

## Mentoring
*(None listed)*

---

*Source: https://baseball.corp.amazon.com/baseball/sdeugoue*
