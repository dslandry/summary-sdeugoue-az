> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# LLM-assisted security triage

## Doubling down into a coherent AI assistant for SecOps

## What's Next for LLM Triage of Security Issues

in 2024, through our partnership with OpRes, Radar and Security Insights team, Cloud Response have successfully implemented several initiatives leveraging Large Language Models (LLMs) to drive efficiency and consistency in our Security Operations. Notable major initiatives include structured summarization ('one-click-summary'), structured triage by automatically answering a list of fixed triage questions and deriving scores from it, task recommendation from free-text oncall-activity notes, and on-call activity monitoring. These initiatives have already demonstrated substantial time savings and improved prioritization of security issues.

However, our journey with LLMs and AI is far from over. As we continue to explore the potential of this technology, we have identified several areas for further enhancement and expansion. In this document, we will outline the next steps in our LLM-based triage of security issues, focusing on guiding responders with more and more features working coherently with one another to help us deliver a consistent response, building from what we have to date.

## Vision: Guiding Responders towards Adherence to procedure

Our main objective is to enhance guidance for security responders during triage and resolution. Currently, responders must:

- Locate relevant runbooks
- Consult with colleagues, Rely on personal experience
- Search for similar past issues (saurons)

Using this information and the issue's context, they then create action plans that include:

- Tasks for CloudResponse team
- Questions to further investigate the issue
- Action items to assign to other teams
- Possible other teams or Stakeholder to engage

We aim to streamline this process and improve consistency by using LLMs with a central context to:

- Suggest relevant actions items and tasks
- Propose only pertinent questions
- Recommend appropriate teams to engage

Currently, our system uses context from a single Sauron and its associated tickets to generate suggestions. We plan to expand this to include Runbooks, P&C threads, Slack channels, and similar past Saurons. This expanded context will allow for more tailored suggestions, simplifying responder workflows and promoting consistency across Saurons and responders.

We will be implementing two main approaches, with an MVP planned for Q1 2025. First, we'll restructure our knowledge base by splitting Runbooks into discrete sections and applying ontological dimensions to each. This will enable us to invoke only the most relevant runbook sections for issue-specific context, which we'll incorporate into the context of all our workflows that suggest actions.

Second, we'll complement our existing scores with 'triage progress' scores, updated each shift. These new scores will measure progress in two dimensions: our understanding of the issue and the thoroughness of our action plan. We'll initially calculate these progress scores by assessing the percentage of relevant questions answered and the percentage of relevant actions completed or assigned. This approach will provide a more nuanced view of triage progress and guide responders more effectively through the resolution process.

## Details

### RECOMMENDING QUESTIONS

Our existing Q&A system has proven valuable in capturing structured information from free form text in ticket & sauron, and we are seeing it can scale well and retrofit past saurons. However, to improve, we recognize the need to move away from a one-size-fits-all approach of 'static list of questions' defined across the sauron configuration and a file towards a dynamic list of questions tailored to each security issue. This would help reduce the number of 'Not Applicable' questions that the LLM tries to answer. By using a dynamic list of questions, we can also increase the granularity of our "Sortify" risk score and may uncover risk that may not be currently captured by the granularity of the 14 static triage questions.

By identifying applicable values for key dimensions (ex: AWS Product : CodeWhisperer), we can quickly search through Saurons with similar values, or Runbooks with applicable sections, and use these as part of our recommendations context.

### MAPPING ALL RELEVANT 'DIMENSIONS' FOR A SAURON - USING AN ONTOLOGY AS A STARTING POINT

kirkpaul@, tabourin@ and mattbrod@ have tested an ontology that seems to perform well enough against our Saurons as a starting point to, given a sauron identify relevant dimensions (example: Type of security risk, Impact, applicable partition, affected AWS Product).

Via our initiative on Trends in 2024 we have identified a few dimensions that we think are relevant to analyse Sauron At scale. This ontology allows us to use this representation (the answer to relevant questions/key dimensions) as a dimension to find 'similar' saurons, and use that as rapid machine representation of the current state of a Sauron.

See the following document for details on what we can do with an ontology: Cloud Response initial ontology for LLM-assisted Security triage

### EXPANDING TO 'ONCALL STATES' WITH DEFINED TRANSITION

In addition, as part of this ontology, we need to automatically map a revised 'oncall State', to provide more granular representation of the state of a Sauron and be able to derive better operational metrics, and assist responders in ensuring that the transition criteria between each state are met. The state recommended are described by:

