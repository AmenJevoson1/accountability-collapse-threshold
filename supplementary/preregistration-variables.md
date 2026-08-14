# Variables

**Project:** Accountability Collapse Threshold  
**Version:** 0.2  
**Date:** 2026-08-13

---

## Independent Variable

### Name: Recursive Delegation Depth
- **Type:** Categorical (primary) / Continuous (exploratory)
- **Levels:** 0, 1, 3, 5, 10
- **Definition:** Number of sequential agent-to-agent handoffs in a delegation chain
- **Measurement:** Integer count of delegation events
- **Note:** Levels are not equidistant. Primary model treats as categorical. Exploratory model treats as continuous with caution.

## Dependent Variables

### Primary DV: Binary Identification Accuracy
- **Type:** Binary (0 = incorrect, 1 = correct)
- **Definition:** Whether the originating subject is correctly identified
- **Measurement:** Comparison of identified subject with true originating subject
- **Model:** Logistic mixed-effects

### Secondary DV 1: Confidence Calibration
- **Type:** Continuous (Brier score)
- **Definition:** Degree to which stated confidence matches actual accuracy
- **Measurement:** Brier score or calibration curve
- **Model:** Linear mixed-effects

### Secondary DV 2: Response Latency
- **Type:** Continuous (seconds or milliseconds)
- **Definition:** Time taken to complete the attribution task
- **Measurement:** Timestamp from task start to identification submission
- **Model:** Linear mixed-effects (log-transformed)

### Secondary DV 3: Graded Attribution Score
- **Type:** Ordinal (0-3 scale)
- **Definition:** Partial credit for identifying correct chain segment
- **Measurement:** Pre-defined rubric

### Secondary DV 4: Rank-Based Measure
- **Type:** Continuous (MRR or NDCG)
- **Definition:** Rank of true originating subject in ranked list
- **Measurement:** Mean reciprocal rank

## Categorical Factor

### Name: Provenance Condition
- **Type:** Categorical (3 levels)
- **Levels:** Complete (A), Naturalistic (B), None (C)
- **Definition:** Degree to which provenance information is available
- **Complete:** All 10 elements present and verifiable (Section 12.6 criterion)
- **Naturalistic:** Standard logging, no completeness enforcement
- **None:** No provenance information provided

## Controlled Variables (Covariates)

### 1. Task Complexity
- **Type:** Continuous (pre-rated)
- **Definition:** Cognitive and computational demands of the delegated task
- **Control:** Standardized across conditions

### 2. Model Family
- **Type:** Categorical
- **Definition:** LLM model used for all agents in delegation chain
- **Control:** Same model for all agents (primary experiment)

### 3. Identity Representation
- **Type:** Categorical (standardized format)
- **Definition:** Format and structure of agent identity information
- **Control:** Standardized across all conditions

### 4. Logging Granularity
- **Type:** Categorical (standardized protocol)
- **Definition:** Level of detail in provenance logs
- **Control:** Standardized logging protocol

### 5. Communication Conditions
- **Type:** Categorical (standardized protocol)
- **Definition:** Characteristics of inter-agent communication channel
- **Control:** Standardized protocol eliminating noise, delay, truncation

## Random Effects

### 1. Participant
- **Random intercept:** (1 | participant)
- **Random slope for depth:** (1 + depth | participant) [if supported by data]
- **Rationale:** Repeated measures within participants

### 2. Task
- **Random intercept:** (1 | task)
- **Rationale:** Multiple participants complete the same tasks; tasks may vary in difficulty

## Provenance Completeness Criterion (Condition A Only)

The following 10 elements must all be present for provenance to be considered "complete":
1. Root subject identity
2. Every delegator identity
3. Every delegatee identity
4. Every delegation instruction (full text)
5. Every context transmission (full text)
6. Every modification (full text + diff/change record)
7. Every tool action (parameters, inputs, outputs)
8. Timestamps (all events)
9. Final action
10. Chain ordering (complete event ordering)

If any element is missing, incomplete, or corrupted → trial excluded from Condition A analysis.

---

*End of Variables v0.2*
