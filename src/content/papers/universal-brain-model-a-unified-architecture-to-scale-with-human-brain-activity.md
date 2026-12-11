---
title: "Universal Brain Model: A unified architecture to scale with human brain activity"
summary: >-
  Banville and colleagues introduce one shared transformer model for EEG, MEG,
  intracranial EEG, fMRI and fNIRS, with a separate input tokenizer for each
  recording type. It is pretrained by reconstructing masked brain-signal
  patches and, when available, predicting features of the stimuli participants
  saw, heard or read. The authors report training on 113,100 hours from 526
  studies and 38,100 people, then evaluating on NeuralBench: 74 tasks and 132
  task-device pairs. The largest model led the aggregate leaderboard on each
  device and ranked in the top three on 73% of task-device pairs. Performance
  was less consistent on clinical tasks, and benchmark results do not establish
  clinical usefulness.
whyItMatters: >-
  Brain recordings are usually modelled separately because devices capture
  different signals at different spatial and temporal scales. A shared model
  creates a common way to evaluate and adapt representations across these
  devices, and the results suggest that pretraining across modalities can help
  especially where data are scarce, such as MEG.
limitations: >-
  These are developer-run benchmark results, not an independent replication or
  evidence of patient benefit. The model ranked first in only 6 of 28 Clinical
  task-device pairs, and some benchmark tasks can be affected by shortcuts such
  as acquisition site or word length. Pretraining also included some benchmark
  datasets, although test data were held out; the authors report one pretraining
  seed per configuration. Performance varies widely by task and device, and
  public research data do not represent every population or recording setting.
  The paper explicitly excludes diagnosis, monitoring and individual-level
  decisions without validation for the intended population, device and task.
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
sourceContext: fulltext
capturedAt: '2026-12-11T18:00:00+00:00'
draft: false
---
## Summary

Universal Brain Model (UBM) is a single transformer-based model built to process five types of human brain recordings: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI) and functional near-infrared spectroscopy (fNIRS). Each modality has a device-specific tokenizer, while a shared encoder processes the resulting tokens. During pretraining, the model reconstructs signal patches hidden from it; when a recording is paired with a stimulus, it also predicts features of what the participant saw, heard or read.

The paper reports a pretraining collection of 113,100 hours from 526 studies and 38,100 people. The authors also extend NeuralBench to cover all five devices: 74 tasks, 132 task-device pairs, 99 public datasets and 15,200 participants. The tasks cover vision, audition and language, movement, executive function, states, clinical outcomes and traits. The largest UBM model achieved the highest aggregate score on each device leaderboard and was among the top three models on 73% of task-device pairs.

The detailed results are more mixed than the overall rankings suggest. UBM ranked first on 52 of 86 pairs in the vision, audition and language, motor, and executive-function categories, but on only 6 of 28 clinical and trait pairs. For clinical tasks, it ranked first on fNIRS and between third and ninth on the other devices. Pretraining improved performance over training the same model from scratch on 112 of 132 task-device pairs. Joint pretraining across devices did not significantly reduce performance compared with single-device pretraining, and it helped significantly on MEG and iEEG.

The paper also tests image retrieval, speech decoding, seizure detection and sleep staging. Results vary by task: for example, image retrieval from EEG, MEG and fMRI was above chance but remained modest, while UBM performed strongly on some seizure-detection and speech-decoding comparisons. Scaling experiments found lower validation loss as model size and compute increased, across all five modalities.

## Why This Matters

Neuroscience data are split across recording technologies, studies and tasks. A shared model and a common benchmark could make it easier to compare methods and reuse learned representations across devices. The paper’s results also suggest that large-scale pretraining may be useful for less common modalities, although each task still needs its own evaluation.

## Caveats and Limitations

The leaderboard results are produced by the model developers and are not an independent replication or evidence of patient benefit. Aggregate scores summarize many different tasks; some task categories remain close to a dummy predictor, and UBM ranked first in only 6 of 28 clinical and trait task-device pairs.

The authors identify possible shortcuts in some benchmark tasks. For example, acquisition site can help predict clinical labels in fMRI, and word length or class ordering can affect other tasks, so a score may not always reflect decoding of the intended brain process. UBM pretraining overlaps with some benchmark datasets, though the test data for each task were held out. The study reports one pretraining seed per model configuration, and the authors note that public research datasets do not represent every population, device or experimental setting.

The paper describes UBM as a research model. It rules out clinical diagnosis, monitoring and individual-level decisions without validation for the intended population, device and task.

## Key Takeaways

- UBM uses a shared transformer encoder for EEG, MEG, iEEG, fMRI and fNIRS.
- Its reported pretraining corpus contains 113,100 hours from 526 studies and 38,100 people.
- It led the aggregate leaderboard for each device, but its results varied across tasks, particularly in the clinical and trait categories.
- Pretraining improved the model over training from scratch on most benchmark task-device pairs.
- Benchmark performance does not establish clinical utility.

## Source

- Paper PDF: [Universal Brain Model](https://github.com/facebookresearch/universal-brain/blob/main/paper%2Funiversal_brain_model.pdf)
- Project and code: [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain)
- Benchmark documentation: [NeuralBench model page](https://facebookresearch.github.io/neuroai/stable/neuralbench/models/universal_brain.html)
