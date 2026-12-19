# ClaimTrail – Experimental Plan

## Overview

Before developing the full ClaimTrail Chrome extension, I want to test whether the main technical features are achievable and work as expected. The project focuses on finding related claims across different languages, comparing how claims change, and making sure the results returned by the system are relevant.

I have identified three experiments that will help me investigate these areas. The experiments will initially use a small dataset and simple Python-based tests before the results are used to inform the development of the extension.

The languages I plan to support are English, Bengali, Spanish, French, Arabic, Mandarin Chinese, and Hindi.

These experiments have not yet been carried out. This document outlines the steps I plan to follow and how I will evaluate the results.

---

## Experiment 1: Testing Multilingual Claim Retrieval

### Research Question
Can a multilingual embedding model identify the same claim when it is written in different languages or expressed in different ways?

### What I want to test

ClaimTrail needs to be able to find related claims even when the user is searching in a different language from the original source. For example, if a claim originally appears in English, I want to see whether a Bengali or Arabic version of the same claim can be found.

I plan to use LaBSE, a multilingual sentence embedding model, to test this.

### Steps

1. **Create a small dataset.** Start with 10 original claims. Translate each claim into English, Bengali, Spanish, French, Arabic, Mandarin Chinese, and Hindi. This will give me 70 claim entries.

2. **Give each claim a matching ID.** Each translation of the same claim will share an ID. This will allow me to identify which search results are correct.

3. **Set up a Python notebook.** I will use Python to load the dataset and the LaBSE model.

4. **Convert the claims into embeddings.** LaBSE will turn each claim into a numerical representation that captures its meaning.

5. **Run cross-language searches.** I will use a claim in one language as a search query and see whether the equivalent claim in another language is retrieved. For example, I will search using Bengali and check whether the English version appears in the results.

6. **Test paraphrases.** I will also test a few claims that have been rewritten rather than directly translated, to see whether the model can still identify the same meaning.

7. **Record the results.** I will check whether the correct claim appears within the first result, the top three results, or the top five results.

### How I will evaluate it

I will use Recall@1, Recall@3, and Recall@5 to measure whether the correct matching claim appears in the search results.

I will also compare the results across different language pairs to identify whether the model performs better for some languages than others.

### What this experiment will help me decide

The results will help me decide whether LaBSE is suitable for ClaimTrail's multilingual retrieval feature and whether any language pairs require further investigation.

---

## Experiment 2: Testing LLM Claim Comparison with and without Retrieved Evidence

### Research Question
Does providing an LLM with retrieved evidence help it produce a more accurate comparison of how a claim has changed?

### What I want to test

ClaimTrail is intended to show users how claims develop or change across different sources. I want to investigate whether an LLM can explain these differences accurately and whether giving it supporting evidence improves its output.

I plan to test a Retrieval-Augmented Generation (RAG) approach against an LLM that is not provided with retrieved evidence.

### Steps

1. **Select a small group of claims.** I will use some of the claims from Experiment 1.

2. **Prepare the evidence.** For each selected claim, I will collect its different versions, along with relevant source information.

3. **Create two test conditions.** I will use the same comparison task for both conditions:
   - Condition A: The LLM receives the claim comparison task without retrieved evidence.
   - Condition B: The LLM receives the same task, but with retrieved claims and their source information.

4. **Generate comparisons.** I will ask the LLM to explain what has changed between the claim versions.

5. **Review the outputs.** I will compare each generated explanation against the original claims and the evidence provided.

6. **Record any errors.** I will note whether the LLM changes the meaning of a claim, invents information, incorrectly attributes a source, or fails to identify an important difference.

7. **Compare both conditions.** I will examine whether the outputs produced with retrieved evidence are more accurate and better supported.

### How I will evaluate it

I will assess the outputs based on:

- Whether the comparison accurately represents the claims.
- Whether the model correctly identifies changes.
- Whether source information is attributed correctly.
- Whether the model includes unsupported information.
- Whether it acknowledges uncertainty when the evidence is incomplete.

### What this experiment will help me decide

This experiment will help me determine whether RAG is a suitable approach for ClaimTrail's claim comparison feature and what limitations need to be considered when presenting AI-generated explanations.

---

## Experiment 3: Testing Search Result Relevance

### Research Question
How relevant are the results returned by ClaimTrail's search system?

### What I want to test

Even if the retrieval model can identify matching claims, it may also return unrelated or only partially relevant results. This experiment will focus on how useful the search results are and whether the correct claims are ranked highly.

### Steps

1. **Prepare a set of search queries.** I will use claims from my dataset, including queries in different languages and selected paraphrases.

2. **Run each query through the retrieval system.** I will collect the top five results returned for each query.

3. **Manually review the results.** I will compare each retrieved claim with the original search query.

4. **Assign relevance scores.** Each result will receive a score:
   - 2 – Highly relevant: expresses the same or an equivalent claim.
   - 1 – Partially relevant: relates to the same topic but does not express the same claim.
   - 0 – Irrelevant: does not meaningfully match the query.

5. **Calculate the evaluation metrics.** I will use Precision@5 and Mean Reciprocal Rank (MRR) to evaluate the quality and ranking of the search results.

6. **Compare results across languages.** I will look for differences in relevance and ranking between English, Bengali, Spanish, French, Arabic, Mandarin Chinese, and Hindi.

7. **Identify areas for improvement.** I will use the results to consider whether the search system needs adjustments to its ranking or similarity threshold.

### How I will evaluate it

Precision@5 will help me measure how many of the first five results are relevant.

Mean Reciprocal Rank will help me measure how highly the first relevant result appears in the search results.

### What this experiment will help me decide

The results will help me understand whether ClaimTrail can return useful and relevant claim matches, rather than simply retrieving claims that share similar wording or topics.

---

## Dataset and Testing Approach

I will initially use a small dataset of approximately 10 original claims, translated into the seven languages supported by ClaimTrail.

Each claim will have a unique ID so that I can identify which versions are intended to match. I will also include a small number of paraphrases and unrelated claims to make the retrieval tests more meaningful.

The dataset will be kept manageable at the beginning so that I can focus on setting up the experiments and understanding the results. If necessary, I can expand it later.

Translations will need to preserve the original meaning as closely as possible. This is particularly important because differences in translation could affect the retrieval results.

---

## Limitations

There are a few limitations I need to consider when carrying out these experiments.

The initial dataset will be small, so the results may not represent how the system performs across all online claims.

Translation quality may also affect the results, as some expressions may not translate directly between languages.

Additionally, finding two semantically similar claims does not prove that one source influenced another, or that either claim is factually correct. ClaimTrail will need to distinguish between finding related claims and verifying their accuracy.

Finally, an LLM may still produce incorrect or unsupported explanations even when retrieved evidence is provided. This will need to be considered when evaluating the second experiment.

---

## Summary

These three experiments will form the initial technical investigation for ClaimTrail.

The first experiment will test whether multilingual claim retrieval is possible using LaBSE. The second will investigate whether retrieved evidence improves LLM-generated claim comparisons. The third will assess whether the results returned by the retrieval system are relevant and ranked appropriately.

The findings will be used to guide the next stage of development, including the implementation of the retrieval system and the Chrome extension prototype.
