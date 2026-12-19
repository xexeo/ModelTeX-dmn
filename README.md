![ModelTeX-dmn](logo.svg)

# ModelTeX-dmn

Decision Model and Notation (DMN 1.3) diagrams in LaTeX: decision requirements diagrams (DRD), typed requirements and presentation-only decision tables. Part of the [ModelTeX](https://github.com/xexeo/ModelTeX) family.

**Status:** v0.2.0 — the symbols follow the DMN 1.3 notation, with authority requirements drawn with a filled circle, decision services, listed inputs, tables with hit policy, and a complete manual.
**Reference:** [OMG DMN 1.3](https://www.omg.org/spec/DMN/1.3).
**Site:** <https://xexeo.github.io/ModelTeX-dmn/>

## Examples

Each example is a standalone file in `examples/`. The images below are the output of those files.

### Decision requirements diagram

```latex
\begin{dmndiagram}
  \DMNDecision[at={(0,0)}]{elig}{Eligibility}
  \DMNInput[at={(-3.6,-3.2)}]{inc}{Income}
  \DMNInput[at={(0,-3.2)}]{age}{Age}
  \DMNKnowledge[at={(3.6,-3.2)}]{rules}{Eligibility rules}
  \DMNSource[at={(4.8,0)}]{pol}{Credit policy}
  \DMNInformation{inc}{elig}   \DMNInformation{age}{elig}
  \DMNKnowledgeRequirement{rules}{elig}
  \DMNAuthority{pol}{elig}
\end{dmndiagram}
```

![Decision requirements diagram](docs/ex-drd.png)

### Decision service

```latex
\begin{dmndiagram}
  \DMNDecisionListed[at={(0,0)}]{loan}{Approve loan}{Amount\\Score}
  \DMNDecision[at={(0,-3.4)}]{score}{Compute score}
  \DMNInput[at={(0,-6)}]{hist}{History}
  \DMNInformation{score}{loan}  \DMNInformation{hist}{score}
  \DMNService{svc}{(loan)(score)}{Loan service}
\end{dmndiagram}
```

![Decision service](docs/ex-service.png)

### Decision table

```latex
\DMNTable[Eligibility]{U}{cc||c}{Income & Age & Eligible}{
  \DMNRule{1}{$<2000$ & $\geq 18$ & Yes}
  \DMNRule{2}{$\geq 2000$ & $\geq 18$ & No}
  \DMNRule{3}{--- & $<18$ & No}}
```

![Decision table](docs/ex-table.png)

## Elements

| Element | Shape | Command |
|---|---|---|
| Decision | rectangle | `\DMNDecision` |
| Input data | rectangle with semicircular ends | `\DMNInput` |
| Business knowledge model | rectangle with two cut corners | `\DMNKnowledge` |
| Knowledge source | three straight sides and one wavy side | `\DMNSource` |
| Decision service | box around the grouped elements, split by a line | `\DMNService` |
| Annotation | text box linked to a target | `\DMNAnnotation` |
| Decision with listed inputs | rectangle split in two parts | `\DMNDecisionListed` |

## Requirements

| Requirement | Line | Arrowhead | Command |
|---|---|---|---|
| Information requirement | solid | filled arrow | `\DMNInformation` |
| Knowledge requirement | dashed | open arrow | `\DMNKnowledgeRequirement` |
| Authority requirement | dashed | filled circle | `\DMNAuthority` |
| Association | dotted | none | `\DMNAssociation` |

## Commands

| Command | Purpose |
|---|---|
| `dmndiagram` (environment) | Opens a DRD; placement is explicit. |
| `\DMNDecision[opts]{id}{label}` | Decision element. |
| `\DMNInput[opts]{id}{label}` | Input data element. |
| `\DMNKnowledge[opts]{id}{label}` | Business knowledge model element. |
| `\DMNSource[opts]{id}{label}` | Knowledge source element. |
| `\DMNAnnotation[opts]{id}{text}{target}` | Annotation linked to a target element. |
| `\DMNDecisionListed[opts]{id}{label}{inputs}` | Decision with a list of inputs. |
| `\DMNService[opts]{id}{(d1)(d2)}{label}` | Decision service grouping the listed nodes. |
| `\DMNInformation[opts]{from}{to}` | Information requirement. |
| `\DMNKnowledgeRequirement[opts]{from}{to}` | Knowledge requirement. |
| `\DMNAuthority[opts]{from}{to}` | Authority requirement. |
| `\DMNAssociation[opts]{from}{to}` | Association. |
| `\DMNTable[name]{policy}{columns}{headers}{rules}` | Decision table with hit policy. |
| `\DMNRule{n}{cells}` | One rule of a decision table. |

## Two integrated languages

Use the concise modeling commands above, or the underlying TikZ styles: `dmn decision`, `dmn input`, `dmn knowledge`, `dmn source`, `dmn service`, `dmn annotation`, `dmn information`, `dmn knowledge requirement`, `dmn authority` and `dmn association`. Placement is explicit; routing and arrow labels use the shared ModelTeX core.

## Build and install

- Engines: pdfLaTeX and LuaLaTeX.
- Depends on [modeltex-base](https://github.com/xexeo/ModelTeX-base), which must be installed first.
- Run `pdflatex modeltex-dmn.ins` to generate the package.
- Compile the manual with `pdflatex modeltex-dmn.dtx` or `lualatex modeltex-dmn.dtx`.
- Run the demo from the package root with `pdflatex examples/demo.tex`.

## Scope and roadmap

Initial DRD subset and explicit tabular presentation only. XML/DMNDI import, full service compartments, FEEL parsing, hit-policy validation and execution remain planned. The CTAN decision-table package already covers decision tables.

## Links

- Site: <https://xexeo.github.io/ModelTeX-dmn/>
- ModelTeX hub: <https://github.com/xexeo/ModelTeX>
- Reference: [OMG DMN 1.3](https://www.omg.org/spec/DMN/1.3)

## Declaration of AI use

Initial implementation generated with ChatGPT on 19 December 2026; human review pending.

License: LPPL 1.3c or later.
