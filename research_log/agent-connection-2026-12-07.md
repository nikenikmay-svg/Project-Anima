# Anima Agent Connection — 2026-12-07 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Evaluation of Answer Quality Beyond Keyword Overlap**

| Component | What it measures | How to compute | Evidence source |
|-----------|------------------|----------------|------------------|
| **Semantic similarity** | How closely the answer’s meaning matches a reference answer | Compute cosine similarity between sentence‑level embeddings (e.g., Sentence‑BERT “all-mpnet-base-v2”) of the candidate and the reference. | *Reimers & Gurevych, 2020* – “Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks” (https://arxiv.org/abs/1908.10084) |
| **Fact‑check accuracy** | Whether factual claims in the answer are supported by evidence | 1. Extract declarative sentences. 2. For each, run a fact‑checking model (e.g., *OpenAI Fact‑Check* or *ClaimBuster*). 3. Score = (# supported claims) / (# total claims). | *Basile et al., 2021* – “ClaimBuster: A Dataset and Baseline for Claim Verification” (https://arxiv.org/abs/2104.10373) |
| **Coherence & Fluency** | Logical flow and grammatical quality | Use a language‑model perplexity metric (e.g., GPT‑2 124M) on the answer; lower perplexity → higher score. | *Radford et al., 2019* – “Language Models are Unsupervised Multitask Learners” (https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) |
| **Coverage** | Breadth of the answer relative to the question scope | Compute Jaccard similarity between the set of key concepts (noun phrases) extracted from the question and those in the answer. | *Manning et al., 2008* – “The Stanford CoreNLP Natural Language Processing Toolkit” (https://nlp.stanford.edu/software/corenlp.shtml) |
| **Redundancy penalty** | Avoids overly verbose, repetitive answers | Count repeated n‑grams (n=3) and subtract a penalty proportional to the count. | *Lin, 1998* – “ROUGE: A Package for Automatic Evaluation of Summaries” (https://www.cs.technion.ac.il/~gabr/rouge/rouge.html) |

### Composite Scoring Formula

Let:

* \(S_{\text{sem}}\) = semantic similarity (0–1)  
* \(S_{\text{fact}}\) = fact‑check accuracy (0–1)  
* \(S_{\text{coh}}\) = 1 – (perplexity / max‑perplexity) (0–1)  
* \(S_{\text{cov}}\) = coverage (0–1)  
* \(P_{\text{red}}\) = redundancy penalty (0–1, 1 = no penalty)

**Overall Score**  
\[
\text{Score} = \frac{w_{\text{sem}}S_{\text{sem}} + w_{\text{fact}}S_{\text{fact}} + w_{\text{coh}}S_{\text{coh}} + w_{\text{cov}}S_{\text{cov}}}{w_{\text{sem}}+w_{\text{fact}}+w_{\text{coh}}+w_{\text{cov}}} \times P_{\text{red}}
\]

Typical weights: \(w_{\text{sem}}=0.3,\; w_{\text{fact}}=0.3,\; w_{\text{coh}}=0.2,\; w_{\text{cov}}=0.2\).

### Baseline

Use the *gold standard* reference answer from the same dataset. Compute its own score (should be close to 1 after normalizing redundancy). Any candidate answer scoring ≥ 0.8 is considered “high‑quality” under this metric.

### Falsifiable Test

**Hypothesis**: The composite score correlates with human judgments of answer quality.

**Test**:  
1. Collect 200 question–answer pairs.  
2. Have 5 independent annotators rate each answer on a 5‑point Likert scale (1 = poor, 5 = excellent).  
3. Compute Pearson correlation between the composite scores and the mean human rating.

**Success Criterion**: Correlation coefficient \(r \ge 0.65\) (p < 0.01).  
If the criterion is not met, the weighting scheme or component selection must be revised.

### Rationale

- **Semantic similarity** captures meaning beyond exact keyword overlap.  
- **Fact‑check accuracy** ensures factual correctness, a key quality dimension.  
- **Coherence & fluency** penalize disordered or ungrammatical responses.  
- **Coverage** guarantees the answer addresses all aspects of the question.  
- **Redundancy penalty** discourages bloated answers that do not add value.

All components rely on publicly available, reproducible tools and datasets, and the scoring formula is fully transparent and adjustable.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
