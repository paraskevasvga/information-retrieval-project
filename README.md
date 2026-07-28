# SciFact Scientific Claim Verification System

An end-to-end **Information Retrieval and Scientific Claim Verification pipeline** developed on the SciFact dataset.

Given a scientific claim, the system retrieves relevant research abstracts, ranks and extracts the strongest supporting evidence, and produces one of three final verdicts:

```text
SUPPORTS
REFUTES
NOT ENOUGH INFORMATION
```

The project combines classical information retrieval, dense semantic search, hybrid retrieval, LLM-based query rewriting, cross-encoder reranking, extractive question answering, and evidence-grounded language generation.

Rather than treating retrieval, ranking, and classification as isolated tasks, the project evaluates how each component affects the complete verification pipeline.

---

## Repository Structure

```text
information-retrieval-project/
├── dense_retrieval_benchmarking.ipynb
├── sciclaim_pipeline_experiments.ipynb
├── Presentation_Slides.pdf
└── README.md
```

This repository contains one unified project implemented across two complementary notebooks.

### [`dense_retrieval_benchmarking.ipynb`](./dense_retrieval_benchmarking.ipynb)

Focuses on the retrieval foundation of the system.

The notebook includes:

- loading and preprocessing the SciFact corpus and relevance judgments;
- benchmarking multiple dense sentence encoders;
- generating semantic document embeddings;
- retrieving relevant abstracts for scientific claims;
- evaluating retrieval using Recall@1, Recall@3, Recall@5, Recall@10, and Recall@20;
- comparing general-purpose and biomedical encoders;
- fine-tuning MPNet on SciFact claim-document pairs;
- analysing retrieval improvements after domain adaptation;
- comparing sparse, dense, and hybrid retrieval strategies;
- selecting the final dense retriever for the complete pipeline.

### [`sciclaim_pipeline_experiments.ipynb`](./sciclaim_pipeline_experiments.ipynb)

Implements and evaluates the complete scientific claim-verification pipeline.

The notebook includes:

- BM25 sparse retrieval;
- fine-tuned MPNet dense retrieval;
- hybrid lexical-semantic retrieval;
- Qwen and Llama query rewriting;
- separate sparse and dense query formulation;
- cross-encoder document reranking;
- hard-negative and random-negative construction;
- pairwise ranking fine-tuning;
- BGE and MiniLM reranker comparison;
- SpanBERT-based evidence extraction;
- Qwen and Llama verdict generation;
- component-level and end-to-end evaluation;
- final pipeline configuration and error analysis.

### [`Presentation_Slides.pdf`](./Presentation_Slides.pdf)

Provides a concise visual presentation of:

- the task and dataset;
- the complete system architecture;
- the retrieval benchmark;
- query-rewriting experiments;
- reranker training;
- evidence extraction;
- generation results;
- the final selected pipeline.

---

# Project Overview

Scientific claims are frequently expressed in language that does not exactly match the wording used in scientific publications. A reliable verification system must therefore perform more than keyword search.

The system must:

1. interpret the scientific claim;
2. preserve its key entities and relationships;
3. retrieve relevant scientific documents;
4. distinguish genuinely relevant evidence from semantically similar distractors;
5. extract focused evidence;
6. generate a verdict grounded only in the retrieved information.

The implemented architecture addresses these stages separately while evaluating their effect on final performance.

---

# Task Definition

The project uses the **SciFact** scientific fact-verification dataset.

For each input claim, the system must retrieve evidence from a collection of scientific abstracts and predict one of three labels:

| Verdict | Meaning |
|---|---|
| `SUPPORTS` | The retrieved scientific evidence supports the claim |
| `REFUTES` | The retrieved evidence contradicts the claim |
| `NOT ENOUGH INFORMATION` | The available evidence is insufficient to support or refute it |

The dataset used in the project contains:

```text
5,183 scientific abstracts
300 test claims
```

The test-label distribution is approximately:

| Label | Percentage |
|---|---:|
| SUPPORTS | 41.12% |
| NOT ENOUGH INFORMATION | 37.50% |
| REFUTES | 21.40% |

The average abstract length is approximately:

```text
1,401 characters
```

