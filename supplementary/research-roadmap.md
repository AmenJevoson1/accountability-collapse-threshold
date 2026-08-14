# Research Roadmap

**Project:** Accountability Collapse Threshold  
**Date:** 2026-08-13

---

## Version History

### V0.1 (2026-08-13)
- Initial research framework
- 26 sections covering research question, literature, hypotheses, experimental design, statistical plan, falsification criteria, limitations, and future research
- 22 references included
- Identified gaps: No citation audit performed; statistical model treated depth as continuous without justification; no threshold operationalization; no distinction between originating subject and responsible subject; no provenance completeness criterion; "negative control" terminology used imprecisely

### V0.2 (2026-08-13)
- Comprehensive citation audit completed
- 3 fabricated author names corrected (References 9, 16, 20)
- Santoni de Sio & Mecacci four gaps description corrected
- DELEGATE-52 quantitative claims corrected against primary source
- Added Section 10: Originating Subject vs. Responsible Subject
- Added Section 12.6: Provenance Completeness Criterion (10 required elements)
- Added Section 12.7: Provenance Completeness vs. Provenance Usability distinction
- Added Section 13.4: Proposed operational definitions including ACT
- Added Section 15.3: Revised primary statistical model (depth as categorical)
- Added Section 15.4: Exploratory continuous model
- Added Section 15.5: Discussion of whether interaction is the best test
- Added Section 15.7: Exploratory threshold and change-point analysis
- Added Section 15.8: Threshold criterion pre-registration
- Added Section 15.14: Attribution complexity as mediator (exploratory)
- Added Section 20.9: Limitation on originating vs. responsible subject
- Added Section 20.10: Limitation on completeness vs. usability
- Added Section 20.11: Limitation on causal inference
- Added Section 23.8: SHALLOW-LARGE-GRAPH condition (proposed future negative test)
- Added Section 23.9: Information-theoretic direction (exploratory)
- Added Section 25: Claim Boundaries
- Changed "negative control" to "critical isolation condition" throughout
- Causal language made explicit and cautious throughout
- Repository structure created with preregistration documents

### Future Versions
- **V0.3:** Pilot protocol (detailed procedure for pilot study)
- **V0.4:** Pilot results (data from pilot study, power analysis)
- **V1.0:** Final preregistered protocol (complete, locked protocol ready for pre-registration on OSF or AsPredicted)

---

## Manuscript Evolution: Key Decisions

### Decision 1: Depth as Categorical (V0.2)
**Change:** Primary statistical model changed from treating depth as continuous to treating it as categorical.
**Rationale:** Depth levels (0, 1, 3, 5, 10) are not equidistant. Treating them as continuous imposes a linear assumption across non-uniform intervals, which may produce biased estimates. The categorical model avoids this assumption. An exploratory continuous model is retained for supplementary analysis.

### Decision 2: "Critical Isolation Condition" Terminology (V0.2)
**Change:** Replaced "negative control" with "critical isolation condition."
**Rationale:** "Negative control" in experimental methodology typically refers to a condition in which the treatment is absent and no effect is expected. In this experiment, the treatment (delegation depth) is present in all conditions; what is controlled is the confound (information loss). "Critical isolation condition" more accurately describes the function: isolating the effect of depth from the effect of information loss.

### Decision 3: Proposed Operational Definition of ACT (V0.2)
**Change:** Added a proposed operational definition of the Accountability Collapse Threshold.
**Rationale:** The concept of a "threshold" is implied by the title but was not operationalized in V0.1. V0.2 provides an explicit proposed operational definition, specifies pre-registration criteria for when a threshold can be claimed, and explicitly acknowledges that a threshold may not exist (reliability may degrade monotonically without a discrete change-point).

### Decision 4: Originating Subject vs. Responsible Subject (V0.2)
**Change:** Added explicit distinction between originating-subject identification and responsibility attribution.
**Rationale:** V0.1 conflated "identifying who originated an action" with "attributing responsibility." These are distinct: the former is factual (who started the chain), the latter is normative (who bears moral, legal, or causal responsibility). The study measures only the former.

### Decision 5: Provenance Completeness Criterion (V0.2)
**Change:** Added a 10-element completeness criterion for provenance in Condition A.
**Rationale:** V0.1 used the term "complete provenance" without specifying what counts as complete. Without an explicit criterion, the experiment cannot ensure that provenance is truly complete, and the critical isolation condition cannot function as intended.

### Decision 6: Attribution Complexity Mechanism (V0.2)
**Change:** Added attribution complexity as a proposed candidate mechanism.
**Rationale:** If degradation is observed in the complete-provenance condition, an alternative explanation is that the provenance graph is simply larger and harder to search at greater depths, not that delegation depth per se causes degradation. This mechanism is explicitly proposed and distinguished from information loss. A future SHALLOW-LARGE-GRAPH condition is proposed to test this distinction.

### Decision 7: Citation Audit (V0.2)
**Change:** Comprehensive verification of all 22 references.
**Rationale:** V0.1 contained three fabricated author names and several minor errors. These have been corrected. No reference was removed; all were verified to exist.

---

## Research Timeline (Proposed)

1. **V0.2 (Current):** Preregistration-ready draft. Manuscript, citation audit, claim-evidence map, repository structure complete.
2. **V0.3 (Next):** Pilot protocol. Detailed procedure for pilot study, including task selection, agent configuration, provenance implementation, and participant recruitment.
3. **V0.4:** Pilot results. Data from pilot study, effect size estimates, formal power analysis.
4. **V1.0:** Final preregistered protocol. Complete, locked protocol submitted to OSF or AsPredicted before data collection.
5. **V1.1:** Full experiment results. Data collection complete, primary and exploratory analyses conducted.
6. **V1.2:** Replication and extension. Replication study, SHALLOW-LARGE-GRAPH condition, heterogeneous multi-agent systems.

---

## Open Questions

1. What is the optimal number of participants and tasks for adequate statistical power?
2. Should the attribution task be performed by humans, automated systems, or both?
3. What is the appropriate baseline accuracy at depth 0 with complete provenance?
4. How should the provenance completeness criterion be implemented in practice (e.g., automated validation, manual review)?
5. Should the SHALLOW-LARGE-GRAPH condition be included in the primary experiment or reserved for a follow-up study?

---

*End of Research Roadmap*
