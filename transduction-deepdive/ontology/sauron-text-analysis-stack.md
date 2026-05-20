> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# Sauron Text Analysis for Classification and Knowledge (STACK)

**Version**: 1.1

**Author**: tabourin@

**Date**: 01/03/2023

**Status**: reviewed by:

**Cloud Response**: dask@, madhuanb@, kirkpaul@, enlinnev@, bsf@, pilleraj@

**ORD**: aht@, chrhilde@, xan@, loichb@, zigh@, aureliew@

**Security Analytics**: rgangu@, benwwhi@, jluperez@, justch@

Related proposition (2021-zaked@) PR/FAQ: Shelob PR/FAQ

PR:

Amazon Confidential

Dublin, Republic of Ireland, 4th June 2023.

AWS introduces Sauron Text Analysis for Classification and Knowledge (STACK). With STACK, engineers in Cloud Response see their Sauron issues automatically classified in dimensions such as Common Weakness Enumeration, associated services, and a set of internal labels without the need for manual efforts from Cloud Response engineers.

In turn, this classification triggers the suggestion of corrective actions items, typical questions that form the issue response, and typical resources to consult. With this list of suggestions, Cloud Response on-boarding is facilitated as new joiners have a framework that helps them think about issues they have not encountered before. With a structured mapping between issues and expected actions, STACK helps mechanize a consistent response.

In addition, Engineers, program managers, automation builders and leaders gain insight into patterns of issues, to assist with unbiased prioritization and help make decisions on automation investment.

Engineers in Response maintain the ability to adjust the automated classification directly within Sauron. This helps build a feedback loop that iteratively builds a curated dataset. Combined with the datapipeline from this effort, this dataset is an asset for further machine learning in the future, and a stepping stone to address in the future topics such as similarity between an incoming Sauron and past ones, identification of outliers, or estimating the relative importance of a Sauron and its likelihood of needing review by Senior Leadership.

"The Sauron Issue Classifier has really made our lives easier by removing the overhead/work needed to categorize our Saurons!" says Paul Kirk - AWS Cloud Security Operations IAD Tech Lead. "Not only is it seamless for us, it also provide more consistent categories than a manual review. This gives us better and more accurate metrics with less hassle!". "Being able to rely on actions taken in a previous Sauron is immensely helpful when handling a new Sauron," says Jason Andrews - AWS Cloud Security Operations Seattle Tech Lead. "We used to only have a manual classification of Saurons based on how which team escalates the initial ticket to us. Now we can dive into greater detail not just on who reported an issue, but on what type of issue that is. That really helps our Cloud Response Leadership team gain insight on where to prioritize training or invest in tooling", says Enlin Neveling, Cloud Response EMEA Lead.

## FAQ

### 5 CUSTOMER QUESTIONS

### Q1. Who is the customer and what insights do you have about them?

Cloud Response engineers are confronted to a broad set of issue types and have to consistently recommend and manage a response for each type of issue. While each issue context is distinct, Cloud Response engineers and AWS SecOps leaders seek patterns in issues and response activities; they need insight into the most prevalent types of issues, to prioritize training, procedures, and maximise the return on investment from our automation development team.

### Q2. What is the customer opportunity?

With a free-form text-based interface (be it within tickets, or within attributes in Sauron), security issues and their associated response lack structure. In turn, unstructured format limits the opportunity for automation and limits efforts to consistently have the same response to a given issue type. SecOps is repeating manual work without an ability to improve efficiency, and subject to human errors.

### Q3. What data informed this opportunity?

Our experience in the role (5y), combined with feedback from Cloud Responders confirms that this remains a core issue. In addition, feedback from ORD members indicates that while ORD built automation for event triggers capable of performing actions such as ticketing updates or action items creation on behalf of responders in both Transduction and Epoxy Engage, a key blocker to adoption remains knowing what action to automate under which condition. In 2022, we learned that each Security Operation site is exposed to very different type of issues, sustaining a growing tension between builders priorities. We are missing a mechanism that would allow unbiased prioritization: ORD delivered 4 features in 2022 that are still unused due to a unclear impact.

### Q4. What is the solution? Why is it the right solution to address the customer need versus other alternatives?

