---
title: "Second language proficiency modulates layer and region-dependent alignment between brain activity and large language models"
summary: >-
  Kubo and colleagues examined fMRI responses in 54 native Japanese speakers
  listening to English conversations. They compared individual brain responses
  with representations from language models and related prediction accuracy to
  independently measured English listening proficiency. Overall alignment was
  highest in shallow GPT-2 layers, whereas the association with proficiency
  peaked around layers 7–9. The superior temporal sulcus was consistently
  proficiency-sensitive across GPT-2, XLNet and Llama 2.
whyItMatters: >-
  The layer that best predicts brain activity overall need not be the layer
  whose prediction tracks comprehension. An independent behavioural measure
  helps distinguish these two questions.
limitations: >-
  This is a cross-sectional association in 54 young, right-handed Japanese
  speakers learning English, not a demonstration that learning causes a change
  in neural representations. The proficiency groups were unequal in size.
  Acoustic tracking, signal quality and head motion were examined as controls;
  some associations weakened after adjustment. Model layers are not direct
  equivalents of neural processing stages.
authors:
  - Rieko Kubo
  - Shinji Nishimoto
  - Tomoya Nakai
theme: "Brain & Neuroscience"
sourceUrl: https://www.nature.com/articles/s42003-026-11645-3
sourceHost: nature.com
doi: 10.1038/s42003-026-11645-3
year: 2026
journal: "Communications Biology"
sourceContext: abstract-only
capturedAt: '2026-12-16T12:00:00+00:00'
draft: false
---
## Summary

The authors used English listening proficiency as an independent measure of comprehension. Fifty-four native Japanese speakers aged 19–32 listened to naturalistic English conversations during fMRI. The EF Standard English Test listening score provided a continuous measure of proficiency. The authors fitted individual voxelwise encoding models using representations from the 12 GPT-2 layers, then examined how prediction accuracy varied with proficiency across 148 anatomical regions. They also tested XLNet and Llama 2.

Overall prediction accuracy declined from the first to the last GPT-2 layer. The association between proficiency and alignment instead followed an inverted U, peaking near layer 8. The superior temporal sulcus was consistently associated with proficiency across the three models. The broad categorical comparison between proficiency groups did not show a significant group-by-layer interaction; the continuous regional analysis addressed a different question.

## Why This Matters

A model can predict neural responses well without that correspondence tracking successful comprehension. The distinction helps interpret which model representations may be relevant to individual differences in language understanding.

## Caveats and Limitations

The study is cross-sectional and cannot establish that language learning caused the observed alignment. Participants were young Japanese speakers listening to English; generalisation to other languages, ages or clinical populations remains untested. Some associations weakened after controlling for acoustic alignment or inter-subject correlation. The findings do not establish that a model layer implements the same computation as a brain region.

## Key Takeaways

- Overall alignment and proficiency-related alignment peaked at different model depths.
- The superior temporal sulcus showed a consistent proficiency association across three models.
- An independent behavioural measure helps interpret brain–model correspondence.

## Source

- [Published article](https://www.nature.com/articles/s42003-026-11645-3)
- DOI: [10.1038/s42003-026-11645-3](https://doi.org/10.1038/s42003-026-11645-3)
- [Earlier preprint](https://doi.org/10.1101/2025.06.17.660057)