Only scientific abstracts are available rather than complete research papers, which limits the amount of evidence accessible to the system.

---

# End-to-End Architecture

The complete system follows this pipeline:

```text
Scientific claim
       ↓
LLM-based query rewriting
       ↓
Sparse query + dense query
       ↓
BM25 retrieval + MPNet dense retrieval
       ↓
Hybrid candidate fusion
       ↓
Fine-tuned BGE cross-encoder reranking
       ↓
Top three scientific abstracts
       ↓
SpanBERT focused evidence extraction
       ↓
Qwen evidence-grounded generation
       ↓
SUPPORTS / REFUTES / NOT ENOUGH INFORMATION
```

Each component was evaluated independently before being integrated into the final system.

---

# 1. Dense Retrieval Benchmarking

The first stage investigates which embedding model provides the strongest semantic retrieval performance for scientific claims.

The retriever encodes:

- each scientific claim as a dense vector;
- each SciFact abstract as a dense vector.

Documents are ranked according to semantic similarity between their embeddings.

## Evaluated Dense Encoders

The following models were compared:

- MPNet;
- MiniLM;
- PubMedBERT Sentence Transformer;
- MultiQA MiniLM;
- SciBERT Sentence Transformer.

## Baseline Recall@20

| Dense retriever | Recall@20 |
|---|---:|
| MPNet | **0.8530** |
| PubMedBERT-ST | 0.8387 |
| MiniLM | 0.8373 |
| SciBERT-ST | 0.7486 |
| MultiQA-MiniLM | 0.7102 |

MPNet achieved the strongest baseline result.

An important observation is that the general-purpose MPNet model outperformed several encoders specialised for scientific or biomedical language.

This shows that domain-specific pretraining does not automatically guarantee stronger document retrieval. The quality of the learned embedding space and its alignment with the retrieval objective remain essential.

---

# 2. MPNet Fine-Tuning

The strongest baseline retriever was further adapted to SciFact.

The objective of fine-tuning was to move relevant claim-document pairs closer together in the embedding space while separating non-relevant documents.

The training data was constructed from:

- scientific claims;
- relevant abstracts;
- non-relevant or difficult negative abstracts.

## Fine-Tuning Improvement

```text
Baseline MPNet Recall@20:   0.8530
Fine-tuned MPNet Recall@20: 0.9109
Absolute improvement:       +0.0579
```

The improvement demonstrates that task-specific adaptation substantially strengthens retrieval, even when the starting encoder already performs well.

The fine-tuned MPNet was therefore selected as the dense component of the production pipeline.

---

# 3. Sparse, Dense and Hybrid Retrieval

Three retrieval approaches were evaluated.

## BM25 Sparse Retrieval

BM25 performs lexical matching between the words in the claim and the words in each abstract.

It is particularly effective when:

- important scientific terms appear exactly in both texts;
- rare entities or technical expressions must be matched;
- lexical overlap is high.

However, BM25 may fail when the claim and evidence express the same meaning using different words.

## Dense MPNet Retrieval

Dense retrieval captures semantic similarity beyond exact word overlap.

It can retrieve relevant documents even when the claim and abstract use different phrasing.

However, dense models may retrieve semantically similar but factually irrelevant documents.

## Hybrid Retrieval

The hybrid method combines:

```text
BM25 lexical evidence
+
MPNet semantic evidence
```

The two retrievers provide complementary signals:

- BM25 preserves exact technical terminology;
- MPNet captures semantic equivalence and paraphrases.

## Final Retrieval Result

The final Hybrid MPNet system achieved:

```text
Recall@20 = 0.9279
```

This was the best retrieval configuration and was selected for the final pipeline.

---

# 4. LLM-Based Query Rewriting

Scientific claims may contain unnecessary wording, complex grammatical structures, or relationships that are not represented clearly enough for retrieval.

Query rewriting was introduced to transform each claim into retrieval-oriented queries.

Two models were evaluated:

```text
Qwen2.5-3B-Instruct
Llama-3.2-3B-Instruct
```

## Dual-Query Formulation

The rewriting stage produces separate query types.

### Sparse Query

Designed for BM25 and exact keyword matching.

It prioritises:

