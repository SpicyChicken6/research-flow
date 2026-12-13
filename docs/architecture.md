# Research Flow architecture proposal

[Current planner](../README.md) · [Design notebook](design.md) · [Idea log](../IDEAS.md)

How did we get from a dataset to a claim, and what would change our minds?

Research Flow already records what a team plans to do. The proposed extension would let a researcher return to a finding months later and trace it to the analysis, data, discussion and decision behind it. One project would support five ways to explore that history.

**Proposal status.** The diagrams describe a possible extension. The current planner uses local YAML. The agent, LaminDB integration and five views below are proposed features.

## Project map

```mermaid
flowchart TD
    A("Scripts and notebooks") --> E("Research agent")
    B("Data and figures") --> E
    C("Meetings and discussions") --> E
    D("Papers and references") --> E
    E --> F[("Project knowledge graph")]
    G("LaminDB") --> F
    F --> H("Sun map")
    F --> I("Research cascade")
    F --> J("Timeline")
    F --> K("Research wiki")
    F --> L("Next steps")
```

[Original diagram](images/project-map.webp) · The Mermaid diagram above is the editable version of the original sketch.

The research agent would propose links between source material, findings and decisions. LaminDB could supply the recorded history of datasets, code and runs. Researchers would review interpretations before treating them as conclusions.

## Five views of the same project

| View | Question it answers |
| --- | --- |
| Sun map | What do we know, what are we testing, and where are the gaps? |
| Research cascade | Which analyses led to this finding, and which explanations fit it? |
| Timeline | When did we change direction, and what prompted the change? |
| Research wiki | Where are the methods, notes, results and references behind a claim? |
| Next steps | What could distinguish competing explanations, and what is blocking us? |

## Try the workflow today

A fictional single-cell study finds a higher interferon signal in cases. Did the cells change their expression, did the mix of cell types change, or did both happen?

The [example YAML](../examples/interferon-study.yaml) opens in the current planner. From a repository checkout with Research Flow installed, run

```bash
research-flow --project examples/interferon-study.yaml
```

Select **Estimate myeloid fractions** to find the source of the 18% estimate. Follow the arrows to **Reweight cell types**, then **Revisit the activation claim**. The last two steps are pending. This is a planning example with invented numbers and paths. Opening it does not run an analysis.

The sketches below illustrate the proposed interface. The same finding stays selected as the researcher changes views.

[![Sun map of the example study with the myeloid abundance finding selected](images/sun-map.png)](design.md#sun-map)

[![Cascade tracing the myeloid fraction to the reweighting test](images/research-cascade.png)](design.md#research-cascade)

## How this fits the current planner

Keep the existing single-project editor and offline preview. Build the knowledge graph as a view of the workflow and any linked evidence. A reader should be able to open the project without a network connection, an agent or a database account.

| Existing record | Proposed use | Boundary to preserve |
| --- | --- | --- |
| Task ID, goal and status | Identify the task across views and link it to individual runs | Finishing a task does not settle a hypothesis. |
| `parent_id` | Group related tasks in the Sun map | Membership in a branch says nothing about execution order. |
| `depends_on` | Draw the execution path in the cascade | Evidence links must never reorder the workflow. |
| Inputs, outputs and notes | Start a reference list for each task | A planned output is not evidence that a run produced it. |
| Stages, Freeform and branch focus | Keep the existing editing modes | Selecting a finding should preserve the saved layout. |

## A trace through one finding

1. **Record the run.** When run 16 finishes, link its code revision, input versions and fraction table to the task. A local record or optional LaminDB adapter can provide those details.
2. **Record the observation.** Give the comparison its own ID and cite the exact table, groups and summary statistic. Reuse that ID across all five views.
3. **Review the interpretation.** The agent can link the observation to a possible mixture effect and cite the source. A researcher can accept, revise or reject that link while keeping other explanations open.
4. **Record the decision.** Link D01 to both the uncertainty and the next tests. Preserve earlier versions so that a future reader can see why the team changed its mind.
5. **Handle a revision.** If the cell labels change, flag the affected results and claims for review. Keep the old records readable and leave unaffected branches alone.

## First implementation milestone

Start with read-only Sun map and cascade views over the example workflow. Preserve the selected task when switching views. Verify that switching views leaves the YAML unchanged and that the original editor can still open and save the project. Then test evidence links and review history before adding automated imports.

Keep input files under the researcher's control. A future agent should only read explicitly selected sources. Store references to sensitive datasets in the local project and use synthetic examples in shared documentation.
