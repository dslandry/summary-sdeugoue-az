> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# Ontology: a Data Structure for Cloud Response issues

**Primary Owner** aws-secops-clousec-eng (POSIX)

Last modified 11 months ago by Aymeric Tabourin (tabourin) - Principal Security Engineer (L7|9.9y) - AWS Security (SecOps) - VAR.

## Ontology Mapping Foundation

### TL;DR

The Ontology Mapping Foundation is a structured data extraction system that creates JSON representations of security cases, automatically mapping and categorizing security issues across multiple dimensions to create a structured knowledge base that enables other security workflows to rely on structured data while providing visualization capabilities for security patterns.

The project moved to production in early 2025, with implementation beginning in late 2024.

### Problem Statement

Cloud Response was facing three critical challenges:

1. **Inefficient Unstructured Approach**: With 140,000 Saurons and 800 pages of Runbooks, engineers struggled to identify patterns and track solution improvements over time.
2. **Burdensome Automation Workflows**: Previous automation relied on generic updates, making it difficult to trigger precise, context-aware actions.
3. **Missed Inspection Opportunities**: Critical details were often buried in text, making it challenging to identify potential blind spots.

### What Launched

This foundational infrastructure automatically extracts applicable dimensions of interest from Sauron cases (e.g., affected product, type of security issue, persons or teams impacted, mitigations deployed, constructs and root causes). This creates a structured representation of security issues that powers recommendation engines and enables other AI-powered workflows.

### Customer Experience

This backend infrastructure change enhances security engineers' capabilities in two key ways:

- **Improved Security Workflows** (operates seamlessly in background):
  - The Dynamic Question Engine
  - Enhanced runbook recommendations
  - Improved security pattern detection
  - More consistent incident handling
  - Task Recommendation System
  - One-Click Summary generation

- **Interactive Sauron Visualization** (optional):
  - Security engineers can install the "Sauron LLM Helper" Greasemonkey script
  - Graph representation of the ontology for each Sauron
  - Ability to explore ontology evolution over time
  - Intuitive visualization of complex security patterns and relationships
  - Tools to identify potential blind spots in security coverage

### Technical Implementation

- **Continuous Updates**
  - Automatic refresh of ontology mapping after every Sauron update (with 1-hour cooldown)
  - Event-driven architecture using existing Transduction infrastructure

- **Ontology Model**
  - JSON-based definition stored in S3
  - Defines entity types, attributes, and relationships
  - Supports tenant-specific customizations

- **Storage Layer**
  - Storage-agnostic API providing stable interface for workflows and Automated Runbooks
  - Abstracts underlying storage implementation (currently DynamoDB)
  - Enables future storage technology changes without impacting consuming workflows
  - Enables differential updates and subscription notifications

- **Internal Tools**
  - Automated Runbook (Jupyter notebook) for manual triggering, visualization, and debugging
  - Integration with Amazon Bedrock using Claude 3.7 foundation models
  - Advanced prompt engineering techniques for data extraction

### Metrics & Impact

- **Estimated engineer hours saved**: 100 hours per month (through enabled workflows)
- **Number of affected users**: 20+ (indirect impact through powered workflows)
- **Processing time**: up to 3 minutes for complex WSM Saurons
- **Update frequency**: Continuous with 1-hour cooldown between updates
- **Scale**: Processing 140,000+ Saurons with structured data extraction

### Vision Documents

- https://quip-amazon.com/QbstACUlzbt0/LLM-assisted-security-triage
- https://quip-amazon.com/5R9fAobPtYYG/Cloud-Response-initial-ontology-for-LLM-assisted-Security-triage

### Implementation and Metrics

- Implementation SIM: https://sim.amazon.com/issues/OpRes-14337
- Feature request: https://t.corp.amazon.com/P195008762

### Early Documents

- https://quip-amazon.com/k4H4AJqiDimV/Sauron-Text-Analysis-for-Classification-and-Knowledge-STACK
- https://quip-amazon.com/g1ZmAG2VDwwh/Sauron-Cockpit-Mode-A-summary-with-less-free-text-to-support-automated-actions

### What's Next

This foundation enables:

- **Dynamic Question Engine integration** (OpRes-14408) - Generates targeted questions to guide security engineers in filling gaps and directing their investigation efficiently

- **Enhanced runbook recommendation systems** (transduction-1512) - Automatically suggests and tracks relevant tasks from multiple runbooks to improve procedure adherence and response consistency

- **Project ARIMA: Augmented Risk Intelligence & Measure Analysis** (transduction-1626) - Evaluates overall security risk through multiple factors (Dynamic, Uncertainty, Containment, and Base Risk scores) to enable better prioritization and response

- **Security Report for AWS Security Executives** (OpRes-14259) - Generates concise, actionable security reports that categorize and prioritize issues for executive visibility and decision-making

- **Cross-Sauron relationship mapping** - Identifies and visualizes connections between different security issues, enabling a more holistic understanding of complex security landscapes

- **Automated validation mechanisms** - Leverages the ontology structure to verify whether security issues have been properly remediated

### Team

- **Idea Authors**: Aymeric Tabourin (@tabourin), Paul Kirk
- **Implementation**: Mael Guillossou (@gjm), Alex Popa (@axp)
- **Feedback & Guidance**: @xan, @aht

### Additional Resources

- Design Doc: Design Notes - Structured Representation of Sauron
- Q&A Integration: Extend Q&A to support Ticket-Level scope
- Initial Ontology: Cloud Response initial ontology for LLM-assisted Security triage
- Ontology Mapper Code: https://code.amazon.com/packages/TabourinARRepo/trees/mainline/--/Ontology_Mapper
