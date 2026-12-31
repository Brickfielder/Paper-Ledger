---
title: 'The Three-Body Problem is Computationally Hard'
summary: >-
  Doron-Arad and Mossel show that predicting the distance between two bodies
  in a Newtonian three-body system is PSPACE-hard in the worst case. Their
  construction encodes quantified Boolean formulas in gravitational
  interactions. The hardness persists for very coarse approximations,
  rational inputs and collision-free planar trajectories at a fixed
  prediction time. They report formal verification in Lean.
whyItMatters: >-
  This gives a computational complexity perspective on a classical mechanics
  problem. It distinguishes the existence of numerical approximations from
  the possibility of a general efficient algorithm.
limitations: >-
  The result concerns specially constructed worst-case inputs. It does not
  imply ordinary astronomical simulations are always intractable. The
  conclusion about polynomial-time algorithms depends on the widely held
  assumption that P differs from PSPACE. This is an arXiv preprint.
authors:
  - Ilan Doron-Arad
  - Elchanan Mossel
sourceUrl: 'https://arxiv.org/abs/2612.22767'
sourceHost: arxiv.org
doi: 10.48550/arXiv.2612.22767
year: 2026
journal: arXiv
theme: AI & Cognition
sourceContext: fulltext
capturedAt: '2026-12-31T00:00:00+00:00'
draft: false
---
## Summary
The authors reduce the evaluation of quantified Boolean formulas to predicting a distance in a three-body system. Gravitational deflections implement logical operations. A polynomial-time algorithm that approximated the distance even within an exponentially large factor would imply P = PSPACE.

## Why This Matters
The construction connects continuous physical dynamics to the limits of computation, even with a fixed prediction time.

## Caveats and Limitations
This is a worst-case complexity result. It does not rule out efficient methods for restricted or typical systems. The paper reports AI assistance in finding the proof and formal verification in Lean.

## Key Takeaways
- The result is PSPACE-hardness, not a claim that every orbit is hard to simulate.
- The construction uses rational inputs and can avoid collisions in the plane.
- The revised preprint is version 2.

## Source
- [Full PDF](https://arxiv.org/pdf/2612.22767v2)
- [arXiv record](https://arxiv.org/abs/2612.22767)
