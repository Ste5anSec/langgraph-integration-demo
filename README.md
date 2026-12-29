# LangGraph Integration — Case Study Demo

A public case study of a synthetic approval service built with LangGraph and SQLite.

## Boundary graph

![Boundary graph with normal and negative scenario branches](docs/assets/boundary-matrix-graph.svg)

[Open the graph and scenario notes](GRAPH.md) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Editable Canvas](docs/assets/boundary-matrix-graph.canvas)

Green = normal scenario. Pink = negative scenario. Dashed = planned. Colors indicate scenario type. Outcomes and their source are listed in the graph notes.

## What went wrong

The host should keep each caller's actions within their permitted state and store consistent approval decisions. Three checks found stored approval state inconsistent with those expectations.


## What I verified

I compared what the host returned with the state recorded in the sample application. The checks covered allowed and denied actions and state across restarts. The result applies to this host and its test data.

[MatrixBound Case Study Demos](https://github.com/Ste5anSec/MatrixBound-demo)
