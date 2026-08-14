# Claim-to-Evidence Map

**Version:** 0.2  
**Date:** 2026-08-13  
**Manuscript:** Accountability Collapse Threshold, V0.2

---

## Evidence Classification Scheme

Each key claim in the manuscript is tagged with one of the following evidence classifications:

- **FACT:** Established by verified empirical evidence in peer-reviewed literature or official sources.
- **INFERENCE:** Reasonable inference from established evidence, not directly tested but logically supported.
- **HYPOTHESIS:** Proposed but not yet tested. No empirical evidence either way.
- **PROPOSED OPERATIONALIZATION:** A proposed definition, measurement, or framework that is constructed for this study, not established in prior literature.
- **EXPLORATORY:** Suggested direction for future research, not a claim or hypothesis of the current study.

---

## Claim-to-Evidence Map

### Domain 1: Philosophical Foundations

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| The "problem of many hands" makes it difficult to ascribe moral responsibility in multi-actor systems | Thompson (1980), Van de Poel et al. (2015) | Thompson: "the diffusion of contributions across multiple actors makes it difficult to ascribe moral responsibility to any single individual" | FACT | High |
| Autonomous learning machines create a "responsibility gap" | Matthias (2004) | "the unpredictability of machine behavior creates a responsibility gap in which neither the designer nor the operator can reasonably be held responsible" | FACT | High |
| Four responsibility gaps exist with AI: culpability, moral accountability, public accountability, active responsibility | Santoni de Sio & Mecacci (2021) | "a set of at least four interconnected problems: gaps in culpability, moral and public accountability, active responsibility" | FACT | High |
| The techno-responsibility gap concept is founded on questionable premises | Gogoshin (2022) | "the responsibility gap concept is itself founded on false premises" | FACT | High |
| LLM deployment exacerbates the many-hands problem | Constantinescu & Kaptein (2025) | "the pervasive deployment of LLMs exacerbates the long-standing problem of many hands" | FACT | High |
| Challenges in creating accountable AI stem from distributed nature of AI systems | Slota et al. (2023) | "the distributed nature of AI system design, development, deployment, and regulation creates barriers to effective accountability" | FACT | High |

### Domain 2: Provenance and Technical Infrastructure

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| W3C PROV provides domain-agnostic provenance standard | W3C (2013) | W3C Recommendation defining entities, activities, agents, and relationships | FACT | High |
| PROV-AGENT extends W3C PROV for AI agent workflows | Souza et al. (2025) | "extends W3C PROV to capture agent-centric metadata" published at IEEE eScience 2025 | FACT | High |
| Evidence tracing and execution provenance models exist for LLM agents | Wang et al. (2026) | "evidence tracing (projection of provenance onto evidence-support relations), execution provenance (structured representation of how agent execution unfolds)" | FACT | High |
| Responsible agentic AI requires provenance with quantifiability, traceability, interventionability | arXiv:2605.17169 (2026) | Three properties defined: quantifiability, traceability, interventionability | FACT | High (preprint) |

### Domain 3: Empirical Findings on Delegation

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| Frontier LLMs corrupt 25% of document content over 20 delegated iterations | Laban et al. (2026) | "even frontier models (Gemini 3.1 Pro, Claude 4.6 Opus, GPT 5.4) corrupt an average of 25% of document content" | FACT | High (preprint) |
| Average degradation across all tested models is 50% | Laban et al. (2026) | "average degradations of 50% across tested models by the end of simulation" | FACT | High (preprint) |
| Failure mode is sparse but severe | Laban et al. (2026) | "they introduce sparse but severe errors that silently corrupt documents" | FACT | High (preprint) |
| 80% of simulated conditions show at least 20% degradation | Laban et al. (2026) | "models severely corrupting documents (at least -20% degradation) in 80% of our simulated conditions" | FACT | High (preprint) |
| Agentic tool use does not improve delegation outcomes | Laban et al. (2026) | "agentic tool use does not improve performance on DELEGATE-52" | FACT | High (preprint) |

### Domain 4: Causal and Computational Models

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| Formal definitions of blameworthiness can be based on structural causal models | Halpern & Kleiman-Weiner (2018) | "formal definitions of blameworthiness, intention, and moral responsibility using structural causal models" | FACT | High |
| Blame attribution can be formalized in multi-agent sequential decision making | Triantafyllou et al. (2021) | "On Blame Attribution for Accountable Multi-Agent Sequential Decision Making" NeurIPS 2021 | FACT | High |
| Causal responsibility can be attributed in human-AI collaboration using SCMs | Qi & Schölkopf (2024) | "causal framework based on Structural Causal Models for systematically attributing responsibility in human-AI systems" | FACT | High (preprint) |
| Computational models of responsibility judgments in sequential human-AI collaboration can be developed | Tsirtsis et al. (2024) | "Towards a computational model of responsibility judgments in sequential human-AI collaboration" CogSci 2024 | FACT | High |

