# LangGraph / Public case / Boundary graph

![Rules with normal and negative branches](docs/assets/boundary-matrix-graph.svg)

[SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas) · [Graph data](docs/graph-scenarios.json)

Green identifies normal scenarios and pink identifies negative scenarios. Colors do not mean pass or fail. Thin links group related catalog entries and do not indicate execution order.

Dashed, hollow branches are PLANNED. Solid branches link to existing public summaries, demo source or a recorded trace. They do not claim a fresh execution.

This public graph uses only information already present in the case README. Full MatrixBound code, private matrices and internal automation remain excluded.

## Rule entries

### APPROVAL-STATE

Keep permitted actions and stored approval decisions consistent.

Three inconsistencies are reported for the synthetic host. No upstream-framework claim.

| Branch | Scenario | Expected | Basis |
| --- | --- | --- | --- |
| normal | Permitted action in the sample host. | The response and stored decision agree. | PUBLIC SUMMARY |
| negative | Denied action or restart boundary. | Protected state remains consistent with the decision. | PUBLIC SUMMARY |

[Source](https://github.com/Ste5anSec/langgraph-integration-demo/blob/a41c2a3554f85fc8517ad20a794c538037b0f347/README.md)
