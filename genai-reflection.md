# Reflection on GenAI usage — Final

## AI-aided pairs

### Phase I

- André Ferdinánd — Student ID: K12522553
- Patrik Palenčár — Student ID: K52202321

### Phase II

- Xhesika Gjyla — Student ID: K12539281
- Aina Vidal i Vázquez — Student ID: K12631452

## Introduction

This document reflects on the integration of generative AI throughout both phases of our project, where we evaluated a pre-trained DenseNet121 model on the CheXpert dataset. In Phase I, we investigated the model's behavior as a black box, while in Phase II, we examined its internal representations and decision-making mechanisms. The two pairs switched roles between phases, allowing all group members to experience both AI-assisted and human-only approaches.

## Documented use

Generative AI was mainly used for two purposes: as a tool for transforming data, generating code and developing visualizations, and as a collaborator for suggesting ideas, formulating hypotheses and interpreting results.

During Phase I, AI supported exploratory data analysis and the investigation of prediction biases across different patient and acquisition characteristics. During Phase II, AI helped us explore more advanced explanation techniques, including Grad-CAM, UMAP with KNN, and Concept Activation Vectors (CAV), to investigate the AP–PA prediction gap.

## Benefits and limits

One of the main benefits of AI was the ability to obtain initial results quickly. The AI-assisted pair could explore different ideas and more complex visualization designs, while the human-only pair followed a more structured, step-by-step approach.

During Phase II, AI also helped broaden the investigation by suggesting complementary explanation techniques and supporting the development of interactive visualizations.

However, while the human-only pair spent time writing code and analyzing results, the AI-assisted pair spent considerable time validating generated code, fixing errors and verifying AI-generated interpretations.

AI was also useful for debugging environment-specific problems, Git conflicts and library incompatibilities. Nevertheless, technical challenges, including local storage limitations and dataset loading issues, required manual intervention and migration to Google Colab.

Another limitation was that AI sometimes proposed inaccurate or convincing explanations without sufficient experimental evidence.

## Comparison of investigative directions and findings

Both pairs followed the same overall research direction but developed different analytical approaches.

During Phase I, the human-only pair focused on metadata analysis and prediction patterns, while the AI-assisted pair explored subgroup differences, confounding factors and potential shortcut learning.

During Phase II, the human-only pair focused more on anatomical regions using image masking and Grad-CAM, while the AI-assisted pair investigated spatial attribution, internal representations and classifier sensitivity.

Both pairs found that border markers alone could not explain the AP–PA prediction gap. However, the human-only pair identified the potential importance of anatomical regions outside the lungs, while the AI-assisted pair discovered that projection information was strongly encoded within the model without establishing that the learned AP concept directly influenced pleural effusion predictions.

These complementary findings demonstrate the value of investigating the same problem from different perspectives.

## Human checks still required

Although AI accelerated code generation and visualization design, human oversight was essential to ensure the validity of the results.

During Phase I, we manually inspected X-ray images from extreme prediction clusters to identify common visual characteristics. Throughout both phases, we reviewed generated code, corrected errors, adjusted prompts and verified AI-generated analytical claims.

During Phase II, human verification was particularly important when interpreting unexpected results. For example, the Grad-CAM analysis contradicted our initial expectation that AP images would have higher border attribution. Furthermore, the strong separation between AP and PA representations could have been incorrectly interpreted as proof of shortcut learning.

These examples demonstrate the importance of distinguishing between what the results actually show and what AI suggests they might mean.

## Best practices and lessons learned

Throughout both phases, we improved our collaboration with AI by providing more specific instructions, dividing complex tasks into smaller steps and verifying results before continuing. We also learned to prioritize meaningful visualizations over unnecessarily complex or visually attractive designs.

Overall, AI helped us explore more ideas, implement advanced techniques and develop richer visualizations. However, human reasoning, experimental verification and critical thinking remained essential. AI was most effective as a collaborative tool rather than a replacement for independent scientific investigation.
