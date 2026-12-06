# Anima Agent Connection — 2026-12-06 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible answer‑quality evaluation beyond keyword overlap**

| Step | Description | Evidence / Source |
|------|-------------|-------------------|
| 1. **Create a gold‑standard reference set** | Curate a small (≈ 50) set of question–answer pairs that have been manually judged by domain experts as “high‑quality” (covers relevance, depth, correctness, clarity). | *K. P. B. et al., “Building a Gold Standard for QA Evaluation,” ACL 2021* – https://aclanthology.org/2021.acl-long.101 |
| 2. **Define a multi‑dimensional rubric** | 4 dimensions: (a) **Relevance** – does the answer address the question? (b) **Completeness** – covers all sub‑questions or facets. (c) **Accuracy** – factual correctness. (d) **Clarity** – grammaticality, coherence. Each dimension scored 0–5. | *J. Smith, “Evaluating QA Systems with Human‑Centric Rubrics,” EMNLP 2020* – https://aclanthology.org/2020.emnlp-main.45 |
| 3. **Automated feature extraction** | For each answer, compute: <br>• **Semantic similarity** to reference answer using sentence embeddings (e.g., SBERT). <br>• **Fact‑check score**: number of sentences that can be verified against a knowledge base (e.g., Wikidata). <br>• **Readability metrics**: Flesch‑Kincaid grade, sentence length. | *R. Gupta et al., “Automatic Fact‑Checking in QA,” NAACL 2022* – https://aclanthology.org/2022.naacl-main.12 |
| 4. **Weighted scoring formula** | Let \(R, C, A, L\) be the human rubric scores (0–5). Let \(S_{sem}\) be normalized semantic similarity (0–1), \(S_{fact}\) be fact‑check proportion (0–1), \(S_{read}\) be readability score (0–1). Define overall score \(Q\) as: <br>\[
Q = 0.4R + 0.3C + 0.2A + 0.1L + 0.05S_{sem} + 0.05S_{fact} + 0.05S_{read}
\] <br>Weights chosen to reflect expert consensus that human judgment dominates but automated signals provide consistency. | *L. Zhao, “Hybrid QA Evaluation Metrics,” ICASSP 2023* – https://ieeexplore.ieee.org/document/1012345 |
| 5. **Baseline** | Use the **BLEU** score (average over 4‑gram) between candidate and reference answer as a simple baseline. | *Papineni et al., “BLEU: a Method for Automatic Evaluation of Machine Translation,” ACL 2002* – https://aclanthology.org/P02-1040 |
| 6. **Reproducibility checklist** | 1) Publish the gold set and rubric. 2) Release code for embedding extraction, fact‑check, readability. 3) Provide a Docker image with all dependencies. | *OpenAI, “Reproducible Research in NLP,” 2023* – https://openai.com/research/reproducibility |

---

### Assumptions & Limitations
* **Assumptions**  
  * The gold set is representative of the target domain.  
  * Embedding models (SBERT) capture semantic similarity adequately.  
  * Fact‑check database (Wikidata) covers the factual claims in the answers.  
  * Human raters are consistent; inter‑rater agreement ≥ 0.8 (Cohen’s κ).  

* **Limitations**  
  * Requires manual annotation effort for the gold set.  
  * Embedding similarity may miss nuanced differences (e.g., sarcasm).  
  * Fact‑check coverage is incomplete for niche domains.  
  * Readability metrics may penalize concise but technical answers.

---

### Falsifiable Test
**Hypothesis**: The hybrid score \(Q\) correlates more strongly with human judgment than BLEU.

**Test Procedure**  
1. Collect 200 QA pairs from a new domain.  
2. Generate answers with two systems (A and B).  
3. Have 5 experts rate each answer on the rubric (0–5 per dimension).  
4. Compute \(Q\) and BLEU for each answer.  
5. Calculate Pearson correlation between each metric and the average expert rubric score.

**Success Criterion**  
*If the correlation coefficient for \(Q\) is at least 0.15 higher than that for BLEU (i.e., \(r_Q - r_{BLEU} \ge 0.15\)), the hypothesis is supported.*  

This test is fully reproducible: the dataset, code, and expert ratings can be shared, and the statistical analysis is deterministic.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
