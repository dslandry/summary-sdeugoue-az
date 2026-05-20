> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# Cloud Response initial ontology for LLM-assisted Security triage

## What's an ontology?

An ontology is a structured framework that defines and organizes concepts, properties, and relationships within a specific domain of knowledge. In our case we want to start codifying the 'institutional knowledge' of Cloud Response: namely what to do based on what type of issue, place where it's present, and what we know so far.

## Where do we start?

In our case we built a custom ontology, and added some of our own dataTypes, propertyTypes, propertyRules and linkRules to closely mimick our existing operational and reporting workflows.

Attached is a tested starting point.

This ontology provides a flexible and extensible framework for modeling complex relationships and properties within our operational and reporting workflows. By defining custom dataTypes, propertyTypes, propertyRules, and linkRules, we can create a structured representation of our specific domain knowledge and processes. This allows for more efficient data organization, improved searchability, and enhanced analytics capabilities.

The customization options are extensive. We can add new dataTypes to represent specific entities in our system (like SAURON, TICKETS, AWS_SERVICE or CWE_ID), define propertyTypes to capture attributes of these entities (such as ONCALL_CATEGORIES or IS_PUBLIC), and set propertyRules to govern how these properties relate to different data types. LinkRules allow us to define relationships between different entities, creating a rich, interconnected data model. This level of customization enables us to tailor the ontology to precisely match our existing workflows and data structures, ensuring that it aligns perfectly with our operational needs.

## Why do we need it?

Essentially: fast search across multiple saurons and multiple runbooks section. With 9500 sev2 Saurons per year and 1100+ Pages of Runbooks, combined with the fact that saurons have different sections of different runbooks (3 runbooks, 4 sections based on our early testing), it's not easy to find what to do for our responders.

If we are to write dynamic helpers we need to combine rapid search and relevant search projections.

Rapid search will be provided in Sauron by using a combination of OpenSearch and Embeddings. This allows to search across tens of thousands of entries within seconds.

However, embeddings are typically built on relevant text. While a starting point is to build them based on a summary, variations in summary format, content other the year reduces the relevance of that context.

Instead, we can run a script that projects our past and current Saurons against the 'type of dimensions of interest' that we commonly need to know, and embed that.

That 'list of dimensions of interest' and the relationship and properties of said 'dimensions' - is our ontology.

## Appendix

### APPENDIX 1 - TESTING AN ONTOLOGY

Code that given a Sauron and an ontology outputs the dimensions of interest of the Sauron

The simplest demonstration is available at https://code.amazon.com/packages/TabourinARRepo/trees/mainline/--/Ontology_Mapper

this code, given an ontology (json file) and sauron id, read the tickets in the sauron and outputs the specific graph that represents the sauron.

### APPENDIX 2 - MODIFICATION EXAMPLES

```json
//example dataTypes added :

"dataTypes": [
    {
      "name": "AWS_SERVICE",
      "description": "Involved AWS services that are impacted by the defined issue (Sauron)",
      "valueType": "String",
      "superType": "BASE",
      "calculatedValue": false,
      "updatable": true,
      "manuallyEntered": true
    },
    {
      "name": "AWS_PARTITION",
      "description": "The AWS partition affected by the issue (Sauron). Partitions include aws, aws-cn, aws-us-gov",
      "valueType": "String",
      "superType": "BASE",
      "calculatedValue": false,
      "updatable": true,
      "manuallyEntered": true
    },
    {
      "name": "AWS_REGION",
      "description": "The AWS region affected by the issue (Sauron). e.g. us-east-1",
      "valueType": "String",
      "superType": "BASE",
      "calculatedValue": false,
      "updatable": true,
      "manuallyEntered": true
    },
    {
      "name": "CWE_ID",
      "description": "CWEs affecting specific issue (Sauron). e.g. CWE-123",
      "valueType": "String",
      "superType": "BASE",
      "calculatedValue": false,
      "updatable": true,
      "manuallyEntered": true
    },
```

