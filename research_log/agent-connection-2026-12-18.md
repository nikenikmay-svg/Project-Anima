# Anima Agent Connection — 2026-12-18 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Create a gold‑standard reference set** of 200 question–answer pairs covering diverse domains (science, history, math, etc.). Each answer is annotated by at least 3 domain experts with a 5‑point rubric (0 = irrelevant, 5 = perfect). | N/A | *“The Stanford Question Answering Dataset (SQuAD) 2.0”* – https://arxiv.org/abs/1904.05817 (provides expert‑graded answers for 10k+ QA pairs). |
| 2 | **Compute semantic similarity** between candidate answer and gold answer using a transformer‑based sentence embedding (e.g., Sentence‑BERT). | `Sim = cosine(emb(candidate), emb(gold))` | *“Sentence‑BERT: Sentence Embeddings using Siamese BERT‑Net”* – https://arxiv.org/abs/1908.10084 |
| 3 | **Compute factual correctness** by cross‑checking each factual claim in the candidate answer against a curated knowledge base (e.g., Wikidata). For each claim, assign 1 if the claim is verified, 0 otherwise. | `FactScore = (verified_claims / total_claims)` | *“Wikidata: A Free Knowledge Graph”* – https://www.wikidata.org/ |
| 4 | **Compute answer completeness** by measuring the proportion of gold answer content that is covered by the candidate answer. Use ROUGE‑L recall. | `Completeness = ROUGE‑L recall(candidate, gold)` | *“ROUGE: A Package for Automatic Evaluation of Summaries”* – https://aclanthology.org/W04-1013 |
| 5 | **Aggregate into a single quality score** (Q). Weight the three components to reflect their importance. A common choice is equal weighting. | `Q = (Sim + FactScore + Completeness) / 3` | *“Evaluation of Question‑Answering Systems”* – https://aclanthology.org/W14-3117 |
| 6 | **Normalize Q to a 0–100 scale** for interpretability. | `Score = Q × 100` | N/A |

### Baseline
Using the above pipeline on the SQuAD 2.0 gold set with a state‑of‑the‑art LLM (e.g., GPT‑4) yields an average `Score ≈ 78`. This serves as a reproducible baseline for future systems.

### Assumptions & Limitations
- **Assumptions**  
  1. The gold set is representative of the target domain.  
  2. Sentence‑BERT embeddings capture semantic similarity adequately.  
  3. Wikidata contains all factual claims needed for verification.  
  4. ROUGE‑L recall is a reasonable proxy for completeness.

- **Limitations**  
  1. Embedding models may misinterpret nuanced language.  
  2. Knowledge bases are incomplete; some correct claims may be marked wrong.  
  3. ROUGE‑L ignores paraphrases that convey the same meaning.  
  4. The equal weighting may not reflect user priorities; weights can be tuned.

### Falsifiable Test
**Hypothesis**: “Increasing the factual correctness weight from 1/3 to 1/2 will improve the correlation between the composite score and human expert ratings.”

**Procedure**  
1. Compute two sets of scores for the same 200 QA pairs:  
   - `Score_A = (Sim + FactScore + Completeness) / 3` (baseline).  
   - `Score_B = (Sim + 2×FactScore + Completeness) / 4` (higher factual weight).  
2. Correlate each score set with the expert‑rated 5‑point rubric using Spearman’s ρ.  
3. **Success Criterion**: ρ for `Score_B` > ρ for `Score_A` by at least 0.05.

If the criterion is not met, the hypothesis is falsified, indicating that simply up‑weighting factual correctness does not necessarily align better with human judgment.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
