# Experiment 3: Manual Relevance Evaluation of Multilingual Claim Retrieval

**Experiment:** Manual Relevance Evaluation of Multilingual Claim Retrieval  
**Model:** LaBSE (Language-agnostic BERT Sentence Embedding)  
**Dataset:** 10 underlying claims across 7 languages (70 claim-language entries)  
**Evaluation queries:** 70  
**Retrieved results:** Top-5 per query (350 query-result pairs)  
**Evaluation metrics:** Precision@5 and Mean Reciprocal Rank (MRR)  
**Relevance scoring:** 0 = Irrelevant, 1 = Partially relevant, 2 = Highly relevant  
- **Google Colab notebook:** https://colab.research.google.com/drive/1PC5lqq3dKwmxYUtqky_udq_n-kcCYKaM?usp=sharing)
- **GitHub notebook:** https://github.com/jmariahmed/graduation-project/blob/52262e355b1b0394a78f1030d535bb14a58576c8/experiments/experiment-3/Experiment_3_Retrieval_Relevance.ipynb
- **Scored dataset:** [experiment3_manual_relevance_scored.csv](experiment3_manual_relevance_scored.csv)

---

## 1. Introduction

Experiment 3 evaluated the retrieval performance of ClaimTrail’s multilingual claim-history system. The experiment investigated whether LaBSE (Language-agnostic BERT Sentence Embedding) could retrieve semantically equivalent versions of claims across different languages.

The central objective was to determine whether the system could identify relevant claim translations when a user submitted a claim in one language and the dataset contained corresponding versions in other languages. This experiment builds upon the previous embedding and evidence-grounded LLM experiments by focusing specifically on the quality of multilingual retrieval.

The experiment used a dataset of 10 underlying claims, each represented in seven languages: English, Bengali, Spanish, French, Arabic, Chinese, and Hindi. This produced 70 claim-language entries. Each entry was used as an individual query, and the system retrieved the five highest-ranked results after excluding the query’s self-match.

The resulting 350 query-result pairs were evaluated using a manual relevance-scoring framework. Precision@5 and Mean Reciprocal Rank (MRR) were then used to measure retrieval performance.

## 2. Research Objective

The objective of Experiment 3 was to assess the effectiveness of LaBSE-based multilingual retrieval in identifying semantically equivalent claims across languages.

The experiment addressed the following research question:

**How accurately can a multilingual semantic retrieval system identify relevant versions of the same underlying claim across different languages?**

The experiment aimed to:

- Evaluate the relevance of the top-five retrieved results.
- Assess whether equivalent claims could be retrieved across language boundaries.
- Measure retrieval precision using Precision@5.
- Measure the ranking position of the first relevant result using MRR.
- Identify methodological limitations affecting the reliability and interpretation of the results.

## 3. Methodology

### 3.1 Dataset

The dataset consisted of 10 underlying claims, each translated into seven languages. The resulting dataset contained 70 entries.

Each entry included a claim identifier, language, and claim text. The claim identifier was used to associate translations with their corresponding underlying claim.

The dataset covered a mixture of factual statements and common misconceptions, including claims concerning science, geography, the human body, and medicine.

### 3.2 Embedding Generation

LaBSE was used to generate multilingual sentence embeddings for each claim. Each embedding contained 768 dimensions.

The embeddings represented the semantic content of the claim texts in a shared vector space. Cosine similarity was used to compare the embeddings and rank candidate results according to their semantic similarity to the query.

This approach enabled the retrieval system to compare claims written in different languages without requiring exact lexical matches.

### 3.3 Retrieval Process

Each of the 70 claim-language entries was used as an individual query.

For each query, the system:

1. Generated or accessed the corresponding LaBSE embedding.
2. Calculated cosine similarity against the other dataset entries.
3. Excluded the query’s own entry from the retrieval results.
4. Ranked the remaining entries according to similarity.
5. Returned the five highest-ranked results.

This produced 70 individual queries and five retrieved results per query, resulting in 350 query-result pairs.

### 3.4 Manual Relevance Scoring

The retrieved results were evaluated using a three-point relevance scale.

| Score | Definition |
|---|---|
| 2 | Highly relevant: represents the same underlying claim or meaning. |
| 1 | Partially relevant: relates to the same topic but does not represent the same claim meaning. |
| 0 | Irrelevant: represents a different claim or meaning. |

For the calculation of Precision@5 and MRR, a score of 2 was treated as relevant. Scores of 0 and 1 were treated as non-relevant.

This distinction was necessary because topical similarity alone does not demonstrate that two claims express the same proposition.

### 3.5 Evaluation Metrics

#### Precision@5

Precision@5 measures the proportion of the five retrieved results that are relevant.

\[
Precision@5 = \frac{\text{Number of relevant results in top five}}{5}
\]

The metric was calculated for each individual query and then averaged across the 70 queries.

#### Mean Reciprocal Rank (MRR)

MRR measures how highly the first relevant result appears in the retrieval ranking.

\[
MRR = \frac{1}{N}\sum_{i=1}^{N}\frac{1}{rank_i}
\]

