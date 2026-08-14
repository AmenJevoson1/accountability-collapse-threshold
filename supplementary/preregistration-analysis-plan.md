# Analysis Plan

**Project:** Accountability Collapse Threshold  
**Version:** 0.2  
**Date:** 2026-08-13

---

## 1. Primary Analysis

### Model
Logistic mixed-effects model predicting binary identification accuracy (correct/incorrect).

```
logit(P(correct)) = β₀ 
                     + β₁(depth=1) + β₂(depth=3) + β₃(depth=5) + β₄(depth=10)
                     + β₅(provenance_complete) + β₆(provenance_naturalistic)
                     + γ₁(depth=1 × provenance_complete) + γ₂(depth=3 × provenance_complete)
                     + γ₃(depth=5 × provenance_complete) + γ₄(depth=10 × provenance_complete)
                     + δ₁(depth=1 × provenance_naturalistic) + δ₂(depth=3 × provenance_naturalistic)
                     + δ₃(depth=5 × provenance_naturalistic) + δ₄(depth=10 × provenance_naturalistic)
                     + task_complexity + model_family
                     + (1 + depth | participant) + (1 | task)
```

### Depth Treatment
Depth treated as CATEGORICAL (not continuous) in primary model because levels 0, 1, 3, 5, 10 are not equidistant.

### Pre-Registered Primary Contrast
Joint test: H₁: At least one γⱼ < 0 (one-sided, Bonferroni-corrected, α = 0.05)

### Supplementary Pre-Registered Test
Simple effect of depth within Condition A (testing whether the complete-provenance depth slope differs from zero).

## 2. Exploratory Analysis: Continuous Depth Model

```
logit(P(correct)) = β₀ + β₁(depth_continuous) + β₂(provenance_complete)
                     + β₃(provenance_naturalistic)
                     + β₄(depth_continuous × provenance_complete)
                     + β₅(depth_continuous × provenance_naturalistic)
                     + task_complexity + model_family
                     + (1 + depth_continuous | participant) + (1 | task)
```

β₄ = depth slope under complete provenance. Interpreted with caution given non-equidistant spacing.

## 3. Secondary Analyses

### Confidence Calibration
Linear mixed-effects model predicting Brier score from depth, provenance, and interaction.

### Response Latency
Linear mixed-effects model predicting log(latency) from depth, provenance, and interaction.

## 4. Exploratory Threshold/Change-Point Analysis

Conducted ONLY if primary analysis reveals significant effect.

### Methods
1. **Segmented regression:** Fit breakpoint at unknown depth d*. Estimate d* and CI.
2. **Nonlinear mixed-effects:** Logistic/exponential decay model. Compare to linear via LRT/AIC.
3. **Spline-based:** Restricted cubic spline with knots at 1, 3, 5, 10.
4. **Change-point detection:** strucchange package in R.

### Threshold Criteria (Pre-Registered)
1. Absolute accuracy threshold (pre-specified minimum, e.g., 80%)
2. Relative degradation threshold (pre-specified percentage, e.g., 20%)
3. Odds ratio threshold (pre-specified, e.g., OR < 0.8)
4. Change-point criterion (significant by at least 2 independent methods)

ACT = smallest depth meeting any criterion. Labeled as "proposed operational definition."

## 5. Exploratory Mediation: Attribution Complexity

If primary analysis significant, test whether provenance graph size / maximum path length / number of candidate subjects mediates the depth → reliability relationship.

## 6. Effect Estimation

- Odds ratios with 95% CI (logistic model)
- Standardized mean differences (linear models)
- Parametric bootstrap or profile likelihood CIs for mixed-effects

## 7. Multiple Comparison Correction

- Primary: Bonferroni correction across 4 depth-level interaction tests
- Exploratory: No correction (explicitly labeled as exploratory)

## 8. Sample Size

Pilot data required. No formal power analysis possible at this stage. Pilot study should estimate:
1. Baseline accuracy at depth 0, complete provenance
2. Expected effect size
3. Within-participant and within-task correlation structure

## 9. Software

- R (lme4, glmerTMB for logistic mixed-effects)
- strucchange (change-point detection)
- segmented (segmented regression)
- nlme (nonlinear mixed-effects)
- splines (spline-based analysis)

## 10. Data Exclusion Criteria

- Trials in which provenance completeness criterion (Section 12.6) is not met → excluded from Condition A analysis
- Participants who fail attention checks → excluded from all analyses
- Technical failures (system crashes, API errors) → excluded and reported

## 11. Reporting

- All results reported regardless of direction or significance
- Effect sizes with confidence intervals
- Pre-registered analyses labeled as "confirmatory"
- Exploratory analyses labeled as "exploratory"
- Null results reported with same rigor as positive results

---

*End of Analysis Plan v0.2*
