# Preregistration Protocol

**Project:** Accountability Collapse Threshold  
**Version:** 0.2  
**Date:** 2026-08-13  
**Status:** Preregistration-ready draft (not yet submitted to OSF/AsPredicted)

---

## 1. Title

Accountability Collapse Threshold: An Experimental Framework for Testing Whether Recursive Delegation Depth Independently Affects the Reliability of Originating-Subject Identification in Multi-Agent AI Systems

## 2. Research Question

Under conditions of complete and verifiable provenance, does recursive delegation depth independently affect the reliability of identifying the originating subject of an agent action?

## 3. Hypotheses

### H1 (Alternative)
Increasing recursive delegation depth may reduce the reliability of identifying the originating subject, even when provenance is complete and verifiable.

### H0 (Null)
After controlling for provenance completeness and information availability, delegation depth does not independently reduce originating-subject identification reliability.

### Directional Specification
H1 is directional: it predicts that increasing delegation depth will be associated with decreasing identification reliability.

### Causal Language Statement
This study uses an experimental design with randomization. If properly implemented, evidence may support causal claims about the effect of delegation depth on identification reliability under controlled experimental conditions. Generalization to real-world settings requires caution.

## 4. Design

Controlled, between-within factorial design.

**Independent Variable:** Recursive delegation depth (categorical: 0, 1, 3, 5, 10)  
**Provenance Condition:** Complete (Condition A), Naturalistic (Condition B), None (Condition C)  
**Dependent Variable:** Binary identification accuracy (primary); confidence calibration, response latency (secondary)

## 5. Conditions

### Condition A: Complete Provenance (Critical Isolation Condition)
All 10 provenance elements (Section 12.6 of manuscript) recorded and verifiable. Provenance graph accessible to attribution agent.

### Condition B: Naturalistic Provenance
Standard logging, no completeness enforcement.

### Condition C: No Provenance (Floor Condition)
No provenance information provided.

## 6. Depth Levels
0, 1, 3, 5, 10

## 7. Provenance Completeness Criterion
Provenance is "complete" if and only if all 10 elements are present:
1. Root subject identity
2. Every delegator
3. Every delegatee
4. Every delegation instruction
5. Every context transmission
6. Every modification
7. Every tool action
8. Timestamps
9. Final action
10. Chain ordering

## 8. Attribution Task
Identify the originating subject of the final action in the delegation chain.

**Originating Subject Definition:** The entity whose instruction or intent initiated the chain of delegations that culminated in the final action.

**Note:** This study measures originating-subject identification only, not moral, legal, or causal responsibility attribution.

## 9. Primary Analysis

Logistic mixed-effects model:
```
logit(P(correct)) = β₀ + depth(categorical) + provenance + depth×provenance + covariates
                     + (1 + depth | participant) + (1 | task)
```

**Pre-registered primary contrast:** Joint test of whether at least one interaction coefficient γⱼ < 0 (one-sided, α = 0.05, Bonferroni-corrected).

## 10. Exploratory Analyses
- Continuous depth model
- Threshold/change-point analysis (segmented regression, nonlinear mixed-effects, splines, strucchange)
- Attribution complexity mediation
- Simple effect of depth within Condition A

## 11. Falsification Criteria
1. Primary: No significant negative γⱼ (Bonferroni-corrected, one-sided, α = 0.05)
2. Secondary: Odds ratio > 0.95 in Condition A
3. Robustness: Effect not robust across task types, model families, or measurement strategies
4. Alternative explanation: Effect explained by uncontrolled confounder

## 12. Threshold Criteria (Pre-registered)
If primary analysis reveals significant effect, threshold analysis conducted using:
1. Absolute accuracy threshold (pre-specified)
2. Relative degradation threshold (pre-specified)
3. Odds ratio threshold (pre-specified)
4. Change-point criterion (at least two independent methods)

## 13. Commitments
- Null results reported with same rigor as positive results
- No empirical results have been collected, fabricated, or simulated
- All references verified (citation audit complete)
- Pilot data required before formal power analysis

---

*End of Protocol v0.2*