A solution would be to derive classification asynchronously, by using Natural-language processing and classification algorithms to map Sauron issues and their attributes to a set of dimensions such as issue types (CWE), and associated entities. We propose to bootstrap this solution with supervised learning using important Saurons selected for the WSM, pre-processing steps that prepare and weigh the relative importance of text-based elements related to a Sauron, and a third party framework (CWE) used in state of the art security labeling research. Combined, and capitalizing on AWS Comprehend and AWS Sagemaker, this creates an opportunity to label a dataset (add tags to Saurons), which can trigger further actions such as ticket correspondence, suggestion of documentation, or creation of Sauron Action items, further, can be used to address higher order problems such as similarity between Saurons or estimate the relative importance of an issue (ranking and prioritisation).

### Q5. How would we describe the end-to-end customer experience?

Security Operations engineer see their Saurons automatically enriched with tags mapped to issue types. In turn, a set of proposed questions, resources and action items is suggested to the cloud response engineer via a dedicated UI, or directly created on his/her behalf. SecOps users have a way to retrieve the labels via Sauron Datawarehouse, and derive trends and analyses accordingly.

### Q6. What is the most important customer benefit?

Classification allows the mechanization of response actions, such as the creation of action items, or the collection of the answer for specific question. In turn, this systematization helps in efficiency gain, either directly (by reducing the need for a security engineer to manually create action or request information via correspondence), or indirectly (by helping engineers and leaders prioritize operational improvements on the most frequent classes of issues; by reducing time to train for an issue type).

### Q7. What are our hotly debated topics?

The comments we received when surfacing this idea to date mostly challenge who should build it, as opposed to whether it's worth building. Indeed, AWS Security ORD has limited familiarity with machine learning (not employed in any of our products to date). In addition, the type of effort required to make this project sustainable long term would potentially align more with a mix of SDE/SecEng/Data Scientist roles, rather than purely a team of Security Engineers. We recognize these challenges and discuss it further in questions below.

### Q8. What is a proposed minimum Viable product? How could we get there? What do the first 60 days look like?

In phase zero (2 engineers-3 months), we will do exploratory work jointly with Security Insights/ORD to validate that CWE classification is a promising dimension to start automating issue triage.

**Phase zero plan**

| | A | B | C | D | E |
|---|---|---|---|---|---|
| | Work/Task | Personnel | MoSCoW | Estimate Timeframe | Status |
| 1 | Walkthrough/doc for how ORD can contribute to building an extraction and mutate Saurons (tags) for follow-on actions | Security Insights | Must | 2023-03-29 - 2023-04-12 | Complete |
| 2 | Identify 3 issue types, create associated actions and relevant keyword | ORD | Must | 2023-03-29 - 2023-04-12 | Complete |
| 3 | [Spike] Explore and decide the desired output of the keyword -> category -> action associated. The interaction would mutate a Sauron by adding a tag. The tag will drive the action on the ORD side | Security Insights/ORD (inputs) | Must | 2023-03-29 - 2023-04-12 | Complete |
| 4 | [Spike] Identify the best way to enable ORD to programmatically, dynamically provide keywords. | Security Insights | Must | 2023-04-12 - 2023-04-26 | Complete |
| 5 | [Story] Implement needed modifications to existing STAR system to fully support configurable keyword-based extraction. A nice to have - ORD doesn't have an issue with submitting a CR so a config file isn't a MUST. We need to better understand #3 to make a decision on #6 being a must v. should | Security Insights | Should | 2023-04-26 - 2023-05-10 | Complete |
| 6 | [Story] Implement method to deliver results in the desired format to ORD - Mutation of a Sauron; add a tag | Security Insights | Must | 2023-05-10 - 2023-05-24 | Complete |
| 7 | [Story] Write one-pager doc that shows how to add new keyword-based entity configurations. Could be a one pager, could be a demo/review. It is important to show the value/what is possible to convince leadership that an additional commitment will be valuable. | Security Insights/ORD (additions, review) | Must | 2023-05-10 - 2023-05-24 | |
| 8 | Deliver 3 workflows and release in Production | SI (tagging) + ORD (actions) | Must | 5/15/2023 ECD: 06/23 | ...more |

In the next phase 1: (pending review of phase 0 with customers and leadership from ORD + Security Analytics)

- We proposed a series of path forward in Postmortem - First POC for event-driven automation around Sauron. The next tactical step is categorization of all issues escalated from AWS Support to AWS SecOps with a time-limit of 6 months, as a shared Goal Security Insights + AWS SecOps

### Q9. What does an end-to-end workflow look like? Provide an example.

A Sauron is classified as a FAS token issue: the issue at stake is that a service teams has logged FAS tokens.

Initially the mapping may be done by looking for terms 'FAS' or 'CalledVia' in artifacts. (Supervised Learning). After enough training of the algorithm, one goal would be to automatically classify it as a FAS token issue and a logging issue.

