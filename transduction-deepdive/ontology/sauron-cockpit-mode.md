> **⚠️ NOTE:** This document references Amazon internal URLs (w.amazon.com, code.amazon.com, sauron.security.aws.dev, etc.) and local file paths that are NOT reachable outside the Amazon corporate network. These links are preserved for reference only and cannot be accessed from this sandbox environment.

# Sauron 'Cockpit' Mode: A summary with less free text to support automated actions

## Problem Statement

### Context

Since 2010 Security issues have been describe within Sauron using free-text form.

The primary goal of writing a Sauron are as follows:

- writing down Cloud Response 'current understanding' of the security issue at play, namely how well we understand where the issue applies, what can be done with it under which conditions (impact), its root cause
- describing actions performed to date by Cloud Response (these updates tend to be on worklog & activity)
- documenting the teams engaged to date as well as their current posture (are they affected by this issue)
- documenting next actions recommended for future responders
- documenting actions assigned to non-security teams using Sauron Action items (2017 onwards).

As an attempt to capture systematic input, there are 13 questions prepopulated in the summary. These 13 questions help capture different dimensions of the security issue Cloud Response leaders want to systematically document.

This attempt at consistent understanding of an issue falls short: the free text form answers do not help with consistency (see appendix). Due to data quality issues, it is also comparatively harder to trigger actions (such as templated action items, correspondence etc).

We propose to move towards a model where we capture the same dimensions as Sauron attributes.

This step will help consistently document Security Issues in the expected dimensions, allow triggering automated actions, reduce rampup time for engineers new to an issue, increase efficiency compared to current summary writeups, and, long term, will gradually build datasets that can facilitate future initiatives that will use ML technology or programmatic access to pre-populate some of these dimensions without the need for manual input by engineers.

### In one picture, what could it look like?

I took an example of a real issue and how we represent it today, vs how we could represent the same content.

**Before:**
This is how we capture an XSS issue in SIM, internally reported, where SecOps has already engaged the SWIM team and not yet revalidated the issue nor got a fix plan.

![Current Sauron summary view - Before (free text form with 13 questions)](images/sauron-cockpit-mode-a-summary-with-less-free-text-to-support-automated-actions-p2.png)

**After** We propose to represent it in the following ways: (note: this is a Mockup but would look like the Sauron Attributes page)

![Proposed new Sauron attributes mockup - After (structured form fields)](images/sauron-cockpit-mode-a-summary-with-less-free-text-to-support-automated-actions-p3.png)

More details about these fields and how they can be partially automated below:

The proposition above does not require an engineer to set all values manually themselves, in fact, over time, using predefined fields with approved values will allow teams support Cloud Response to develop programs that pre-populate these attributes.

| | A | B | C | D | E |
|---|---|---|---|---|---|
| | Dimension | Field type | Prepopulated values | Ways to automate it short term | Ways to automate it long term |
| 1 | Type of Security issue | Search box with dropdown | All CWE values (934 types) | None | |
| 2 | Teams engaged to date | Text automatically written by automation using the 'involved services' existing field | existing 'involved services' value | See dedicated proposition: Efficiency increase - Auto-populating involved Services for Cloud Response | Search within all ticket correspondence |
| 3 | Source of Report | Search box with dropdown and fixed options covering Bug bounty, Support escalation etc | | Automatically set based on requester of ticket and/or ticket template | |
| 4 | Ease of discovery | Search box with dropdown and fixed options covering network posture, need to access source code, etc. | | None | Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 5 | Evidence of active exploitation | Boolean | | FALSE | Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 6 | External awareness of issue | Boolean | | FALSE | Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 7 | Log dive started | Boolean | | FALSE | triggered when a quarry pull is associated with a ticket associated with this sauron |
| 8 | Log dive complete | Boolean | | FALSE | Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 9 | Product impacted | Free text form + lookup of past values. Also qualifier with fixed values (internal tool, external AWS product) | | None | |
| 10 | Numbers of impacted customer | int | | None | |
| 11 | Categories | Search box with dropdown | existing 'categories' | | |
| 12 | Communications | Text automatically written by automation | | None | Search Pace and automatically populate. Add a lookup for slack channels |
| 13 | Security Impact | Text input | | None | use LLM to write an impact statement based on other fields (Issue type, ease of discovery etc) and patterns of tickets with same classification |
| 14 | Root cause | Text input | | None | CR for code fix automatically extracted from tickets. Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 15 | Issue introduced | date picker | | None | Could be sent as a question to teams we ticket using a webform. See Quasimodo |
| 16 | Executive Summary | Text Input | | None | N/A, this is reserved for formal writeup to executives for the issues that warrant it |
| 17 | Risk Score | int/progress bar | | None | Automatically calculated based on dimensions above |
| 18 | Maturity Score (how well we understand the issue) | int/progress bar | | None | Automatically calculated based on dimensions above |
| 19 | Actions taken by SecOps | Text automatically generated based on SecOps tasks | | | |

