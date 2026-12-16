# Workflow automation before AI: a 2015 case study

*[Türkçe](workflow-automation-before-ai.tr.md)*

## The job

Workflow automation is on every company's agenda now, mostly because of AI. In 2015 I built one without AI, n8n or any of today's tools: a district municipality in Istanbul was moving its business licensing into software, and my job was to work out how a license was really issued so the software could run it. I did the analysis on my own and ended up with a BPMN 2.0 model of 42 steps across 11 roles and several directorates, drawn in a BPMN modeler inside Spring Tool Suite.

The license in question is the workplace opening and operating license (*İşyeri Açma ve Çalışma Ruhsatı*). Almost every shop, café or small business in Turkey needs one from its municipality. This process covered *sanitary establishments*: low-risk premises such as shops, cafés and restaurants without alcohol service. In Istanbul, the district municipality issues these.

This page is the longer version of a short post. It covers how the model ran, how the analysis was done, the difference between the software process and the business process behind it, the process stage by stage, what has changed in the law since then, what this kind of automation can't do, and what happened when I rebuilt the model with AI this year.

## A model that ran

This model ran the process. It was imported into the system, and staff could see on the diagram itself where each file stood. That was possible because BPMN 2.0, published in 2011, was designed for exactly this: the same diagram people read can also be run by software.

Every decision point carried a condition, such as whether the zoning check had passed or whether an e-mail address was on file, and that condition decided which way a file went next. Developers wrote code only where a condition needed more than a simple rule. Everything else was the model.

In day-to-day work, this meant the system moved each file to the next desk on its own, started legal deadlines without anyone counting days, and notified the right people at each step. And because every step left a record, it became far easier to report on the process and see where files were slowing down.

## How the analysis was done

I learned the process at the desks where the work was done. My first draft had five steps. It was far from the real process, and the only way to see how far was to watch the work being done.

So I went from directorate to directorate, spending days alongside the people doing the work: the clerk at the counter, the staff who surveyed premises, the chiefs who reviewed zoning files, the directors who signed. Each visit added steps that had never come up in meetings, mostly routine work and exceptions people handle without thinking about them. The map went from five steps to ten, then twenty, thirty, and finally more than forty.

A few remote meetings can seem enough to model a process like this. Here they weren't. People rarely describe what they do every day, and the right questions usually came from watching first. Being there also showed where files got stuck: the bottlenecks the automation had to remove, for the business owner waiting on a license and for the staff passing files between desks. A further reason to be there was language: staff talk in their own working terms, and part of the job was translating those terms into something both they and the developers could read.

Once the map held, I defined the rules and constraints the software had to follow, such as who may act at each step, what moves a file forward, and when a deadline starts, and worked with the development team to take the process into the software.

## The software process and the business process

What the software saw was only part of the work. The software workflow sat on top of a business process run by people, from different directorates and units, each with their own job: the clerk at the counter, the inspector who visits the shop in person, the fire department unit that issues its report, and the municipal police who seal the door if it comes to that. Much of that business never appears in the software: site visits, papers handed over and collected, notices given in person.

Turning a business process like this into a software workflow is a skill of its own. You have to understand the parts the system will never see, then decide what it needs to know about them. I learned most of it by spending days alongside the staff in each department, watching the whole process as it happened.

The goal was twofold: make the license easier for the business owner applying for it, and make the whole process manageable for the municipality by tracking and automating dozens of interdependent bureaucratic steps. The regulation says what has to happen. How it actually happens is worked out by people in the field, and the software has to fit both.

One step shows all three. When an inspection finds something missing:

| Layer | What it says or does |
| --- | --- |
| Regulation | The business gets 15 days, once, to fix it. If it doesn't, the license is revoked and the premises are closed (Article 13). |
| Field | An inspector visits the premises and notes what is missing. After 15 days someone goes back. |
| Software | The owner gets an SMS or e-mail automatically. When the 15 days are up, the second inspection shows up in the team's queue. |

Across the whole process, this is what the system recorded and what happened around it:

| In the system | In the field |
| --- | --- |
| Application registered | The owner comes to the municipality and hands in paper documents |
| Forms issued | Printed sample forms are handed over |
| Application in progress | The owner receives a printed document while the license is being finalized |
| Notification sent | An SMS reaches the owner |
| Inspection completed | An inspector visits the premises in person |
| Premises closed | Municipal police seal the door, then record it in the system |

This is also why you can't hand an AI the regulation and ask it to draw the process. The regulation is one layer of three.

## The process, stage by stage

The 42 steps fall into six stages. Every task the system took on in a stage is a task no one had to track by hand. The rebuilt model has an overview and one diagram per stage: 142 elements across 9 diagrams. Every original step is still there, and everything added is marked in red. See the [overview diagram](../diagrams/v2/00-overview.svg) and [all stage diagrams](../diagrams/v2/).

1. **Registration and site survey.** The application is registered, documents and outstanding debts are checked, and the declaration form is taken. *The system starts the site survey at the same time, so neither unit waits for the other.*
2. **Technical opinions.** A fire report where needed, an address check and a zoning review. *All three run in parallel, and the system holds the file until every one is complete.*
3. **Site inspection.** If zoning was rejected, the application is cancelled; otherwise the premises are inspected. *If something is missing, the system counts the 15 days and opens the second inspection itself.*
4. **Commission and fee.** The licensing commission reviews the file and the fee is collected. *The system invites the owner to pay and moves the file on once the payment is recorded.*
5. **Executive approval.** The deputy mayor and the mayor approve or revoke. *The file goes to whichever desk the decision points to, and a revoked file can be resubmitted.*
6. **Licensing.** The final license is issued. *The owner is informed automatically.*

