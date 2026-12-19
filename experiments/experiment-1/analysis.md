# Experiment 1: Multilingual Claim Retrieval Using LaBSE

**Project:** ClaimTrail  
**Experiment:** Multilingual Claim Retrieval  
**Model:** LaBSE (`sentence-transformers/LaBSE`)  
**Dataset:** 70 claim entries across 7 languages  
**Status:** Initial retrieval experiment completed; further analysis and validation ongoing.

## Notebook and Dataset

- **Google Colab notebook:** https://colab.research.google.com/drive/1mjDQMIcNjgdfq7y5zAOwW31ZIT3cpWl_?usp=sharing
- **GitHub notebook:** https://github.com/jmariahmed/graduation-project/blob/05c30269b0992bfae2723231bfadd334423843d1/experiments/experiment-1/Experiment_1_Multilingual_Retrieval.ipynb
- **Dataset:** `multilingual_dataset.csv`

## 1. Introduction

This experiment investigated whether a multilingual sentence-embedding model could retrieve semantically equivalent claims across different languages. The experiment forms part of the technical investigation for ClaimTrail, a proposed multilingual interface designed to help users explore the evolution and context of online claims.

A key technical challenge for ClaimTrail is that the same claim may appear in different languages. A retrieval system therefore needs to identify semantically related content without relying solely on exact keyword matching.

LaBSE (Language-agnostic BERT Sentence Embedding) was selected because it is designed to represent sentences from different languages in a shared embedding space. This makes it suitable for investigating cross-lingual semantic retrieval.

The experiment focused on the following question:

**How effectively can LaBSE retrieve semantically equivalent claims across multiple languages?**

## 2. Experimental Objectives

The objectives were:

- To construct a small multilingual dataset containing semantically equivalent claims.
- To generate sentence embeddings using LaBSE.
- To calculate cosine similarity between claim embeddings.
- To retrieve the most semantically similar claims for each query.
- To evaluate retrieval performance using Recall@1, Recall@3 and Recall@5.
- To identify the potential and limitations of multilingual semantic retrieval for ClaimTrail.

## 3. Dataset Construction

A dataset was created containing 10 original English claims. Each claim was translated into six additional languages: Bengali, Spanish, French, Arabic, Mandarin Chinese and Hindi.

Including the original English versions, the dataset covered seven languages.

| Dataset characteristic | Value |
|---|---:|
| Original claim families | 10 |
| Languages | 7 |
| Total claim entries | 70 |
| Dataset columns | 3 |
| Claim identifiers | C01–C10 |

Each entry contained three fields:

- `claim_id`: Identifies the original claim and its translations.
- `language`: Specifies the language of the claim.
- `claim`: Contains the claim text.

The claim identifier was used to establish which entries represented the same underlying claim meaning. This allowed retrieval results to be compared against a known set of semantically equivalent entries.

Translations were generated using the NLLB-200 distilled 600M translation model. The resulting translations were machine-generated and have not yet been comprehensively validated by fluent speakers. This is an important limitation of the dataset.

## 4. Methodology

### 4.1 Loading the model

LaBSE was loaded using the Sentence Transformers library. The model was used consistently across the dataset to produce embeddings for each claim.

### 4.2 Generating sentence embeddings

The text from the `claim` column was passed to LaBSE using the `encode()` method.

Each claim was represented as a vector containing 768 dimensions.

The resulting embedding matrix had the shape:

`(70, 768)`

This indicated that embeddings were successfully generated for all 70 claim entries.

### 4.3 Calculating cosine similarity

Cosine similarity was used to compare the embeddings. It measures the similarity between two vectors based on the angle between them.

A higher cosine similarity value indicates that two sentence embeddings are closer in the shared embedding space.

The similarity matrix was calculated for all claim entries. Self-matches were excluded by setting the diagonal values to -1, ensuring that a query did not retrieve itself as its most relevant result.

### 4.4 Retrieving the top results

For each of the 70 claim entries, the five highest-scoring results were retrieved.

This generated:

70 queries × 5 retrieved results = 350 retrieval results.

The retrieved results included the query claim, query language, result claim, result language, rank and cosine similarity score.

### 4.5 Evaluation metrics

Retrieval performance was evaluated using Recall@1, Recall@3 and Recall@5.

Recall@K measures the proportion of relevant items retrieved within the first K results.