a set of tags get added: classification:CWE-532 (sensitive information logging). and entity:FASToken.

A periodic lookup in Sauron searches CWE-532 tag, looks at action items content. If the issue is marked mitigated, it proposed a 'scrub logging' at sev3 assigned to the oncall of the service team with an action ticket.

Based on these tags, separate functions in Transduction/Epoxy Engage suggest resources, questions to the impacted team and action items:

**suggested resources associated with FAS tokens:**
https://w.amazon.com/bin/view/Identity_Authentication/Impersonation_Delegation/FAS_Best_Practices/

**suggested questions to the impacted team:**
- Are FAS token encrypted? Who has access to the keys? who has access to the logs? (how is this list of people defined and how many people)
- what's the validity/expiration date for the Token?

**suggested Action items proposed:**
- review permissions for log access: sev2 AI on service team owner at t+1d
- log scrubbing: sev3 AI on service team owner at t + 21d
- update code to prevent logging these

### Q10. What do we mean exactly by machine learning in this context? What will we use ML for?

We plan to address 2 direct applications and have identified 3 nice-to-have and longer term areas of exploration:

1. **Classification**: Given an issue figuring out what 'type of Sauron' it is. (primary goal)
2. **Clustering**: helping a Cloud Response responder find a similar Sauron (secondary goal)

Long term nice-to-have:

3. **Entity-extraction**: extract entities for enrichment
4. **Ranking**: figuring out if a Sauron would be wsm-worthy
5. **Summarization**: writing a summary of the issue

**Classification**

Classification would be used to try to derive from Sauron Summary, Worklog and Associated tickets a series of mapping.

The first proposed mapping is that of CWE:
Mapping to a type of vulnerability within NIST CWE framework. (example: Serialization issue, vs XSS issue, vs excessive logging). While we may not use all aspects of CWE, this will provide a common terminology of reference, and the major benefit of open-source training datasets available.

After that mapping is complete, and based on the review of saurons and result to date, we could reuse the method and expand it with internal mapping. Mapping to one or more internal labels corresponding to meaningful entities in an Amazon context (examples: Dev-Desktop, FAS token, Route53Domain, Polaris framework, EC2 instance). This will help identify patterns of issues that apply to more than one team, but also help suggest resources, services to engage, or tools that can be used to help contain and prevent recurrence. It will also assist ORD in identifying areas where enrichment can be provided and their relative frequency. The source of these mappings could be: patterns identified by Agora team, Woz/WSM labels, manually created labels.

1. Optionally (long term) - map response stage (detection, analysis, containment, eradication, recovery, post-incident) based on NIST SP800-61 terminology

This classification will initially need a part of supervised learning (where our engineers write routines that search Saurons and manually tag occurrences with the mapping).

The goal of the classification effort is to automatically add tags to Saurons. Based on that tagging, separate (different stack, asynchronous event-driven actions) can perform actions.

**Clustering:**

The goal is to help CloudSec engineers find similar Saurons. While Clustering is typically unsupervised, the complexity in this operation will be to implement pre-processing steps to weigh elements of the text differently (vectorization) and iterate until we evaluate a model to be good enough. We may have to perform clustering based on sets of partially classified Saurons first (example: clustering of Saurons associated with permission issues).

**Entity - extraction:**

While the extraction of entities is not a primary goal of this effort, as we mechanize classification, we propose to structure entities in a list of approved types, that would be a valuable support for enrichments. In turn, this may help other teams (Agora) or lookup tools (Transduction, Polymer) prioritize features and provide consolidated views or precomputed enrichments.

**Ranking:**

While ranking is not a primary goal of this effort, while analysing WSM Saurons, we may be able to derive a set of dimensions that make a Sauron particularly valuable, based on the type of issue, the stage in response, or extracted entities (ex: authorization issue in production where at least one external customer account is identified).

**Summarization:** After our pre-processing and initial classification, we can propose a summarization of the issue using the datasets built in phase 1

### Q11. Why work with CWE?

While there are type of issues specific to an AWS context (such as a messaging approval request), we wanted to work with an approach that would cover a large range of IT Security issue types. As Cloud Response is the default route for security issues, we have to remain open to a broad range of threats/weaknesses in Sauron, not just, for instance, web application security issues. CWE is a standard with 933 known threats. It is likely too specific, but after a first mapping, we may chose to reduce or iterate. We prefer to face this issue rather than introduce biases with insufficiently broad mapping.

