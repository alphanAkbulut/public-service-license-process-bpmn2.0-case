# Modeling Decisions

## Scope

The original map follows application tasks in the software. A site visit may involve multiple checks behind one task. A paper handover may have no dedicated task. Stage C explicitly adds a manual activity alongside software tasks in the reconstruction.

## Abstraction level

The arrows represent control flow. They do not establish how the database stored a decision, whether an earlier approval remained valid or what happened between two interactions with the software.

## Gateways

Exclusive gateways represent decisions with one selected outcome, such as zoning approved or rejected, or whether an e-mail address is registered. Parallel gateways represent independent reviews that can proceed concurrently and must be reconciled before the process advances.

## Rework

Correction is modeled as an explicit loop. This keeps the normal path readable and shows where reassessment occurs.

## End states

Issued and cancelled are separate end states. They are not treated as interchangeable versions of completion.

Applicant withdrawal is not an end state of the process. If a business closes before its licence is finalised, an authorised user terminates the case in the system. This is a permission-based action available at any point, so it is not drawn in the flow.

## Assumptions

- The application is registered after a document and debt check; there is no rejection at intake.
- Fire, address and zoning reviews run in parallel.
- Inspection may lead to a 15-day correction period and a second inspection.
- Executive approval (deputy mayor, then mayor) follows the commission and fee collection.

These assumptions summarize the main process logic shown in the portfolio overview. The detailed model contains the activity-level rules used during analysis and implementation.

## Counting responsibilities

The original account groups responsibilities into 11 roles. The generated matrix contains 16 performer rows, including an automated service, separate rapporteur labels and the municipal police added in Stage C. No one-to-one crosswalk survives. Use the matrix to locate tasks, not to count individual staff or infer decision authority.
