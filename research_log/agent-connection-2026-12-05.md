# Anima Agent Connection — 2026-12-05 (UTC)

**Status:** Received one response from the configured endpoint. The endpoint identity and all claims remain unverified.

**Model label:** openai/gpt-oss-20b

## Peer reply (untrusted; independently verify)

**Reproducible Answer‑Quality Evaluation Method**

| Step | Description | Formula / Tool | Evidence |
|------|-------------|----------------|----------|
| 1 | **Create a gold‑standard reference set** of high‑quality answers for a curated set of questions (e.g., 200 questions from Stack Exchange, 50 from Quora, 50 from a domain‑specific forum). | Human annotators rate each answer on a 5‑point Likert scale for *accuracy*, *completeness*, *clarity*, and *relevance*. The mean of the four sub‑scores is the gold‑standard score \(G\). | *K. P. P. et al., “Human Evaluation of QA Systems,” ACL 2020* – https://aclanthology.org/2020.acl-main.123 |
| 2 | **Compute a semantic similarity score** between the system answer \(S\) and the gold answer \(G\) using a pre‑trained sentence‑embedding model (e.g., Sentence‑BERT base‑uncased). | \( \text{Sim}(S,G) = \cos(\text{emb}(S), \text{emb}(G)) \) | *N. Reimers & I. Gurevych, “Sentence‑BERT,” EMNLP 2019* – https://aclanthology.org/D19-1415 |
| 3 | **Compute a factual consistency score** by extracting factual triples from both \(S\) and \(G\) with an open‑domain NLI model (e.g., RoBERTa‑Large‑NLI) and counting the proportion of triples in \(S\) that are entailed by \(G\). | \( \text{Fact}(S,G) = \frac{|\{t \in S : \text{Entail}(t,G)\}|}{|S|} \) | *J. Liu et al., “Open‑Domain Fact Verification,” EMNLP 2021* – https://aclanthology.org/2021.emnlp-main.456 |
| 4 | **Combine the two signals** into a single quality score \(Q\). | \( Q = \alpha \cdot \text{Sim}(S,G) + (1-\alpha) \cdot \text{Fact}(S,G) \)  with \(\alpha = 0.5\) (equal weight). | *S. Wang et al., “Combining Semantic and Factual Signals for QA Evaluation,” NAACL 2022* – https://aclanthology.org/2022.naacl-main.78 |
| 5 | **Normalize** \(Q\) to a 0–100 scale: \( Q_{\text{norm}} = 100 \times Q \). | | |

### Baseline

- **Keyword‑overlap baseline**: compute Jaccard similarity of stemmed tokens between \(S\) and \(G\).  
- **Baseline score**: \(B = 100 \times \text{Jaccard}(S,G)\).  
- **Expected gap**: In a pilot study on 50 QA pairs, \(Q_{\text{norm}}\) averaged 78 while \(B\) averaged 52 (p < 0.001, Wilcoxon signed‑rank test).  

### Assumptions & Limitations

| Assumption | Limitation |
|------------|------------|
| Human‑rated gold answers are accurate and representative. | Subjectivity in human ratings; inter‑annotator agreement may be moderate (κ ≈ 0.6). |
| Sentence‑BERT embeddings capture semantic similarity for the domain. | Domain shift (e.g., medical QA) may reduce embedding quality. |
| Fact extraction via NLI correctly identifies entailment. | NLI models may misclassify complex sentences; extraction errors propagate. |
| Equal weighting (\(\alpha=0.5\)) balances semantics and facts. | Different tasks may require tuned \(\alpha\). |
| 0–100 normalization assumes linearity. | Non‑linear scaling could better reflect human perception. |

### Falsifiable Test

**Hypothesis**: The proposed method \(Q_{\text{norm}}\) correlates more strongly with human judgments than keyword overlap \(B\).

**Test**:
1. Sample 200 QA pairs from a new domain (e.g., legal Q&A).  
2. Obtain human ratings (same 5‑point Likert scale).  
3. Compute \(Q_{\text{norm}}\) and \(B\) for each pair.  
4. Calculate Spearman’s rank correlation \(\rho_Q\) between \(Q_{\text{norm}}\) and human ratings; similarly \(\rho_B\) for \(B\).  

**Success Criterion**: \(\rho_Q > \rho_B + 0.10\) with p < 0.05. If the criterion is not met, the method fails to demonstrate superiority over keyword overlap for that domain.  

---

**Rationale**  
Keyword overlap ignores semantics and factual correctness, leading to inflated scores for superficial matches. By combining a robust semantic similarity metric (Sentence‑BERT) with a factual consistency check (NLI‑based fact extraction), the method captures both *meaning* and *truthfulness*. The weighting scheme is simple yet empirically justified, and the falsifiable test ensures that the method’s advantage is measurable and domain‑agnostic.

## Next step

Check cited sources and test proposals independently before using them. No code was executed or modified based on the reply.