**Cancellation and closure** was added in the rebuild. Since the business is usually already open, every cancellation ends with the premises being closed: the case becomes a work order for the municipal police, who seal the door and confirm it in the system.

The original was one sheet on purpose: staff and developers needed to see the whole flow at once, on one wall. The layered version is for readers who weren't in the room.

## Ten years of legislation

The articles at the heart of this process (6, 12 and 13 of the regulation) have not changed since 2007, so the core flow would still hold today. What has changed sits around it:

| Date | Change | What it would mean for this process |
| --- | --- | --- |
| Jan 2026 | Lodging premises must present a fire report; otherwise the license is revoked and the premises closed ([source](https://www.alomaliye.com/2026/01/10/konaklama-tesislerinde-yangin-uygunlugu-itfaiye-raporu-sunulamazsa-ruhsat-iptali-ve-kapatma/amp/)) | Update the fire-report rule for that sector |
| Dec 2025 | New Article 45/A: if a compliant application gets no license within two months, the ministry can issue it ex officio ([source](https://www.alomaliye.com/2025/12/11/isyeri-acma-ve-calisma-ruhsatlarina-iliskin-yonetmelikte-degisiklik-karar-sayisi-10681/)) | A two-month clock from the application date, worth tracking in the software |
| Apr 2021 | Stricter rules for license transfers ([source](https://www.alomaliye.com/2021/04/17/isyeri-acma-ve-calisma-ruhsatlari-degisiklik-3835/)) | Transfers were outside this process |
| Jun 2020 | Proof of professional competence where a certificate exists for the trade ([source](https://www.alomaliye.com/2020/06/09/isyeri-acma-ve-calisma-ruhsatlari-2626/)) | An extra document check at registration |

The Dec 2025 change is the interesting one for software: a legal deadline that the municipality, not the applicant, has to watch. This comparison is a process analysis, not legal advice.

## What this kind of automation can't do

This approach has its limits. Every path has to be drawn in advance, so a case that fits none of them still lands on someone's desk to be handled by hand. The model reflects the law of the day it was drawn: when the regulation changes, the model has to change with it. The upside is that the change is made in the model, where everyone can see it, rather than buried in code.

It also can't fix a process nobody understands. Automating a broken or half-understood process makes it run faster, not better, which is why most of the effort went into the analysis rather than the build.

## Rebuilding it with AI

AI rebuilt this model in a few hours. Deciding what was true was still my job.

All I had was an image of the original model. I asked for two things: make it readable for someone who wasn't there, and check it against today's laws and regulations. Before it started, I set the limits: nothing from the original could be removed, every addition had to be marked in red, and no change to the process could happen without my knowing about it.

The result was genuinely useful. The stage diagrams, role lanes, a legal basis for each step and a comparison with ten years of amendments were ready within a few hours. But four of its conclusions needed correcting, and none of those corrections came from the regulation. They came from the field:

| What the AI concluded | What I knew from the field |
| --- | --- |
| The process breaks the law, because the inspection comes before the license. | Businesses opened first and applied later. This was the workflow that finalizes a license. |
| A one-month window here is a serious risk. | Those steps took a few days in practice. |
| Some paths can be merged to simplify the map. | Every path stays. Nothing removed, every addition marked in red. |
| A notification ends the step. | The notice becomes a work order for municipal police. They seal the premises and confirm it in the system. |

When I work with AI, I hand it the fast part and keep the part that has to be right.

## Why it still matters

What I built in 2015 hasn't aged. The technology for this kind of automation has been around for more than a decade; what has changed is the attention. Today, even AI agents in regulated processes tend to work inside a model like this one, because every step still has to follow explicit rules and leave an audit trail: workflow engines provide the fixed skeleton, and the agent's more flexible behaviour runs inside it ([Scott Logic](https://blog.scottlogic.com/2026/07/08/auditable-agentic-orchestration.html), [Backbase](https://www.backbase.com/blog/agentic-ai-vs-bpm-in-banking)).

The records such a system leaves behind are also what process mining works from today: reading event logs to find bottlenecks and inefficiencies ([Google Cloud](https://cloud.google.com/discover/what-is-process-mining?hl=en)).

What decides whether any of it works is still how well you understand the process behind it.

## Files

The nine diagrams are standard BPMN 2.0 files. They open in [Camunda Modeler](https://camunda.com/download/modeler/) or in the browser at [bpmn.io](https://demo.bpmn.io/), where you can follow each path yourself. The files are in [model/v2](../model/v2/), and the [original 2015 model](../diagrams/license-process-bpmn.jpg) is kept unchanged.

If you work on regulated processes, in the public sector or anywhere else, and want to compare notes, I'm at hello@alphanakbulut.com.

*Old craft. New tools. Same curiosity.*

## Sources

- [BPMN 2.0 specification, Object Management Group](https://www.omg.org/spec/BPMN/2.0)
- [On the evolution of BPMN 2.0 support in process engines, University of Bamberg](https://www.uni-bamberg.de/fileadmin/pi/Geiger2016OnTheEvolution.pdf)
- [The rise of agentic orchestration, Scott Logic](https://blog.scottlogic.com/2026/07/08/auditable-agentic-orchestration.html)
- [Agentic AI vs BPM in banking, Backbase](https://www.backbase.com/blog/agentic-ai-vs-bpm-in-banking)
- [What is process mining?, Google Cloud](https://cloud.google.com/discover/what-is-process-mining?hl=en)
- [n8n press page](https://n8n.io/press/) (founded 2019)