## FAQ

### Q1. What are the goals of this initiative? Why would we do this?

While free text this is the preferred form to provide executive updates, currently this constitutes a limitation.

As of 2023 Q3, the AWS Cloud Response team alone creates 30 new sev2 Sauron daily. To deal with such volume, and the anticipated 30% volume increase year on year, Cloud Response engineers would ideally

- spend less time writing a Sauron summary (current estimate: 30mins)
  - where possible, programmatically extract relevant values and automatically set them
- have easy UI elements to classify saurons in multiple dimensions, where the answers would be written in a consistent manner. (see below)
- automatically start templated actions based on dimensions against which a Sauron is classified
  - Action items to non-Security teams
  - SecOps Tasks (reducing need to write worklog/oncall activity)
- establish 'relationships' with similar Saurons, based on type of issue, service involved, source of discovery, etc.
- Help prioritize reviews without engineers or leaders having to 'rampup' and read the entire Sauron / associated tickets. This can be accomplished by establishing scores:
  - have a score that measures how much we currently know about a Sauron, to help prioritize it differently. Automatically approve a drop if a certain score is met.
  - have a score of 'risk level' to help propose a sauron for WSM or other forms of executive review, or help signal a need to review by senior staff.
  - automatically monitor updates in Tickets or P&C associated to the Sauron and signal to oncall engineers.

### Q2. What are some additional anticipated benefits of this approach? (not direct goals)

- more accurate summaries that are programmatically built from the dimensions captured.
- Leads or senior staff can have reports on the 'worse issues' without having to resort to reading all issues
- over time, 'suggest' the classification to engineers based on automated analysis of incoming tickets and previous Saurons
- After adoption, we can train machine learning models based on the extracted dimensions. For instance, once we have 100 issues classified as 'XSS' in the 'Issue Type' dimension, we can train LLM on their inbound ticket to 'suggest' this Type of issue to a Cloud Responder. In turn, this can help with consistency in documentation, but also rapidly get an assessment of the issue. In addition, over time, we can train a model to suggest teams to engage based on the dimensions of 'issue type', suggest action items, etc. Keep in mind that LLM typically need 100-1000 inputs (In this case, Saurons with associated tickets) to become reasonably good at setting a particular field.
- we can select issues for WSM or formal review based on highest risk

### Q3. Is this another tool?

No. This proposition is seen as an iteration of the "Sauron Attributes" page. Example for this sauron:

The current attribute pages already has some limited attributes. The vision is to expand with dimensions more useful to represent the things that Cloud Response needs when documenting Security issues.

![Current Sauron Attributes page with standard attributes, characteristics, tags, and dates](images/sauron-cockpit-mode-a-summary-with-less-free-text-to-support-automated-actions-p8.png)

### What are the dimensions we must capture within a Sauron?

A set of proposed dimensions based on how Cloud Response currently captures issues is proposed in this doc. This can be expanded/changed: the vision is that the *Business* side would own them. Namely: Sauron Tenants would define their own characteristics and maintain them over time. Specifically, each Sauron Tenant would supply (likely via Team configuration), a set of:

| | A | B | C |
|---|---|---|---|
| 1 | Dimension | Field type | Prepopulated values |

applicable for their Sauron Tenant.

For Cloud Response, Tech Leads, Senior Engineers and Site leads would own iterating on these dimensions and allowed values over time.

### Q4. Are we going to prevent writing an executive summary? What about the WSM?

If we move to a form-based summary we can programmatically generate a summary for most issues, and only write summaries in free text form for issues above a certain score, or upon request by leaders, such as when selected for WSM.

### Q5. How much time would we save by using this approach vs current?

See appendix

### Q6. What about oncall activity? can we automate that as well using a similar approach?

