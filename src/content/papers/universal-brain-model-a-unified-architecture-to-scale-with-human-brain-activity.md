---
title: "Universal Brain Model: A unified architecture to scale with human brain activity"
summary: >-
  Banville and colleagues present a shared transformer encoder for EEG, MEG,
  intracranial EEG, fMRI and fNIRS. Each modality has its own input layer, while
  the shared encoder is jointly pretrained to reconstruct masked brain signals
  and, when available, predict features of the stimuli people saw or heard.
  The project reports pretraining on about 113,000 hours from 526 studies and
  evaluation on 74 NeuralBench tasks. The authors report that their largest
  model achieved the top aggregate score for each modality against 60 other
  models. This is a research foundation model, not a clinical tool.
whyItMatters: >-
  Brain recordings are often modelled separately because EEG, MEG, intracranial
  recordings, fMRI and fNIRS differ in their signals and sampling scales. A
  shared encoder could help researchers compare and adapt representations
  across devices and tasks, creating common modelling infrastructure for
  neuroscience.
limitations: >-
  The reported rankings are the authors' benchmark results, not an independent
  replication or evidence of clinical benefit. Performance varies across tasks
  and modalities, and public research datasets may not represent all
  populations, devices or conditions. The benchmark results are associated
  with the 308-million-parameter Large model, while the released checkpoints
  are smaller, were trained on a subset of studies and have non-commercial
  weights. The model card rules out clinical decisions without validation.
  The supplied PDF could not be retrieved during this capture; this entry was
  checked against the official project overview, repository and model card.
authors:
  - Hubert Banville
  - Stéphane d'Ascoli
  - Simon Dahan
  - Julien Gadonneix
  - Bruno Aristimunha
  - Yohann Benchetrit
  - Pierre Guetschel
  - Jérémy Rapin
  - Marlène Careil
  - Jarod Lévy
  - Saarang Panchavati
  - Antoine Ratouchniak
  - Linnea Evanson
  - Mingfang (Lucy) Zhang
  - Elisa Cascardi
  - Katelyn Begany
  - Teon Brooks
  - Josephine Raugel
  - Sophia Houhamdi
  - Corentin Bel
  - Andrea Santos Revilla
  - Cédric Rommel
  - Bhargav Kowshik
  - Juan Cobos Álvarez
  - Cuong Trinh Manh
  - Quoc Duc Nguyen
  - Julie Bonnaire
  - Pierre Bourdillon
  - Christophe Pallier
  - Thomas Moreau
  - Arnaud Delorme
  - Jean-Rémi King
theme: "Brain & Neuroscience"
sourceUrl: https://github.com/facebookresearch/universal-brain/blob/main/paper%2Funiversal_brain_model.pdf
sourceHost: github.com
year: 2026
journal: "Technical report"
sourceContext: metadata-only
capturedAt: '2026-12-10T00:00:00+00:00'
draft: false
---
## Summary

Universal Brain Model is designed to read five kinds of human brain recordings: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI) and functional near-infrared spectroscopy (fNIRS). Each modality has a separate input layer, while a shared transformer encoder processes the resulting tokens.

The model is jointly pretrained on brain recordings. It learns by reconstructing signal patches hidden during training and, where stimulus information is available, predicting features of what participants saw or heard. Meta's project materials report a training corpus of roughly 113,000 hours from 526 studies and more than 35,000 people.

The team evaluates the model on NeuralBench, a benchmark of 74 tasks across the five modalities. They report that the largest version achieved the best aggregate score for each modality among 60 models. The project overview also shows examples of stimulus decoding, sleep staging and seizure detection.

## Why This Matters

Neuroscience datasets are fragmented across recording technologies, studies and tasks. A common encoder could make it easier to reuse methods and compare results across devices, and to adapt representations learned from large collections of public brain recordings to new research questions.

## Caveats and Limitations

The rankings are reported by the model developers, not an independent replication, and a top aggregate score does not mean the model wins every task. Performance varies across modalities and domains.

The headline results are associated with the 308-million-parameter Large model; the initial released checkpoints are smaller, trained on a subset of the data, and their weights are licensed for non-commercial use. The training corpus may not represent all populations, devices or experimental conditions. The model card excludes clinical diagnosis, monitoring and individual-level decisions without validation for the intended population and task.

I could not retrieve the supplied PDF during this capture. This entry uses the official project repository, Meta's project overview and the model card; the article's full text was not independently checked.

## Key Takeaways

- The model uses one shared encoder across EEG, MEG, iEEG, fMRI and fNIRS, with a modality-specific input layer for each.
- Pretraining combines masked-signal reconstruction with prediction of stimulus features when available.
- The project reports about 113,000 hours of training data and top aggregate NeuralBench scores across all five modalities.
- The headline results belong to the largest model, which was not among the initial released checkpoints.
- It is a research model; benchmark performance does not establish clinical utility.

## Source

- Paper PDF: [Universal Brain Model](https://github.com/facebookresearch/universal-brain/blob/main/paper%2Funiversal_brain_model.pdf)
- Project and code: [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain)
- Project overview: [Meta FAIR](https://aidemos.atmeta.com/universal-brain/)
- Model card and intended-use limits: [Hugging Face](https://huggingface.co/facebook/universal-brain-base)
- Benchmark documentation: [NeuralBench model page](https://facebookresearch.github.io/neuroai/stable/neuralbench/models/universal_brain.html)