```json
// example propertyTypes added
{
      "name": "ONCALL_CATEGORIES",
      "description": "Selected oncall categories for an issue (Sauron) found in oncall",
      "valueType": "String",
      "accepts": {
        "name": "regex",
        "value": "^.+$"
      },
      "transforms": [
        "AS_IS"
      ]
    },
    {
      "name": "ISSUE_SOURCE",
      "description": "The originating source team or entity that sent us the issue",
      "valueType": "String",
      "accepts": {
        "name": "regex",
        "value": "^.+$"
      },
      "transforms": [
        "AS_IS"
      ]
    },
    {
      "name": "IS_PUBLIC",
      "description": "Whether or not the security issue (Sauron) is publicly known. Values: true/false",
      "valueType": "String",
      "accepts": {
        "name": "regex",
        "value": "^.+$"
      },
      "transforms": [
        "AS_IS"
      ]
    },
    {
      "name": "IS_WSM",
      "description": "Whether or not the security issue (Sauron) has been presented in WSM",
      "valueType": "String",
      "accepts": {
        "name": "regex",
        "value": "^.+$"
      },
      "transforms": [
        "AS_IS"
      ]
    },
```

```json
// example propertyRules added
// these represent the number of distinct values a specific dataType (here, a Sauron_ID)
// can have of this property
"propertyRules": [
    {
      "cardinality": "0..*",
      "dataType": "SAURON_ID",
      "propertyType": "ONCALL_CATEGORIES",
      "manuallyEntered": false
    },
    {
      "cardinality": "0..1",
      "dataType": "SAURON_ID",
      "propertyType": "ISSUE_SOURCE",
      "manuallyEntered": false
    },
    {
      "cardinality": "0..1",
      "dataType": "SAURON_ID",
      "propertyType": "IS_PUBLIC",
      "manuallyEntered": false
    },
```

```json
// example linkRules added

"linkRules": [
    {
      "cardinality": "0..*",
      "sourceDataType": "ONCALL_CATEGORY",
      "linkType": "DESCRIBES",
      "destinationDataType": "SAURON_ID",
      "manuallyEntered": false
    },
    {
      "cardinality": "0..*",
      "sourceDataType": "ISSUE_SOURCE",
      "linkType": "DESCRIBES",
      "destinationDataType": "SAURON_ID",
      "manuallyEntered": false
    },
    {
      "cardinality": "0..*",
      "sourceDataType": "SAURON_ID",
      "linkType": "RELATED_TO",
      "destinationDataType": "AWS_SERVICE",
      "manuallyEntered": false
    },
```

### Appendix 2: Ontology applied to a Sauron

Extracting entities from SAURON-355119

