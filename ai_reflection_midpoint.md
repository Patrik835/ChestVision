# Reflection on GenAI usage — Midpoint

## Phase I — AI-aided pair

- André Ferdinánd — Student ID: K12522553
- Patrik Palenčár — Student ID: K52202321

## Introduction

During Phase I, we evaluated a pre-trained DenseNet121 model on the CheXpert dataset as a black box. Our goal was to understand its prediction behavior across different patient characteristics and X-ray acquisition conditions. We worked in two pairs: one used generative AI as an active part of the investigation, while the other conducted a human-only exploratory analysis.

## Documented use

Generative AI was used for two main purposes: as a tool for transforming data, generating code and developing visualizations, and as a collaborator for suggesting ideas, formulating hypotheses and interpreting results. AI supported the analysis of subgroup differences, potential confounding factors and possible shortcut learning.

## Benefits and limits

AI helped the AI-aided pair obtain initial results quickly and explore more complex visualization designs. The human-only pair followed a more structured, step-by-step approach and spent more time developing the initial analysis.

However, while the human-only pair spent time writing code and analyzing plots, the AI-aided pair spent considerable time checking generated code, correcting errors and verifying AI-generated interpretations. AI was also useful for troubleshooting environment-specific problems, Git conflicts and library incompatibilities.

One limitation was that AI sometimes suggested inaccurate explanations of plots or numerical results without sufficient evidence. Its interpretations therefore required careful review.

## Comparison of investigative directions and findings

Both pairs investigated prediction differences related to patient metadata and X-ray acquisition conditions. The human-only pair used scatter plots and UMAP of model outputs to explore patterns associated with projection type and support devices. The AI-aided pair investigated false positive rates, age-related confounding, images labeled No Finding and the possible influence of border markers.

Both approaches identified AP–PA projection as an important factor associated with model predictions. The AI-aided border-masking experiment suggested that border markers alone could not explain the prediction gap, leaving an open question for Phase II.

## Human checks still required

Human oversight was essential to ensure that the results were valid. We manually inspected X-ray images from extreme prediction clusters to identify common visual characteristics. We also reviewed and modified generated code, refined prompts and checked AI-generated analytical claims against the actual results.

## Lessons learned

AI was useful for brainstorming, coding and exploring visualization alternatives, but its suggestions could not be accepted without verification. Clear prompts, incremental implementation and direct inspection of the results helped us use AI more effectively.
