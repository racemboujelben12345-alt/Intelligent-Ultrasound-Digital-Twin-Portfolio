# Scientific Scope and Limitations

## What this project is

An engineering research prototype for quantitative ultrasound image analysis, provenance-aware data workflows, reference comparison, candidate monitoring methods, controlled digital software experiments, and evidence reporting.

## What the evidence can support

- Descriptive characterization of the image files and datasets that were actually audited.
- Software behavior exercised by the recorded automated tests and V&V workflows.
- Numerical response of selected image descriptors to the tested digital transformations.
- External characterization of the specified public phantom dataset subset.
- Traceability of inputs and generated artifacts where the recorded hashes and manifests are available.

## What has not been established

- Clinical diagnostic performance, patient benefit, or clinical safety.
- Accuracy, sensitivity, specificity, AUROC, false-positive rate, or validated detector performance for technical image quality without suitable independent ground truth.
- Subject-, patient-, examination-, session-, or parent-independent generalization for image groups where those identifiers are absent or unresolved.
- A verified physical cause for any image-derived deviation.
- Detection or diagnosis of a real scanner fault.
- Physical validation of the project's own ultrasound scanner. This is out of scope for this project version.
- Validation of a complete acoustic simulator or equivalence between digital transformations and physical acquisition changes.

## Important interpretation rules

1. BUSI disease/content labels and segmentation masks are not technical image-quality labels.
2. AUS/RUS results are image-file-level descriptive analyses; file count is not subject count.
3. Perceptual-hash proximity identifies candidates for review, not confirmed duplicate patients, sessions, or acquisitions.
4. An anomaly is a deviation from a reference distribution; it is not proof of equipment failure.
5. A robust-z score, anomaly score, ensemble vote, or state label is not automatically a calibrated probability.
6. Batch image curves ordered by upload order are not temporal history unless chronological order is independently established.
7. A SHA-256 match establishes byte identity, not scientific correctness or data completeness.
8. Passing tests establishes only the software behavior exercised by those tests.
9. Digital perturbations are software stress tests, not physical acoustic experiments.
10. External phantom characterization is not validation of the project's own scanner.

## Validation maturity

The project has substantial software implementation and automated verification evidence. Its public-data benchmark and digital stress tests remain exploratory and bounded by their manifests, samples, and metadata. A held-out detector evaluation with independent technical-quality ground truth has not been established. Physical scanner validation and clinical validation have not been performed.

## Responsible communication

Use language such as “image-derived descriptor”, “reference deviation”, “candidate anomaly”, “digital software stress test”, “external phantom characterization”, and “exploratory result”. Avoid “diagnosis”, “clinical accuracy”, “scanner fault detected”, or “validated medical device”.
