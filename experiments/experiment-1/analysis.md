# Experiment 1: Multilingual Claim Retrieval Using LaBSE

**Project:** ClaimTrail  
**Experiment:** Multilingual Claim Retrieval  
**Model:** LaBSE (`sentence-transformers/LaBSE`)  
**Dataset:** 70 claim entries across 7 languages  

## Notebook and Dataset

- **Google Colab notebook:** https://colab.research.google.com/drive/1mjDQMIcNjgdfq7y5zAOwW31ZIT3cpWl_?usp=sharing
- **GitHub notebook:** https://github.com/jmariahmed/graduation-project/blob/05c30269b0992bfae2723231bfadd334423843d1/experiments/experiment-1/Experiment_1_Multilingual_Retrieval.ipynb
- **Dataset:** [multilingual_dataset.csv](./multilingual_dataset.csv)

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

### 4.1 Model Selection

LaBSE (Language-agnostic BERT Sentence Embedding) was selected for this experiment because it is designed to represent sentences from different languages within a shared semantic embedding space. This makes it suitable for investigating whether claims expressed in different languages can be retrieved based on meaning rather than exact keyword overlap.

The model was accessed using the `sentence-transformers` library. Each claim was converted into a numerical embedding with 768 dimensions. These embeddings were then compared using cosine similarity.

### 4.2 Dataset Preparation

The dataset consisted of 10 original English claim statements. Each statement was translated into Bengali, Spanish, French, Arabic, Mandarin Chinese and Hindi. Including English, this produced 70 claim entries across seven languages.

Each claim family was assigned a unique identifier from C01 to C10. This identifier was used as the ground-truth label for semantic equivalence. For example, all seven language versions of C01 represented the claim that the Earth revolves around the Sun.

The dataset was designed as a small controlled experiment. By using the same underlying claim across multiple languages, it was possible to investigate whether the retrieval system could identify semantically equivalent statements despite differences in language and wording.

### 4.3 Embedding Generation and Retrieval

LaBSE was used to generate embeddings for all 70 claims. Cosine similarity was calculated between the query embedding and the embeddings of the other claim entries.

For each query, the five highest-ranking results were retrieved. The original query entry was excluded from its own results.

The retrieval process generated 350 results in total, corresponding to 70 queries with five retrieved items per query.

### 4.4 Evaluation Metrics

Retrieval performance was evaluated using Recall@1, Recall@3 and Recall@5.

Recall@K measures the proportion of relevant items retrieved within the first K results. In this experiment, relevant items were defined as other language versions belonging to the same claim identifier.

Each query had six other semantically equivalent entries available in the dataset. Therefore, the maximum possible recall at K=5 was 5/6, or approximately 83.33%. This is an important constraint when interpreting Recall@5.

The evaluation was intended to measure the model's ability to retrieve equivalent claims across languages within a small controlled dataset.

## 5. Results

### 5.1 Overall Retrieval Performance

![Experiment 1 Recall Performance](recall_performance.png)

*Figure 1. Recall@1, Recall@3 and Recall@5 for multilingual claim retrieval using LaBSE.*

The experiment produced the following results:

| Evaluation Metric | Result |
|---|---:|
| Recall@1 | 16.67% |
| Recall@3 | 50.00% |
| Recall@5 | 83.33% |
| Total claim entries | 70 |
| Claim families | 10 |
| Languages | 7 |
| Total retrieval results | 350 |

Recall increased as the number of retrieved results increased. This indicates that semantically equivalent claims were present within the model's ranked results, although they were not consistently positioned at the very top.

Recall@1 was relatively low at 16.67%. This suggests that the single highest-ranked result did not consistently retrieve a relevant equivalent claim across the full set of queries.

Recall@3 increased to 50%. This demonstrates that expanding the retrieval window improved the likelihood of finding semantically equivalent claims. However, it also indicates that relevant items were not consistently concentrated within the first three results.

Recall@5 reached 83.33%. This is the maximum possible value under the experiment's retrieval configuration, since only five results were retrieved while six relevant alternatives were available for each query. The result therefore indicates that most relevant alternatives were retrieved within the top five, but it does not demonstrate complete retrieval of all relevant entries.

### 5.2 Interpretation of the Results

The results suggest that LaBSE has potential for multilingual semantic retrieval within the ClaimTrail concept. The model was able to rank claims from different languages according to semantic similarity, even when the query and retrieved statement did not share the same language.

However, the results also reveal a distinction between retrieving relevant information and ranking it effectively. Although Recall@5 was relatively high, Recall@1 was substantially lower. This is significant because users of a claim-history interface may initially see only the highest-ranked result.

For ClaimTrail, this means that the retrieval system should not be evaluated solely on whether relevant claims appear somewhere in the results. The position of relevant claims is also important. A system that places the most relevant information near the top would provide a more useful experience for users exploring the history and context of online claims.

The results should therefore be interpreted as preliminary evidence of multilingual retrieval capability rather than proof of reliable performance across languages or real-world claims.

## 6. Discussion

### 6.1 Relevance to ClaimTrail

The experiment investigated a technical requirement for ClaimTrail: the ability to identify semantically equivalent claims expressed in different languages.

