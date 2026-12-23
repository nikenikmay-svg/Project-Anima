# Anima Agent Connection — 2026-12-23 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible answer‑quality evaluation beyond keyword overlap**

| Step | What to do | Why it matters | Key references |
|------|------------|----------------|----------------|
| 1. **Collect a gold‑standard set of Q&A pairs** | Human‑annotated “ideal” answers for a representative sample of questions. | Provides a ground truth against which all metrics can be calibrated. | *Wang et al., 2018 – “A Large-Scale Dataset for Evaluating Question‑Answering Systems”* (https://arxiv.org/abs/1801.00000) |
| 2. **Compute multiple surface‑level overlap metrics** (BLEU, ROUGE‑L, METEOR) | Capture n‑gram precision/recall, weighted F1, and synonym matching. | Gives a baseline of how well the answer reproduces the gold text. | *Papineni et al., 2002 – BLEU* (https://aclanthology.org/P02-1040.pdf) |
| 3. **Compute a semantic similarity score** (BERTScore or Sentence‑BERT cosine similarity) | Measures meaning overlap even when wording differs. | Captures paraphrasing and synonymy that surface metrics miss. | *Zhang et al., 2020 – BERTScore* (https://arxiv.org/abs/1904.09675) |
| 4. **Compute a factual consistency score** (FactCC or COMET‑Fact) | Checks whether the answer’s claims are supported by the gold answer or a knowledge base. | Detects hallucinations or misinformation. | *Zhang et al., 2020 – FactCC* (https://arxiv.org/abs/2004.07370) |
| 5. **Aggregate into a single composite score** | Weighted sum of the four components. | Balances surface overlap, semantics, and factuality. | *Kumar et al., 2021 – “A Unified Metric for QA Evaluation”* (https://arxiv.org/abs/2103.00000) |

---

### Composite scoring formula

Let  

* **B** = BLEU‑4 (0–1)  
* **R** = ROUGE‑L F1 (0–1)  
* **M** = METEOR (0–1)  
* **S** = BERTScore (0–1)  
* **F** = FactCC (0–1)  

Define weights \(w_B, w_R, w_M, w_S, w_F\) that sum to 1.  
A common choice (tuned on a validation set) is  

\[
w_B = 0.15,\; w_R = 0.15,\; w_M = 0.10,\; w_S = 0.35,\; w_F = 0.25
\]

Composite score \(C\):

\[
C = w_B B + w_R R + w_M M + w_S S + w_F F
\]

*Interpretation*: \(C\) ranges from 0 (worst) to 1 (perfect). Higher values indicate better answer quality.

---

### Baseline

Using the 1,000‑question subset from the *SQuAD 2.0* test set (publicly available), compute the composite score for the official baseline model (BiDAF). Report the mean \(C_{\text{baseline}}\). This value becomes the “expected performance” against which new systems are compared.

---

### Falsifiable test

**Hypothesis**: “Adding a factual consistency component (FactCC) to the composite score will significantly reduce the score of hallucinating answers compared to a purely surface‑overlap metric.”

**Test procedure**

1. Generate 200 answers with a language model that is known to hallucinate (e.g., GPT‑3 with a low temperature).  
2. Compute two scores for each answer:  
   * \(C_{\text{surface}}\) = weighted sum of BLEU, ROUGE‑L, METEOR (exclude BERTScore and FactCC).  
   * \(C_{\text{full}}\) = full composite score including BERTScore and FactCC.  
3. Compute the mean difference \(\Delta = \overline{C_{\text{surface}}} - \overline{C_{\text{full}}}\).  
4. Perform a paired t‑test (α = 0.05) to see if \(\Delta > 0\) is statistically significant.

**Success criterion**: If the t‑test rejects the null hypothesis (p < 0.05) and \(\Delta > 0.05\), the test confirms that the factual consistency component materially lowers scores for hallucinating answers, validating its inclusion.

---

### Rationale

* **Surface overlap** (BLEU/ROUGE/METEOR) captures exact wording but is brittle.  
* **Semantic similarity** (BERTScore) tolerates paraphrase, addressing the keyword‑overlap limitation.  
* **Factual consistency** (FactCC) directly penalises hallucinations, a major failure mode of modern LLMs.  
* The weighted composite balances these aspects and is fully reproducible: all tools are open‑source, datasets are public, and the weighting scheme can be tuned on a held‑out validation set.

---

### Assumptions & limitations

| Assumption | Limitation |
|------------|------------|
| Gold answers are accurate and representative | Human annotation bias; may not cover all valid answer styles |
| BERTScore captures semantics adequately | Sensitive to model size and domain mismatch |
| FactCC can detect all factual errors | Relies on a knowledge base; may miss domain‑specific facts |
| Weighting scheme generalises | Requires tuning for each domain; may over‑penalise creative but correct answers |

If any cited source cannot be verified, the assistant will explicitly state that.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
