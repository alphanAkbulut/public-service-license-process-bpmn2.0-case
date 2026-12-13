# How five steps became 42

I was the business analyst responsible for translating a district municipality’s business licensing process into software. My first outline showed five steps. To understand what each step involved, I spent days with staff in the directorates that handled the applications.

At the counter, staff checked documents and recorded the application. Elsewhere, an inspector visited the premises. A fire report was required for some businesses. Each person could explain their part in detail. I had to follow the file across those desks to see which decisions depended on one another.

## What a rejection meant

Two teams reviewed the same application in parallel. One dealt with building inspection, the other with mapping. A chief could send a report back to its author. The zoning director could return one opinion to the corresponding chief. Once the two opinions reached the deputy mayor together, a rejection sent both back for director review.

That distinction determined who received work next. Restarting both reviews after a local correction would have repeated work on an opinion that had already passed. Returning only one opinion after a joint rejection would have skipped a required review.

[Inspect the two return paths](../diagrams/v2/02a-zoning-opinions.svg) · [See source activities O14–O22](../docs/v2-traceability.md)

## What we implemented

I defined the routing rules and worked with the developers to implement the workflow. Applicants received updates by SMS and a printed document while the license was being finalized. The original map captures only part of that communication. The [implementation notes](../docs/implementation-notes.md) distinguish recorded steps from field recollections.

## What the surviving image left out

In 2026 I used AI to reconstruct the workflow from the surviving image. One cancellation path appeared to finish with a notification. I remembered what happened next. The municipal police received a work order, sealed the premises on site and recorded the outcome. I included that sequence in [Stage C](../diagrams/v2/07-cancellation-and-closure.svg) and marked it in red so readers can distinguish it from the original record.

The [regulatory comparison](../docs/legal-basis.md) is a separate, later review. It cannot establish compliance for individual applications processed at the time.
