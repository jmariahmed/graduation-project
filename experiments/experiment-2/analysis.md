# ClaimTrail — Experiment 2: Evidence-Grounded LLM Evaluation

**Experiment:** Evidence-Grounded LLM Evaluation  
**Model:** Google FLAN-T5-base  
**Dataset:** 3 pilot claims  
**Evaluation conditions:** Claim-only and claim-with-evidence  
**Execution environment:** Google Colab, CPU runtime
- **Google Colab notebook:** https://colab.research.google.com/drive/1vm8BBMgwW_sv-48NBNOj9MOwu3xPe7CC?usp=sharing
- **GitHub notebook:** https://github.com/jmariahmed/graduation-project/blob/9da98a06b5adcbe24833b26466bec56762d812bd/experiments/experiment-2/Experiment_2_Evidence_Grounded_LLM.ipynb

## 1. Introduction

This experiment investigated whether providing a language model with supporting evidence improves its ability to assess the accuracy of online claims.

Within ClaimTrail, an important design consideration is how users are presented with information that supports or contradicts a claim. A language model may produce an answer based on its learned parameters, but this answer may be inaccurate, incomplete or insufficiently grounded in reliable information.

Retrieval-augmented generation (RAG) offers a potential approach to this problem. By supplying relevant evidence alongside a claim, the model may be able to produce a more informed response. However, the presence of evidence does not automatically guarantee that the model will interpret it correctly or use it consistently.

This experiment therefore compared the outputs of the same model under two conditions: answering a claim without supporting evidence and answering the same claim with supporting evidence.

The experiment formed part of the technical investigation for ClaimTrail, particularly the proposed use of evidence to help users explore the context and reliability of online claims.

The research question was:

**To what extent does providing supporting evidence improve the accuracy of an LLM's assessment of online claims compared with answering without evidence?**

## 2. Experimental Objectives

The objectives were:

- To establish a baseline for claim assessment using an LLM without supporting evidence.
- To investigate whether providing evidence improves the correctness of model responses.
- To compare model outputs under evidence-free and evidence-grounded conditions.
- To identify cases where evidence improves, fails to improve or does not change the model's response.
- To examine the limitations of using an LLM as part of a claim-exploration interface.
- To identify design implications for the ClaimTrail prototype.

## 3. Methodology

### 3.1 Model Selection

Google FLAN-T5-base was selected as the language model for this pilot. The model was loaded using the Hugging Face Transformers library in Google Colab.

The model was successfully loaded and inference was conducted using a CPU runtime. The experiment therefore demonstrated that the model could be executed within the available environment without requiring a GPU.

The model was used for both experimental conditions to maintain consistency between the comparisons.

### 3.2 Dataset Construction

The pilot consisted of three claims:

| ID | Claim | Expected assessment |
|---|---|---|
| E2C01 | The Earth revolves around the Sun. | Supported |
| E2C02 | Humans use only 10 percent of their brains. | False |
| E2C03 | Antibiotics can treat viral infections. | False |

The claims were selected to represent different types of factual statements, including a supported scientific fact and two widely circulated misconceptions.

Supporting evidence was prepared for each claim using relevant informational sources. These included NASA for the Earth-related claim, MIT McGovern Institute for the brain-use misconception and the NHS for the antibiotics claim.

The evidence was provided as concise textual summaries. This allowed the experiment to focus on whether the model's output changed when supporting information was introduced.

### 3.3 Experimental Conditions

Each claim was tested under two conditions.

**Condition A: Claim-only**

The model received the claim without any supporting evidence. This condition established a baseline for the model's ability to respond using its learned knowledge.

**Condition B: Claim-with-evidence**

The model received the same claim alongside a supporting evidence summary. This condition investigated whether the additional information improved the correctness of the response.

The same model was used in both conditions. Generation was configured with `do_sample=False`, reducing variation caused by random sampling.

### 3.4 Evaluation Method

The responses were evaluated using a binary scoring approach.

| Score | Meaning |
|---|---|
| 1 | The response correctly assessed the claim. |
| 0 | The response was incorrect, ambiguous or failed to clearly assess the claim. |

The expected assessment for each claim was established before comparing the outputs.