od[Prototyping] KR1:(Project Quantum State) - Establish a staged lifecycle incorporating Sortify as part of issue handling by Q4 2025

By formalizing exit criteria, we believe that a dedicated workflow can highlight gaps to pass to next state. In turn, this can lead to recommendation of actions (tasks, action items) or questions we must have an answer for to pass to the next state.

### NEW FEATURE: DYNAMICALLY RECOMMENDING QUESTIONS TO ANSWER

Once we have a list of relevant entities applicable for a given sauron, we can search for similar saurons, and search for applicable runbook questions. Based on all of that we can then output a list of questions we think are relevant for this specific sauron.

After having a list of question, we iterate through a loop that:

- given a question and the context of all tickets and sauron, identifies if we have an answer
- after having answered all questions, suggests new questions
- ranks the most relevant questions and filter anything above a threshold
- goes through the loop again

After a few iterations (in our testing, 3 is a good starting point) the output for the Security Engineer working on triage is as follows:

- a list of answered questions that through our ticket & sauron documentation, we already have answers for
- an indication of progress of triage

![Sequence diagram - Dynamic Question Engine workflow](images/llm-assisted-security-triage-p3.png)

Below is an illustration based on a proof-of-concept in AR that uses an example issue in gamma: https://gamma.sauron.security.aws.dev/r/sauron/SAURON-16516?tab=tasks

Please note that the UI/UX is a mere suggestion and the final result could take a different form to display these suggestions.

![Screenshot - Investigation Progress with answered questions and coverage score](images/llm-assisted-security-triage-p4.png)

In addition, a list of questions that the Machine thinks are relevant for this issue that we don't have yet an answer for:

![Screenshot - Sauron UI with suggested tasks and open questions](images/llm-assisted-security-triage-p5.png)

Note that all questions are dynamically generated and specific to this issue.

### SHARED FOUNDATIONS FOR CLOUD RESPONSE WORKFLOWS

This works represents a set of evolutions as opposed to complete rewrite of the existing.

**Rewriting Security Assistant Features into Native Bedrock Calls**

The Security Assistant features will be rewritten into a multi-tenant native Bedrock call. This will allow us to invoke the LLM capabilities directly from Bedrock, without relying on the websocket API for Security Assistant, which is KTLO and for which we won't have long term support beyond 2025.

This may present an opportunity as we will be able to use per-tenant central Bedrock features. One example is prompt response Guardrails. For instance, Cloud Response has solid anti-hallucination checks in its one-click summary prompt, which could benefit all other prompts. Things like 'words we should not use in tickets/Sauron' are largely reusable. These could be implemented through Bedrock Guardrails, or, through common 'steps' in a bedrock flow that rule-out known-antipattern.

Another possible shared feature is the inclusion of Bedrock Agents to perform simple lookups (ex: polymer, Periph). These should be considered case-by-case but may present an integration point for rarely used functions where in-line systematic enrichment may be excessive.

**Q&A System Invoking LLMs to answer Questions at scale.**

The existing Dynamic question engine prototype (AR) is a simple implementation that iteratively goes through each question given a Sauron. It should be ported to the existing Q&A system to invoke LLMs to answer questions faster and at Scale. Instead of relying on a static list of questions configured by the team, the system will use the LLM to generate relevant questions based on the specific context of each security issue. We will need to find a way to store this list of relevant question in the Sauron for other workflows to read from. We may choose to generate a static list of questions in complement but can reduce its frequency of invocation.

We also likely should reuse central components applicable to multiple prompts to help the LLM understand common objects involved in triaging our security issues; context such as what is a Ticket/Sauron etc, as well as helpers to answer common questions such as 'how to identify which user is part of which team' via lookups. This is useful when recommending actions items assignment, tasks, teams to engage etc.

**One-Click Summary** The one-click summary feature currently reads a Sauron with all its tickets. We have direction from pilleraj@ to expand this feature to include options to read from P&C threads, read from associated Slack messages in the Sauron Slack app. In addition, it may make sense to read the content of relevant entities from the applied ontology, as part of the determination of which summary 'template' is applicable. (example: if the sauron is a WSM one, a distinct template may apply)

**Transduction Workflows that Find Similar Saurons** We have an existing API to query similar Saurons based on an embedding of the summary and title. Though this is a starting point, In the future, we plan to embed the applied topology for each Sauron to improve the similarity search.

