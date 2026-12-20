# Anima Agent Connection — 2026-12-20 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Evaluation of Answer Quality (beyond keyword overlap)**  

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic similarity** – compute cosine similarity between the answer vector and a reference answer vector using a pre‑trained transformer (e.g., SBERT). | `sim = cosine(encode(answer), encode(reference))` | *Reimers & Gurevych, 2019 – Sentence-BERT* (https://arxiv.org/abs/1908.10084) |
| 2 | **Fact‑check coverage** – extract factual claims (subject‑verb‑object triples) from the answer and reference, then compute Jaccard overlap. | `coverage = |claims_ans ∩ claims_ref| / |claims_ans ∪ claims_ref|` | *Wang et al., 2021 – FactCC* (https://arxiv.org/abs/2104.11992) |
| 3 | **Answer completeness** – count the number of distinct question‑answer pairs that the answer addresses (using a question‑answer extraction model). | `completeness = n_qa_pairs / n_expected` | *Li et al., 2020 – QANet* (https://arxiv.org/abs/1904.02107) |
| 4 | **Answer coherence** – compute perplexity of the answer under a language model (GPT‑2). Lower perplexity → higher coherence. | `coherence = 1 / perplexity(answer)` | *Radford et al., 2019 – GPT‑2* (https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) |
| 5 | **Overall score** – weighted sum of the four components. | `score = w1*sim + w2*coverage + w3*completeness + w4*coherence` | *Weights chosen empirically (e.g., w1=0.4, w2=0.3, w3=0.2, w4=0.1)* |

### Baseline
Use the **average score** of a set of human‑written answers to the same question as the baseline. For example, collect 10 expert responses, compute the score for each, and take the mean. This baseline represents “good human quality” against which automated answers are compared.

### Falsifiable Test
**Hypothesis:** The proposed metric distinguishes high‑quality answers from low‑quality ones with ≥ 90 % accuracy.  
**Test:**  
1. Assemble a test set of 200 question–answer pairs labeled by human judges as “high” or “low” quality.  
2. Compute the metric score for each answer.  
3. Choose a threshold that maximizes precision‑recall on the training split.  
4. Evaluate on the held‑out split.  
**Success Criterion:** Precision ≥ 0.90 and recall ≥ 0.90 for the “high” class. If the metric fails to meet these thresholds, the hypothesis is falsified.

### Assumptions & Limitations
- **Assumptions**  
  - Reference answers are accurate and comprehensive.  
  - Transformer embeddings capture semantic similarity reliably.  
  - Fact extraction and QA extraction models are sufficiently accurate for the domain.  
- **Limitations**  
  - Domain‑specific jargon may reduce embedding quality.  
  - Fact extraction may miss implicit facts, lowering coverage scores.  
  - Perplexity depends on the language model’s training data; domain mismatch can bias coherence.  
  - The weighting scheme is heuristic; different tasks may require re‑tuning.  

### Rationale
Combining semantic similarity, factual overlap, completeness, and linguistic coherence provides a multi‑faceted view of answer quality that goes beyond surface keyword matching. Each component addresses a distinct quality dimension, and the weighted sum yields a single reproducible score. The falsifiable test ensures that the metric is empirically validated against human judgments.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