The evaluation was manually conducted by comparing the recorded model responses against the expected assessments. This was a preliminary evaluation rather than an independently validated scoring process.

## 4. Results

### 4.1 Comparative Results

The pilot produced the following scores:

| Claim ID | Claim-only score | With-evidence score | Outcome |
|---|---:|---:|---|
| E2C01 | 1 | 1 | Correct in both conditions |
| E2C02 | 0 | 0 | Incorrect in both conditions |
| E2C03 | 0 | 1 | Improved with evidence |
| **Total correct** | **1/3** | **2/3** | **One additional correct response** |

The claim-only condition achieved an accuracy of 33.3%, while the evidence-grounded condition achieved 66.7%.

This represents an observed increase of approximately 33.3 percentage points.

The result suggests that providing evidence may improve the correctness of an LLM's claim assessments. However, the small sample size means that this finding should be interpreted as preliminary rather than conclusive.

### 4.2 Claim-Level Analysis

#### E2C01 — The Earth revolves around the Sun

The model correctly assessed the claim under both conditions.

Providing evidence did not change the correctness of the response. This suggests that the model already possessed sufficient learned knowledge to answer this straightforward scientific claim.

This result illustrates that evidence does not necessarily improve every response. Where the model already produces a correct answer, additional information may have limited measurable impact on binary accuracy.

However, the experiment did not assess whether the evidence improved the response's explanation, confidence or source attribution.

#### E2C02 — Humans use only 10 percent of their brains

The model failed to correctly reject the misconception in both conditions.

In the claim-only condition, the response repeated the misconception rather than clearly identifying it as false. In the evidence-grounded condition, the response also failed to provide a clear rejection.

This is an important finding because it demonstrates that providing supporting evidence does not guarantee that the model will use that evidence correctly.

The model may have been influenced by the familiar wording of the misconception, or it may have failed to interpret the evidence in a way that changed its response. However, the experiment did not investigate the model's internal reasoning, so these explanations remain possible interpretations rather than established causes.

This case highlights a limitation of evidence-grounded generation: the evidence must be not only relevant but also correctly interpreted by the model.

#### E2C03 — Antibiotics can treat viral infections

The model incorrectly assessed the claim in the claim-only condition.

When supporting evidence was provided, the response correctly stated that antibiotics do not work against viral infections.

This was the clearest positive outcome of the pilot. It demonstrates a case where additional evidence changed the response from incorrect to correct.

The result supports further investigation into whether evidence-grounded generation can improve assessments of claims where the model's baseline knowledge is insufficient or unreliable.

However, because only one claim demonstrated this improvement, the result cannot establish that evidence will consistently improve responses across a wider range of claims.

## 5. Discussion

### 5.1 Effect of Supporting Evidence

The overall accuracy increased from 33.3% in the claim-only condition to 66.7% in the evidence-grounded condition.

This is a positive preliminary result. It suggests that supplying relevant information can help a model produce more accurate assessments of online claims.

However, the improvement was not consistent across the three claims. One claim was correct in both conditions, one remained incorrect in both conditions and one improved when evidence was introduced.

This variation is significant. It suggests that the effect of evidence may depend on the claim itself, the quality and relevance of the evidence, and the model's ability to interpret the supplied information.

The findings therefore do not support the assumption that adding evidence will automatically produce a correct answer.

### 5.2 Evidence Grounding and Model Reliability

A key distinction in this experiment is between the availability of evidence and the successful use of evidence.

The evidence-grounded condition supplied the model with additional information, but the model did not consistently produce a correct assessment. E2C02 remained incorrect despite the inclusion of evidence.

This suggests that a reliable ClaimTrail system should not treat the presence of an evidence summary as sufficient to establish the accuracy of an LLM-generated response.

Instead, the interface should make the supporting evidence visible to users. Users should be able to inspect the source and compare it with the model's assessment rather than relying solely on the generated conclusion.

This design implication is particularly important for a project focused on helping users explore online claims. The interface should support investigation and interpretation rather than presenting the model as an unquestionable authority.

### 5.3 Implications for ClaimTrail

The experiment provides preliminary support for investigating an evidence-grounded approach within ClaimTrail.

A potential interface could display:

