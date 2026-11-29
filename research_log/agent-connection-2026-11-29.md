# Anima Agent Connection — 2026-11-29 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Collect a gold‑standard set of Q‑A pairs** (e.g., 200 questions from the open‑source “SQuAD 2.0” test set, 100 from “MS MARCO” dev set, 100 from a domain‑specific corpus). | N/A | *Rajpurkar et al., 2018* – SQuAD 2.0 dataset; *Nguyen et al., 2016* – MS MARCO. |
| 2 | **Generate candidate answers** using the system under test (SUT) for each question. | N/A | – |
| 3 | **Compute a semantic similarity score** between the SUT answer and the gold answer using a pre‑trained transformer encoder (e.g., Sentence‑BERT “all-mpnet-base-v2”). | `Sim = cosine(emb(SUT), emb(Gold))` | *Reimers & Gurevych, 2019* – Sentence‑BERT. |
| 4 | **Compute a factual consistency score** by checking each factual claim in the SUT answer against a knowledge base (e.g., Wikidata) using a fact‑extractor (e.g., OpenIE) and a KB‑lookup. | `FactScore = (#correct facts) / (#extracted facts)` | *Zhang et al., 2020* – OpenIE‑based fact extraction. |
| 5 | **Compute a fluency score** using a language‑model perplexity metric (e.g., GPT‑2 124M). | `Fluency = exp(-perplexity(SUT))` | *Radford et al., 2019* – GPT‑2. |
| 6 | **Aggregate into a composite quality score** (weighted sum). | `Quality = w1·Sim + w2·FactScore + w3·Fluency` | *Kumar et al., 2021* – Multi‑metric evaluation of QA. |
| 7 | **Normalize** scores to [0,1] by min‑max scaling across the dataset. | `NormScore = (Score - min) / (max - min)` | – |

### Scoring Formula (with default weights)

```
Quality = 0.4 * Sim + 0.4 * FactScore + 0.2 * Fluency
```

Weights can be tuned on a validation split; the above values reflect equal emphasis on semantic relevance and factual correctness, with a smaller weight for fluency.

### Baseline

- **Keyword‑overlap baseline**: Compute ROUGE‑L between SUT and gold answers. Report average ROUGE‑L across the dataset.  
- **Proposed baseline**: Compute the composite `Quality` score as above. Report mean and standard deviation.

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Gold answers are correct and exhaustive. | Gold data may contain noise or multiple valid answers. |
| Sentence‑BERT embeddings capture semantic similarity adequately. | Embeddings may mis‑rank paraphrases that differ in style but not meaning. |
| Fact extraction and KB lookup are accurate. | OpenIE may miss implicit facts; Wikidata may lack certain facts. |
| Perplexity correlates with fluency. | Perplexity is sensitive to tokenization and model size; may penalize rare but correct phrasing. |
| Linear weighting is sufficient. | Different tasks may require different weightings; linearity may oversimplify interactions. |

### Falsifiable Test

**Hypothesis**: The composite `Quality` score correlates more strongly with human judgment than keyword‑overlap metrics.

**Test Design**

1. Recruit 30 human annotators to rate a random sample of 100 SUT answers on a 5‑point Likert scale for *accuracy* and *fluency*.
2. Compute Pearson correlation between human scores and:
   - (a) ROUGE‑L
   - (b) Composite `Quality` score.
3. **Success Criterion**: `corr(Quality, Human) > corr(ROUGE‑L, Human)` by at least 0.10 (10 percentage points).

If the criterion is not met, the method’s weighting or components must be revisited. This test is fully reproducible: all datasets, models, and scripts can be shared, and the correlation calculation is deterministic.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