Yes, we can automate parts of oncall activity/worklog writeup. see other future doc, this is focusing on the summary.

### Q7. Was this presented to Cloud Response leaders/built with their feedback?

To date, this has been presented to: tdw@, shkadati@, kirkpaul@, bairlo@, enlinnev@, azjason@, bsf@.

Quoting some feedback.

"I absolutely love this. As a whole, conceptually, I love implementation and from an engineering perspective, this makes it much easier to grab data fields and leave short form responses. Narratives tend to get messy, so keeping it svelt definitely is better imho." - kirkpaul@, 2023/09/06

"This is the future and i want it" - bsf@, 2023/09/12

### Engineering questions collected by reviewers:

### Q8: Want more info about the risk and maturity score. What does it mean? How do we help it mean something and be consistent?

'Risk Scoring is exactly where I think we should head… it gives us an approximate output of "how bad it is" and turns it into a machine understandable figure that we can iterate on.' kirkpaul@, 2023/09/07

The intent of the risk score is to answer 'how bad is this issue'. For instance, an RCE with evidence of exploitation should rank higher than an information disclosure risk which requires source code access and CORP connectivity.

The intent of the maturity score (we can name it better, that name is bad) is to answer how much do we know about this issue. There may be a 4-shift old issue we know little about as we are pending engagement from a team, or something we understand very well within an hour. I'd anticipate that we calculate that maturity field by programmatically checking all the things associated with the sauron. (are they populated, do we have action items, etc.)

The reason we included these scores in the document is to demonstrate that IF we have structured data, Team leaders can own prioritization in ways they couldn't do before. It can help with bar-raising as well: a team can focus their most advanced engineers on the worst issues, or delegates log dives to an engineer that expressed an interest in it. Perhaps a Sauron team doesn't need 2PR on the lowest-impact+well understood issues. A whole world opens leaders, to have mechanical scrutiny.

How you build these scores is *Externally defined from Sauron*. They will be terrible at first, and we will iterate until it's useful.

For this reason, I propose that the *sauron tool* exposes an API to set a Score, but that score not to be defined within Sauron. This, to allow for rapid iterations around it using API and scheduled jobs/event driven automation

### Q9: what's in Sauron? What's outside of Sauron?

The configuration of the dimensions to represent a Security Issue are within Sauron, recorded as Team configuration attributes.

The setting of the score(s) for a sauron issue is exposed via API, but the business logic is outside of sauron.

Modifying the attributes with the dimensions and pre-populated values is done directly using the Sauron Attributes page

### Q10: How is the backend data stored for the various fields, How would we add things that are missing/make sure we aren't duplicating

The data is stored in Sauron Attributes, and the list of allowed values is recorded in the Sauron Team configuration

This allows iterations over time without the need for new development. It also allows for UI elements that facilitate data entry (drop down lists, pre-populated options as we type etc)

### Q11: Where should a SecEng get state on an issue? Where should a SecEng write state for an issue? Will this data be sufficient for leadership?

The vision is that SecEng will use the Sauron attributes to see where we are at for an issue, and use it as the primary place where to write state. This, as opposed to the current method where: Summaries are not kept up to date (see Appendix analysis), requiring engineers to read Summaries, attributes, action items, and each ticket.

The dimensions should be designed to capture enough information for Leadership to be satisfied and offer an opportunity to systematically incorporate their comments.

### Q12: Why not automatically extract the values using ML instead of asking engineers to select values?

"It would be neat if we could use the upcoming Amazon generative AI to read the sauron summary and extract values instead of a bunch of regex's that would need to be constantly updated" - azjason, 2023/09/15

The answer is we want to go there.

We have identified use cases where extraction of relevant values (ECD for fixes, root cause, impact), summarization or classification could be facilitated using machine learning, be it using Large-Language Models or more 'traditional' specialized ML algorithms.

These models do need a training dataset: namely a set of structured data designed to train them on answering a specific question. Even using Large Language Models, to 'classify' whether an issue is of issue type 'XSS' vs not, a team would need to fine tune an algorithm with 100-1000 examples of the sauron summary or tickets that are positively classified as XSS, and the ones that are not. (100 is considered a 'small' dataset). After that initial tuning, the team would have to adjust it to ensure accuracy is above a certain threshold.

