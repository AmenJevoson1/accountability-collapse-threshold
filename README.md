# Accountability Collapse Threshold

**A research manuscript proposing an experimental framework for testing whether recursive delegation depth independently affects the reliability of originating-subject identification in multi-agent AI systems.**

| | |
|---|---|
| **Author** | Amen Jevoson |
| **Version** | V0.2 |
| **Date** | 2026-08-13 |
| **Status** | First Public Release (pre-registration-ready draft; no empirical results collected) |
| **License** | MIT |

---

## Abstract

As AI systems increasingly delegate tasks to other AI systems in recursive chains, identifying who originated an action becomes harder. Existing literature attributes this to information loss: records become incomplete as chains grow. This manuscript proposes a controlled experiment to test whether delegation depth itself, independent of information loss, reduces the reliability of originating-subject identification. A critical isolation condition holds provenance complete across all depths, isolating structural chaining from record degradation. The work introduces a proposed operational definition of the Accountability Collapse Threshold (ACT), a pre-registration-ready statistical analysis plan, and explicit falsification criteria.

## Core Research Question

Does the depth of recursive agent-to-agent delegation, as a structural variable, independently reduce the reliability of identifying the originating subject of an action, even when all provenance information is complete and verifiable?

---

## What This Is

This repository contains a research manuscript that proposes a controlled experiment to test whether the depth of recursive agent-to-agent delegation, as a structural variable, independently reduces the reliability of identifying who originated an action, even when all provenance information is complete and verifiable.

The manuscript proposes:

- A distinction between two potential causes of attribution degradation: **information loss** (records become incomplete) and **delegation structure** (chaining itself introduces complexity)
- A **critical isolation condition** in which provenance is held complete across all delegation depths, designed to isolate one variable from the other
- A **proposed operational definition** of the Accountability Collapse Threshold (ACT)
- A pre-registration-ready statistical analysis plan treating delegation depth as categorical
- Explicit falsification criteria and a null-result commitment

## What This Is Not

- This is **not** a report of empirical findings. No experiment has been conducted.
- This is **not** a peer-reviewed publication. It has not undergone journal review.
- This is **not** a software project. There is no code to run.
- The ACT is a **proposed operational definition**, not an established or validated concept.
- No claim is made that delegation depth *does* reduce attribution reliability. That is the hypothesis to be tested.

## Research Status

- **Manuscript:** V0.2
- **Reference audit:** Completed (22 references verified against primary sources)
- **First public release:** 2026-08-13
- **Peer review:** Not yet completed
- **Empirical validation:** Not yet conducted; no data collected
- **Pilot data:** Not yet collected; power analysis pending
- **Pre-registration:** Protocol drafted but not yet submitted to OSF or AsPredicted
- **Replication materials:** Not applicable (no experiment conducted)

See [RESEARCH_STATUS.md](RESEARCH_STATUS.md) for the full status statement.

## Research Integrity Note

The reference list underwent a dedicated audit before public release. Three references in V0.1 contained fabricated author names and were corrected in V0.2:

1. NeurIPS 2021 blame attribution paper: "Braham & van Hees" corrected to Triantafyllou, Singla, & Radanovic
2. "Many hands make many fingers to point": "O'Neil & Wall" corrected to Slota et al.
3. Responsibility gaps and LLMs: "Veliz & Heering (forthcoming)" corrected to Constantinescu & Kaptein (2025)

Additionally, the description of Santoni de Sio and Mecacci's four responsibility gaps was corrected, and specific quantitative claims about the DELEGATE-52 benchmark were verified and corrected against the primary source. The full audit is available in [REFERENCE_AUDIT_V0.2.md](REFERENCE_AUDIT_V0.2.md).

Claims in the manuscript are intended to be distinguished from hypotheses and conceptual proposals. A claim-to-evidence map is provided in the supplementary materials.

## Known Limitations

- No empirical data have been collected. All hypotheses, expected outcomes, and statistical plans are proposed but not executed.
- The experiment uses simulated delegation scenarios; generalizability to real-world multi-agent systems is untested.
- The study measures only originating-subject identification (a factual question), not moral, legal, or causal responsibility attribution (a normative question).
- A threshold (ACT) may not exist; reliability may degrade monotonically without a discrete change-point.
- The proposed "attribution complexity" mechanism (depth increases search burden) is not distinguished from delegation depth itself in the current design; a future SHALLOW-LARGE-GRAPH condition is proposed to address this.
- Sample size and power analysis require pilot data that do not yet exist.
- Several cited works are preprints or Internet-Drafts, not peer-reviewed publications; they are labeled as such in the manuscript.

## Repository Contents

| File | Description |
|---|---|
| `MANUSCRIPT.pdf` | The V0.2 manuscript (PDF, 25 pages) |
| `MANUSCRIPT.md` | The V0.2 manuscript (Markdown source) |
| `RESEARCH_STATUS.md` | Current epistemic status, what is and is not claimed |
| `REFERENCE_AUDIT_V0.2.md` | Full citation verification table for all 22 references |
| `CHANGELOG.md` | Version history from V0.1 to V0.2 |
| `CITATION.cff` | Machine-readable citation metadata (GitHub "Cite this repository") |
| `CITATION.md` | Human-readable citation instructions (APA, BibTeX) |
| `LICENSE` | MIT License |
| `supplementary/` | Supporting documents: claim-evidence map, preregistration materials, research roadmap, V0.1 manuscript |

## How to Cite

If you reference this work, please cite it as:

> Jevoson, A. (2026). *Accountability Collapse Threshold: An Experimental Framework for Testing Whether Recursive Delegation Depth Independently Affects the Reliability of Originating-Subject Identification in Multi-Agent AI Systems* (Version V0.2) [Research manuscript]. GitHub. https://github.com/AmenJevoson1/accountability-collapse-threshold

Or use the "Cite this repository" button on GitHub (generated from `CITATION.cff`). Full citation instructions, including BibTeX, are in [CITATION.md](CITATION.md).

## Keywords

AI accountability; recursive delegation; provenance; multi-agent systems; responsibility attribution; originating subject; delegation depth; experimental design; agent identity; attribution complexity
