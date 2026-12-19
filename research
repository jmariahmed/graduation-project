# Technical Literature Review: Multilingual Retrieval, RAG and Large Language Models

## 1. Introduction

ClaimTrail is a multilingual Chrome extension designed to investigate how online claims evolve across sources and languages. Its technical approach is informed by research into multilingual misinformation, semantic retrieval, large language models (LLMs) and retrieval-augmented generation (RAG).

This review examines how these technologies can support the retrieval and comparison of related claims. It also considers their limitations, particularly in relation to source accuracy, cross-language performance and the reliability of AI-generated explanations.

## 2. Multilingual Misinformation and Claim Evolution

Quelle et al. (2025) investigated the prevalence and evolution of multilingual misinformation using 264,487 fact-checks spanning 95 languages. The researchers represented fact-checks using multilingual sentence embeddings and constructed a graph connecting semantically similar claims. Their findings showed that misinformation claims can be repeated across languages and gradually change over time. They also found that claims crossing language boundaries may undergo greater alteration.

This research is particularly relevant to ClaimTrail because it demonstrates that misinformation cannot always be treated as a fixed statement. A claim may be modified through translation, paraphrasing or changes in context. This supports the project's focus on exploring claim histories and relationships between different versions of online information.

Muda et al. (2023) examined how language affects people's ability to detect fake news. Across two preregistered experiments involving 570 participants, the researchers found that proficient bilingual participants were less accurate at distinguishing true from false news when using a foreign language. The findings suggest that language can affect how users evaluate information.

Together, these studies provide a research basis for investigating multilingual claim exploration. They do not establish that ClaimTrail will improve users' understanding; this remains something the project needs to evaluate.

## 3. Multilingual Sentence Embeddings and Semantic Retrieval

A key technical challenge for ClaimTrail is identifying related claims when their wording differs or when they appear in different languages. Traditional keyword matching may fail when claims are translated or paraphrased.

Feng et al. (2022) introduced Language-agnostic BERT Sentence Embedding (LaBSE), a multilingual sentence-embedding model designed for cross-lingual semantic retrieval. The model combines multilingual language modelling and translation-based training methods to represent sentences in a shared embedding space. The authors reported 83.7% bi-text retrieval accuracy across 112 languages on the Tatoeba benchmark.

LaBSE provides a potential method for ClaimTrail to identify claims with similar meanings even when they are expressed in different languages. A selected claim could be converted into an embedding and compared against embeddings stored in a collection of source passages.

However, semantic similarity should not be interpreted as evidence that one source directly influenced another. Two sources may express similar information independently. Therefore, ClaimTrail would need to distinguish between semantically related claims and verified source relationships.

The performance reported by Feng et al. is also benchmark-specific. It cannot be assumed that LaBSE will achieve the same accuracy when retrieving misinformation claims within ClaimTrail's dataset.

## 4. Retrieval-Augmented Generation

Retrieval-Augmented Generation combines information retrieval with language generation. Rather than relying exclusively on an LLM's internal knowledge, a RAG system retrieves external information and provides it as context for generating a response.

Lewis et al. (2020) introduced a foundational RAG architecture combining a pretrained sequence-to-sequence language model with a dense vector index and neural retriever. Their research investigated how retrieved information could support knowledge-intensive natural language processing tasks. The study demonstrated that retrieval-augmented models could generate more specific and factual language than a parametric-only baseline in the evaluated tasks.

Gao et al. (2023) provide a broader review of RAG systems, discussing retrieval, augmentation and generation as key components. Their survey also identifies challenges relating to retrieval quality, hallucination and evaluation.

RAG is relevant to ClaimTrail because the system requires explanations to be connected to retrieved source material. An LLM could receive the selected claim alongside relevant passages, source URLs, dates and language metadata. This context could be used to generate a comparison of the retrieved claim versions.

A proposed RAG workflow for ClaimTrail is:

1. The user selects a claim on a webpage.
2. The selected text is processed and converted into a multilingual embedding.
3. The retrieval system identifies potentially related passages from a source collection.
4. Relevant passages and their metadata are supplied to an LLM.
5. The LLM generates a comparison or explanation grounded in the retrieved material.
6. The interface displays the explanation alongside source links and claim versions.