- The original claim.
- The model's assessment.
- A concise explanation of the assessment.
- The supporting evidence.
- The source of the evidence.
- A link allowing users to inspect the original source.

This would allow the model to assist users while keeping the underlying evidence accessible.

The experiment also suggests that ClaimTrail should avoid presenting a generated verdict without showing its evidential basis. The model's output should be treated as an aid to exploration rather than a replacement for source evaluation.

However, this experiment did not test a user interface or measure user understanding. These implications are therefore design recommendations for subsequent prototype development, not demonstrated user outcomes.

## 6. Limitations

### 6.1 Small Sample Size

The experiment evaluated only three claims. This is insufficient to establish a reliable general relationship between evidence provision and model accuracy.

The observed increase from 33.3% to 66.7% represents one additional correct response. A larger dataset would be necessary to determine whether the improvement persists across different claim categories.

### 6.2 Limited Claim Diversity

The claims focused on familiar scientific facts and misconceptions. They did not represent the full range of online claims, such as political statements, breaking news, historical claims or claims involving conflicting evidence.

The results may therefore not generalise to more complex or ambiguous topics.

### 6.3 Manual Binary Scoring

Responses were evaluated using a binary scoring system. This made the comparison straightforward, but it did not capture differences in explanation quality, uncertainty, completeness or source attribution.

A response may be factually correct while still providing a weak explanation. Similarly, a response may contain relevant information without clearly answering whether the claim is supported or false.

The evaluation therefore measured correctness at a basic level rather than the overall quality of the response.

### 6.4 Evidence Quality and Provenance

The evidence summaries were prepared from selected sources. The pilot did not systematically compare different evidence sources or assess how source quality affected the model's output.

The quality, relevance and completeness of the evidence may have influenced the results.

Future testing should preserve the original source text, record exact excerpts and URLs, and establish a consistent evidence-selection procedure.

### 6.5 Model-Specific Results

The experiment used FLAN-T5-base only. Different language models may respond differently to the same evidence.

The results therefore cannot be generalised to all LLMs or to the model that may ultimately be integrated into ClaimTrail.

### 6.6 No Independent Evaluation

The scoring was manually conducted and was not independently validated by a second evaluator.

This introduces the possibility of subjective interpretation, particularly for responses that did not clearly state whether a claim was true or false.

A more robust evaluation would use an explicit rubric and independent assessment.

## 7. Future Improvements

The following improvements would strengthen the experiment:

- Expand the dataset to include a larger number of claims across different topics.
- Include more complex claims that require interpretation of evidence.
- Define a more detailed scoring rubric covering correctness, evidence use, source attribution and uncertainty.
- Evaluate whether the model's explanation is directly supported by the supplied evidence.
- Record exact source excerpts and retain their URLs for reproducibility.
- Conduct independent scoring or compare scores from multiple evaluators.
- Compare FLAN-T5-base with additional models to determine whether the observed effect is model-specific.
- Investigate cases where evidence fails to improve the model's assessment.
- Evaluate whether the evidence-grounded approach improves users' understanding through later prototype testing.

These improvements would provide a more comprehensive evaluation of evidence-grounded claim assessment.

## 8. Conclusion

This experiment investigated whether providing supporting evidence improves an LLM's assessment of online claims compared with answering without evidence.

In the three-claim pilot, the claim-only condition achieved 33.3% accuracy, while the evidence-grounded condition achieved 66.7%. One claim improved when evidence was supplied, one remained correct in both conditions and one remained incorrect in both conditions.

The results provide preliminary evidence that supporting information can improve the correctness of an LLM's assessment. However, the inconsistent outcomes demonstrate that evidence provision alone does not guarantee reliable responses.

The experiment therefore supports further investigation of evidence-grounded generation as a potential component of ClaimTrail. It also highlights the importance of exposing sources to users, evaluating model outputs critically and avoiding reliance on generated verdicts without supporting information.

Due to the limited sample size, simple scoring method and lack of independent validation, the findings should be interpreted as an initial technical pilot rather than a conclusive evaluation.

Overall, Experiment 2 established an initial basis for investigating how evidence can be incorporated into ClaimTrail and identified important limitations that should inform the subsequent prototype and evaluation stages.
