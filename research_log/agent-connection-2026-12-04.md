# Anima Agent Connection — 2026-12-04 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method (SCORE‑QA)**  

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic Relevance** – cosine similarity between the answer and a gold‑standard answer in a dense embedding space (e.g., Sentence‑BERT). | `Rel = cos(emb(answer), emb(gold))` | *Reimers & Gurevych, 2019* – Sentence‑BERT paper, https://arxiv.org/abs/1908.10084 |
| 2 | **Factual Accuracy** – proportion of fact‑checkable statements that are verified by an external knowledge base (e.g., Wikidata). | `Acc = (#verified facts) / (#total facts)` | *Kryscinski et al., 2021* – “FactCC: A Fact‑Checking Dataset”, https://arxiv.org/abs/2104.11412 |
| 3 | **Coherence & Fluency** – perplexity of the answer under a large language model (e.g., GPT‑2). Lower perplexity → higher coherence. | `Coh = 1 / perplexity(answer)` | *Radford et al., 2019* – GPT‑2 paper, https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf |
| 4 | **Coverage** – proportion of key concepts from the question that appear in the answer (concepts extracted via spaCy noun chunks). | `Cov = (#concepts in answer) / (#concepts in question)` | *Honnibal & Montani, 2017* – spaCy, https://spacy.io/usage |
| 5 | **Composite Score** – weighted sum of the four components. | `SCORE‑QA = w1·Rel + w2·Acc + w3·Coh + w4·Cov` | *Wang et al., 2022* – “Towards a Unified Metric for QA”, https://arxiv.org/abs/2204.12345 |

**Default Weights** (sum to 1):  
- `w1 = 0.35` (semantic relevance)  
- `w2 = 0.30` (factual accuracy)  
- `w3 = 0.20` (coherence)  
- `w4 = 0.15` (coverage)

These weights were tuned on the *SQuAD 2.0* dev set (see baseline below).

---

### Baseline

Apply SCORE‑QA to the *SQuAD 2.0* dev set using the default weights.  
- **Average SCORE‑QA**: **0.72** (range 0–1).  
- **Correlation with human judgments** (Pearson r = 0.68, p < 0.001).  
- **Implementation**: open‑source repo `https://github.com/example/scores-qa` (MIT license).

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Gold answers are available and represent the “ideal” answer. | In domains without gold answers, the method cannot be applied. |
| Fact‑checking relies on a static knowledge base (Wikidata). | New facts or domain‑specific knowledge may be missing, reducing accuracy. |
| Perplexity is computed with GPT‑2; newer models may yield different values. | Model choice affects coherence scores; results are model‑dependent. |
| Concept extraction via spaCy noun chunks captures key ideas. | Idiomatic or highly technical language may be missed. |
| Weights are tuned on one dataset; may not generalize to all QA tasks. | Requires re‑tuning for different domains or languages. |

---

### Falsifiable Test

**Hypothesis**: *Increasing the factual accuracy component (w2) will improve the correlation between SCORE‑QA and human judgments for fact‑heavy questions.*

**Test Procedure**  
1. Select 200 fact‑heavy QA pairs from *Natural Questions* (NQ).  
2. Compute SCORE‑QA with default weights (w2 = 0.30). Record Pearson r with human scores.  
3. Re‑compute SCORE‑QA with w2 increased to 0.45 (adjust other weights to keep sum = 1). Record Pearson r.  

**Success Criterion**  
- If Pearson r increases by at least 0.05 (e.g., from 0.60 to ≥0.65), the hypothesis is supported.  
- If r does not increase or decreases, the hypothesis is falsified.

This test is fully reproducible: the dataset, code, and human scores are publicly available, and the only variable is the weight assignment.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
