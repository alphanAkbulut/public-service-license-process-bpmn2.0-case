# How I translated a municipal business licensing process into software

My first outline had five steps. I spent days alongside staff in each directorate of an Istanbul district municipality and mapped 42 activities. I was the sole analyst on the workflow. I defined its business rules and worked with the development team to implement them in the municipal software.

One rule illustrates why I followed applications across departments. If the zoning director returned a report, only that review went back to the chief. If the deputy mayor returned the combined submission, both opinions went back to the zoning director. The software had to route each decision to the right desk and preserve the work already completed.

[Read the case study](case-study/case-study.md) · [Follow the zoning decisions](diagrams/v2/02a-zoning-opinions.svg) · [Trace the original steps](docs/v2-traceability.md)

## The original work and the reconstruction

The original map records the software workflow for a sanitary establishment, such as a café or a shop, around 2014–2015. My surviving [original image](diagrams/license-process-bpmn.jpg) records 42 activities and one timer.

In 2026 I used AI to reconstruct the map. The build checks that each of the 43 source elements appears exactly once. The current model has six main stages, a nested zoning review and a closure stage. Four cancellation outcomes appear in the source. The commission rejection path brings the reconstructed total to five. Red markings identify additional process elements confirmed during reconstruction. The [modeling record](docs/structured-model-v2.md) distinguishes these from explanatory labels.

## Explore the workflow

![Overview of the structured model](diagrams/v2/00-overview.svg)

| Stage | Diagram | BPMN file |
| --- | --- | --- |
| Overview | [SVG](diagrams/v2/00-overview.svg) | [BPMN](model/v2/00-overview.bpmn) |
| 1 Register application and survey site | [SVG](diagrams/v2/01-register-and-survey.svg) | [BPMN](model/v2/01-register-and-survey.bpmn) |
| 2 Collect technical opinions | [SVG](diagrams/v2/02-technical-opinions.svg) | [BPMN](model/v2/02-technical-opinions.bpmn) |
| 2a Prepare zoning opinions | [SVG](diagrams/v2/02a-zoning-opinions.svg) | [BPMN](model/v2/02a-zoning-opinions.bpmn) |
| 3 Inspect premises | [SVG](diagrams/v2/03-site-inspection.svg) | [BPMN](model/v2/03-site-inspection.bpmn) |
| 4 Commission review and fee collection | [SVG](diagrams/v2/04-commission-and-fee.svg) | [BPMN](model/v2/04-commission-and-fee.bpmn) |
| 5 Executive approval | [SVG](diagrams/v2/05-executive-approval.svg) | [BPMN](model/v2/05-executive-approval.bpmn) |
| 6 License and inform applicant | [SVG](diagrams/v2/06-licensing.svg) | [BPMN](model/v2/06-licensing.bpmn) |
| C Cancel license and close premises (added) | [SVG](diagrams/v2/07-cancellation-and-closure.svg) | [BPMN](model/v2/07-cancellation-and-closure.bpmn) |

How to read the diagrams: a person icon is a screen in the software, a hand icon is physical work on site, an envelope is an automated SMS or e-mail notice. Dotted notes give legal references and interpretations.

## The regulatory framework for zoning and business licensing

The [regulatory comparison](docs/legal-basis.md) separates statutory requirements from observed practice and internal approvals. The image alone cannot establish when an initial license was issued. A business already operating at application was a field observation and provides no evidence of legal compliance. The comparison is dated November 2026.

## Further reading

- [From field observations to software rules](docs/implementation-notes.md)
- [Stage guide](docs/process-overview.md) and [modeling decisions](docs/modeling-decisions.md)
- [Who performs each task](docs/v2-responsibilities.md) and [stage outcomes](docs/v2-milestones.md)
- [Source model](tools/v2/model.py) and [generator](tools/v2/build.py). Run `python3 tools/v2/build.py` to regenerate the documents and diagrams.

## License

© 2026 Alphan Akbulut. Licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): you may share this work with attribution, but not use it commercially or distribute modified versions.