Where:

- \(N\) represents the number of queries.
- \(rank_i\) represents the rank of the first relevant result for query \(i\).
- Queries with no relevant result in the top five receive a reciprocal rank of zero.

A higher MRR indicates that relevant results appear closer to the top of the retrieval list.

## 4. Results

### 4.1 Overall Retrieval Performance

The evaluation produced the following results:

| Metric | Result |
|---|---:|
| Number of underlying claims | 10 |
| Number of languages | 7 |
| Number of individual queries | 70 |
| Retrieved results per query | 5 |
| Total query-result pairs | 350 |
| Highly relevant results (score 2) | 350 |
| Partially relevant results (score 1) | 0 |
| Irrelevant results (score 0) | 0 |
| Precision@5 | 1.00 (100%) |
| MRR | 1.00 |

The results indicate that all five retrieved results for each query were assigned the highest relevance score. Consequently, every query achieved a Precision@5 of 1.00.

The first relevant result appeared at rank 1 for every query. This produced an MRR of 1.00.

### 4.2 Language-Level Results

The retrieval metrics were also examined by query language.

| Query language | Number of queries | Precision@5 | MRR |
|---|---:|---:|---:|
| English | 10 | 1.00 | 1.00 |
| Bengali | 10 | 1.00 | 1.00 |
| Spanish | 10 | 1.00 | 1.00 |
| French | 10 | 1.00 | 1.00 |
| Arabic | 10 | 1.00 | 1.00 |
| Chinese | 10 | 1.00 | 1.00 |
| Hindi | 10 | 1.00 | 1.00 |

All seven query languages achieved the same measured retrieval performance. No difference in Precision@5 or MRR was observed between the language groups in this dataset.

However, these results should not be interpreted as evidence that LaBSE performs equally well across all languages in real-world conditions. The evaluation was limited to seven languages and a relatively small, controlled dataset.

## 5. Analysis and Interpretation

### 5.1 Effectiveness of Multilingual Semantic Retrieval

The results demonstrate that the LaBSE retrieval pipeline successfully identified the corresponding claim translations within the top-five results for the evaluated dataset.

The high retrieval scores suggest that the multilingual embeddings captured sufficient semantic similarity between the translated claim versions to enable effective cross-language retrieval.

Unlike keyword-based retrieval, which may struggle when a claim is expressed using a different language or vocabulary, the embedding-based approach compares representations of semantic meaning. This is particularly relevant to ClaimTrail, where users may encounter claims in languages different from the language of the original source.

The retrieval results provide preliminary evidence that multilingual semantic embeddings can support the identification of related claim histories across language boundaries.

### 5.2 Interpretation of Precision@5

The observed Precision@5 of 1.00 indicates that all five retrieved results for each query were labelled highly relevant according to the evaluation framework.

This suggests that the retrieval system consistently returned claim versions associated with the same underlying claim in the dataset.

From a design perspective, high Precision@5 could be beneficial for ClaimTrail because users would be presented with a concentrated set of relevant claim versions rather than a list containing unrelated information.

However, the result reflects the structure and composition of the experimental dataset. Because the dataset contains a fixed set of translations for each claim, retrieval may be easier than retrieving claims from a large, diverse collection of real-world online content.

### 5.3 Interpretation of MRR

The MRR score of 1.00 indicates that the first highly relevant result appeared at rank 1 for all 70 queries.

This is important because users are more likely to engage with results presented near the top of a retrieval interface. A relevant first result could reduce the effort required to locate related claim versions.

For ClaimTrail, this could support a more efficient user experience by allowing users to identify the relevant claim history quickly.

Nevertheless, the experiment did not measure user behaviour or comprehension. Therefore, a perfect MRR does not establish that the interface itself improves users’ understanding of online claims.

### 5.4 Consistency Across Languages

The language-level results showed identical Precision@5 and MRR values for English, Bengali, Spanish, French, Arabic, Chinese, and Hindi.

This provides an initial indication that the retrieval pipeline operated consistently across the seven tested languages.

However, consistency in this controlled dataset does not necessarily indicate equivalent performance across languages with different linguistic structures, writing systems, or translation quality.

A larger evaluation containing more claims, independently validated translations, and naturally occurring multilingual content would be necessary to establish stronger conclusions about language-level performance.

## 6. Critical Discussion

Although the experiment produced perfect retrieval metrics, these results must be interpreted critically.

### 6.1 Dataset Size and Generalisability

The dataset contained only 10 underlying claims and 70 translated entries. Although 70 individual queries and 350 retrieval results were evaluated, these results were derived from a limited set of underlying propositions.

The number of independent claim concepts was therefore substantially smaller than the total number of retrieval observations.

This limits the generalisability of the findings. The experiment demonstrates performance on a controlled dataset rather than on the broad and unpredictable range of online claims encountered in real-world fact-checking environments.

### 6.2 Dependence on Claim Identifiers

The relevance-scoring process used the shared claim identifier to determine whether a retrieved result represented the same underlying claim.

This provided a consistent and reproducible scoring method. However, it also introduced a limitation because the claim identifier was assigned according to the dataset’s predefined structure.

