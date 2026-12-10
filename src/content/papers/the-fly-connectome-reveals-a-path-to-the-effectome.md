---
title: "The fly connectome reveals a path to the effectome"
summary: >-
  Pospisil and colleagues describe how to move from a fly brain's wiring diagram
  to a causal account of how neural activity influences other neurons. Their
  proposed "effectome" estimator combines randomized optogenetic stimulation
  with an instrumental-variable method, using the connectome as a prior to make
  estimation more data-efficient. Simulations and analysis of the FlyWire
  connectome suggest that many dominant dynamical modes involve relatively
  small, partly independent neural circuits, including circuits that resemble
  known visual computations. The work lays out a route toward a causal model of
  brain dynamics, rather than reporting a completed whole-brain experimental
  effectome.
whyItMatters: >-
  A connectome describes which neurons are wired together, but anatomy alone
  does not show how strongly one neuron changes another's activity in a living
  brain. This paper connects structural wiring to causal dynamics and proposes
  a way to estimate those effects despite hidden inputs and the enormous
  number of possible neuron pairs. It also suggests that researchers may be
  able to study whole-brain dynamics by measuring carefully selected small
  circuits.
limitations: >-
  The estimator depends on optogenetic stimulation acting as a valid
  instrumental variable: stimulation must be randomized and affect the measured
  outcomes only through the targeted neurons. The paper validates key
  properties in simulations and analyses of the connectome; the integrated
  imaging, stimulation and cell-identification experiment needed to measure the
  effectome has not yet been demonstrated. The model is a first-order,
  state-dependent linear approximation to nonlinear brain dynamics, and its
  predictions depend on assumptions about neural inputs and biophysical
  properties.
authors:
  - Dean A. Pospisil
  - Max J. Aragon
  - Sven Dorkenwald
  - Arie Matsliah
  - Amy R. Sterling
  - Philipp Schlegel
  - Szi-Chieh Yu
  - Claire E. McKellar
  - Marta Costa
  - Katharina Eichler
  - Gregory S. X. E. Jefferis
  - Mala Murthy
  - Jonathan W. Pillow
theme: "Brain & Neuroscience"
sourceUrl: https://www.nature.com/articles/s41586-024-07982-0
sourceHost: www.nature.com
doi: 10.1038/s41586-024-07982-0
year: 2024
journal: Nature
sourceContext: fulltext
capturedAt: '2026-12-10T00:00:00+00:00'
draft: false
---
## Summary

A wiring diagram can show which neurons have synapses between them, but it cannot by itself say how much one neuron changes another's activity in a living brain. Pospisil and colleagues propose to build that missing causal map, which they call an "effectome," for the fruit fly.

Their method pairs random optogenetic stimulation with an instrumental-variable estimator. Because the experimenter controls the stimulation, the light pattern can serve as an independent cause of activity in the targeted neurons. The estimator then uses how that randomized signal propagates to other neurons to estimate causal effects, even when unmeasured inputs influence both cells. The fly connectome helps by acting as a prior: direct effects are more plausible between neurons with synaptic connections, so the method can focus data collection on likely links instead of treating every possible neuron pair equally.

The authors test the estimator in simulations, including simulations based on the FlyWire connectome and a more biophysically realistic neural model. They also analyze the connectome to identify candidate dynamical circuits. Many leading modes involve relatively small groups of neurons, and some align with known or hypothesized visual circuits. This suggests that a full causal description may be approachable by studying selected circuits across experiments, rather than measuring every neuron at once.

## Why This Matters

Connectomes are structural maps; they are not yet functional explanations. The effectome idea provides a principled bridge from anatomical connections to causal influence, while accounting for hidden inputs that can make ordinary correlations misleading.

The analysis also offers a practical strategy for systems neuroscience. If important patterns of brain activity can be explained by sparse, partly independent circuits, researchers may be able to test and refine a whole-brain model through targeted experiments on manageable groups of neurons.

## Caveats and Limitations

The approach relies on the assumptions behind instrumental-variable estimation. Optogenetic stimulation must be randomized, must influence the relevant outcomes through the targeted cells, and must be measured at a timescale appropriate to neural interactions. Violations could bias causal estimates.

The paper establishes the method through simulations and connectome analyses, not through a completed experiment that measures the fly's effectome. The authors describe the required technologies—sparse cell selection, voltage recording, independent stimulation and matching cells to the connectome—as available in principle but not yet integrated for this purpose.

The estimator describes local, first-order effects. Real neural dynamics are nonlinear and can change with brain state, so one linear effectome may not capture how the system behaves across different conditions. The authors also note that their analysis depends on assumptions about inputs and neuronal properties.

## Key Takeaways

- The connectome shows the fly brain's wiring; the proposed effectome would estimate how neurons causally influence one another's activity.
- Randomized optogenetic stimulation is combined with instrumental-variable estimation to reduce confounding from unobserved inputs.
- The connectome serves as a prior that can make estimation more data-efficient by focusing attention on plausible direct effects.
- Simulations and connectome analyses identify sparse candidate circuits, but the integrated experiment to measure the effectome remains future work.
- The method offers a path toward causal brain models, with important assumptions about stimulation and the limits of linear approximations.

## Source

- DOI: [10.1038/s41586-024-07982-0](https://doi.org/10.1038/s41586-024-07982-0)
- Full text: [Nature](https://www.nature.com/articles/s41586-024-07982-0)
- Open full text: [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC11446844/)
- PMID: [39358526](https://pubmed.ncbi.nlm.nih.gov/39358526/)