### Domain 5: Agent Identity and Delegation Protocols

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| Cryptographically derived persistent identifiers for AI agents can be defined | Singla (2026) IETF Draft | "Agent Identity Protocol (AIP): Decentralized Identity and Delegation for AI Agents" | FACT | High (Internet-Draft, not formal standard) |
| Delegation chains can be represented as ordered sequences of delegation tokens | arXiv:2604.02767 (2026) | SentinelAgent: "delegation chains as ordered sequences of delegation tokens" | FACT | High (preprint) |
| Structured provenance metadata can be maintained for multi-agent LLM systems | Prakash (2026) | LDP: "five key mechanisms: rich delegate identity cards, progressive payload modes, governed sessions, structured provenance tracking, trust domains" | FACT | High (preprint) |

### Domain 6: Research Design Claims

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| No published study has directly tested whether delegation depth independently affects attribution reliability when provenance is held complete | Literature search | Absence of such a study in the reviewed literature | INFERENCE | Medium |
| Delegation depth may reduce identification reliability even under complete provenance | This manuscript (H1) | Proposed hypothesis | HYPOTHESIS | N/A |
| Delegation depth does not independently reduce identification reliability after controlling for provenance | This manuscript (H0) | Proposed null hypothesis | HYPOTHESIS | N/A |
| Delegation depth may increase attribution search space, which may decrease identification reliability | This manuscript (Section 9) | Proposed mechanism | PROPOSED OPERATIONALIZATION | N/A |
| An Accountability Collapse Threshold can be operationalized as the smallest depth at which reliability falls below a criterion | This manuscript (Section 13.4) | Proposed operational definition | PROPOSED OPERATIONALIZATION | N/A |
| Provenance completeness requires all 10 specified elements (root subject, delegators, delegatees, instructions, context, modifications, tool actions, timestamps, final action, chain ordering) | This manuscript (Section 12.6) | Proposed criterion | PROPOSED OPERATIONALIZATION | N/A |
| Complete provenance does not imply usable provenance | This manuscript (Section 12.7) | Proposed distinction | PROPOSED OPERATIONALIZATION | N/A |
| A SHALLOW-LARGE-GRAPH condition could distinguish depth effects from graph complexity effects | This manuscript (Section 23.8) | Proposed future experiment | EXPLORATORY | N/A |
| Delegation depth affects identification reliability through information-theoretic properties of the provenance graph | This manuscript (Section 23.9) | Proposed future direction | EXPLORATORY | N/A |

### Domain 7: Regulatory Context

| Claim | Source | Supporting Passage | Classification | Confidence |
|-------|--------|-------------------|----------------|-------------|
| The EU AI Act imposes accountability, transparency, and record-keeping obligations on high-risk AI systems | Regulation (EU) 2024/1689 | Official regulation text, EUR-Lex | FACT | High |
| The Act presupposes that accountability can be maintained in AI systems | This manuscript (inference from regulation) | Inference from regulatory text | INFERENCE | Medium |

---

## Downgraded Claims (V0.1 to V0.2)

| V0.1 Claim | Issue | V0.2 Status |
|------------|-------|-------------|
| "approximately 19 to 34% semantic fidelity degradation across models" | Not verified against primary source; specific numbers not found in DELEGATE-52 paper | DOWNGRADED to "25% average content corruption for frontier models, 50% average across all models" |
| "80 to 98% of total degradation attributed to rare critical failures" | Not verified; the paper states "80% of conditions show at least 20% degradation," which is a different claim | DOWNGRADED to "80% of simulated conditions show at least 20% degradation" |
| "No citation has been fabricated" (V0.1 Section 20.4) | Three references had fabricated author names | CORRECTED: citation integrity section now explicitly acknowledges and corrects the three fabricated author names |
| Santoni de Sio & Mecacci gaps described as "knowledge, control, tracing, and public demand" | Incorrect description of the four gaps | CORRECTED to "culpability, moral accountability, public accountability, and active responsibility" |
| "negative control" terminology for Condition A | Methodologically imprecise; "negative control" typically means treatment is absent | CHANGED to "critical isolation condition" throughout |

---

## Falsification-First Architecture

The following claims are falsifiable and specify the conditions under which they would be rejected:

| Claim | Falsification Criterion |
|-------|----------------------|
| H1: Delegation depth reduces identification reliability under complete provenance | If the joint test of interaction coefficients (γⱼ) is not significantly negative (one-sided, α = 0.05, Bonferroni-corrected) |
| H1 (effect size) | If odds ratio > 0.95 in complete-provenance condition, even if statistically significant |
| H1 (robustness) | If effect is observed only for one task type, model family, or measurement strategy |
| ACT exists | If no change-point is detected by at least two independent methods, or if reliability degrades monotonically without a discrete threshold |

---

## Null-Result Commitment

This study explicitly commits to reporting null results with the same rigor as positive results. If H0 is supported (delegation depth does not independently reduce identification reliability under complete provenance), this is a legitimate and meaningful scientific outcome that contributes to understanding the conditions under which accountability is maintained in multi-agent systems.

---

*End of Claim-to-Evidence Map v0.2*
