---
title: "Optimizing biophysical large-scale brain circuit models with deep neural networks"
summary: >-
  Zeng, Tian and colleagues introduce DELSSOME, a learned cost predictor that
  speeds parameter fitting in large-scale biophysical brain models. Rather than
  simulating every candidate parameter set with costly numerical integration,
  DELSSOME predicts how well simulated resting-state brain activity would match
  empirical functional connectivity (FC) and its time-varying dynamics (FCD).
  Across feedback-inhibition, mean-field and Hopf circuit models, it made
  individual evaluations 1,500–8,000 times faster and full parameter
  optimization about 50–100 times faster, with estimates comparable to
  numerical integration. The method enabled the authors to estimate cortical
  excitation–inhibition (E/I) ratios in 12,005 people from 14 datasets, spanning
  ages 4.5–98.4 years, and map lifespan and network-level patterns.
whyItMatters: >-
  This paper tackles a practical bottleneck in mechanistic brain modeling:
  fitting biophysical models to many people can demand so much computation that
  population studies become impractical. DELSSOME keeps the expensive simulator
  in the training and fidelity-checking loop but uses a fast neural surrogate
  to rank candidate parameters during optimization. That makes individual-level
  and larger-cohort modeling feasible, and lets researchers test how structural
  connectivity and local excitation–inhibition mechanisms relate to functional
  brain dynamics at scale.
limitations: >-
  DELSSOME does not provide formal uncertainty estimates for fitted parameters;
  the optimizer's search distribution should not be read as a Bayesian
  posterior. Its realism score is based on FC and FCD summaries, and the
  authors note that the FCD comparison discards temporal ordering and state
  transitions. The E/I ratios are model-derived estimates from resting-state
  fMRI, not direct measurements of synaptic excitation and inhibition. The
  lifespan curves pool people across datasets and ages, so they describe
  population-level normative patterns rather than within-person change.
authors:
  - Tianchu Zeng
  - Fang Tian
  - Shaoshi Zhang
  - Xin Li
  - Ai Peng Tan
  - Bart Larsen
  - Sina Mansour L.
  - Fang Ji
  - Joanna Su Xian Chong
  - Kwong Hsia Yap
  - Christopher Chen
  - Nicolai Franzmeier
  - Sebastian N. Roemer-Cassiano
  - Sidhant Chopra
  - Carrisa V. Cocuzza
  - Justin T. Baker
  - Juan Helen Zhou
  - Marielle V. Fortier
  - Yap Seng Chong
  - Michael J. Meaney
  - Xi-Nian Zuo
  - Nagaendran Kandiah
  - Woon-Puay Koh
  - Eric Kwun Kei Ng
  - Voon Hao Lew
  - Fiona Jia Wen Goh
  - Ruben C. Gur
  - Raquel E. Gur
  - Tyler M. Moore
  - Theodore D. Satterthwaite
  - Gustavo Deco
  - Avram J. Holmes
  - B. T. Thomas Yeo
  - Alzheimer’s Disease Neuroimaging Initiative
theme: "Brain Maps & Connectomes"
sourceUrl: https://www.nature.com/articles/s41592-026-03292-7
sourceHost: www.nature.com
doi: 10.1038/s41592-026-03292-7
year: 2026
journal: Nature Methods
sourceContext: fulltext
capturedAt: '2026-12-09T00:00:00+00:00'
draft: false
---
## Summary

This paper introduces **DELSSOME** (Deep Learning for Surrogate Statistics Optimization in Mean field modeling), a framework for fitting large-scale biophysical brain-circuit models without numerically integrating the model every time the optimizer tests a parameter set.

The authors focus on stochastic models whose parameters determine simulated neural activity and resting-state fMRI. Traditional optimization repeatedly integrates the model’s differential equations, then compares simulated and observed activity. DELSSOME instead trains a neural cost predictor to estimate that comparison directly. A transformer encodes the model’s dynamics, while multilayer perceptrons encode empirical functional connectivity (FC) and functional connectivity dynamics (FCD). The predicted score combines FC similarity and scale difference with the Kolmogorov–Smirnov distance between FCD distributions. The evolutionary optimizer, CMA-ES, can then evaluate many candidate parameter sets cheaply; numerical integration remains available for validation and final checks.

Across three circuit models—the feedback inhibition control (FIC) model, a mean-field model and a Hopf model—the surrogate predicted model fit far faster than numerical integration. For FIC, a single evaluation was about 2,000 times faster, and the complete optimization workflow was about 50 times faster when validation and testing still used the simulator. Similar full-workflow speedups were reported for the other two models, with parameter estimates that matched the numerical-integration approach. A model trained using Human Connectome Project data also reproduced established developmental findings in a separate youth dataset without further tuning.

The authors then used DELSSOME to fit FIC models to 12,005 individuals from 14 datasets in North America and Asia, aged 4.5 to 98.4 years. Their model-derived cortical E/I ratio declined during childhood, changed more gradually through adulthood, and increased again in later life. The pattern differed by cortical network: visual and somatomotor regions tended to have higher ratios and stronger age-related changes than association networks. Females showed higher estimated ratios and greater between-person variability than males across much of the lifespan.

## Why This Matters

The key contribution is computational: the surrogate makes repeated model fitting practical at the scale of individual participants and large cohorts. That enables researchers to study variation between people and across age ranges with mechanistic models, rather than relying only on group averages or descriptive connectivity measures.

The work also illustrates a useful design choice for scientific machine learning. DELSSOME predicts the summary statistics the optimizer needs, instead of trying to reproduce an entire noisy time series. Its learned predictor accelerates the search, while the original simulator is retained to check candidate solutions.

## Caveats and Limitations

DELSSOME does not formally quantify uncertainty in its parameter estimates. Although CMA-ES tracks a distribution while searching, that distribution reflects optimization behavior and is not a calibrated posterior over plausible biological parameters.

The fitting target uses established FC and FCD summaries. Comparing FCD distributions avoids needing exact time alignment between resting-state recordings, but it also loses information about the order of brain-state transitions. Different metrics or data modalities would require appropriate targets and new simulated training data.

Finally, the cortical E/I ratios are inferred through a particular biophysical model fitted to resting-state fMRI; they are not direct neurochemical measurements. The lifespan curves summarize pooled datasets spanning different ages, rather than tracking the same individuals continuously from childhood through old age.

## Key Takeaways

- DELSSOME learns to predict how well a candidate parameter set reproduces empirical FC and FCD, avoiding numerical integration for most optimizer evaluations.
- Across FIC, mean-field and Hopf models, the approach substantially accelerated optimization while producing estimates comparable to simulator-based fitting.
- The method supported individual-level analysis of 12,005 participants across 14 datasets, revealing nonlinear, network-specific and sex-associated patterns in model-derived cortical E/I ratio over the lifespan.
- Parameter uncertainty remains unresolved, and E/I ratio should be interpreted as a model-based estimate rather than a direct measurement.

## Source

- DOI: [10.1038/s41592-026-03292-7](https://doi.org/10.1038/s41592-026-03292-7)
- URL: [https://www.nature.com/articles/s41592-026-03292-7](https://www.nature.com/articles/s41592-026-03292-7)
