> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# (DRAFT DRAFT DRAFT) Ontology V2 - **Palantíri**



>(plural of Palantír) - The network of seven seeing stones




#### US-1: Ontology Graph Visualization in Sauron

As a security engineer investigating a case in Sauron, I want to view the ontology graph directly on the case page so that I can see all entities and their relationships at a glance, extract key information like impacted services, teams, regions and partitions, and explore the graph to understand the full scope of an incident.

**Status: ❌** Not available. Ontology data exists but there is no visualization in Sauron. SecEngs have no way to see the graph or explore relationships from the case page. This is the highest-visibility gap.


#### US-2: Surface Auto-Enrichments in Sauron

As a security engineer, I want the auto-enrichments that are already running on ontology entities to be visible in Sauron, so that I can immediately see enriched data like account details, user information and related context without having to look it up manually.

**Status: ⚠️** Partially done. Auto-enrichments (account IDs, user aliases) are running in the backend, but results are invisible to users. The work is mostly about surfacing existing data, not generating new data.


#### US-3: Query Ontology by Entity Type

As a workflow builder, I want to query the ontology by entity type so that I can programmatically retrieve specific categories of entities and use them as inputs in my automated workflows.

**Status: ✅** Works today. No work needed.


#### US-4: Reliable Ontology Storage

As a workflow builder, I want to use the ontology as reliable structured storage for concise case data, with the guarantee that data I write will not be erased or overwritten when the LLM-based generation process runs again.

**Status: ❌** Broken. The generation process can overwrite everything, including data stored by workflows or users. There is no separation between LLM-generated data and manually/programmatically written data. No one can depend on the ontology as storage if regeneration wipes it.


#### US-5: Entity Provenance Metadata

As a user of the ontology, I want every entity and relationship to carry provenance metadata — including the source system, the specific field it was extracted from, the extraction method (LLM, deterministic rule, or human input), and the author type (secops, service team, or system) — so that I can trace where any piece of data came from and assess its reliability.

**Status: ❌** Not tracked. Entities have no provenance metadata. You can't tell if something came from a ticket field, was inferred by the LLM, or was added by a human. This blocks trust, debugging, and feedback loops.


```
┌─────────────────────────────────────────────────────────────────────────┐                        INCIDENT DATA SOURCE                            │
│    (Summary, Oncall Activity, Code Reviews, Tickets, Comments, ...      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      1. ENTITY EXTRACTION LAYER                         │
│  ┌─────────────────────────────┐  ┌─────────────────────────────────┐   │
│  │  Deterministic Extractors   │  │  LLM-Based Extractors           │   │
│  │  ├─ IPExtractor             │  │  ├─ ActionExtractor             │   │
│  │  ├─ AccountIDExtractor      │  │  ├─ ThreatActorExtractor        │   │
│  │  ├─ TicketIDExtractor       │  │  ├─ RootCauseExtractor          │   │
│  │  ├─ CRIDExtractor           │  │  └─ RelationshipExtractor       │   │
│  │  ├─ AttachmentExtractor     │  │                                 │   │
│  │  └─ MitigationIDExtractor   │  │                                 │   │
│  └─────────────────────────────┘  └─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       2. GRAPH CONSTRUCTION                             │
│         Nodes (Entities) + Edges (Relationships)                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         3. SCHEMA VALIDATION                                │
│                                                                             │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────┐   │
│  │ Entity Validator │  │ Relation Valid.  │  │ Property Validator       │   │
│  │                  │  │                  │  │                          │   │
│  │ • Type exists?   │  │ • Allowed edge?  │  │ • Required props?        │   │
│  │ • Valid format?  │  │ • Source valid?  │  │ • Type constraints?      │   │
│  │ • Deduplication  │  │ • Target valid?  │  │ • Value constraints?     │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────────────┘   │
│                                                                             │
│  Output: ValidatedEntities, ValidatedRelationships, ValidationReport        │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       4. ENRICHMENT LAYER                               │
│  ┌─────────────────────────────┐  ┌─────────────────────────────────┐   │
│  │    Context Enrichers        │  │      Entity Enrichers           │   │
│  │  ├─ SummaryGenerator        │  │  ├─ IPGeolocationEnricher       │   │
│  │  ├─ EvidenceLinker          │  │  ├─ AccountProfileEnricher      │   │
│  │  ├─ TimelineBuilder         │  │  ├─ TicketMetadataEnricher      │   │
│  │  └─ ImpactAssessor          │  │  └─ ThreatIntelEnricher         │   │
│  └─────────────────────────────┘  └─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    5. GRAPH OUTPUT + VISUALIZATION                      │
└─────────────────────────────────────────────────────────────────────────┘
```

## Sources

Sauron + all related tickets
Mainly “primary” source (human sources, validated) no llm based text if possible
We might use llm based sources in a second time for summarize related item (summarized ticket, cr, etc)


## 1 - Entities extraction (deterministic + llm)

* deterministic extraction: with regex, fields in sauron, etc...
    * entities marked as “validated”
    * system must be generic and provide an interface to implement other extractor
* llm extraction: from sauron context, llm extract other entities relevant to the understanding of the issue. Possible type of entities to extract are defined in ontology schema.
    * entities marked as “llm extracted”
    * confidence score
    * evidence (where was the entity found, link to ticket comment, oncall activity, etc)
* Relationship extraction: same




## 2 - Graph construction

* construct graph with extracted entities + relationships
* llm can assist to link unlinked entities
* llm can add context to entities (relevance field: why this entity exists in the security context)
* add context to a link (relevance field: how are two entities linked)



## 3 - Schema validation + LLM Correction Loop

Purpose: Ensure the graph conforms to the ontology schema, using LLM to correct recoverable errors.
A schema exists for ontologies https://code.amazon.com/reviews/CR-250288023/revisions/1#/diff
Every graph generated must match the schema
The schema contains

*  **`dataTypes`**  every possible entity type
* **`propertyRules`**  properties are defined on entities and relationship. This describes which property can be applied on which entity
* **`linkTypes`** relationship type with description
* **`linkRules`**  describes for each relationship type, the possible source and dest entity with cardinality

This schema structure can be refactor for easier parsing/maintenance etc...

We can split validation in two step that happens before and after graph construction step.

Error correction must be llm driven. If an error is detection, llm corrects it and we iterate again with validation


## 4 - Enrichment

deterministic enrichment that runs on a given entity type, or at graph level

* account enrichment
* people
* team
* service name normalization using rip
* partition and region for a given service
* etc...



## 5 - Output in dynamodb




## 6 - Iterating

Ontologies are generated regularly, after updates in sauron/tickets
New generation must not start from scratch, each steps must include previous data as a starting point

