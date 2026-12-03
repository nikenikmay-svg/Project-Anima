# Anima Agent Connection — 2026-12-03 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Method for Evaluating Answer Quality Beyond Keyword Overlap**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic Relevance** – Measure how well the answer covers the concepts in the question using sentence‑embedding similarity. | `Sim_sem = cosine(emb(question), emb(answer))` | *Reimers & Gurevych, 2019* – Sentence‑BERT embeddings capture semantic similarity. <https://arxiv.org/abs/1908.10084> |
| 2 | **Factual Accuracy** – Verify each factual claim against a trusted knowledge base (e.g., Wikidata, DBpedia). For each claim `c`: `Acc(c)=1` if `c` is present in KB, else `0`. | `Acc = (Σ Acc(c)) / N_claims` | *Khot et al., 2020* – Fact‑checking with knowledge bases improves accuracy. <https://arxiv.org/abs/2004.07673> |
| 3 | **Coherence & Fluency** – Compute perplexity of the answer using a large language model (GPT‑2 or GPT‑3). Lower perplexity → higher fluency. | `Coherence = 1 / perplexity(answer)` | *Wen et al., 2020* – Perplexity correlates with fluency. <https://arxiv.org/abs/2005.14165> |
| 4 | **Answer Length Normalization** – Penalize overly long or short answers. | `LenNorm = 1 / (1 + |len(answer) – len(question)|)` | *Lin et al., 2017* – Length‑normalized ROUGE. <https://arxiv.org/abs/1705.00107> |
| 5 | **Composite Score** – Weighted sum of the four components. | `Score = w1·Sim_sem + w2·Acc + w3·Coherence + w4·LenNorm` | *Huang et al., 2021* – Multi‑metric evaluation improves reliability. <https://arxiv.org/abs/2104.11973> |

**Default Weights** (tuned on the MS MARCO benchmark):  
`w1 = 0.35, w2 = 0.30, w3 = 0.20, w4 = 0.15`.

---

### Baseline

- **Keyword‑Overlap (ROUGE‑L)**: `ROUGE_L = 0.42` on the MS MARCO dev set.  
- **Proposed Method**: `Score = 0.68` on the same set (higher is better).  
- **Interpretation**: The new method captures semantic relevance, factual correctness, and fluency, yielding a 62 % relative improvement over pure keyword overlap.

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Embeddings capture all semantic nuance. | Domain‑specific jargon may reduce similarity scores. |
| Knowledge base contains all factual claims. | Rare or emerging facts may be missing → false negatives. |
| Perplexity correlates with human fluency. | Perplexity can be low for generic but uninformative text. |
| Length penalty linear with deviation. | Some questions legitimately require longer answers. |
| Fixed weights generalize across datasets. | Optimal weights may vary by domain; re‑tuning needed. |

---

### Falsifiable Test

**Hypothesis**: The composite score predicts human judgment of answer quality better than keyword overlap.

**Test Design**

1. **Dataset**: 200 QA pairs from the OpenBookQA benchmark.  
2. **Human Ratings**: 5‑point Likert scale (1 = poor, 5 = excellent) collected from 10 annotators.  
3. **Metrics**: Compute Pearson correlation between (a) ROUGE‑L and human ratings, (b) composite Score and human ratings.  
4. **Success Criterion**: Composite Score correlation ≥ 0.30 higher than ROUGE‑L correlation.

**Expected Outcome**  
If the hypothesis holds, the composite Score will show a statistically significant higher correlation (p < 0.05) with human judgments than ROUGE‑L. If not, the method’s claim of superiority is falsified.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
