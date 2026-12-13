# Research Flow design notebook

[Project map](architecture.md#project-map) · [Ideas and open questions](../IDEAS.md)

## The first design test

Imagine returning to an analysis six months later. You remember the figure, but you cannot remember why the team held back a claim. Can you find the evidence, the alternative explanation and the follow-up test without reading the entire project history?

The sketches below use one fictional scRNA-seq study. All counts, filenames, run IDs and decisions are illustrative.

## Sun map

![The IFN study organized into inputs, analyses, findings, hypotheses, tests and decisions](images/sun-map.png)

Start with the research question in the center. Give each major topic a labeled branch and keep individual findings short. A filled dot marks a recorded finding, an open circle marks a hypothesis, and a diamond marks a proposed test. Include a text legend so the design works without color.

Select **More myeloid**. The detail panel shows the comparison, the donor as the unit of analysis, and the source table from run 16. Switch to the cascade and keep that finding selected.

## Research cascade

![The myeloid abundance finding linked to its inputs, analysis, possible interpretation and next test](images/research-cascade.png)

Read across from inputs to analyses, findings, possible explanations and follow-up tests. Use solid lines for recorded data flow. Use dashed lines for interpretation and proposed tests. Show the exact relationship on selection.

| What we observed | What it leaves open | What to check |
| --- | --- | --- |
| Run 14 found a higher pooled interferon score in cases. | Different cell mixtures and changes within a cell type can both affect the score. | Compare the two explanations using the same donors. |
| Run 15 gave imprecise within-cell-type estimates. | A meaningful change could still be present. | Inspect effect sizes, confidence intervals and sensitivity to individual donors. |
| Run 16 found median myeloid fractions of 18% in cases and 10% in controls. | The fraction difference alone cannot establish how much it contributes to the pooled score. | Recompute the score with common cell-type weights. |

**Example decision D01.** Report the pooled difference and keep cell activation open. Revisit the interpretation after the two sensitivity checks. The timeline records the decision, the wiki explains the reasoning, and Next steps lists the checks.

## How the graph should work

Give each object a stable ID. A finding that appears in several views should retain the same evidence, revision and review state everywhere. Keep run status and scientific judgment separate. A successful run can give an inconclusive answer.

| Relationship | Example, read from left to right |
| --- | --- |
| `generated_by` | Fraction table → run 16 |
| `derived_from` | Donor-level fractions → annotated cells |
| `supports` | A finding → a hypothesis it favors |
| `contradicts` | A finding → a prediction it conflicts with |
| `motivated_by` | Reweighting task → higher myeloid fraction |
| `supersedes` | Revised estimate → earlier estimate |
| `blocked_by` | Sensitivity check → missing donor labels |
| `requires_review` | An interpretation → a change in its supporting data |

For each link, retain the source, version, date and who recorded it. The agent can propose an explanation and cite the evidence. A reviewer can accept, revise or reject the proposal. Preserve earlier interpretations and unresolved disagreements.

## Visual direction

- Use a warm ivory canvas, a dark center, light connectors and small periwinkle accents. Reserve outlines for meaningful groups and selections.
- Try locally available Fraunces or Georgia for branch headings and Inter, Geist or a system sans-serif for details. Keep the project title and offline font behavior unchanged. Check actual legibility at laptop size.
- Keep the full map visible when a detail panel opens. Support click, touch and keyboard selection. Hover can preview a source.
- Zooming out should group details before text becomes hard to read. Zooming in should reveal figures, parameters and source links.
- When a dataset changes, highlight the affected results and claims. Preserve the earlier version so a reader can reconstruct the original decision.

## References to explore

| Reference | Design question |
| --- | --- |
| [Patient Map Kit](https://mayafrommiami.github.io/patient-map-kit/) · [source](https://github.com/mayafrommiami/patient-map-kit) | How can one switch between a quiet overview and competing explanations? |
| [Crux](https://github.com/mehdiforoozandeh/crux) | What belongs on a hypothesis branch, and what belongs in the evidence panel? |
| [FOREST](https://github.com/mikamikasuki/forest) | How should branches share results while retaining their own history? |
| [LaminDB](https://docs.lamin.ai/track) | Which relationships can a run record establish automatically? |
| [Obsidian Canvas](https://obsidian.md/canvas) | How could a local folder of notes remain readable outside the map? |

## Decision log

The proposed views are open for discussion. For a decision, record the date, question, alternatives, rationale, affected views and evidence that would justify reopening it. Link the discussion here.