- named entities;
- scientific terminology;
- important noun phrases;
- explicit relationships;
- discriminative keywords.

### Dense Query

Designed for semantic embedding retrieval.

It preserves:

- the complete semantic meaning;
- causal or relational structure;
- the central scientific hypothesis;
- relevant contextual information.

The final retrieval process therefore becomes:

```text
Original claim
      ↓
Sparse retrieval query → BM25
Dense retrieval query  → MPNet
      ↓
Hybrid candidate fusion
```

---

## Qwen Controlled Rewriting

Qwen was prompted to:

- preserve the central entities;
- preserve scientific relationships;
- remove redundant language;
- avoid unsupported expansion;
- generate stable sparse and dense queries.

Qwen produced more consistent query transformations and was selected for the final pipeline.

## Llama Expanded Rewriting

Llama generated more expansive queries and relation-oriented formulations.

This occasionally improved retrieval but could also introduce additional concepts that were not necessary for the original claim.

The extra complexity sometimes produced retrieval noise.

## Main Finding

```text
Query rewriting is not automatically better than the original claim.
```

Its effectiveness depends on the balance between:

- clarification and useful expansion;
- preservation of the original information need;
- introduction of irrelevant or unsupported terms.

Controlled rewriting was generally more reliable than aggressive query expansion.

---

# 5. Candidate Retrieval

The retrieval stage aims to maximise recall before precise ranking.

For each claim:

```text
BM25 returns 20 candidates
MPNet returns 20 candidates
```

These candidate sets are combined and deduplicated.

At this stage, the goal is not to determine the final evidence order. The goal is to ensure that the truly relevant documents are included somewhere in the candidate pool.

The hybrid candidate set is subsequently passed to a more computationally expensive cross-encoder.

---

# 6. Cross-Encoder Reranking

Bi-encoder retrieval represents the claim and document independently.

This makes retrieval efficient, but it limits the model's ability to capture detailed token-level interactions.

A cross-encoder instead processes the pair jointly:

```text
[Scientific claim, candidate abstract]
```

This allows the model to reason over fine-grained relationships between the claim and evidence.

The project evaluates:

- a MiniLM cross-encoder;
- a BGE large reranker;
- a fine-tuned BGE reranker.

---

# 7. Reranker Training Data

The reranker is trained using three types of documents.

## Positive Documents

Positive examples are documents marked as relevant in the SciFact relevance judgments.

Multiple positive abstracts may exist for the same claim.

## Hard Negatives

Hard negatives are retrieved documents that appear semantically relevant but are not labelled as evidence.

These are particularly valuable because they force the model to distinguish:

```text
topically related
```

from:

```text
factually relevant to the specific claim
```

## Random Negatives

Random documents are sampled from the corpus while excluding positives and hard negatives.

They provide easier negative examples and increase training diversity.

---

# 8. Pairwise Ranking Objective

The BGE reranker is trained using pairs:

```text
(claim, positive document)
(claim, negative document)
```

The model produces scalar relevance scores:

```text
s_positive = score(claim, positive document)
s_negative = score(claim, negative document)
```

The pairwise objective encourages:

```text
s_positive > s_negative
```

This directly optimises document ordering instead of treating relevance as an isolated classification problem.

---

# 9. Reranking Results

The rerankers were evaluated using:

- nDCG@k;
- Recall@k.

## nDCG Results

| k | No reranking | MiniLM | Fine-tuned BGE |
|---:|---:|---:|---:|
| 1 | 0.6033 | 0.5867 | **0.6900** |
| 2 | 0.6681 | 0.6328 | **0.7353** |
| 3 | 0.6955 | 0.6577 | **0.7546** |

## Recall Results

| k | No reranking | MiniLM | Fine-tuned BGE |
|---:|---:|---:|---:|
| 1 | 0.5776 | 0.5603 | **0.6593** |
| 2 | 0.6980 | 0.6532 | **0.7533** |
| 3 | 0.7591 | 0.7094 | **0.7988** |

The fine-tuned BGE model clearly outperformed both the original ranking and the MiniLM reranker.

The strongest improvement occurred at the highest-ranked positions, which are particularly important because only the top three documents are passed to the final generation stage.

---

# 10. Evidence-Grounded Verdict Generation