CWE has a few benefits: there is a public dataset of 145000 entries that map it to CVE that we believe can be used for training. It is also used internally (SDO side) in vulnerability source. Last, there are public databases and python connector that can facilitate the analysis. In short, it should give this project a head start compared to starting from scratch.

If you can think of a better classification system that would help get started fast, please let us know.

### Q12. How is this different from Agora initiatives?

To our knowledge, to date Agora (notably via Insights) focuses on entity extraction and ranking. These are great methods to identify outliers, namely saurons that may need more attention than what a first glance would yield. This is helpful as, with volume, time to focus on what initially appears as low-risk is scarce. Outlier identification helps to counterbalance that and identify 'hidden risk'.

Based on our review of their goal, the Agora / Analytics team do not have 2023 goals to implement classification applications in Sauron. The goal of our proposition to build a classification is to identify the most frequent types of issues within Cloud Response issues to start automating response actions for them - to give back time without growing headcount linearly. With the classification, Cloud Response leaders know what training is most needed. They can broker conversations with teams that should own controls for common flaws.

With the classification, ORD has an unbiased view of the most frequent issue encountered - we can use that to better prioritize our tooling investment. With the classification, we know what process improvement should be prioritized based on frequency of expected usage. We also believe that the classification has a more direct alignment with the goal of 'giving back time' to Cloud Security Responder and helping them drive a very large pool of issues consistently.

Therefore our view is that the proposed classification complements the current efforts from Agora to accomplish entity extraction / outlier identification. It could be implemented by the same team in addition to their current roadmap, or another team.

### Q13. Should this be separate from Agora? Are there opportunities for tech/knowledge reuse?

We should explore, where possible, where existing efforts from Agora insights can be used to accomplish this effort.

from a tech perspective:

- At minimum, considering tickets and associated Saurons are the source of text for this classification effort, we should investigate whether text-retrieval and text pre-processing implementations can be reused.
- The analytics team also has access to Data Scientists whose knowledge on best-suited algorithms to accomplish our idea far outweighs the one of our current engineers. As such, another collaboration suggested is to consult with them and get their guidance - recommendation.
- There may be options to partially or fully reuse some data pipelines, provided the Agora team is interested in this idea. In any case, operational lesson learnt on doing ML around Sauron using AWS services and internal tools are worth sharing with ORD if ORD builds a separate analysis engine.

From an impact perspective:

- extracted entities from Agora may influence the text pre-processing of issues, and at minima, should be reviewed.
- similarly, CWE mapping should influence an associated risk level as part of a feedback loop.

### Q14. Who will be building this? Who should be?

At this time the team to support this project is not assembled. We propose that 2-3 engineers in ORD work on this project on a part time basis, with support (consultations) from Analytics team. While some engineers in ORD have expressed an interest, so far all of them have existing commitments that are currently taking precedence in the short term (<6months.)

Security Engineers in ORD have a good mix of knowledge of CloudSec and automation. Organizational alignment, a strong goal to give back time to cloudsec, and a vested interest in getting this classification right are strong reasons in favor of investing in this idea within ORD. As of January 2022, this idea is going to be added as a proposed goal for ORD future OP1.

Reasons to build it elsewhere, such as within Analytics team, include: dedicated Data Scientists, preexisting efforts around ML in Sauron. For this reason, this document will be reviewed by leadership from the Analytics team.

Ideally this would take at minima the form of a collaboration around the same technical stack, provided goals align.

### Q15. Others have tried ML around Sauron data before, what will we do differently?

First, we are reaching out to Amazonians involved in past attempts to get some of these learnings directly. We identified shallyi@, rpt@, aahackwo@ for early discussions on past initiatives and learning, and will continue these exchanges throughout the project. We will also exchange with the ICC ML group and Machine learning University members for consultation on how to approach this project.

Second, with our close proximity to AWS Cloud Response, ORD engineers have a deep knowledge of where to gain insights to weigh words differently in pre-processing of the text content. For instance, we are familiar with the various stage a Sauron summary finds itself in. We understand that text-based analysis is difficult, but also that a Sauron will be more clinical after our engineers have taken a look at it and reworded some of the initial understanding from the reporter. From this understanding, we can derive pre-processing steps. As an example, we can assign different weights to sections of a WSM Sauron and train our programs on WSM dataset to identify elements of language for the most important Saurons. Similarly, we can prioritize content of summary after a full cycle around the oncall view, as opposed to trying to build clustering from purely incoming tickets. Similarly, we can attend the 'wonky' ticket, Woz or Staypuft series of meeting to see what elements of text should have the most weight or, opposite, should have their importance reduced in text pre-processing.

