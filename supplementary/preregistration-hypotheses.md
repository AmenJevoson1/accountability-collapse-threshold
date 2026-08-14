# Hypotheses

**Project:** Accountability Collapse Threshold  
**Version:** 0.2  
**Date:** 2026-08-13

---

## H1 (Alternative Hypothesis)

Increasing recursive delegation depth may reduce the reliability of identifying the originating subject, even when provenance is complete and verifiable.

**Direction:** Directional (predicts negative association between depth and reliability)

**Mechanism:** Proposed but not confirmed. Candidate mechanisms include:
1. Delegation structure effect (depth itself causes degradation)
2. Attribution complexity (depth → graph size → search space → degradation)

**Condition:** Tested under Condition A (Complete Provenance / Critical Isolation Condition)

## H0 (Null Hypothesis)

After controlling for provenance completeness and information availability, delegation depth does not independently reduce originating-subject identification reliability.

**Interpretation if supported:** Existing provenance frameworks, when properly implemented, are sufficient to maintain attribution reliability across delegation chains.

## Causal Language Statement

This study uses an experimental design with randomization of delegation depth levels and controlled assignment of provenance conditions. If randomization is properly implemented and the experiment is conducted as designed, evidence from this study may support causal claims about the effect of delegation depth on identification reliability under the specified conditions. However, because the experiment simulates delegation scenarios rather than manipulating delegation depth in naturally occurring systems, the generalizability of causal claims to real-world settings should be interpreted with caution. Where causal language is used in this manuscript, it refers to the experimental context under controlled conditions.

## Scope Limitation

This study measures only originating-subject identification reliability. It does not measure:
- Moral responsibility attribution
- Legal liability
- Causal responsibility (counterfactual)

The originating subject (who started the chain) is a factual question. The responsible subject (who bears blame) is a normative question. This study tests only the former.

## Falsification Criteria

1. **Primary:** If the joint test of interaction coefficients (γⱼ) is not significantly negative (one-sided, α = 0.05, Bonferroni-corrected), H1 is not supported.
2. **Secondary:** If odds ratio > 0.95 in Condition A, H1 is weakened even if statistically significant.
3. **Robustness:** If effect is not robust across task types, model families, or measurement strategies.
4. **Alternative explanation:** If effect is fully explained by uncontrolled confounder.

## Null-Result Commitment

A null result is a legitimate and meaningful scientific outcome. If H0 is supported, this will be reported with the same rigor as a positive result.

---

*End of Hypotheses v0.2*