RAG does not guarantee that generated explanations will be correct. The quality of the response depends partly on the relevance and accuracy of the retrieved evidence. Consequently, source visibility and evidence checking are important design considerations.

## 5. Large Language Models and Hallucination

LLMs can perform tasks such as summarisation, question answering and text comparison. Within ClaimTrail, an LLM could help explain differences between retrieved claim versions in language accessible to non-specialist users.

However, language models can produce plausible statements that are not supported by their input. Ji et al. (2023) provide a comprehensive survey of hallucination in natural language generation, examining its causes, evaluation and mitigation. Their research highlights the difficulty of ensuring that generated text remains factually consistent with its supporting information.

This limitation is significant for ClaimTrail. An LLM might incorrectly interpret a change in wording, infer a relationship between unrelated sources or present an unsupported explanation as fact.

The LLM should therefore be used as an explanatory component rather than an independent fact-checking authority. The interface should provide access to the original retrieved sources and make it possible for users to inspect the evidence behind an explanation.

Potential safeguards include:

- Providing retrieved passages as context for generation.
- Including source URLs and relevant metadata.
- Asking the model to distinguish evidence from uncertainty.
- Avoiding unsupported claims about the origin or influence of a source.
- Clearly labelling AI-generated explanations.
- Allowing users to inspect the original source material.

## 6. Synthesis and Relevance to ClaimTrail

The literature reviewed provides complementary foundations for ClaimTrail's proposed technical approach.

Quelle et al. (2025) demonstrate that multilingual misinformation can evolve across languages and over time. Feng et al. (2022) provide a technical approach for representing sentences across languages in a shared semantic space. Lewis et al. (2020) establish a foundational retrieval-augmented generation architecture, while Gao et al. (2023) review developments and challenges in RAG. Ji et al. (2023) highlight the limitations of generated language, particularly hallucination and factual consistency.

These studies suggest that multilingual semantic retrieval could help identify related claims, while RAG and LLMs could support the presentation of comparisons in an understandable format. However, the technologies have limitations that affect how their results should be represented.

For ClaimTrail, the distinction between semantic similarity, source provenance and factual verification is particularly important. Retrieved passages may be related without proving that one claim originated from another. An LLM-generated explanation may also be fluent without being fully supported by the evidence.

The project will therefore investigate a design that combines multilingual retrieval with evidence-linked claim comparison. Its effectiveness will be assessed through technical testing and user evaluation, rather than assumed from the performance reported in existing studies.

## 7. Harvard References

Feng, F., Yang, Y., Cer, D., Arivazhagan, N. and Wang, W. (2022) ‘Language-agnostic BERT sentence embedding’, *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pp. 878–891. Available at: https://doi.org/10.18653/v1/2022.acl-long.62

Gao, Y. et al. (2023) ‘Retrieval-augmented generation for large language models: A survey’, *arXiv*. Available at: https://arxiv.org/abs/2312.10997

Ji, Z. et al. (2023) ‘Survey of hallucination in natural language generation’, *ACM Computing Surveys*, 55(12), Article 3571730. Available at: https://doi.org/10.1145/3571730

Lewis, P. et al. (2020) ‘Retrieval-augmented generation for knowledge-intensive NLP tasks’, *Advances in Neural Information Processing Systems*, 33, pp. 9459–9474. Available at: https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

Muda, R., Pennycook, G., Hamerski, D. and Białek, M. (2023) ‘People are worse at detecting fake news in their foreign language’, *Journal of Experimental Psychology: Applied*, 29(4), pp. 712–724. Available at: https://doi.org/10.1037/xap0000475

Quelle, D., Cheng, C.Y., Bovet, A. and Hale, S.A. (2025) ‘Lost in translation: using global fact-checks to measure multilingual misinformation prevalence, spread, and evolution’, *EPJ Data Science*, 14, Article 22. Available at: https://doi.org/10.1140/epjds/s13688-025-00520-6
