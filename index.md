---
layout: default
title: Intelligent Ultrasound Digital Twin
description: A provenance-aware biomedical-engineering research framework for quantitative ultrasound image analysis and reproducible digital experiments.
---

# Intelligent Ultrasound Digital Twin

**A provenance-aware biomedical-engineering research framework for quantitative ultrasound image analysis, uncertainty-aware monitoring, controlled digital experiments, and reproducible evidence.**

> **Research prototype — not a clinical device.** This project does not diagnose patients, certify ultrasound systems, or establish physical equipment faults from image appearance alone.

[Project overview](docs/PROJECT_OVERVIEW.md){: .btn } [Architecture](docs/ARCHITECTURE_OVERVIEW.md){: .btn } [Verified evidence](docs/VERIFIED_EVIDENCE.md){: .btn }

## About the project

Ultrasound image appearance is influenced by anatomy, acquisition settings, probe, operator, scanner processing, and data export. A single image score cannot reliably identify which factor caused an observed change.

This research framework brings together:

- **Data provenance and validation** — source metadata, file integrity, image properties, and explicit limitations.
- **Quantitative image analysis** — measurable image-derived descriptors with documented interpretation limits.
- **Reference and monitoring** — comparison against declared reference states where the required metadata are available.
- **Uncertainty and abstention** — withholding conclusions when evidence or domain compatibility is insufficient.
- **Controlled digital experiments** — reproducible software stress tests, not physical acoustic validation.
- **Evidence-oriented reporting** — traceable runs, denominators, and scientific boundaries.

## Research evidence

Selected results and their limitations are documented in the [Verified Evidence Summary](docs/VERIFIED_EVIDENCE.md).

- AUS/RUS benchmark: 1,543 of 1,543 manifest images processed, with zero processing failures in the recorded run. Subject/session independence is not established.
- Digital stress tests: a primary full-frame residual-MAD failure for RUS speckle was retained in the recorded result.
- Clipping experiment: 39/40 expected-direction checks passed. This is a digital software test, not physical scanner validation.
- External Open-H-RF / Weill Cornell data: external phantom characterization, not validation of this project's own scanner.

## Explore the portfolio

- [Project overview](docs/PROJECT_OVERVIEW.md)
- [Architecture overview](docs/ARCHITECTURE_OVERVIEW.md)
- [Demo walkthrough](docs/DEMO_WALKTHROUGH.md)
- [Verified evidence](docs/VERIFIED_EVIDENCE.md)
- [Scientific scope and limitations](docs/SCIENTIFIC_SCOPE_AND_LIMITATIONS.md)
- [Dataset attribution](docs/DATASET_ATTRIBUTION.md)

## About this public repository

This is a documentation-only portfolio edition. It does not publish the private executable implementation, raw datasets, restricted manifests, or internal experiment artifacts. Third-party dataset rights remain separate.

**Author:** Racem Boujelben  
**Academic context:** INTEK — Université de Jendouba

[GitHub repository](https://github.com/racemboujelben12345-alt/Intelligent-Ultrasound-Digital-Twin-Portfolio)

