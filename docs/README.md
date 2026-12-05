# burgerCodeEmployes docs

Docs index for the repository. Last updated: 2026-12-05.

## What is where

| Folder | Holds |
|--------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/](adr/README.md) | Architecture Decision Records. Index, template and one file per decision. |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) from requirements to design, code and tests. |

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to behaviour, structure or configuration updates the docs in the same pull request as the code.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it with a new one and mark the old one as superseded.
- Every new requirement gets a row in the [RTM](requirements/traceability-matrix.md).
