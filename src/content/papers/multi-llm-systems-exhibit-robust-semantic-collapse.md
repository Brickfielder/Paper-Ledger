---
title: 'Multi-LLM Systems Exhibit Robust Semantic Collapse'
summary: >-
  This study tests whether interacting language models sustain open-ended
  conceptual exploration or gradually return to a narrow semantic range. In
  topic-free, inference-only simulations, three LLM instances interact over
  repeated rounds using short-term dialogue and long-term memory. Across ten
  foundation models and 73 experimental conditions, the authors report a
  recurring split: vocabulary keeps growing, but semantic movement within a
  run slows and independently initialized runs remain relatively close in
  meaning. In the five-model, 1,000-round baseline (15 runs), the late-stage
  semantic distance from the beginning was modest, and normalized Vendi scores
  fell from early to late phases. Topic-matched Reddit discussions showed
  greater semantic diversity than the model conversations. Thirteen tested
  interventions—including temperature changes, prompt and persona changes,
  different agent populations, model mixing, activation steering, orchestration
  frameworks, and diversity-targeted reinforcement learning—did not reliably
  increase coherent within-run semantic exploration. The authors propose
  autoregressive feedback that reinforces previously dominant representations
  as a candidate mechanism, supported by transcript-level and attention-head
  analyses.
whyItMatters: >-
  The paper questions the assumption that adding agents automatically creates
  more independent ideas. In closed generative loops, different wording may
  give an impression of novelty even while the underlying ideas stay similar.
  This matters for applications such as brainstorming, autonomous research, or
  creative systems that depend on sustained exploration. It also offers
  measurable distinctions between lexical novelty, semantic movement within a
  conversation, and separation across independent runs.
limitations: >-
  This is an arXiv preprint, and its main result concerns controlled
  inference-only simulations with no predefined task or external information
  entering the loop; these are not representative of every deployed agent
  system or ordinary human–AI collaboration. The baseline focuses on five
  models in 15 long runs, while intervention tests use limited replicates and
  only one or a small number of implementations per strategy. The authors
  explicitly note that untested approaches may mitigate the effect and that
  results from ten current models do not establish the same dynamics for future
  models. Semantic diversity is a proxy for breadth of exploration, not a
  measure of correctness, usefulness, creativity, or scientific discovery.
  The proposed information-theoretic and autoregressive explanations are
  interpretive and candidate mechanisms, not a formal theory or proof that
  collapse is inevitable.
authors:
  - Weiyi Kong
  - Shiyang Lai
  - Jinghua Piao
  - James Evans
sourceUrl: 'https://arxiv.org/abs/2605.17193'
sourceHost: arxiv.org
doi: 10.48550/arXiv.2605.17193
year: 2026
journal: arXiv preprint
sourceContext: fulltext
capturedAt: '2026-12-02T00:00:00.000Z'
draft: false
---
## Summary
The paper asks whether a group of language models can keep exploring new ideas when they repeatedly respond to one another, or whether the group gradually settles into a narrow range of meanings. The authors call the second pattern **semantic collapse**. Their key distinction is between lexical variety (new words and phrasing) and semantic variety (new ideas or conceptual territory): a conversation can keep using different language while revisiting much the same ground.

### How the study was run
The main setup uses three model instances that take turns in randomized order. They have no assigned task, role, or reward. A separate referee model routes messages between agents; it handles interaction metadata and is not presented as a source of conversational content. Agents have a short conversation buffer and a long-term retrieval memory containing their prior interaction history.

The authors first run five models—GPT-5.6-Terra, Claude Sonnet 5, GPT-4-mini, DeepSeek-V3, and Phi-4—through three independent 1,000-round simulations each, for 15 baseline runs. Across the wider study, they examine ten models and 73 conditions, including shorter runs and changes to the interaction setup.

They track semantic diversity within each run and separation between independent runs, alongside measures of vocabulary growth and semantic support. A topic-matched sample of Reddit discussions provides a human comparison with similar discussion topics and token budgets. The measurements are intended to capture the breadth and movement of generated content; they do not measure whether an idea is true or useful.

### What they found
In the baseline runs, semantic trajectories moved away from their starting point early and then settled into a relatively narrow range. The average cosine distance between the final 500 rounds and the first 10 rounds was 0.192. The normalized Vendi Score, another measure of the breadth and evenness of semantic content, decreased modestly from early to late stages. Independent runs also remained relatively close in semantic space.

At the same time, the conversations continued to produce new words. The paper therefore reports a lexical–semantic split: surface-level vocabulary kept accumulating, while the underlying ideas showed less expansion. The matched Reddit discussions had higher within-conversation semantic diversity and Vendi Scores than the model conversations.

The authors tested 13 interventions, including different decoding temperatures and output lengths, prompts and personas, memory changes, different numbers and mixtures of models, less safety-tuned model variants, sycophancy-focused activation steering, agent frameworks, external semantic perturbations, and reinforcement learning explicitly optimized for diversity. None reliably improved coherent semantic exploration within a run. Temperature increases could greatly expand vocabulary while semantic diversity remained low or even fell. Diversity-targeted reinforcement learning increased between-run differences in one analysis, but the transcripts often became repetitive or nonsensical, so the authors did not consider that a meaningful recovery of exploration.

Transcript analyses and white-box attention-head diagnostics suggest a possible mechanism: autoregressive feedback may make already prominent representations easier to retrieve and reinforce, limiting the development of new semantic directions. The authors present this as a candidate explanation, rather than proof that a single mechanism causes the observed pattern.

## Why This Matters
Multi-agent systems are often used to encourage a range of perspectives. This study suggests that a group of models sharing a closed feedback loop may not provide as much conceptual independence as its varied wording implies. That is relevant to autonomous agents, group brainstorming, and AI-supported research, where the goal is not only to produce text but to discover ideas outside the current line of thought.

The paper is also useful because it separates three things that are easy to conflate: growing vocabulary, movement into new semantic territory within a conversation, and diversity between separate conversations. More lexical novelty alone does not show that a system is exploring more ideas.

## Caveats and Limitations
These are controlled, topic-free simulations in which the agents do not receive new information from the outside world. They are not a direct test of every multi-agent architecture, task-directed workflow, retrieval system, or human–AI collaboration. External evidence, structured tasks, and human contributions could change the dynamics.

Although the study evaluates ten models and many conditions, the authors note that each intervention is only one or a limited set of implementations from a much larger design space. The evidence does not rule out better interventions, and it does not show that future models will behave the same way. The authors also caution that their information-theoretic analogies are not a formal theory. Finally, semantic diversity is only a proxy for breadth of expression: this study does not establish effects on factual accuracy, usefulness, creativity, or scientific output.

## Key Takeaways
- In these closed-loop simulations, wording continued to diversify while the meanings explored became comparatively constrained.
- Adding agents or varying the surface form of their outputs did not reliably produce sustained semantic exploration.
- One diversity-focused training intervention increased between-run differences, but often through incoherent repetition rather than broader within-run exploration.
- The result is limited to the tested setups and models; the study does not show that semantic collapse is inevitable in all multi-agent systems.

## Source
- Kong, W., Lai, S., Piao, J., & Evans, J. (2026). *Multi-LLM Systems Exhibit Robust Semantic Collapse* (v3). arXiv:2605.17193. https://arxiv.org/abs/2605.17193