For this dataset, each query had six other relevant entries: the translations of the same claim into the remaining six languages.

The recall calculation was therefore based on the known claim identifiers.

## 5. Results

The initial retrieval run produced the following results:

| Metric | Result |
|---|---:|
| Recall@1 | 16.67% |
| Recall@3 | 50.00% |
| Recall@5 | 83.33% |

### 5.1 Recall@1

Recall@1 was 16.67%.

This indicates that, on average, the first retrieved result accounted for one-sixth of the six relevant cross-language entries for each query.

The relatively low value reflects the fact that only one result could be retrieved at rank one, while each query had six relevant translations.

### 5.2 Recall@3

Recall@3 was 50.00%.

This indicates that the first three retrieved results contained half of the relevant items, on average.

The increase from Recall@1 suggests that relevant cross-language matches were often present further down the ranked retrieval list.

### 5.3 Recall@5

Recall@5 was 83.33%.

This indicates that the top five retrieved results contained five of the six relevant cross-language entries on average.

The maximum possible Recall@5 for this dataset was 83.33%, because each query had six relevant entries while only five results were retrieved.

Therefore, the Recall@5 result reached the theoretical maximum possible under the chosen top-five retrieval setting.

## 6. Interpretation

The initial results suggest that LaBSE can retrieve semantically equivalent claims across languages within this controlled dataset.

The increase in recall as the retrieval depth increased indicates that relevant translations were generally present within the top-ranked results. This provides preliminary support for the use of multilingual sentence embeddings as a retrieval component in ClaimTrail.

The experiment also demonstrated that the model could represent claims written in different scripts within a shared embedding space. This was relevant to the project because the intended interface aims to support users exploring claims across language boundaries.

However, these results should be interpreted as a preliminary technical evaluation rather than evidence of general multilingual fact-checking performance.

The dataset contained controlled translations of a small number of claims. It did not yet represent the full complexity of online claim histories, where claims may be paraphrased, altered, disputed or presented with different contextual information.

## 7. Limitations

Several limitations were identified.

### 7.1 Dataset size

The dataset contained only 10 original claim families. This limits the diversity of the evaluation and means that the results may not generalise to a larger or more varied collection of online claims.

### 7.2 Machine-generated translations

The translations were generated using NLLB-200. Although the translated entries were successfully produced, they have not been comprehensively reviewed by fluent speakers.

Translation errors or unnatural phrasing could influence the similarity scores and retrieval rankings.

### 7.3 Controlled claim equivalence

The dataset used claim identifiers to establish known equivalence between translations. This creates a controlled evaluation environment.

Real-world claims may contain paraphrases, partial matches, changes in wording or differences in meaning. These were not comprehensively represented in this experiment.

### 7.4 Limited evaluation metrics

The initial evaluation focused on Recall@1, Recall@3 and Recall@5. Additional metrics and language-specific analysis will be considered during the wider analysis stage.

### 7.5 Retrieval is not verification

The experiment evaluated semantic retrieval rather than factual correctness.

A high similarity score does not establish that a claim is true, false or supported by evidence. LaBSE identifies semantic relationships between text; it does not independently verify the factual accuracy of the claims.

## 8. Relevance to ClaimTrail

This experiment provides an initial technical basis for the multilingual retrieval component of ClaimTrail.

The results suggest that sentence embeddings could be used to identify equivalent claim content across languages. This could support a future interface in which users explore related claims and compare their appearances across different language contexts.

The experiment does not demonstrate a complete claim-history system. Further work is required to incorporate source information, evidence, temporal relationships, contextual changes and claim verification.

The results will inform the design of the ClaimTrail prototype, particularly the retrieval component and the way multilingual claim relationships are presented to users.

## 9. Conclusion

The experiment successfully generated LaBSE embeddings for 70 claim entries across seven languages and retrieved the top five semantically similar entries for each query.

The initial evaluation produced Recall@1 of 16.67%, Recall@3 of 50.00% and Recall@5 of 83.33%.

Within the controlled dataset, the results indicate that LaBSE was able to retrieve semantically equivalent translations across languages. However, the limited dataset size, machine-generated translations and controlled claim structure mean that the findings should be treated as preliminary.

Further analysis, translation validation and evaluation using more diverse claim content will be necessary before drawing broader conclusions about the suitability of multilingual semantic retrieval for ClaimTrail.
