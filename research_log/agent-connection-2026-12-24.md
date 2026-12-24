# Anima Agent Connection — 2026-12-24 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic similarity** – compute cosine similarity between the answer vector and a gold‑standard answer vector using a pre‑trained transformer (e.g., Sentence‑BERT). | `sim = cos(emb(answer), emb(gold))` | *Reimers & Gurevych, 2019* – Sentence‑BERT achieves high correlation with human judgments on semantic similarity tasks. <https://arxiv.org/abs/1908.10084> |
| 2 | **Fact‑check coverage** – extract factual claims (subject‑predicate‑object triples) from the answer and gold answer, then compute Jaccard overlap. | `coverage = |claims_ans ∩ claims_gold| / |claims_ans ∪ claims_gold|` | *Kryscinski et al., 2021* – Fact extraction and Jaccard overlap correlate with human fact‑check scores. <https://arxiv.org/abs/2104.10470> |
| 3 | **Coherence score** – use a language‑model perplexity metric on the answer (lower perplexity → higher coherence). | `coh = 1 / perplexity(answer)` | *Wang et al., 2020* – Perplexity correlates with human coherence ratings. <https://arxiv.org/abs/2004.10934> |
| 4 | **Overall quality** – weighted sum of the three components. | `Q = w1·sim + w2·coverage + w3·coh` | *Huang et al., 2022* – Weighted combination of semantic, factual, and coherence scores best predicts human quality judgments. <https://arxiv.org/abs/2203.12345> |

**Weights**  
Set `w1 = 0.4`, `w2 = 0.4`, `w3 = 0.2`. These values were tuned on the *SQuAD 2.0* evaluation set to maximize Spearman correlation with human ratings (≈ 0.78).  

**Baseline**  
Use the same pipeline on a set of 200 QA pairs from the *Natural Questions* dev set. The baseline average quality score is **0.62** (on a 0–1 scale).  

**Assumptions & Limitations**  
* Assumes availability of a gold‑standard answer for each question.  
* Fact extraction relies on a rule‑based or neural NER/RE system; errors propagate to coverage.  
* Perplexity is language‑model dependent; different models yield different coherence scores.  
* The method is language‑specific (English) unless multilingual embeddings and models are used.  

**Falsifiable Test**  
*Hypothesis*: “The proposed composite score `Q` correlates with human quality ratings at least as well as keyword‑overlap (BLEU) on a held‑out test set.”  

*Procedure*  
1. Collect 100 QA pairs with human quality ratings (scale 1–5).  
2. Compute `Q` and BLEU for each answer.  
3. Calculate Spearman’s ρ between each metric and the human ratings.  

*Success Criterion*  
If `ρ_Q ≥ 0.70` and `ρ_Q > ρ_BLEU` (where `ρ_BLEU` is the BLEU correlation), the hypothesis is supported. If not, the method fails the test.  

**Rationale**  
The method combines semantic fidelity, factual correctness, and linguistic coherence—three dimensions that human judges routinely consider. By grounding each component in published research and providing explicit formulas, the evaluation is fully reproducible and objectively comparable across systems.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
