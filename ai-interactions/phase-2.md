# Phase II AI Interaction Record

## 1. Tool and Setup

We used ChatGPT (OpenAI) for brainstorming, code generation, debugging, visualization design and interpretation. We shared our Phase I notebook and the assignment requirements. We ran the generated code ourselves in Google Colab using the same pretrained DenseNet121 model and CheXpert dataset as in Phase I. We then shared the executed notebook with ChatGPT for analysis.

## 2. Important Prompts

The prompts below are reconstructed analytical formulations of the topics discussed during Phase II, not verbatim chat quotations. They should be checked against the actual interaction history before being submitted as a record of prompts used.

| Stage (reconstructed) | Prompt | What it led to |
| Research direction | Phase I showed that the AP–PA prediction gap remains after border masking. How can we investigate the underlying reasons using internal model information? | Established the research direction for Phase II. |
| Method selection | Which explanation techniques would complement each other and provide insights beyond the Phase I analysis? | Selection of Grad-CAM, UMAP + KNN and CAV. |
| Experimental design | How can we investigate whether the model learns projection information without confusing it with actual disease features? | Focus on the No Finding subset and internal representations. |
| Visualization design | How can we visualize differences between AP and PA across network layers rather than examining individual images? | Layerwise representation analysis and interactive visualizations. |
| Implementation | How can we ensure that the nearest-neighbor results are not influenced by class imbalance or images from the same patient? | Chance-adjusted agreement and exclusion of same-patient neighbors. |
| Critical evaluation | Does strong separation between AP and PA representations necessarily mean that the model uses projection information for disease prediction? | Distinction between learned information and its direct use by the classifier. |
| Interpretation | How can we explain the apparently contradictory findings from Grad-CAM, KNN and CAV? | Combined analysis and consideration of alternative explanations. |
| Visualization refinement | Which visualizations provide the strongest scientific evidence, and which are redundant or unnecessary? | Selection of four complementary visualizations for the presentation. |
| Comparative analysis | Where do the human-only and AI-aided findings agree, and what did each approach discover that the other overlooked? | Identification of complementary anatomical and representation-level findings. |

## 3. How AI Suggestions Affected Our Analysis

- **Grad-CAM:** AI suggested comparing attribution across AP and PA images rather than relying on individual examples. Contrary to our expectation, AP images showed less relative border attribution.
- **UMAP + KNN:** AI suggested examining features across network layers. We found that the model strongly distinguishes AP from PA images internally.
- **CAV:** AI suggested comparing the learned AP concept direction with the effusion classifier. The alignment was close to zero, showing that strong projection decoding alone is not proof of shortcut learning.
- **Combined analysis:** Correlation plots helped connect the findings from all three techniques.

## 4. Accepted, Modified and Rejected Suggestions

| Suggestion | Decision | Why |
| Three complementary explanation techniques | Accepted | Addressed different aspects of the same research question. |
| Individual Grad-CAM examples | Extended | Added group comparisons and confidence intervals. |
| UMAP visualization | Extended | Added KNN analysis and chance baselines for stronger evidence. |
| Local execution | Modified | Moved to Colab because of insufficient disk space. |
| Present all generated visualizations | Not selected | Prioritized meaningful findings over visual complexity. |
| Treat projection separation as proof of shortcut learning | Rejected as a conclusion | The evidence did not establish direct use of the learned AP direction. |

## 5. Failure Patterns We Observed

- **Environment assumptions:** Local package installation failed due to insufficient disk space, and dataset paths required adjustments.
- **Code errors:** The nearest-neighbor gallery encountered a Pandas column-access conflict that needed correction.
- **Interpretation risks:** High projection decoding accuracy could be mistaken for proof of shortcut learning. The CAV results showed why this conclusion would be too strong.
- **Visual complexity:** Some interactive plots were less useful for the presentation than simpler quantitative plots.

AI was most helpful for suggesting new methods, generating code and connecting the findings. Human verification remained necessary. Our contradicted hypotheses were meaningful experimental results, not failures of the techniques.

## 6. Emerging Best Practices

1. Share previous findings and clear requirements with AI.
2. Run and check generated code step by step.
3. Use statistical controls and robustness checks.
4. Provide actual outputs before asking AI to interpret results.
5. Question AI suggestions and avoid unsupported conclusions.
6. Select visualizations based on their findings, not just their appearance.

_This record summarizes our Phase II interactions. Development time was not systematically measured, so we do not claim a quantified productivity improvement._