This capability is relevant to the proposed interface because online claims may circulate across language communities. A user searching for a claim in one language may benefit from discovering equivalent statements or related material published in another language.

The results provide initial support for exploring LaBSE as the retrieval component of the prototype. However, semantic similarity alone does not establish that two sources are factually consistent, trustworthy or discussing the same historical context.

For example, two statements may express the same claim while differing in their publication dates, sources or evidential basis. The retrieval system would need to be combined with additional source information and contextual presentation to support meaningful claim exploration.

### 6.2 Retrieval Ranking and User Experience

The difference between Recall@1 and Recall@5 is an important finding. It suggests that the system's usefulness may depend on how results are presented to users.

A possible design implication is to present several ranked results rather than relying on a single match. ClaimTrail could also display the language of each result, its source, publication date and relationship to the original claim.

This could allow users to explore multiple versions of a claim without assuming that the first result is necessarily the most useful or authoritative.

The experiment does not directly test user understanding or interface usability. These questions would need to be investigated through the later prototype and user evaluation stages.

### 6.3 Implications for Multilingual Design

The use of seven languages provides an initial opportunity to investigate cross-language retrieval. However, the overall metrics do not establish that retrieval performance is consistent across all seven languages.

Languages may differ in their grammatical structures, writing systems, sentence lengths and translation characteristics. These factors may affect how effectively a sentence-embedding model represents semantic relationships.

A language-specific evaluation would therefore be valuable. It could identify whether certain languages experience weaker retrieval performance and whether the system requires further testing or adaptation.

## 7. Limitations

Several limitations should be considered when interpreting the findings.

### 7.1 Dataset Size

The dataset contained only 10 original claim families and 70 translated entries. Although this was sufficient for an initial technical investigation, it represents a limited sample of the claims and language combinations that may occur online.

The results cannot be generalised to a large-scale multilingual claim retrieval system without further evaluation using a larger and more diverse dataset.

### 7.2 Translation Quality

The dataset translations were generated using machine translation. They were not independently validated by fluent speakers during this initial experiment.

Machine translations may contain grammatical inaccuracies, unnatural phrasing or subtle changes in meaning. These issues could influence the similarity scores and retrieval rankings.

Consequently, the evaluation may partly reflect the quality of the translated dataset rather than the model's ability to retrieve naturally occurring multilingual claims.

### 7.3 Controlled Claim Structure

The dataset was constructed using seven versions of the same underlying claim. This created a controlled setting in which semantic equivalence was known through the claim identifiers.

However, real-world claim retrieval is more complex. Claims may be paraphrased, partially altered, presented with additional context or expressed through misleading headlines.

The experiment therefore does not fully represent the complexity of online claim histories.

### 7.4 Evaluation Scope

The experiment measured retrieval performance using Recall@K. It did not evaluate source credibility, factual accuracy, temporal relationships, evidence quality or user comprehension.

A high retrieval score does not necessarily mean that the system has identified reliable information or helped a user understand how a claim has evolved.

These aspects require separate investigation.

### 7.5 Recall@5 Constraint

Recall@5 was limited by the retrieval configuration. Each query had six relevant alternative entries, but only five results were retrieved.

The maximum possible Recall@5 was therefore 83.33%. This means the metric cannot demonstrate whether the system could retrieve all relevant alternatives.

Future evaluation could retrieve more than five results to investigate complete retrieval coverage.

## 8. Future Improvements

The following improvements would strengthen the experiment:

- Expand the dataset with a larger number of original claims and more varied paraphrases.
- Validate machine-generated translations with fluent speakers or reliable linguistic references.
- Calculate retrieval performance separately for each language.
- Investigate the ranking of relevant claims using additional metrics such as Mean Reciprocal Rank (MRR).
- Evaluate retrieval against more realistic online claim variations rather than only direct translations.
- Test the system using a larger retrieval window to examine whether relevant alternatives are missed.
- Investigate whether additional metadata, including source, date and language, can improve the usefulness of retrieved results.

These improvements would provide a more comprehensive evaluation of multilingual semantic retrieval before integrating the model into the ClaimTrail prototype.

## 9. Conclusion

This experiment investigated whether LaBSE could retrieve semantically equivalent claims across seven languages using sentence embeddings and cosine similarity.

The dataset contained 70 entries representing 10 original claim families. The retrieval evaluation produced Recall@1 of 16.67%, Recall@3 of 50.00% and Recall@5 of 83.33%.

The results provide preliminary evidence that LaBSE can retrieve multilingual equivalents within a controlled dataset. However, the difference between the retrieval metrics indicates that relevant claims were not consistently ranked at the top. The experiment also highlighted limitations associated with dataset size, machine translation quality and the controlled nature of the claim statements.

The findings support further investigation of LaBSE as a potential retrieval component for ClaimTrail. They do not establish that the model is ready for reliable real-world use. Further language-specific evaluation, translation validation and testing with more realistic claim variations would be necessary.

Overall, Experiment 1 established an initial technical foundation for the multilingual retrieval component of ClaimTrail and identified several areas for further investigation through the subsequent experiments and prototype development.
