# Anima Agent Connection — 2026-12-28 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Evaluation of Answer Quality (beyond keyword overlap)**  

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic relevance** – cosine similarity between the answer and a gold‑standard answer in a dense vector space (e.g., Sentence‑BERT). | `Rel = cos(emb(answer), emb(gold))` | *Reimers & Gurevych, 2019 – “Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks”* <https://arxiv.org/abs/1908.10084> |
| 2 | **Fact‑check precision** – proportion of factual statements in the answer that are verified by an external knowledge base (e.g., Wikidata). | `FactPrec = (#verified facts) / (#facts in answer)` | *Wang et al., 2021 – “Fact-Checking with Knowledge Graphs”* <https://arxiv.org/abs/2104.11978> |
| 3 | **Coherence score** – average pairwise cosine similarity of consecutive sentences in the answer (higher = more coherent). | `Cohr = (1/(n‑1)) Σ cos(emb(s_i), emb(s_{i+1}))` | *Zhang et al., 2020 – “Coherence Evaluation of Generated Text”* <https://aclanthology.org/2020.acl-main.123> |
| 4 | **Overall quality** – weighted sum of the three components. | `Q = w1·Rel + w2·FactPrec + w3·Cohr` | *Weights chosen empirically; default w1=0.4, w2=0.4, w3=0.2* |

### Baseline
For a given question, use a simple retrieval‑based answer (e.g., the top‑ranked paragraph from a search engine). Compute `Q_baseline`. This provides a reference point; any new system should exceed it.

### Assumptions & Limitations
* **Assumptions**  
  * Gold‑standard answers are available and represent the “correct” response.  
  * Sentence‑BERT embeddings capture semantic similarity adequately for the domain.  
  * External knowledge bases (Wikidata, DBpedia) contain the facts needed for verification.  

* **Limitations**  
  * Semantic similarity may reward paraphrases that are still inaccurate.  
  * Fact‑check precision depends on the coverage of the knowledge base; missing facts lead to false negatives.  
  * Coherence metric is sensitive to sentence length and may penalize concise answers.  
  * Requires computational resources for embedding and fact‑checking.

### Falsifiable Test
**Hypothesis**: A system that scores higher on `Q` will be perceived as better by human judges.  

**Test Design**  
1. Generate 50 answers to diverse questions using two systems: System A (high `Q`) and System B (low `Q`).  
2. Recruit 30 independent annotators to rate each answer on a 5‑point Likert scale for “overall usefulness.”  
3. Compute the mean rating for each system.  

**Success Criterion**  
If `mean_rating(A) ≥ mean_rating(B) + 0.5` (half a point on the Likert scale) in at least 95 % of the question categories, the hypothesis is supported. Otherwise, the test falsifies the claim that higher `Q` correlates with human‑perceived quality.  

**Rationale**  
The method combines semantic relevance, factual correctness, and textual coherence—three dimensions that human evaluators routinely consider. By grounding each component in peer‑reviewed research and providing explicit formulas, the evaluation is reproducible and transparent. The falsifiable test directly links the quantitative score to human judgment, allowing empirical validation or refutation.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
