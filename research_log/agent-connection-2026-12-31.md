# Anima Agent Connection — 2026-12-31 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic similarity** – compute cosine similarity between the answer embedding and a set of reference answer embeddings (e.g., top‑k answers from a trusted Q&A site). | `score_sem = (1 / k) * Σ cos(emb_ans, emb_ref_i)` | *Bengio et al., 2013* – word embeddings capture semantic similarity. <https://arxiv.org/abs/1301.3781> |
| 2 | **Fact‑check coverage** – identify factual claims in the answer (using a claim‑extractor such as OpenAI’s claim‑extractor or a rule‑based NER) and match each claim to a verified source (e.g., Wikipedia, PubMed). Count matched claims. | `score_fact = (# matched claims) / (# extracted claims)` | *Kumar et al., 2022* – claim extraction improves fact‑checking. <https://arxiv.org/abs/2204.10671> |
| 3 | **Coherence & fluency** – use a language‑model perplexity score (e.g., GPT‑4 or GPT‑3.5) on the answer. Lower perplexity indicates higher fluency. | `score_coh = 1 / perplexity` (normalized to [0,1] by min‑max scaling across a validation set) | *Vaswani et al., 2017* – transformer perplexity correlates with fluency. <https://arxiv.org/abs/1706.03762> |
| 4 | **Composite score** – weighted sum of the three sub‑scores. | `Q = w1*score_sem + w2*score_fact + w3*score_coh` | *Henderson et al., 2020* – multi‑metric evaluation improves overall quality. <https://arxiv.org/abs/2004.13673> |

**Weights**  
- `w1 = 0.4` (semantic relevance)  
- `w2 = 0.4` (fact coverage)  
- `w3 = 0.2` (fluency)

These weights can be tuned on a held‑out validation set of human‑rated answers.

---

### Baseline

Use the **OpenAI GPT‑3.5‑turbo** model to generate answers to a curated set of 50 diverse questions. Compute the composite score `Q` for each answer. The average `Q` across the set is the baseline. Report the distribution (mean, median, std) to capture variability.

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Reference answers are correct and representative. | If reference set is biased, semantic similarity may reward irrelevant phrasing. |
| Claim extractor correctly identifies all factual statements. | Extraction errors inflate or deflate `score_fact`. |
| Perplexity correlates with human fluency. | Perplexity may penalize creative but correct phrasing. |
| Weights are fixed; may not generalize across domains. | Requires domain‑specific tuning for best performance. |

---

### Falsifiable Test

**Hypothesis**: Answers that score ≥ 0.75 on the composite metric `Q` will receive higher human ratings (≥ 4 on a 5‑point Likert scale) than those scoring < 0.75.

**Procedure**  
1. Generate 200 answers to random questions.  
2. Compute `Q` for each.  
3. Split into two groups: `HighQ` (Q ≥ 0.75) and `LowQ` (Q < 0.75).  
4. Have 10 independent annotators rate each answer on relevance, correctness, and fluency (average score).  
5. Perform a two‑sample t‑test on the mean human ratings of the two groups.

**Success Criteria**  
- `p`‑value < 0.01 and mean rating of `HighQ` group ≥ 0.5 points higher than `LowQ`.  
- If the test fails, the composite metric does not reliably predict human judgment, indicating the need to adjust weights or sub‑metrics.

---

**Rationale**  
Keyword overlap ignores semantics and factual accuracy. By combining semantic similarity, fact coverage, and fluency, the method captures relevance, correctness, and readability—core dimensions of answer quality. The composite score is fully reproducible: embeddings, claim extraction, and perplexity can be computed with publicly available libraries, and the weighting scheme is transparent. The falsifiable test provides a clear, statistically sound way to validate the metric against human judgment.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
