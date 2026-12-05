# Architecture Overview

## Conceptual pipeline

The project organizes its work around a traceable flow from source image to evidence report:

1. **Image and available metadata** — ingest an image together with metadata only when it is actually provided and documented.
2. **Validation and provenance** — check file readability, dimensions, channels, numeric range, hashes, source labels, and applicable data contracts.
3. **Image-type and domain assessment** — identify the declared image/domain context and reject unsupported or ambiguous inputs.
4. **Quantitative descriptors** — compute selected intensity, contrast, gradient, edge, sharpness, and texture-related measurements.
5. **Reference state and baseline** — compare against a versioned reference built under documented training-data rules.
6. **Monitoring and candidate models** — evaluate statistical, anomaly, or temporal signals only when their input and evaluation requirements are met.
7. **Uncertainty and abstention** — communicate insufficient evidence, unknown domains, or unsupported interpretations.
8. **Evidence and reporting** — preserve run identity, method/configuration, artifact availability, and limitations.

![System overview](../assets/architecture/system-overview.svg)

## Architectural principles

### Provenance first

A measurement should retain its source context. Missing subject, session, parent, timestamp, or acquisition information must remain missing; it must not be inferred from a filename or generated ID.

### Separation of evidence types

The workflow keeps public-data benchmarks, software verification, digital stress tests, external phantom characterization, and physical/clinical validation conceptually separate.

### Reference discipline

Reference states and thresholds must be derived using the declared development/training protocol. Test data must not silently update the reference.

### Abstention is a valid output

When data are out-of-domain, metadata are insufficient, or the available evidence cannot support an interpretation, the system should communicate this explicitly.

### Explainable interpretation

Image descriptors, deviation scores, detector decisions, uncertainty, and permitted interpretation are distinct concepts. A deviation from a reference distribution is not proof of its physical cause.

## Implementation boundary for this public portfolio

This document is intentionally conceptual. It does not publish source code, class names, function signatures, detailed algorithm parameters, internal thresholds, or implementation diagrams that would reproduce the private engine. The executable implementation remains outside this portfolio edition.
