![ModelTeX-dmn](logo.svg)

# ModelTeX-dmn

Decision requirements diagrams, typed dependencies and presentation-only decision tables. Part of [ModelTeX](https://github.com/xexeo/ModelTeX).

**Status:** v0.1.0 — initial implementation, not a full conformance claim.
**Reference:** [DMN 1.6 (DRD subset)](https://www.omg.org/spec/DMN/1.6).

## Two integrated languages

Use the concise modeling commands, or the underlying TikZ styles (`dmn node`, `dmn edge` and the specific styles defined in the source). Placement is explicit; routing and arrow labels use the shared core.

```latex
\usepackage{modeltex-dmn}
\begin{dmndiagram}
  \DMNDecision[at={(0,0)}]{eligible}{Eligibility}
  \DMNInput[below left=15mm and 4mm of eligible]{income}{Income}
  \DMNKnowledge[below right=15mm and 4mm of eligible]{rules}{Eligibility rules}
  \DMNSource[right=13mm of eligible]{policy}{Policy}
  \DMNInformation{income}{eligible}
  \DMNKnowledgeRequirement{rules}{eligible}
  \DMNAuthority{policy}{eligible}
\end{dmndiagram}

\DMNTable{U}{c||c}{Income & Eligible}{
 \DMNRule{1}{\(< 2000\) & Yes}
 \DMNRule{2}{\(\geq 2000\) & No}
}
```

## Build and install

Install [base-magic](https://github.com/xexeo/ModelTeX-base) first.
Run `pdflatex modeltex-dmn.ins` to generate the package.
Compile the manual using `pdflatex modeltex-dmn.dtx` or `lualatex modeltex-dmn.dtx`. Run the example from the package root with `pdflatex examples/demo.tex`.

## Scope and roadmap

Initial DRD subset and explicit tabular presentation only; XML/DMNDI import, full service compartments, FEEL parsing, hit-policy validation and execution remain planned. The CTAN decision-table package already covers decision tables.

## Declaration of AI use

Initial implementation generated with ChatGPT on 19 December 2026; human review pending.

License: LPPL 1.3c or later.
