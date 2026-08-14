# Changelog

## V0.2 — 2026-08-13 (First Public Release)

### Reference corrections

- Corrected three fabricated author names from V0.1:
  - Ref 9 (NeurIPS 2021): "Braham, M., & van Hees, M." corrected to Triantafyllou, S., Singla, A., & Radanovic, G. (arXiv:2107.11927)
  - Ref 16 ("Many hands make many fingers to point"): "O'Neil, C., & Wall, P." corrected to Slota, S.C., Fleischmann, K.R., Greenberg, S., Verma, N., Cummings, B., Li, L., & Shenefiel, C. (AI & Society, 2023, DOI: 10.1007/s00146-021-01302-0)
  - Ref 20 (Responsibility Gaps, LLMs & Organisations): "Veliz, C., & Heering, J. (forthcoming)" corrected to Constantinescu, M. & Kaptein, M. (2025, Science and Engineering Ethics, 31(6), 36, DOI: 10.1007/s11948-025-00560-1)
- Added missing author names:
  - Ref 11: Hu, J., Huang, X., He, Q., Sun, Y., Dong, Y., & Huang, X. (arXiv:2605.17169)
  - Ref 18: Patil, K.S.R. (arXiv:2604.02767)
  - Ref 21: Xie, Z., Wang, H., Dai, L., Wang, Z., Song, H., & Qian, J. (Frontiers in Public Health, 2026)
- Corrected Ref 22 venue: "Frontiers in Artificial Intelligence, 5, 220659" corrected to "Social Robots in Social Institutions (Robophilosophy 2022), pp. 560-567, Frontiers in Artificial Intelligence and Applications Vol. 366, IOS Press" (DOI: 10.3233/FAIA220659)
- Corrected Santoni de Sio & Mecacci (2021) four gaps description: "knowledge, control, tracing, public demand" corrected to "culpability, moral accountability, public accountability, active responsibility"
- Corrected DELEGATE-52 quantitative claims against primary source (Laban et al., 2026, arXiv:2604.15597):
  - "19-34% semantic fidelity degradation" corrected to "25% average content corruption for frontier models; 50% average across all models"
  - "80-98% critical failures" corrected to "at least 20% degradation in 80% of simulated conditions"

### Methodological revisions

- Added provenance completeness criterion (10 required elements, Section 12.6)
- Added distinction between provenance completeness and provenance usability (Section 12.7)
- Changed "negative control" to "critical isolation condition" throughout
- Revised primary statistical model: delegation depth treated as categorical (not continuous) because levels 0, 1, 3, 5, 10 are not equidistant
- Added exploratory continuous depth model (Section 15.4)
- Added proposed operational definition of the Accountability Collapse Threshold (Section 13.4)
- Added threshold criterion pre-registration (Section 15.8)
- Added exploratory threshold and change-point analysis (Section 15.7)
- Added attribution complexity as a proposed candidate mechanism (Sections 9, 11.10, 15.14)
- Added explicit distinction between originating subject and responsible subject (Section 10)
- Added causal language statement (Section 8.4)
- Added SHALLOW-LARGE-GRAPH condition as a proposed future negative test (Section 23.8)
- Added information-theoretic direction for future research (Section 23.9)
- Added explicit claim boundaries (Section 25)
- Added limitations 20.9 (originating vs. responsible subject), 20.10 (completeness vs. usability), 20.11 (causal inference)

### Repository

- First public release on GitHub
- Added reference audit table, claim-evidence map, preregistration documents, and research roadmap
- Added CITATION.cff, LICENSE, README.md

## V0.1 — 2026-08-13 (internal draft)

- Initial 26-section research framework
- 22 references (three with fabricated author names, later corrected)
- Experimental design: 3 conditions x 5 depth levels
- Logistic mixed-effects model (depth treated as continuous)
- Falsification criteria and limitations
- PDF generated via pandoc and headless Chrome