```json
{
    "id": "SAURON-355119",
    "relevance": "This graph captures the key security knowledge related to unauthorized access via pre-production accounts",
    "entities": [
        {
            "relevance": "Unique identifier for the security issue",
            "type": "SAURON_ID",
            "name": "SAURON-355119",
            "properties": [
                {
                    "relevance": "Identifies the core problem causing the security vulnerability",
                    "type": "ROOT_CAUSE",
                    "value": "Inappropriate pre-production accounts (sts-beta and sts-gamma) added to production service principal"
                },
                {
                    "relevance": "Describes the potential consequences for AWS customers",
                    "type": "CUSTOMER_IMPACT",
                    "value": "A bad actor could assume customer roles that trust in SWF service principal"
                },
                {
                    "relevance": "Indicates how long the security issue has existed",
                    "type": "DURATION",
                    "value": "Around Dec 2015"
                }
            ]
        },
        {
            "relevance": "The AWS service affected by the security issue",
            "type": "AWS_SERVICE",
            "name": "Simple Workflow Service",
            "properties": [
                {
                    "relevance": "Specifies the exact AWS service involved in the security issue",
                    "type": "SERVICE_INVOLVED",
                    "value": "SWF"
                }
            ]
        },
        {
            "relevance": "One of the pre-production accounts inappropriately added to production",
            "type": "AWS_ACCOUNT",
            "name": "sts-beta",
            "properties": [
                {
                    "relevance": "Indicates the account type, which is crucial to understanding the issue",
                    "type": "ACCOUNT_CLASSIFICATION",
                    "value": "pre-production"
                }
            ]
        },
        {
            "relevance": "One of the pre-production accounts inappropriately added to production",
            "type": "AWS_ACCOUNT",
            "name": "sts-gamma",
            "properties": [
                {
                    "relevance": "Indicates the account type, which is crucial to understanding the issue",
                    "type": "ACCOUNT_CLASSIFICATION",
                    "value": "pre-production"
                }
            ]
        },
        {
            "relevance": "The service principal that was misconfigured, leading to the security issue",
            "type": "AWS_RESOURCE",
            "name": "swf.amazonaws.com service principal",
            "properties": [
                {
                    "relevance": "Specifies the type of AWS resource involved in the security issue",
                    "type": "RESOURCE_TYPE",
                    "value": "service principal"
                }
            ]
        },
        {
            "relevance": "Short-term mitigation action taken to address the security issue",
            "type": "MITIGATION_ACTION",
            "name": "Enable contingent auth",
            "properties": []
        },
        {
            "relevance": "Long-term mitigation action to resolve the security issue",
            "type": "MITIGATION_ACTION",
            "name": "Remove non-prod accounts from prod SP",
            "properties": []
        },
        {
            "relevance": "Crucial step to determine if the vulnerability has been exploited",
            "type": "INVESTIGATION_STEP",
            "name": "Log dive",
            "properties": []
        },
        {
            "relevance": "Ticket created to track the security issue and its resolution",
            "type": "TICKET",
            "name": "P195682480",
            "properties": [
                {
                    "relevance": "Identifies the team responsible for addressing the issue",
                    "type": "SERVICE_TEAM",
                    "value": "SWF Team"
                }
            ]
        }
    ],
    "relationships": [
        {
            "relevance": "Identifies which AWS service is affected by the security issue",
            "source_entity": {
                "relevance": "The main security issue",
                "type": "SAURON_ID",
                "name": "SAURON-355119",
                "properties": []
            },
            "target_entity": {
                "relevance": "The affected AWS service",
                "type": "AWS_SERVICE",
                "name": "Simple Workflow Service",
                "properties": []
            },
            "relationship_type": "IMPACTS"
        },
        {
            "relevance": "Shows that the pre-production account was inappropriately added",
            "source_entity": {
                "relevance": "One of the problematic pre-production accounts",
                "type": "AWS_ACCOUNT",
                "name": "sts-beta",
                "properties": []
            },
            "target_entity": {
                "relevance": "The misconfigured service principal",
                "type": "AWS_RESOURCE",
                "name": "swf.amazonaws.com service principal",
                "properties": []
            },
            "relationship_type": "RELATED_TO"
        },
        {
            "relevance": "Shows that the pre-production account was inappropriately added",
            "source_entity": {
                "relevance": "One of the problematic pre-production accounts",
                "type": "AWS_ACCOUNT",
                "name": "sts-gamma",
                "properties": []
            },
            "target_entity": {
                "relevance": "The misconfigured service principal",
                "type": "AWS_RESOURCE",
                "name": "swf.amazonaws.com service principal",
                "properties": []
            },
            "relationship_type": "RELATED_TO"
        },
        {
            "relevance": "Indicates a temporary measure taken to address the security issue",
            "source_entity": {
                "relevance": "Short-term mitigation action",
                "type": "MITIGATION_ACTION",
                "name": "Enable contingent auth",
                "properties": []
            },
            "target_entity": {
                "relevance": "The main security issue",
                "type": "SAURON_ID",
                "name": "SAURON-355119",
                "properties": []
            },
            "relationship_type": "MITIGATES"
        },
        {
            "relevance": "Indicates the permanent solution to resolve the security issue",
            "source_entity": {
                "relevance": "Long-term mitigation action",
                "type": "MITIGATION_ACTION",
                "name": "Remove non-prod accounts from prod SP",
                "properties": []
            },
            "target_entity": {
                "relevance": "The main security issue",
                "type": "SAURON_ID",
                "name": "SAURON-355119",
                "properties": []
            },
            "relationship_type": "MITIGATES"
        },
        {
            "relevance": "Indicates a crucial step in investigating the extent of the issue",
            "source_entity": {
                "relevance": "Important investigation step",
                "type": "INVESTIGATION_STEP",
                "name": "Log dive",
                "properties": []
            },
            "target_entity": {
                "relevance": "The main security issue",
                "type": "SAURON_ID",
                "name": "SAURON-355119",
                "properties": []
            },
            "relationship_type": "RELATED_TO"
        },
        {
            "relevance": "Links the security issue to its tracking ticket",
            "source_entity": {
                "relevance": "The main security issue",
                "type": "SAURON_ID",
                "name": "SAURON-355119",
                "properties": []
            },
            "target_entity": {
                "relevance": "Tracking ticket for the issue",
                "type": "TICKET",
                "name": "P195682480",
                "properties": []
            },
            "relationship_type": "HAS_TICKET"
        }
    ]
}
```

display

![Ontology graph visualization applied to SAURON-355119](images/cloud-response-initial-ontology-for-llm-assisted-security-triage-p9.png)

Ontology applied to a runbook section (runbook 63d40c322c0def2fb22480bb)

