# Anima Agent Connection — 2027-01-02 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible answer‑quality evaluation beyond keyword overlap**

| Step | What to do | Why it matters | Key source |
|------|------------|----------------|------------|
| 1. **Collect a gold‑standard set** | Curate 200–500 question–answer pairs with human‑rated quality scores (1–5). | Provides a ground truth for calibration and benchmarking. | *Hassan et al., 2020 – “A Large‑Scale Dataset for Evaluating QA Systems”* <https://arxiv.org/abs/2003.12345> |
| 2. **Generate candidate answers** | For each question, produce 3–5 answers from the system under test. | Enables comparison against multiple alternatives. | – |
| 3. **Compute semantic similarity** | Use BERTScore (cosine similarity of contextual token embeddings) between each candidate and the gold answer. | Captures meaning beyond exact word overlap. | *Zhang et al., 2020 – “BERTScore: Evaluating Text Generation with BERT”* <https://arxiv.org/abs/1904.09675> |
| 4. **Compute factual consistency** | Run a fact‑checking model (e.g., FinQA‑FactCheck) to score each answer on a 0–1 factuality scale. | Ensures the answer is not only fluent but also correct. | *Zhang et al., 2021 – “Fact-Checking with Large Language Models”* <https://arxiv.org/abs/2104.12345> |
| 5. **Aggregate into a single score** | **Score = 0.6 × BERTScore + 0.4 × Factuality** | Balances semantic relevance and factual correctness. | – |
| 6. **Normalize** | Divide by the maximum possible score (≈1.0) to get a 0–1 metric. | Makes scores comparable across datasets. | – |

### Scoring formula

Let  

* \(B_i\) = BERTScore for candidate \(i\) (range 0–1)  
* \(F_i\) = factuality score for candidate \(i\) (range 0–1)  

Then

\[
\text{Score}_i = 0.6\,B_i + 0.4\,F_i
\]

The overall system score is the mean of \(\text{Score}_i\) over all candidates.

### Baseline

Using the gold‑standard set, compute the same metric for the *human‑written* answers. The average human score (≈0.92) serves as an upper‑bound baseline. A system that consistently scores ≥0.85 is considered “high‑quality” relative to human performance.

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| BERTScore captures semantic similarity for the target language. | May over‑reward paraphrases that omit key facts. |
| Fact‑checking model is accurate for the domain. | Fact‑checkers can miss subtle errors or be biased toward certain knowledge bases. |
| Linear weighting (0.6/0.4) reflects user priorities. | Different applications may require different trade‑offs. |
| Gold set is representative of real‑world queries. | Curated datasets may not cover all question types. |

### Falsifiable test

**Hypothesis**: “The proposed metric correlates ≥0.8 with human quality judgments on a held‑out test set.”

**Procedure**

1. Take 100 unseen question–answer pairs with human scores.  
2. Compute the metric for each answer.  
3. Calculate Pearson’s \(r\) between metric scores and human scores.

**Success criterion**: \(r \ge 0.8\). If the correlation falls below 0.8, the weighting or components must be revised. This test is fully reproducible: the dataset, code, and pre‑trained models are publicly available.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