ORD and Analytics engineers are in a unique positions where we have access to Sauron and the knowledge to operate classification and actions at scale: we know how to script to programmatically enrich with tags based on presence of words in the description. We also know how (Epoxy/Transduction) to programmatically trigger actions such as cutting a ticket, adding permissions, creating an action item etc. This can help provide 'rapid return on investment' from the early phases of supervised learning/manual classification.

### Q16. What are our dependencies?

- SecDevOps team to allow for a suggested action items view.
  - note: If the roadmap does not allow it by the time suggested actions are available, we can add them as SecOps tasks or Worklog entries in the interim. (at the cost of a less efficient Cloud Response-engineer experience)
- SecDevOps team to allow for a 'similar Saurons' view.
- Cloud Response team to provide an impactful set of actions to automate after relevant tag is added to a sauron.

### Q17. What are inputs that we should consider when training algorithms? Should we train on Tickets? Saurons?

We should consider training our algorithms on Sauron attributes such as:
worklog, summaries, title, tags, categories and Action items content.

For tickets associated with Saurons, we should add to the dataset ticket summaries, assigned resolver groups, ticket severity, title, worklogs, and correspondence entries.

Where possible, we should consider relevant entities from Agora.

### Q18. What are interesting dimensions we should map within Sauron that may not need machine learning:

**Service-mapping:** Explicit mapping to one or more l8-based organization owning the asset where the issue is present. Indirect mapping to an AWS external service (as defined by one of the 240 entry in sdk list-services()) where possible.

The mapping of service team could be used as a dimension to suggest relevant point of contacts (affinity engineers, principals etc), or suggest specific runbooks/procedures. While service team mapping could be done by ML, a simple approach would be to programmatically compute most likely L8 based on tickets related to sauron and resolver groups assigned an open ticket.

### Q19. How are we accounting for mutating Saurons (Saurons still seeing frequent updates) or the garbage-in/garbage out problem?

Brand new and mutating Saurons pose the greatest problem when it comes to performing analysis. This is because the Sauron either doesn't have enough information to make a reliable decision or the Sauron is changing so much that the information available at the start isn't valid enough to make a decision. To account for this, we propose to train on Saurons that have been active for some period of time (our initial assumption is 48h-old saurons would be a good cut-off).

To be clear, we want to use this cutoff to train the algorithm in phase 0. After that, our classification algorithm should aim at kicking when we receive an incoming issue.

### Q20. How do we measure success?

At the end of phase 1, Cloud Response has an algorithm capable of mapping a CWE for 80% of the saurons on the oncall view.

In turn, that classification triggers the suggestion of Sauron Action items and typical questions.

### Q21. So, is this project automatically creating Action items, correspondence entries etc?

No, this project adds tags to sauron. in turn, other existing programs can use these tags as trigger to do enrichments, lookups, or actions. See below the high-level representation. (Diagram)

![Architecture diagram - STACK classification and Transduction/EpoxyEngage actions based on tagging](images/sauron-text-analysis-for-classification-and-knowledge-stack-p9.png)

### Q22. Is this just for Cloud Response?

We believe starting with Cloud Response provides the maximum chance of return on investment, in terms of time-saved by this project. Indeed, Cloud Response works on a broad class of issues (being the default route when more repeatable issue patterns are not directed to specialized team), and therefore assistance in automatically classifying the data would yield more gains there.

Within SecOps, a team such as Corp Response that focuses on more traditional enterprise security issues (Malware, phishing) would benefit more from entity-extraction associated with artifacts (IP, processes, executables attributes such as hash or dependencies), as opposed to classification based on CWE.

There is no reason that this method could not be applied to other teams, but we believe Cloud Response is a good initial candidate that can provide high return-on-investment.

## Appendix

**Internal resources:**

ICC ML - notably known for the "Similar COE" tool.

AWS Resources: Comprehend docs: 1. document classification, custom classifier

aws ml resources

**Related projects**

Agora Insights PRFAQ

[DRAFT] Agora 2023 Goals - ORD Review

**State of the art Research:**

- https://www.kaggle.com/datasets/krooz0/cve-and-cwe-mapping-dataset - CWE Dataset mapped to 150k CVE descriptions, the base training dataset for our proposed mapping.
- https://paperswithcode.com/paper/automatic-mapping-of-unstructured-cyber - CVE to MITRE ATT&CK framework.
- https://www.mdpi.com/1424-8220/22/15/5726
- https://ieeexplore.ieee.org/document/9513723

**Software resources:**

CWE database python connector

**Detailed milestones:** Proposed early milestones for Stack.