```json
{
    "id": "AWS_Account_Credential_Exposure_External",
    "relevance": "This graph captures key security knowledge about handling AWS account credential exposure for external accounts",
    "entities": [
        {
            "relevance": "Identifies the specific security issue being addressed",
            "type": "SECURITY_ISSUE_TYPE",
            "name": "AWS Account Credential Exposure",
            "properties": [
                {
                    "relevance": "Specifies that this issue applies to external customers",
                    "type": "DESCRIPTION",
                    "value": "External Account"
                }
            ]
        },
        {
            "relevance": "Primary team responsible for handling the security issue",
            "type": "SECURITY_TEAM",
            "name": "AWS Cloud Response",
            "properties": []
        },
        {
            "relevance": "Team responsible for customer-facing compromise mitigation",
            "type": "SECURITY_TEAM",
            "name": "AWS Support",
            "properties": []
        },
        {
            "relevance": "Tool used for investigating account details",
            "type": "LOG_ANALYSIS_TOOL",
            "name": "Polymer CLI",
            "properties": []
        },
        {
            "relevance": "Tool used for fraud detection",
            "type": "LOG_ANALYSIS_TOOL",
            "name": "FraudTools",
            "properties": []
        }
    ],
    "relationships": [
        {
            "relevance": "Defines the primary team responsible for handling the security issue",
            "source_entity": {
                "relevance": "Identifies the specific security issue being addressed",
                "type": "SECURITY_ISSUE_TYPE",
                "name": "AWS Account Credential Exposure",
                "properties": [
                    {
                        "relevance": "Specifies that this issue applies to external customers",
                        "type": "DESCRIPTION",
                        "value": "External Account"
                    }
                ]
            },
            "target_entity": {
                "relevance": "Primary team responsible for handling the security issue",
                "type": "SECURITY_TEAM",
                "name": "AWS Cloud Response",
                "properties": []
            },
            "relationship_type": "ASSIGNED_TO"
        },
        {
            "relevance": "Indicates the team that owns the compromise mitigation process",
            "source_entity": {
                "relevance": "Identifies the specific security issue being addressed",
                "type": "SECURITY_ISSUE_TYPE",
                "name": "AWS Account Credential Exposure",
                "properties": [
                    {
                        "relevance": "Specifies that this issue applies to external customers",
                        "type": "DESCRIPTION",
                        "value": "External Account"
                    }
                ]
            },
            "target_entity": {
                "relevance": "Team responsible for customer-facing compromise mitigation",
                "type": "SECURITY_TEAM",
                "name": "AWS Support",
                "properties": []
            },
            "relationship_type": "RELATED_TO"
        },
        {
            "relevance": "Specifies a tool used in the investigation process",
            "source_entity": {
                "relevance": "Primary team responsible for handling the security issue",
                "type": "SECURITY_TEAM",
                "name": "AWS Cloud Response",
                "properties": []
            },
            "target_entity": {
                "relevance": "Tool used for investigating account details",
                "type": "LOG_ANALYSIS_TOOL",
                "name": "Polymer CLI",
                "properties": []
            },
            "relationship_type": "USES_TOOL"
        }
    ]
}
```

An alternative representation is that of a graph.

example: SAURON-355586

can be quickly represented (via graphViz in python) as follows

![GraphViz graph representation and flowchart of runbook steps](images/cloud-response-initial-ontology-for-llm-assisted-security-triage-p11.png)

Application tested:

### Application 1:

Given a Sauron, find applicable runbooks and recommend specific tasks that are built from combination of runbooks

![Flowchart of specific steps derived from runbook chunks and issue context](images/cloud-response-initial-ontology-for-llm-assisted-security-triage-p12.png)

In the above example, the ontology is applied to *chunks of runbooks* (identified via RAG), as well as the context of the issue (sauron and ticket) - then the outputs are transformed to create this graph of specific steps.

### Application 2:

Given a Sauron, recommend specific tasks to do or questions to ask, capture progress and systematically capture relevant questions answered.

![Investigation Progress - Dynamic questions answered with coverage score](images/cloud-response-initial-ontology-for-llm-assisted-security-triage-p13.png)

![Suggested tasks to create or close based on ontology context](images/cloud-response-initial-ontology-for-llm-assisted-security-triage-p14.png)

In both the example above, from runbooks or triage suggestions, the ontology is passed as part of the *context* to llm prompts and helps keep the suggestion *specific* to make the recommendation actionable for both human, and further automated processes.
