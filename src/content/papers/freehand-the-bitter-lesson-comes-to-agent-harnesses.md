---
title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses'
summary: >-
  The authors compare Freehand, a minimal agent harness that leaves task
  strategy, execution and working-memory management to the model, with vendor
  and open-source harnesses. Across 11 frontier-model benchmark settings,
  Freehand outscored the vendor harnesses by an average of 5.1 percentage
  points and cost 49% less per task. The result reversed for three
  lower-tier models tested on one benchmark.
whyItMatters: >-
  The same structure can help one model and hinder another. The paper applies
  the Bitter Lesson to the software around the model and suggests testing
  workflow defaults against the model and task rather than assuming more
  scaffolding always helps.
limitations: >-
  The preprint compares specific high-reasoning models, harness versions
  and benchmark configurations. The lower-tier comparison covers one
  benchmark, and the controlled ablations cover one model on two benchmarks.
  Benchmark scores, costs and times do not establish production reliability,
  security or safe handling of irreversible actions.
authors:
  - Zezi Zeng
  - Yuke Zhao
  - Muzhao Tian
  - Yifan Yang
  - Qi Dai
  - Bei Liu
  - Kai Qiu
  - Bohan Zhuang
  - Jihua Zhu
  - Chong Luo
sourceUrl: 'https://arxiv.org/html/2612.02442v1'
sourceHost: arxiv.org
doi: 10.48550/arXiv.2612.02442
year: 2026
journal: arXiv preprint
sourceContext: fulltext
capturedAt: '2026-12-07T00:00:00.000Z'
draft: false
---
## Summary

An agent harness is the software that connects a model to its tools and maintains the task state. This paper asks whether strong models benefit when the harness stops prescribing how to work. Freehand keeps a short prompt, a general execution interface and feedback on resource use. It lets the model decide how to approach the task and when to condense its working history.

### What the authors tested

The main study compares Freehand with vendor and open-source harnesses on five benchmark suites covering systems tasks, scientific computing, research and engineering, graphical interfaces and enterprise workflows. Two frontier model families were tested on all five suites, with a third tested on one. The authors report official task scores, per-task cost at standardised prices and normalised runtime. They also ran a controlled timing comparison.

### What they found

Against the vendor harnesses, Freehand scored higher in all 11 frontier-model settings, averaging **5.1 percentage points higher** at **49% lower mean per-task cost**. It was fastest on average, not on every model–benchmark pairing. In a separate comparison on Terminal-Bench 4, the vendor harnesses scored **5.1–6.7 points higher** than Freehand for three lower-tier models.

In two ablations with a single frontier model, replacing model-directed history management with threshold-based compaction raised cost without a detectable score change. Restoring a vendor's prompt and tool suite together reduced scores and raised cost. This second comparison does not isolate the prompt from the tool suite.

## Why this matters

The results suggest that a useful scaffold can become overhead as a model improves. They also distinguish two effects that are easy to conflate: flexibility in how a model carries out a task, and a cheaper way to manage a long working history.

## Caveats and limitations

These are benchmark results from a preprint, not a general rule that minimal harnesses are better. The lower-tier reversal was tested on one benchmark, and the ablations covered only one model on two benchmarks. The performance measures do not establish production reliability or whether less procedural guidance is appropriate when actions have real-world consequences. Prescribing a workflow and enforcing permissions are different design choices.

## Source

[Zeng et al. (2026), arXiv:2612.02442v1](https://arxiv.org/html/2612.02442v1)
