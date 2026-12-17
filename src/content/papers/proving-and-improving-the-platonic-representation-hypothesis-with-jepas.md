---
title: Proving and Improving the Platonic Representation Hypothesis with JEPAs
summary: >-
  The paper studies the Platonic Representation Hypothesis: whether models trained on different sensory modalities can recover similar underlying representations of the world. The authors analyze joint embedding predictive architectures (JEPAs), which learn by bringing representations of related observations together while preventing collapse to a constant. In an idealized finite-world setting, they show that independently trained encoders can recover the same geometry up to a rotation under assumptions about the observations, positive pairs and optimal solutions. They emphasize that the choice of positive pairs matters: two independently generated descriptions of the same image can share the underlying scene, whereas two corruptions of one caption also share caption-specific details. In experiments, text encoders trained on independently generated captions align well with visual representations and can learn more efficiently than next-token models in the tested setup. The authors also investigate image and video representations and alignment between modalities.
whyItMatters: >-
  The work connects a broad claim about shared representations to a concrete training objective and explains why how training pairs are constructed can matter as much as the modality. It offers a way to test alignment without assuming that language-model scale alone produces a shared geometry.
limitations: >-
  The proof relies on idealized assumptions, including compatible data distributions and conditions on the population optimum; it does not establish that arbitrary real-world training runs converge to the same representation. The results depend on the positive-pair construction, visual reference encoder and alignment metric. Some large-scale experiments have limited replication, and representational alignment is not evidence of general intelligence or identical reasoning.
authors:
  - Randall Balestriero
  - Yann LeCun
sourceUrl: 'https://arxiv.org/abs/2610.39302'
sourceHost: arxiv.org
doi: 10.48550/arXiv.2610.39302
year: 2026
journal: arXiv
sourceContext: fulltext
capturedAt: '2026-12-17T00:00:00+00:00'
draft: false
---
## Summary
The paper studies the Platonic Representation Hypothesis: whether models trained on different sensory modalities can recover similar underlying representations of the world. The authors analyze joint embedding predictive architectures (JEPAs), which learn by bringing representations of related observations together while preventing collapse to a constant. In an idealized finite-world setting, they show that independently trained encoders can recover the same geometry up to a rotation under assumptions about the observations, positive pairs and optimal solutions. They emphasize that the choice of positive pairs matters: two independently generated descriptions of the same image can share the underlying scene, whereas two corruptions of one caption also share caption-specific details. In experiments, text encoders trained on independently generated captions align well with visual representations and can learn more efficiently than next-token models in the tested setup. The authors also investigate image and video representations and alignment between modalities.

## Why This Matters
The work connects a broad claim about shared representations to a concrete training objective and explains why how training pairs are constructed can matter as much as the modality. It offers a way to test alignment without assuming that language-model scale alone produces a shared geometry.

## Caveats and Limitations
The proof relies on idealized assumptions, including compatible data distributions and conditions on the population optimum; it does not establish that arbitrary real-world training runs converge to the same representation. The results depend on the positive-pair construction, visual reference encoder and alignment metric. Some large-scale experiments have limited replication, and representational alignment is not evidence of general intelligence or identical reasoning.

## Key Takeaways
- The theoretical alignment result is up to a rotation and depends on the stated assumptions.
- Independent views of the same scene can discourage reliance on details specific to one caption.
- In one matched-corpus experiment, the good-view JEPA reached similar alignment to next-token training with fewer training samples; the training recipes differed.
- Alignment scores measure similarity to a reference representation, not general reasoning ability.

## Source
- [Full text, version 1](https://arxiv.org/html/2610.39302v1)
- [arXiv record](https://arxiv.org/abs/2610.39302)
- [DOI](https://doi.org/10.48550/arXiv.2610.39302)