The relevance scores therefore reflect the association between dataset entries rather than an independent linguistic assessment of every retrieved result.

In particular, the experiment did not independently verify whether every translation preserved the original claim’s precise meaning. If a translation introduced a semantic change, the shared claim identifier could still result in a score of 2.

This means that the perfect relevance scores should be interpreted as dataset-based retrieval performance rather than conclusive evidence of semantic equivalence in every case.

### 6.3 Translation Quality

The dataset relied on machine-generated translations. Machine translation can introduce changes in wording, nuance, or factual meaning, particularly when translating complex statements across languages.

Although LaBSE was able to retrieve entries associated with the same claim identifiers, the experiment did not include independent human validation of all translations.

Translation quality may therefore have influenced the evaluation. Future work should involve bilingual reviewers to verify that each translated claim accurately preserves the meaning of its source.

### 6.4 Evaluation Scope

Precision@5 and MRR evaluate retrieval relevance and ranking. They do not measure whether retrieved claims are factually correct, whether their sources are trustworthy, or whether users understand the relationship between the claims.

The experiment therefore evaluated a specific technical component of ClaimTrail rather than the complete user-facing research question.

This distinction is important because the overall graduation project investigates how an interactive multilingual claim-history interface may affect non-specialists’ understanding of online claims. Retrieval accuracy alone cannot establish that outcome.

## 7. Implications for ClaimTrail’s Design

The experiment provides preliminary technical support for using LaBSE as the multilingual retrieval component of ClaimTrail.

The ability to retrieve claim versions across the seven tested languages suggests that embedding-based retrieval could help connect claims that are expressed differently across linguistic contexts.

This could inform several design decisions:

- Presenting related claim versions across languages.
- Organising retrieved claims around a shared underlying proposition.
- Supporting multilingual exploration of how online claims appear in different contexts.
- Reducing reliance on exact keyword matching.
- Providing a foundation for a claim-history interface.

However, retrieval should not be presented as a substitute for factual verification. ClaimTrail would still require evidence, source information, and contextual explanation to help users distinguish between accurate claims, misconceptions, and unsupported statements.

The findings therefore support the feasibility of the retrieval component, while the effectiveness of the complete interface remains a separate question for user evaluation.

## 8. Limitations and Future Improvements

Several improvements could strengthen the validity and reliability of future experiments.

### 8.1 Independent Human Relevance Judgements

Future evaluations should include independent relevance judgements from bilingual or multilingual reviewers.

Reviewers could assess whether retrieved claims genuinely express the same proposition, rather than relying solely on claim identifiers.

This would reduce the risk of overestimating retrieval performance due to the dataset’s predefined structure.

### 8.2 Larger and More Diverse Dataset

The dataset should be expanded to include a greater number of underlying claims, more languages, and a wider range of claim types.

A larger dataset would provide a more representative evaluation of multilingual semantic retrieval and improve the ability to identify language-specific weaknesses.

### 8.3 Evaluation Using Real-World Claims

Future work could test the retrieval pipeline using claims collected from online sources, such as social media posts, news articles, and fact-checking websites.

Real-world claims often contain paraphrases, incomplete information, spelling errors, and contextual differences. Evaluating these cases would provide a more realistic assessment of ClaimTrail’s retrieval capabilities.

### 8.4 Additional Retrieval Metrics

Further experiments could incorporate additional metrics, including Recall@K and Normalised Discounted Cumulative Gain (NDCG).

These metrics could provide complementary insights into the proportion of relevant claims retrieved and the quality of the overall ranking.

### 8.5 User Evaluation

A subsequent user study could investigate whether presenting retrieved claim histories improves users’ ability to understand how claims evolve across languages and sources.

This would connect the technical retrieval findings more directly to the project’s central research question.

## 9. Conclusion

Experiment 3 evaluated the multilingual retrieval performance of ClaimTrail using LaBSE embeddings and a controlled dataset of 10 underlying claims represented in seven languages.

The system generated 70 individual queries and retrieved five results for each query, producing 350 query-result pairs. All retrieved results were assigned a relevance score of 2 based on their shared underlying claim identifiers.

The experiment achieved a Precision@5 of 1.00 and an MRR of 1.00. Identical results were observed across all seven query languages.

These findings provide preliminary evidence that LaBSE can retrieve corresponding claim versions effectively within the controlled dataset. The results support the feasibility of using multilingual semantic retrieval as a technical foundation for ClaimTrail.

However, the perfect scores must be interpreted cautiously. The evaluation relied on a small dataset, machine-generated translations, and relevance judgements based on predefined claim identifiers. Consequently, the findings do not establish perfect multilingual retrieval performance in real-world environments.

The next stage of development should focus on independent translation validation, a larger and more diverse dataset, and user testing. These steps would allow the project to move beyond technical retrieval performance and investigate whether the ClaimTrail interface can meaningfully support non-specialists’ understanding of online claims.

Overall, Experiment 3 provides a useful technical foundation for the project while identifying the additional validation required to support stronger conclusions.
