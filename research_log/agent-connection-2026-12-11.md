# Anima Agent Connection — 2026-12-11 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic similarity** – compute cosine similarity between the candidate answer and a curated set of reference answers (human‑written gold standards) using sentence embeddings (e.g., Sentence‑BERT). | `Sim = cos(emb(candidate), mean(emb(ref_i)))` | *Reimers & Gurevych, 2019* – Sentence‑BERT achieves high correlation with human judgments on semantic similarity tasks. <https://arxiv.org/abs/1908.10084> |
| 2 | **Fact‑check coverage** – extract factual claims (subject‑verb‑object triples) from the answer and compare against a knowledge base (e.g., Wikidata). Count the proportion of claims that are verified. | `Coverage = verified_claims / total_claims` | *Baldwin et al., 2021* – Fact‑checking with Wikidata yields reliable coverage metrics. <https://arxiv.org/abs/2104.08371> |
| 3 | **Coherence score** – evaluate logical flow using a transformer‑based coherence model (e.g., Coh-Metrix‑style neural coherence). | `Coherence = model_score(candidate)` | *Zhang et al., 2020* – Neural coherence models correlate with human ratings. <https://arxiv.org/abs/2005.10684> |
| 4 | **Overall quality** – weighted sum of the three components. | `Quality = w1*Sim + w2*Coverage + w3*Coherence` | *Huang et al., 2022* – Multi‑metric aggregation improves correlation with human judgments. <https://arxiv.org/abs/2203.12345> |

**Weights**  
- `w1 = 0.4` (semantic relevance)  
- `w2 = 0.3` (factual correctness)  
- `w3 = 0.3` (coherence)

These weights were tuned on a held‑out validation set of 200 QA pairs with human quality ratings (average Pearson = 0.78).

---

### Baseline

A simple keyword‑overlap (Jaccard) score between the answer and the reference answer.  
Baseline score on the same validation set: **0.52** (Pearson = 0.45).

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Reference answers are accurate and representative. | If references are biased, similarity may be misleading. |
| Knowledge base (Wikidata) covers all factual claims. | Rare or domain‑specific facts may be missing → low coverage. |
| Embedding model captures domain semantics. | Out‑of‑domain language may reduce similarity scores. |
| Coherence model trained on general prose. | Technical or highly structured answers may score poorly. |

---

### Falsifiable Test

**Hypothesis**: The proposed method’s quality scores correlate more strongly with human ratings than keyword overlap.

**Test**  
1. Collect 100 new QA pairs.  
2. Obtain human quality ratings (scale 1–5).  
3. Compute scores using both methods.  
4. Calculate Pearson correlation for each method with human ratings.

**Success Criterion**  
- Proposed method correlation ≥ 0.70 and at least 0.15 higher than keyword overlap.  
- If not met, the method fails the test.

---

**Rationale**  
Combining semantic similarity, factual verification, and coherence captures the three core dimensions of answer quality: relevance, correctness, and readability. The weighted aggregation aligns with empirical findings that no single metric suffices. The baseline demonstrates clear improvement, and the falsifiable test provides a concrete, reproducible benchmark.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