For instance, the SMGS algorithm built by Security Insights Data Scientists to identify cases of 'crosswires' currently has an F1 score of 0.83 up from 0.5 6 weeks ago, and had to be adjusted and fine tuned on 70+ Saurons to reach that point. While we are aware of Few Shot Learning and expect progress in this field, having a structured dataset would *help adopt and expedite delivery* of useful ML (or even simpler pattern matching) algorithms.

Another aspect is to consider is the time to develop classification algorithms: for each dimension, the allowed values would need an algorithm tuned to detect them. Taking the example of 'type of issue' dimension, detecting if an issue is an 'authorization bypass' vs 'excessive logging' would need 2 distinct algorithms fine-tuning. As a data point, as of Q4 2023, the time to fine-tune an algorithm for one allowed-value for one dimension is 4-6weeks.

### Q13. is there a Press Release for this?

This didn't start with a PRFAQ as we felt that using 2 pictures, we could paint the idea faster/more clearly. Yet, here is a PR format below for those who prefer:

## Press Release

Arlington, 12/20/2023

AWS engineers can use a new set of Sauron Attributes to describe Security Issues 30% faster, and unlock more automation.

With the new attributes in Sauron, Security engineers can consistently document security issues in key dimensions, such as type of security issue, prerequisites to leverage it, and what teams have been engaged.

Security Leaders have access to regular reporting on the overall trends in Sauron in each of the captured dimensions, be it about the mechanisms that more frequently discover security issues, the services where they are most common, etc. They can define custom scoring systems to help prioritize the review of security issues, or load-balance between the available pool of engineers according to their own criteria.

Security leaders can modify the dimensions with which they document security issues in a self-service fashion in team configuration, allowing Sauron to evolve with their business needs and processes.

Senior leaders inspecting the handling of security issues have a clear picture of actions taken and teams engaged to date without needing to dive into the associated tickets.

Supporting teams building automation can use any combination of the attributes value as trigger for templated actions, but also have a better grasp on patterns of issues that recur and are worth automating first. Teams using Machine Learning approach to extract information directly from tickets have the training dataset they need to train or fine tune algorithms for each dimensions.

Ben Fenstein, Senior Manager in Security response says "this is the future, this is what I needed to mechanize and operate at our scale". Aurelien Wailly, Senior Manager in Security Automation says: 'Representing issues mechanically allows us to not only react to new requirements, but be a force of proposition for our customers proposing solutions to recurring patterns. We understand our customer business better, and increased their efficiency: win-win.'

## Appendix A - Data Analysis

### How much time would be saved by moving to this approach?

The proposed method would take an estimate of 20" per lookup field, 5" per checkbox, 30" per datepicker and 2min per free form text field. In the wireframe above, the data would be filled in 7'40" using these estimates. (assuming the fields marked as 'short term automation' are implemented).

There is an opportunity to save 20 mins for every oncall issue using this method.

As a datapoint, saving 10mins per issue on oncall would save an estimate 115h/month for Cloud Response.

Since 2023/01/01, Cloud response has spent 2807 engineer-hours to write summaries, and despite it, is facing quality/consistency challenges described below.

### Given the existing 13 templated questions, how well are they followed today?

Very Poorly. In the table below you can see the amount of 'low quality writeup' for each of the 13 questions in the summary.

https://w.amazon.com/bin/view/AWS_IT_Security/Operations/CloudSec/Metrics/Summary_Analysis/

![Data analysis tables showing quality metrics for each of the 13 summary questions](images/sauron-cockpit-mode-a-summary-with-less-free-text-to-support-automated-actions-p12.png)

### How long does it take to update a summary across Sauron Lifetime today?

based on asking Sauron users, a minimum of 30mins.

The current method to update a Sauron is estimated at 27mins, split into an estimate 15mins for first writeup, and 3mins for any subsequent edit.

### How frequently are Sauron Summary Updated today?

An average of 5 times for every Sauron, measured across the last 6 months of Sauron (6238 distinct saurons), determined by DataWareHouse Query.

### How frequently are Sauron Summary updated after the first 2 shifts?

\<Pending\>

## Appendix B: related propositions

[DOC 1]: Quasimodo ← offloading the setting of attributes using webforms answered by Service teams

[DOC2] Sauron Features (UI) Proposition ← proposed UI elements

[DOC3] Efficiency increase - Auto-populating involved Services for Cloud Response ← mechanically setting part of the summary to standard attributes
