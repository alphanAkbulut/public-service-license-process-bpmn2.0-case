# From field observations to software rules

I defined the rules with responsibility for the full analysis and worked with developers on the implementation. These examples describe behavior reconstructed from the original map. They are useful checks for anyone reading the model today.

| Decision | Expected behavior | Source |
|---|---|---|
| A chief returns a draft | The rapporteur in that branch revises the report. The other branch continues independently. | O15–O16, O19–O20 |
| The zoning director rejects one opinion | The corresponding chief reviews it again. The other opinion keeps its progress. | O16–O17, O20–O21 |
| The deputy mayor rejects the combined submission | Both opinions return to director review. The chiefs do not start again at intake. | O17, O21, O22 |
| A first inspection finds deficiencies | The workflow waits for the correction period and routes the case to a second inspection. | Stage 3, original timer |
| A decision is resubmitted at executive level | The file returns to the appropriate approval level. A final cancellation follows a separate path. | O35–O40 |

[Trace each activity](v2-traceability.md) · [Open the zoning review](../diagrams/v2/02a-zoning-opinions.svg)

## Evidence boundaries

The original workflow was implemented. These examples are retrospective descriptions. No production logs or original acceptance tests accompany the surviving image.

I recalled automated updates and the printed document issued to applicants. The reconstructed model explicitly adds the deficiency notice, commission rejection path and closure work order. The [addition register](v2-traceability.md#elements-added-not-in-the-source-diagram) identifies those elements separately.
