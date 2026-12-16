---
title: "Generative causal testing bridges data-driven models and scientific theories in language neuroscience"
summary: >-
  Antonello and colleagues introduce generative causal testing (GCT), a way
  to turn language-model predictions of fMRI responses into testable verbal
  hypotheses. They fitted voxelwise encoding models to about 20 hours of
  narrative listening in three people, generated short descriptions of the
  language features predicted to drive each voxel, and used an LLM to write
  new stories targeting those descriptions. In follow-up scans, 41 of 51
  selected voxels showed increased responses to their target paragraphs;
  the average increase was 0.198 standard deviations per repetition time
  relative to other paragraphs. Responses to related descriptions overlapped,
  so the descriptions do not uniquely label a voxel's function.
whyItMatters: >-
  GCT moves beyond prediction on existing data by testing model-derived
  hypotheses with newly generated stimuli and independent measurements of
  brain responses. The approach also helped distinguish two of three
  place-related regions in a targeted comparison and identify candidate
  small regions in prefrontal cortex.
limitations: >-
  The single-voxel experiment involved three participants and the micro-region
  and language-network experiments involved two. The authors selected well
  predicted, stable voxels, and success depends on the encoding models and
  generated stimuli. Related semantic features can co-occur; changing a
  paragraph does not isolate a single feature or establish a unique neural
  mechanism. The follow-up stimuli were read rather than listened to.
  Failure to separate regions does not prove they are functionally identical.
authors:
  - Richard J. Antonello
  - Chandan Singh
  - Shailee Jain
  - Aliyah Hsu
  - Sihang Guo
  - Jianfeng Gao
  - Bin Yu
  - Alexander G. Huth
theme: "Brain & Neuroscience"
sourceUrl: https://www.nature.com/articles/s41593-026-02526-3
sourceHost: nature.com
doi: 10.1038/s41593-026-02526-3
year: 2026
journal: "Nature Neuroscience"
sourceContext: fulltext
capturedAt: '2026-12-16T00:00:00+00:00'
draft: false
---
## Summary

Large language model representations can predict fMRI responses to language, but it is difficult to tell which properties of the language account for a prediction. Generative causal testing (GCT) turns a predictive model into a source of hypotheses and tests them with new stimuli in a follow-up scan.

The authors fitted regularised linear encoding models for individual voxels in three healthy participants using approximately 20 hours of narrative listening per person. They used LLaMA and OPT features, evaluated predictions on held-out data, and compared model agreement. An instruction-tuned LLM summarised word sequences with high predicted responses into short explanations. Synthetic text was then checked against the encoding model before the team generated coherent stories whose paragraphs targeted different explanations.

In follow-up fMRI experiments, 17 selected voxels per participant were tested. Across the three people, 41 of 51 voxels responded more to their intended paragraphs than to other paragraphs; the mean increase was 0.198 standard deviations per repetition time. Responses often overlapped for related explanations. Agreement between the two encoding models on which word sequences were most predictive was associated with stronger responses to the generated paragraphs.

The researchers extended the approach to established regions of interest and to candidate small prefrontal regions. In a comparison of three place-related regions, paragraphs about location names selectively drove retrosplenial cortex and paragraphs about unappetising food selectively drove the parahippocampal place area. A spatial-directions explanation drove all three. In two participants, attempts to separate language-network regions with generated stimuli were unsuccessful; this is evidence of similarity under these tests, not proof of identical functions.

## Why This Matters

GCT provides an experimental route from an opaque prediction to a concise hypothesis that can be challenged with new language stimuli. It may help researchers investigate fine-grained functional selectivity while keeping the distinction between predictive accuracy and explanation explicit.

## Caveats and Limitations

The study used three participants for single-voxel tests and two for the micro-region and language-network analyses. Voxels were selected for prediction quality and stability, so the results do not establish general performance across the brain or population. The original data involved listening, whereas follow-up driving stories were presented visually.

A phrase can capture one of several overlapping features that drive a voxel. Generated paragraphs may differ in more than the intended feature, and results depend on the encoding models and stimulus generation. The experiments support hypotheses about responses to the tested stimuli; they do not identify a unique neural mechanism or a complete meaning for each voxel. Investigators were not blinded to allocation.

## Key Takeaways

- GCT generates natural-language hypotheses from encoding models, then tests them with newly generated stimuli and fMRI.
- Most selected voxels responded more to their intended paragraphs, but related explanations often overlapped.
- Stability across encoding models was associated with more successful driving.
- Targeted tests distinguished two of three place-related regions; negative tests cannot establish functional equivalence.

## Source

- DOI: [10.1038/s41593-026-02526-3](https://doi.org/10.1038/s41593-026-02526-3)
- [Open article](https://www.nature.com/articles/s41593-026-02526-3)
- [Code and newly collected fMRI data](https://github.com/microsoft/automated-brain-explanations)