After reranking, the top three documents are passed to an instruction-tuned language model.

The generator must:

1. read the retrieved scientific evidence;
2. summarise the relevant information;
3. compare it with the claim;
4. produce a final verdict using only the supplied evidence.

Two models were evaluated:

```text
Qwen2.5-3B-Instruct
Llama-3.2-3B-Instruct
```

The required output is restricted to:

```text
SUPPORTS
REFUTES
NOT ENOUGH INFORMATION
```

## Generator Comparison

| Generator | Overall verdict accuracy |
|---|---:|
| Qwen2.5-3B-Instruct | **0.543** |
| Llama-3.2-3B-Instruct | 0.427 |

Qwen produced the strongest overall performance and was selected as the final generator.

The results also showed that the `SUPPORTS` class was substantially easier than `REFUTES` and `NOT ENOUGH INFORMATION`.

This indicates that the generator can often recognise direct supporting evidence but has greater difficulty with:

- subtle contradictions;
- absent evidence;
- distinguishing insufficient information from refutation.

---

# 11. SpanBERT Evidence Extraction

Passing complete abstracts to the generator can introduce irrelevant information.

Even after reranking, a scientific abstract may contain:

- background information;
- methodology;
- unrelated findings;
- multiple claims;
- details not relevant to the verification target.

To reduce this noise, SpanBERT question answering is used to extract the most focused evidence snippet from each of the top three abstracts.

The revised pipeline becomes:

```text
Top three reranked abstracts
            ↓
SpanBERT evidence extraction
            ↓
Focused evidence snippets
            ↓
Qwen verdict generation
```

Instead of asking the LLM to inspect every part of the abstracts, the system provides short evidence spans that are more directly connected to the claim.

---

# 12. SpanBERT Results

## Without SpanBERT

```text
Qwen verdict accuracy = 0.543
```

## With SpanBERT

```text
Qwen + SpanBERT verdict accuracy = 0.570
```

## Improvement

```text
Absolute accuracy improvement = +0.027
```

The result shows that focused evidence extraction improves final classification.

The gain is especially important because SpanBERT does not modify the retriever or generator. It improves performance by changing how evidence is presented to the language model.

This demonstrates that evidence quality and evidence compression can be as important as model size.

---

# Final Pipeline Configuration

The final selected system uses:

| Pipeline component | Selected method |
|---|---|
| Sparse retrieval | BM25 |
| Dense retrieval | Fine-tuned MPNet |
| Retrieval fusion | Hybrid retrieval |
| Query rewriting | Qwen2.5-3B-Instruct |
| Reranking | Fine-tuned BGE cross-encoder |
| Evidence extraction | SpanBERT |
| Verdict generation | Qwen2.5-3B-Instruct |

The final architecture is:

```text
Claim
  ↓
Qwen controlled query rewriting
  ↓
BM25 + fine-tuned MPNet
  ↓
Hybrid candidate retrieval
  ↓
Fine-tuned BGE reranking
  ↓
Top three abstracts
  ↓
SpanBERT evidence extraction
  ↓
Qwen2.5-3B-Instruct
  ↓
SUPPORTS / REFUTES / NOT ENOUGH INFORMATION
```

---

# Key Results

| Experiment | Result |
|---|---:|
| Best baseline dense retriever | MPNet |
| Baseline MPNet Recall@20 | 0.8530 |
| Fine-tuned MPNet Recall@20 | 0.9109 |
| Final Hybrid MPNet Recall@20 | **0.9279** |
| Fine-tuned BGE nDCG@3 | **0.7546** |
| Fine-tuned BGE Recall@3 | **0.7988** |
| Qwen verdict accuracy | 0.543 |
| Qwen + SpanBERT verdict accuracy | **0.570** |

---

# Main Findings

The experiments demonstrate that:

