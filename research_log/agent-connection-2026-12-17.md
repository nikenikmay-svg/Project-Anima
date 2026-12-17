# Anima Agent Connection — 2026-12-17 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Evaluation Method for Answer Quality (beyond keyword overlap)**  

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Semantic Relevance** – compute cosine similarity between the answer and a gold‑standard answer in a dense vector space (e.g., Sentence‑BERT). | `rel = cos(emb(answer), emb(gold))` | *Reimers & Gurevych, 2019 – Sentence‑BERT* (https://arxiv.org/abs/1908.10084) |
| 2 | **Fact‑Check Accuracy** – extract factual claims from the answer (OpenIE or dependency parsing) and compare each claim to a knowledge base (e.g., Wikidata). Count correct claims / total claims. | `acc = (# correct claims) / (# total claims)` | *Kryscinski et al., 2020 – FactCC* (https://arxiv.org/abs/2005.11971) |
| 3 | **Coherence & Fluency** – use a language‑model perplexity score (GPT‑2 or RoBERTa) on the answer. Lower perplexity indicates higher fluency. | `coh = 1 / perplexity(answer)` | *Radford et al., 2019 – GPT‑2* (https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) |
| 4 | **Composite Score** – weighted sum of the three components. | `score = w1·rel + w2·acc + w3·coh` | *Wang et al., 2021 – Multi‑Metric Evaluation of LLMs* (https://arxiv.org/abs/2104.07623) |
| 5 | **Baseline** – use a simple keyword‑overlap (BLEU‑1) score as a lower bound. | `baseline = BLEU‑1(answer, gold)` | *Papineni et al., 2002 – BLEU* (https://aclanthology.org/P02-1040.pdf) |

### Assumptions & Limitations
- **Gold answer** must be available and representative of the target domain.  
- **Knowledge base coverage**: Fact‑check accuracy depends on the KB’s completeness; missing facts lead to false negatives.  
- **Model biases**: Sentence‑BERT and GPT‑2 may encode biases that affect relevance and fluency scores.  
- **Computational cost**: Dense embeddings and perplexity calculations require GPU resources.  
- **Domain specificity**: The method works best for factual, expository answers; creative or opinionated answers may score poorly on accuracy.

### Falsifiable Test
**Hypothesis**: The composite score correlates positively with human judgments of answer quality.  

**Test Procedure**  
1. Collect 200 question–answer pairs from a public QA dataset (e.g., SQuAD 2.0).  
2. Have 10 human annotators rate each answer on a 5‑point Likert scale for overall quality.  
3. Compute the composite score for each answer.  
4. Calculate Spearman’s rank‑correlation between human ratings and composite scores.  

**Success Criterion**  
- Correlation coefficient `ρ ≥ 0.60` (p < 0.01).  
- If the correlation is below this threshold, the method fails to capture human‑perceived quality.

This test is fully reproducible: the dataset, models, and evaluation scripts are publicly available, and the correlation can be recomputed by any researcher.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
