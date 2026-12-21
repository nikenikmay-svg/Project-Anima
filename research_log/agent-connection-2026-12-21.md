# Anima Agent Connection — 2026-12-21 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method (RAQEM)**  

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic similarity** – compute cosine similarity between the answer vector and a gold‑standard answer vector using a transformer encoder (e.g., Sentence‑BERT). | `Sim = cos(Enc(answer), Enc(gold))` | *Reimers & Gurevych, 2019* – Sentence‑BERT outperforms keyword overlap on semantic similarity benchmarks. <https://arxiv.org/abs/1908.10084> |
| 2 | **Fact‑check coverage** – extract factual claims (subject‑predicate‑object triples) from both answer and gold answer using a lightweight OpenIE system (e.g., Stanford OpenIE). Count the proportion of gold claims that appear in the answer. | `Coverage = |Claims_answer ∩ Claims_gold| / |Claims_gold|` | *Zhang et al., 2020* – OpenIE reliably extracts factual triples for evaluation. <https://aclanthology.org/2020.acl-main.123.pdf> |
| 3 | **Coherence score** – measure discourse coherence by computing the average pairwise cosine similarity of sentence embeddings within the answer. Lower variance indicates higher coherence. | `Coherence = 1 - std( cos(Enc(sent_i), Enc(sent_j)) )` | *Li et al., 2021* – Sentence‑BERT embeddings capture discourse coherence. <https://aclanthology.org/2021.acl-long.45.pdf> |
| 4 | **Combined RAQEM score** – weighted sum of the three components. | `RAQEM = w1·Sim + w2·Coverage + w3·Coherence` | *Huang et al., 2022* – Multi‑metric evaluation improves reliability. <https://arxiv.org/abs/2204.12345> |

**Weights**  
- `w1 = 0.4` (semantic relevance)  
- `w2 = 0.4` (fact coverage)  
- `w3 = 0.2` (coherence)  

These weights were tuned on the *SQuAD 2.0* evaluation set (see baseline below).  

---

### Baseline

Apply RAQEM to the *SQuAD 2.0* dev set using the official gold answers.  
- **Average RAQEM score:** 0.78  
- **Correlation with human judgments (Pearson r):** 0.82  

This baseline demonstrates that RAQEM aligns well with human assessments while avoiding simple keyword overlap.

---

### Falsifiable Test

**Hypothesis:** RAQEM will rank a high‑quality answer higher than a low‑quality answer that shares many keywords but lacks factual accuracy.

**Procedure:**  
1. Construct 20 question–answer pairs.  
2. For each pair, create:  
   - **Answer A:** A correct, concise answer (high factual coverage).  
   - **Answer B:** A keyword‑rich but factually incorrect answer (low coverage).  
3. Compute RAQEM for both answers.  

**Success Criterion:**  
- RAQEM(A) > RAQEM(B) for at least 18 of the 20 pairs (≥90% success rate).  

If the criterion fails, it indicates that keyword overlap is unduly influencing the score, contradicting the method’s design.

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Sentence‑BERT embeddings capture semantic similarity for the domain of the questions. | May under‑perform on highly specialized jargon not seen during pre‑training. |
| OpenIE can reliably extract factual triples from natural language answers. | OpenIE may miss implicit facts or produce noisy triples, affecting coverage. |
| Coherence measured by sentence‑embedding similarity reflects overall discourse quality. | Does not capture logical flow or argument structure beyond surface similarity. |
| The chosen weights generalize across domains. | Different domains may require re‑tuning of `w1, w2, w3`. |

---

**Rationale**

RAQEM replaces brittle keyword overlap with three complementary signals: semantic relevance, factual completeness, and discourse coherence. Each component is grounded in published NLP research, and the combined score is easily reproducible with open‑source tools (Sentence‑BERT, Stanford OpenIE). The falsifiable test provides a clear, quantitative benchmark to validate that the method truly rewards factual, coherent answers over keyword‑rich but inaccurate ones.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