- general-purpose MPNet outperformed several scientific and biomedical encoders;
- SciFact-specific fine-tuning substantially improved dense retrieval;
- sparse and dense retrieval methods capture complementary relevance signals;
- hybrid retrieval achieved the strongest Recall@20;
- controlled query rewriting was more reliable than aggressive expansion;
- query rewriting can also reduce performance when it introduces noise;
- hard-negative mining provides an important training signal for reranking;
- fine-tuned BGE substantially improved the ordering of the top documents;
- MiniLM reranking did not improve the initial ranking;
- Qwen was more accurate and consistent than Llama for final verdict generation;
- full scientific abstracts contain information that may distract the generator;
- SpanBERT evidence extraction improved final verdict accuracy;
- improvements in one pipeline component do not guarantee equivalent end-to-end gains;
- retrieval, reranking, extraction, and generation must be evaluated jointly.

---

# Error Propagation

The system is a sequential pipeline, meaning that errors can propagate across stages.

```text
Poor query rewriting
        ↓
Irrelevant retrieval candidates
        ↓
Incorrect reranking
        ↓
Weak evidence snippets
        ↓
Incorrect final verdict
```

A strong generator cannot recover evidence that was never retrieved.

Similarly, high retrieval recall is not sufficient if:

- the correct document is ranked too low;
- the extracted span omits the decisive evidence;
- the generator misinterprets contradiction;
- the model relies on prior knowledge instead of the provided evidence.

The project therefore evaluates both component-level metrics and final verdict accuracy.

---

# Evaluation Metrics

Different stages require different evaluation criteria.

## Retrieval

```text
Recall@1
Recall@3
Recall@5
Recall@10
Recall@20
```

Recall measures whether the relevant documents are included in the retrieved set.

## Reranking

```text
nDCG@1
nDCG@2
nDCG@3
Recall@1
Recall@2
Recall@3
```

nDCG evaluates both relevance and ranking position.

## Generation

```text
Verdict accuracy
Per-class accuracy
Output failure rate
Inference latency
```

Final accuracy measures whether the system produces the correct scientific verdict.

---

# Limitations

The project has several limitations:

- SciFact contains abstracts rather than full research papers.
- Some claims require evidence that may not be present in the available corpus.
- The test set contains only 300 queries.
- The verdict classes are imbalanced.
- REFUTES examples are less frequent than SUPPORTS examples.
- Dense retrievers may confuse topical similarity with factual relevance.
- LLM query rewriting may introduce unsupported concepts.
- Hybrid fusion introduces additional ranking and weighting decisions.
- Cross-encoder reranking is computationally expensive.
- SpanBERT may extract incomplete or misleading snippets.
- The generator may rely on pretrained knowledge rather than only the supplied evidence.
- The system does not provide calibrated confidence scores.
- Pipeline components were optimised largely in sequence rather than jointly.
- Final accuracy remains limited despite strong retrieval performance.

---

# Possible Extensions

Potential improvements include:

- larger scientific retrieval corpora;
- full-paper retrieval instead of abstract-only retrieval;
- domain-adapted scientific embedding models;
- improved contrastive retriever fine-tuning;
- multiple hard-negative mining iterations;
- reciprocal-rank fusion;
- learnable sparse-dense fusion weights;
- query-rewriting confidence estimation;
- automatic fallback to the original claim when rewriting is unreliable;
- multi-query retrieval;
- stronger cross-encoders;
- joint retriever-reranker training;
- sentence-level scientific evidence indexing;
- claim decomposition into atomic subclaims;
- contradiction-specific evidence extraction;
- natural-language inference models for final classification;
- constrained structured generation;
- confidence calibration;
- evidence citations in the final output;
- abstention when evidence quality is insufficient;
- end-to-end training of the complete verification pipeline.

---

# Technologies and Models

- Python
- Jupyter Notebook
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- SciFact
- BM25
- Dense Retrieval
- Hybrid Retrieval
- MPNet
- MiniLM
- PubMedBERT
- SciBERT
- Qwen2.5-3B-Instruct
- Llama-3.2-3B-Instruct
- BGE Cross-Encoder Reranker
- SpanBERT
- Hard-Negative Mining
- Pairwise Ranking Loss
- Retrieval-Augmented Generation
- Scientific Claim Verification
- Recall@k
- nDCG@k
- Verdict Accuracy

---

# Contributors

Developed for the ECS736P Information Retrieval module:

- Paraskevas Vogiatzopoulos
- Laman Mammadova
- Aishwarya Vijay
- Nimun Kaur Bajwa