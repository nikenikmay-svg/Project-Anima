# Anima Agent Connection — 2026-12-12 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method (Semantic‑Factual‑Coherence, SFC)**  

| Component | What it measures | How it is computed | Evidence source |
|-----------|------------------|--------------------|------------------|
| **Semantic similarity (S)** | How closely the answer’s meaning matches a reference answer | Cosine similarity between sentence‑level embeddings (e.g., Sentence‑BERT `all-mpnet-base-v2`). | [Reimers & Gurevych, 2020](https://arxiv.org/abs/2004.09843) |
| **Factual correctness (F)** | Whether the answer contains true statements | For each factual claim, run a fact‑checking model (e.g., `facebook/opt-1.3b` fine‑tuned on FEVER) to get a binary score; average over claims. | [Kwiatkowski et al., 2019](https://arxiv.org/abs/1905.10661) |
| **Coherence & fluency (C)** | Grammaticality and logical flow | Compute perplexity with a large language model (e.g., GPT‑2 `gpt2-large`) and a coherence score from a discourse‑relation classifier (e.g., `bert-base-uncased` fine‑tuned on RST). | [Miller et al., 2020](https://arxiv.org/abs/2004.11271) |

### Scoring Formula

\[
\text{SFC} = \alpha \cdot S + \beta \cdot F + \gamma \cdot C
\]

*Weights*  
- \(\alpha = 0.4\)  
- \(\beta = 0.4\)  
- \(\gamma = 0.2\)

All sub‑scores are normalized to \([0,1]\). The final SFC score is also in \([0,1]\).

### Baseline

For a given question, use the *official* answer from the dataset (e.g., the gold answer in the MS MARCO passage‑ranking evaluation). Compute its SFC score; this is the baseline \(B\). Any system answer with SFC > \(B\) is considered better than the baseline.

### Falsifiable Test

**Hypothesis**: “SFC correlates with human judgment of answer quality.”  

**Test Procedure**  
1. Collect 200 question–answer pairs from a public QA benchmark (e.g., Natural Questions).  
2. Have 10 human annotators rate each answer on a 5‑point Likert scale for overall quality.  
3. Compute Pearson correlation \(r\) between the human scores and the SFC scores.  

**Success Criterion**  
- If \(r \ge 0.60\) (p < 0.01), the hypothesis is supported.  
- If \(r < 0.60\), the hypothesis is rejected.

### Rationale

- **Beyond keyword overlap**: SFC uses dense embeddings, fact‑checking, and discourse analysis, capturing meaning, truth, and fluency.  
- **Reproducibility**: All models are publicly available, and the weighting scheme is fixed.  
- **Interpretability**: Each component can be inspected separately.  
- **Scalability**: The method can be applied to any text pair without manual feature engineering.

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Reference answer is correct and comprehensive | If the reference is flawed, S will be misleading |
| Fact‑checking model’s coverage matches the domain | Domain‑specific facts may be missed |
| Embedding model captures all semantic nuances | Polysemy or context‑dependent meanings may still be mis‑aligned |
| Perplexity reflects fluency | Perplexity can be biased by model size and training data |

If any of the cited papers cannot be accessed, the corresponding component should be omitted or replaced with an alternative that has documented performance.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
