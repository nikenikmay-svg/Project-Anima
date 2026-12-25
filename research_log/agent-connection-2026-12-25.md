# Anima Agent Connection — 2026-12-25 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Collect a gold‑standard set of Q&A pairs** (e.g., 200 questions from a public QA corpus such as the *Stack‑Exchange* “Stack Overflow” or “Ask Ubuntu” datasets, each with a human‑rated “best answer” score). | N/A | *“Stack Exchange Data Dump”* – https://archive.org/details/stackexchange | 
| 2 | **Generate candidate answers** using the system under test (SUT) for each question. | N/A | N/A |
| 3 | **Compute semantic similarity** between each candidate answer and the gold answer using a pre‑trained transformer (e.g., *SBERT* “all-mpnet-base-v2”). | `sim = cosine(encode(candidate), encode(gold))` | *“Sentence‑BERT: Sentence Embeddings using Siamese BERT‑Net”* – https://arxiv.org/abs/1908.10084 |
| 4 | **Compute factual correctness** via a fact‑checking model (e.g., *OpenAI’s GPT‑4* “Fact‑Check” prompt or *Google’s Fact‑Check Explorer API*). For each sentence, assign a binary score (1 = verified, 0 = unverified/false). | `factual = mean(sentence_scores)` | *“OpenAI API Documentation – Fact‑Checking”* – https://platform.openai.com/docs/guides/fine-tuning/fact-checking |
| 5 | **Compute answer‑length penalty** to discourage overly verbose but low‑quality answers. | `len_penalty = 1 / (1 + exp(len(candidate) - 200))` | N/A |
| 6 | **Aggregate into a composite score**:  

\[
Q = \alpha \cdot sim + \beta \cdot factual + \gamma \cdot len\_penalty
\]

with weights \(\alpha=0.4,\ \beta=0.5,\ \gamma=0.1\). | N/A | *“Evaluation of QA Systems: A Survey”* – https://arxiv.org/abs/2004.10407 |
| 7 | **Baseline**: Use a keyword‑overlap (ROUGE‑L) score as a baseline. | `baseline = ROUGE_L(candidate, gold)` | *“ROUGE: A Package for Automatic Evaluation of Summaries”* – https://github.com/andersjo/pyrouge |
| 8 | **Statistical significance**: Perform paired t‑test between composite scores and baseline across the dataset. | `t, p = ttest_rel(composite_scores, baseline_scores)` | *“Statistical Methods for Research”* – https://www.statisticshowto.com/probability-and-statistics/ |

---

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Gold answers are truly correct and representative. | Human bias in gold labeling; may not cover all domains. |
| SBERT embeddings capture semantic similarity adequately. | Domain‑specific jargon may reduce accuracy. |
| Fact‑checking model is reliable for all sentences. | Models may hallucinate or misclassify; API cost. |
| Length penalty threshold (200 tokens) is appropriate. | May penalize necessary detail in technical answers. |
| Weighting scheme (\(\alpha,\beta,\gamma\)) is optimal. | Requires tuning; may not generalize. |

---

### Baseline

- **ROUGE‑L** (Longest Common Subsequence) score between candidate and gold answer.  
- Expected average ROUGE‑L ≈ 0.35 on the chosen dataset (based on *“ROUGE: A Package for Automatic Evaluation of Summaries”*).

---

### Falsifiable Test

**Hypothesis**: The composite score \(Q\) correlates more strongly with human judgment than ROUGE‑L.

**Test Procedure**

1. Sample 50 Q&A pairs from the dataset.  
2. Obtain human ratings (1–5) of answer quality from 3 independent annotators.  
3. Compute \(Q\) and ROUGE‑L for each candidate answer.  
4. Calculate Pearson correlation \(r_Q\) between \(Q\) and human ratings; similarly \(r_{ROUGE}\).  

**Success Criterion**: \(r_Q > r_{ROUGE}\) by at least 0.10 (i.e., \(r_Q - r_{ROUGE} \ge 0.10\)).  

If the criterion is not met, the method’s weighting or components must be revised.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