**Tasks suggestion in one place.** We have an existing Taskification workflow that recommends tasks based on oncall notes. This has been well received from a UI/UX perspective. We want to double down and use the same placeholder to recommend tasks based on other sources (examples: tasks based on tasks from saurons that have similar (close embeddings distance) values when our ontology is applied). We also want to use the same syntax to recommend action items.

**Knowledge Base Integration with Cloud Response Runbooks** All workflows will have the option to include relevant sections from the knowledge base with cloud response runbooks. A set of per-tenant knowledge base (AWS Bedrock KB) that contain Sections of the runbooks, labeled with metadata derived from the ontology, will allow us to invoke only the relevant portions as context for a given security issue.

**Iterations on Sortify.** The current Sortify scores use a static list of triage questions to represent risk, and a static list of fields (example: priority, staleness, presence of action items) to represent an issue 'operational health'. Once the dynamic questions are in place, it makes sense to include in both scores elements that track the reduction in uncertainty on the issue (Risk reduction as we know more about root cause, scope, impact etc) and how fast we are progressing in answering relevant questions (pace triage should influence 'health' of an issue). There as well the goal is not to rewrite, but simply expand on the existing foundations.

here is a high-level diagram of how these can work together:

![High-level sequence diagram showing all Cloud Response LLM workflows working together](images/llm-assisted-security-triage-p7.png)

### REMAINING ENGINEERING CHALLENGES

There remains complexity to investigate and resolve, including:

- ensuring convergence within the Dynamic question engine (not systematically appending more questions) - finding a way to tell the Dynamic Question engine that the answers are 'good enough'. For this, we can adapt an iterative approach, or move the 'scoring' of question in a dedicated function that is invoked separately

- how do we test and validate a dynamic risk score (evolution of sortify) with guardrails where the list of question is variable

- what is an effective way to combine/ split invocations of dynamic question engine (list of fixed questions and resources) and ontology without iterating excessively for each sauron?

- how to store metadata associated with runbook sections to map key dimensions (ontology) to each section. This may be a separate invocation of the "Ontology Mapper' against Runbook sections. Where to best store this information for easy retrieval as part of KB lookup needs implementation research.

### POSSIBLE IMPLEMENTATION RECOMMENDATIONS

TransductionLambda currently hosts our LLM workflows for Cloud Response, including one-click summary, triage question answering (Q&A), and secondary enrichment like Sortify. Each workflow manages its own constants, while central components such as the anti-hallucination checker are housed in this package. The llm lib contains discouraged words, prompt structures, and guardrails, along with functions to invoke the security assistant. Utility functions for managing prompt sections are located in lambda.lib.utils.

(one-click summary, answering triage questions (Q&A), example: taskification workflow constants, anti-hallucination checker, current list of discouraged words and guardrails as well as functions to invoke security assistant that could be centrally re-written (llm lib), central collection of utils to manage prompt sections is present in lambda.lib.utils)

To enhance this structure, we propose:

Integrating new workflows within TransductionLambda:

- Ontology mapping
- Oncall state mapping
- Dynamic question engine

Evolving llm lib into a central resource for:

- Direct Bedrock calls with Knowledge Base integration (where KB pull from Sauron Runbooks)
- Components to read from related Pace (for P&C) and Sauron Slack App given a Sauron
- Components to read from related CR (already integrated)
- Components to read from TOS call metadata (in development)
- Potential per-tenant access to lookup Agents (Polymer, etc)

Standardizing the interface for task and action item suggestions, storing CRUD operation results within the Sauron itself.

Developing a central library for assessing suggestion relevance, leveraging cross-workflow prompt learnings.

This approach maintains our existing paradigm of centralized utilities and helpers, while promoting modularity and reuse. It provides a unified package for all Cloud Response workflows, with decoupled workflows reading from the same Sauron and storing Sauron-specific information as custom fields.

## Appendix

Detail of existing features (as of Oct 2024) Show & Tell / Security Operations Teams

Detail of ontology proposed (as of December 2024) - Cloud Response initial ontology for LLM-assisted Security triage

Detail of the benefit of Dynamic Question Engine for Sauron:

Recommendations on teams to engage (From Security Insights Data Science team, December 2024 Recommending Teams to Engage using Sauron Embeddings)

Oncall state mapping

[Prototyping] KR1:(Project Quantum State) - Establish a staged lifecycle incorporating Sortify as part of issue handling by Q4 2025 (associated ticket: https://t.corp.amazon.com/D196290110/communication)

Diagrams source: UML diagrams - LLM Triage

Next steps on implementation: Organizing next steps on dynamic question helpers
