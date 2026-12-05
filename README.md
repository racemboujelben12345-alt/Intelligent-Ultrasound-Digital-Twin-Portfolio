# Intelligent Ultrasound Digital Twin — Portfolio

**A provenance-aware biomedical-engineering research framework for quantitative ultrasound image analysis, uncertainty-aware monitoring, controlled digital experiments, and reproducible evidence.**

> **Research prototype — not a clinical device.** This project does not diagnose patients, certify ultrasound systems, or establish physical equipment faults from image appearance alone.

**Project author:** Racem Boujelben
**Academic context:** INTEK — Université de Jendouba
**Portfolio edition:** documentation and research overview
**Reviewed implementation snapshot:** `main` at `6987dfb76479dcad28adc2f68eed4d0d82c1210d` (4 December 2026)

---

## What is the project?

Ultrasound image appearance is influenced by anatomy, acquisition settings, probe, operator, scanner processing, and data export. A single image score cannot reliably identify which factor caused an observed change.

The Intelligent Ultrasound Digital Twin project investigates an engineering workflow that combines measurable image descriptors, provenance and data-quality checks, reference-state comparison, monitoring logic, uncertainty safeguards, controlled software stress tests, and evidence-oriented reporting.

The aim is to make image-derived observations more traceable and interpretable—not to turn an image-only deviation into a diagnosis or a confirmed scanner fault.

## Engineering workflow

![Conceptual architecture](assets/architecture/system-overview.svg)

1. **Data provenance and validation** — record available source metadata, file integrity, image properties, and limitations.
2. **Quantitative image analysis** — compute image-derived descriptors whose meaning depends on image type and processing conditions.
3. **Reference and monitoring** — compare observations with a declared reference and evaluate statistical or temporal signals where required metadata exist.
4. **Uncertainty and abstention** — withhold conclusions when domain compatibility or evidence is insufficient.
5. **Controlled digital experiments** — test software response to defined image transformations; do not equate them with physical acoustic experiments.
6. **Evidence and reporting** — preserve run provenance, result scope, and explicit limitations.

See [Project Overview](docs/PROJECT_OVERVIEW.md) and [Architecture Overview](docs/ARCHITECTURE_OVERVIEW.md).

## Project components

The full implementation includes research modules for image descriptors, data contracts, provenance, reference-state construction, statistical monitoring, anomaly/drift analysis, abstention, digital simulation, validation workflows, and a Streamlit engineering dashboard.

The dashboard implementation is not included in this public portfolio edition. This repository is intended to present the research, architecture, selected verified evidence, and demonstration route without publishing the private implementation source.

## Selected evidence

The [Verified Evidence Summary](docs/VERIFIED_EVIDENCE.md) records the denominators, dates, and scientific boundaries. Highlights include:

- **AUS/RUS benchmark:** 1,543 of 1,543 manifest images processed, with zero processing failures in the recorded run. The evaluation is image-file-level; subject/session independence is not established.
- **Digital stress tests:** the recorded five-scenario experiment exposed a primary full-frame residual-MAD failure for RUS speckle. That failure is retained in the result summary.
- **Clipping experiment:** 39/40 expected-direction checks passed, with non-decreasing responses across the two tested levels for 20/20 files. This is a digital software test, not physical scanner validation.
- **ABME26:** file integrity was reconciled, while published-versus-local split differences and lineage limitations remain unresolved.
- **External Open-H-RF / Weill Cornell:** 120 acquisitions and 2,400 frames were characterized as external phantom data; this is not validation of the project's own scanner.

## Scientific boundaries

- This is a biomedical-engineering research prototype, not a clinical diagnostic device.
- Public dataset labels are not automatically technical image-quality ground truth.
- An anomaly or deviation score is not a probability of equipment failure.
- Image-file counts do not establish independent patients, subjects, examinations, or sessions.
- Digital perturbations are software stress tests, not calibrated acoustic or hardware-fault experiments.
- Physical validation of the project's own ultrasound scanner is out of scope for this project version.
- Clinical validation has not been performed.

The complete statement is in [Scientific Scope and Limitations](docs/SCIENTIFIC_SCOPE_AND_LIMITATIONS.md).

## Demonstration

The source project contains a locally runnable Streamlit dashboard with an Interactive Image Lab, research evidence views, and report exports. The dashboard is not publicly hosted and is intentionally not included in this documentation-only portfolio package.

The [Demo Walkthrough](docs/DEMO_WALKTHROUGH.md) describes the demonstration route and the correct interpretation of its outputs. Dashboard screenshots and a public live demo have not been added to this draft; they require a separate review of the exact media and publication permissions.

## Data sources and attribution

This project uses or characterizes public research datasets, including BUSI, abdominal ultrasound data, and NVIDIA Open-H-RF. Raw images, restricted manifests, and source dataset files are not included here. Dataset permissions are separate from the rights in this portfolio's own text and diagrams.

See [Dataset Attribution](docs/DATASET_ATTRIBUTION.md) before reusing or redistributing any third-party material.

## Repository contents

```text
.
├── README.md
├── assets/
│   └── architecture/
│       └── system-overview.svg
└── docs/
    ├── ARCHITECTURE_OVERVIEW.md
    ├── DATASET_ATTRIBUTION.md
    ├── DEMO_WALKTHROUGH.md
    ├── PROJECT_OVERVIEW.md
    ├── SCIENTIFIC_SCOPE_AND_LIMITATIONS.md
    └── VERIFIED_EVIDENCE.md
```

## Current validation snapshot

The reviewed implementation commit is `6987dfb76479dcad28adc2f68eed4d0d82c1210d`. GitHub Actions reported successful completion of the `unit_tests` and `v_and_v` workflows on that exact commit on 4 December 2026. This supports the software checks performed by those workflows; it does not establish scientific, physical-scanner, or clinical validation.

## License and reuse

No open-source licence is provided for this portfolio edition. No additional permission to reuse or redistribute its original text or diagrams is granted by this repository. Third-party datasets, papers, and materials remain subject to their respective rights and terms. The private executable implementation is not part of this repository and is not licensed here.

## Contact and collaboration

For academic discussion, collaboration, or questions about the research scope, use the contact details published by the project author on their professional profile.

---

*This portfolio edition is a documentation-only presentation. It intentionally does not include the executable source code, internal experiment artifacts, raw datasets, or private development history.*
