# How five steps became 42 software activities

A business owner could leave the counter with a printed document. A field team could visit the premises and carry out several checks. Neither handover nor every individual check needed its own task in the municipal software.

I spent days with staff across the directorates to understand what happened around the screens. I was responsible for the analysis. I defined the rules for routing the tasks and worked with the developers to implement them. My first outline had five steps. The original software workflow grew to 42 activities and a timer.

## Reading an inspection task

The original map distinguishes starting a site inspection (O23) from the inspection task (O25). Where deficiencies are recorded, the workflow includes a timer followed by tasks for a second inspection (O26 and O27). The diagram shows where the software picks up the work again. It does not list what the team checked during a visit.

[Open the inspection workflow](../diagrams/v2/03-site-inspection.svg) · [Trace the original activities](../docs/v2-traceability.md)

## What a return arrow establishes

In the zoning review, one return path leads to a task within a single branch. Another leads back to both director review tasks. The arrows show the routing. Establishing whether a previous approval remained valid would require separate evidence of the rule governing that approval.

[Read the implementation notes](../docs/implementation-notes.md)

## What the surviving image left out

In 2026 I used AI to reconstruct the workflow from the surviving image. One cancellation path appeared to finish with a notification. I remembered what happened next. The municipal police received a work order, sealed the premises on site and recorded the outcome. I included that sequence in [Stage C](../diagrams/v2/07-cancellation-and-closure.svg) and marked it in red so readers can distinguish it from the original record.

The [regulatory comparison](../docs/legal-basis.md) is a separate, later review. It cannot establish compliance for individual applications processed at the time.
