---
title: Calibrating a brain foundation model to individual viewers
summary: >-
  This preprint tests whether a pretrained multimodal brain model, TRIBE v2, can be calibrated to predict an individual’s cortical responses while watching naturalistic movies. Across HCP (174 participants) and Spacetop (79), a population readout trained on frozen model representations improved on zero-shot predictions. Adding a participant-specific ridge regression correction further improved prediction for 169 of 174 HCP participants and 77 of 79 Spacetop participants. Gains grew with the amount of individual calibration data. The authors report that fine-tuning and low-rank adaptation did not improve on the ridge correction. The average response of other viewers to the same movies was substantially more accurate than the personalized model.
whyItMatters: >-
  The study separates improvements due to fitting a population readout from improvements due to individual calibration. It also shows why comparing with an empirical response from other viewers is useful when assessing what a brain foundation model has learned.
limitations: >-
  This is a preprint. This entry is based on the indexed abstract; the full text was not accessible for review. The reported individual gains were small relative to the advantage of averaging other viewers’ responses to the same stimuli. That empirical comparison requires responses to those movies and is not necessarily available for new stimuli. Generalization beyond these cohorts and movie stimuli remains uncertain.
authors:
  - Raphael Hauser
  - Emre Kavak
  - Young-Eun Lee
  - Manish Saggar
sourceUrl: 'https://www.biorxiv.org/content/10.64898/2026.12.10.772790v1'
sourceHost: biorxiv.org
doi: 10.64898/2026.12.10.772790
year: 2026
journal: bioRxiv
theme: Brain & Neuroscience
sourceContext: abstract-only
capturedAt: '2026-12-18T00:00:00+00:00'
draft: false
---
## Summary
This preprint tests whether a pretrained multimodal brain model, TRIBE v2, can be calibrated to predict an individual’s cortical responses while watching naturalistic movies. Across HCP (174 participants) and Spacetop (79), a population readout trained on frozen model representations improved on zero-shot predictions. Adding a participant-specific ridge regression correction further improved prediction for 169 of 174 HCP participants and 77 of 79 Spacetop participants. Gains grew with the amount of individual calibration data. The authors report that fine-tuning and low-rank adaptation did not improve on the ridge correction. The average response of other viewers to the same movies was substantially more accurate than the personalized model.

## Why This Matters
The study separates improvements due to fitting a population readout from improvements due to individual calibration. It also shows why comparing with an empirical response from other viewers is useful when assessing what a brain foundation model has learned.

## Caveats and Limitations
This is a preprint. This entry is based on the indexed abstract; the full text was not accessible for review. The reported individual gains were small relative to the advantage of averaging other viewers’ responses to the same stimuli. That empirical comparison requires responses to those movies and is not necessarily available for new stimuli. Generalization beyond these cohorts and movie stimuli remains uncertain.

## Key Takeaways
- Individual ridge calibration improved predictions in both cohorts.
- More personal data yielded larger calibration benefits.
- Other viewers’ responses to the same movies provided a stronger empirical benchmark.

## Source
- [bioRxiv version 1](https://www.biorxiv.org/content/10.64898/2026.12.10.772790v1)
- [Indexed abstract](https://biorxiv.science/record/biorxiv%3A10.64898%2F2026.12.10.772790/calibrating-a-brain-foundation-model-to-individual-viewers)
- [DOI](https://doi.org/10.64898/2026.12.10.772790)
