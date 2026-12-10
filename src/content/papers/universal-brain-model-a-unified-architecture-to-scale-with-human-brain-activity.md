---
title: "Universal Brain Model: A unified architecture to scale with human brain activity"
summary: >-
  Banville and colleagues present a shared transformer encoder for five kinds
  of human brain recordings: EEG, MEG, intracranial EEG, fMRI and fNIRS. Each
  modality has its own input layer, while the model is jointly pretrained to
  reconstruct masked brain signals and, when available, predict features of the
  stimuli people saw or heard. The project reports pretraining on about 113,000
  hours of data from 526 studies and evaluation on 74 NeuralBench tasks. The
  authors report that their largest model achieved the top aggregate score for
  each recording modality against 60 other models. This is a research
  foundation model, not a clinical tool.
whyItMatters: >-
  Brain recordings are often modelled separately because EEG, MEG, intracranial
  recordings, fMRI and fNIRS differ in their signals and sampling scales. A
  shared encoder could let researchers compare and adapt representations
  across devices and tasks, including cognitive and clinical research. The
  scale of the training corpus and breadth of the benchmark make this a
  substantial attempt to create common modelling infrastructure for
  neuroscience.
limitations: >-
  The reported rankings are the authors' benchmark results and are not an
  independent replication or evidence of clinical benefit. Performance varies
  substantially by task and modality, and public research datasets may not
  represent all populations, devices or recording conditions. The benchmark
  results are associated with the 308-million-parameter Large model, while the
  released checkpoints are smaller, were trained on a subset of the studies,
  and have non-commercial weights. The model card rules out clinical diagnosis,
  monitoring or individual-level decisions without validation. The PDF itself
  could not be retrieved during this capture; details here were checked against
  the project repository, official model overview and model card.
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
sourceContext: repository
capturedAt: '2026-12-10T00:00:00+00:00'
draft: false
---
## Summary

Banville and colleagues introduce a single transformer-based foundation model for five ways of measuring human brain activity: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI) and functional near-infrared spectroscopy (fNIRS). Because these devices produce different kinds of signals, each has a device-specific input layer; a shared encoder then processes the resulting tokens.

The model is pretrained jointly on brain recordings. It learns by reconstructing portions of the signal that were masked during training and, where stimulus information is available, predicting features of what participants saw or heard. The project reports a corpus of roughly 113,000 hours from 526 studies and more than 35,000 people.

For evaluation, the authors introduce NeuralBench, which groups 74 tasks across the five modalities, including perception, movement, cognitive states and clinical classification. They report that the largest Universal Brain Model achieved the highest aggregate score for each modality when compared with 60 other models. The model's learned representations also improved the decoding of some stimuli and supported example tasks such as sleep staging and seizure detection.

## Why This Matters

Neuroscience datasets are fragmented across recording technologies, studies and tasks. A model that can process several modalities through a common encoder could make it easier to reuse methods, compare findings and build on public recordings rather than training a separate model from scratch for every dataset.

The project is also notable for its scale: it combines many studies and evaluates across a broad set of tasks. It offers a research platform for testing whether representations learned from large collections of brain data can transfer to new tasks and recording settings.

## Caveats and Limitations

The reported rankings are benchmark results from the model developers, not an independent replication or evidence that the model improves patient care. A high aggregate rank does not mean the model wins every task; performance varies across modalities and domains.

The results highlighted by the project use the 308-million-parameter Large model. At release, that checkpoint was described as forthcoming; the available encoders are smaller and were trained using a subset of the full pretraining studies. The model weights are licensed for non-commercial use.

As with other large research datasets, the training corpus may not represent all populations, devices or experimental conditions. Some benchmark tasks also involve datasets related to pretraining, so performance must be interpreted in light of the dataset splits and possible overlap. The model card explicitly excludes clinical diagnosis, monitoring and individual-level decisions without validation for the intended population and task.

The PDF at the supplied link could not be retrieved during this capture. This entry was prepared from the official project repository, Meta's project overview and the model card, so the technical details should be checked against the paper itself when PDF access is available.

## Key Takeaways

- One shared encoder is designed to work across EEG, MEG, iEEG, fMRI and fNIRS, using a separate input layer for each modality.
- Pretraining combines masked-signal reconstruction with prediction of stimulus features when those are available.
- The project reports about 113,000 hours of training data and top aggregate NeuralBench scores across all five modalities.
- The headline benchmark results belong to the largest model, which was not included among the initial released checkpoints.
- It is a research model; benchmark performance does not establish clinical utility.

## Source

- Paper PDF: [Universal Brain Model](https://github.com/facebookresearch/universal-brain/blob/main/paper%2Funiversal_brain_model.pdf)
- Project and code: [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain)
- Project overview: [Meta FAIR](https://aidemos.atmeta.com/universal-brain/)
- Model card and intended-use limits: [Hugging Face](https://huggingface.co/facebook/universal-brain-base)
- Benchmark documentation: [NeuralBench model page](https://facebookresearch.github.io/neuroai/stable/neuralbench/models/universal_brain.html)
