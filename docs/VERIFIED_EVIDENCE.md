# Verified Evidence Summary

**Evidence snapshot:** reviewed from the source project's `main` documentation and GitHub checks for commit `6987dfb76479dcad28adc2f68eed4d0d82c1210d` (4 December 2026).

This page records selected results that have explicit denominators and limitations. It is not a replacement for the private detailed reports or raw evidence artifacts.

## 1. Software verification

GitHub Actions reported successful completion of both configured workflows on the reviewed `main` commit:

- `unit_tests` — success, 4 December 2026.
- `v_and_v` — success, 4 December 2026.

A previous reconciled implementation report records 605 passing unit/integration tests and successful V&V on the 26 November 2026 baseline. The later 4 December commit also has successful workflow conclusions, but this portfolio does not infer a test count for that later run.

**Interpretation:** software verification within the executed test scope. It is not clinical, scientific, or physical-scanner validation.

## 2. AUS/RUS abdominal image-level benchmark

Recorded execution: 25 November 2026.

| Measure | Recorded result |
|---|---:|
| Manifest images analyzed | 1,543 / 1,543 |
| Processing failures | 0 |
| AUS images | 926 (633 Train, 293 Test) |
| RUS images | 617 (404 Train, 213 Test) |
| Exact SHA-256 duplicate pairs | 7 |
| Perceptual-hash candidate pairs | 1,440 |
| Candidates crossing recorded Train/Test labels | 147 |
| Focused benchmark tests | 14 passed |

The 147 cross-split findings were perceptual-hash candidates, not exact SHA-256 matches. A preliminary visual review of downscaled contact sheets did not identify a clear identical-frame match; it was not pixel-level proof. The reported same-split candidate count did not reconcile with the total candidate count and remains provisional.

**Interpretation:** manifest-bound, descriptive image-file-level benchmark. The reviewed manifest did not contain verified subject, session, or parent IDs for these 1,543 files. Subject/session-independent generalization, technical-quality ground truth, detector accuracy, physical scanner validation, and clinical validity are not established.

## 3. Digital perturbation stress tests

### Five-scenario experiment

A recorded run used 20 file-level public images (10 AUS and 10 RUS) and generated 200 digital derivatives across blur, contrast reduction, Gaussian noise, intensity shift, and speckle scenarios.

- Derivative-file and array-content hashes reconciled for 200/200.
- Primary expected-response checks: 180/200 (90.0%).
- The 20 failed primary checks were all full-frame residual-MAD speckle checks on RUS images (10 images × 2 severities).
- Supplemental residual-STD checks passed 80/80, but do not erase the primary MAD failure.

### Clipping progression

A separate run used 20 file-level images and produced 40 derivatives at two clipping severities.

- Expected directional response: 39/40 checks (97.5%).
- Non-decreasing response across the two levels: 20/20 images.
- Report-to-selection-manifest reconciliation: 20/20.

**Interpretation:** these are digital software-response tests on a selected file-level sample. They do not establish patient/session independence, physical acoustic equivalence, scanner ADC behavior, real equipment faults, clinical image quality, or detector performance.

## 4. ABME26 public-data track

The handoff records 1,036 image records plus 1,036 annotation records. Integrity reconciliation passed for 2,072/2,072 records, and paired image/annotation dimensions matched. Dimensional agreement does not establish semantic mask alignment.

The paper-reported partition group counts (27/4/8) differ from local Version 6 folder membership (26/2/11). The internal derived analysis used 24 training, 4 calibration, and 11 test groups. Session and parent/sequence lineage, as well as possible cross-source identity overlap, remain unresolved. The readiness result is `review_required`.

**Interpretation:** partially reproducible and descriptive public-data analysis. Deviation flags are not accuracy, sensitivity, specificity, or false-positive rates without independent technical-quality ground truth.

## 5. External Open-H-RF / Weill Cornell phantom characterization

The recorded external characterization covers 120 HDF5 acquisitions and 2,400 frames across three phantom labels and two filename operator labels. File integrity passed for 120/120; all 120 SHA-256 hashes were unique.

Important limitations were documented: theoretical BSC references were invariant across stored frame/spatial dimensions in all acquisitions; pooled Nakagami maps repeated across the frame axis; low within-acquisition variation does not establish inter-session or inter-system repeatability; and the supplemental matched-template leave-one-out analysis covers only two selected acquisitions and has optimistic-bias risk.

**Interpretation:** external public phantom dataset characterization and exploratory temporal-stability analysis. This is not validation of the project's own scanner, scanner-fault detection, or clinical validation.

## Evidence use policy

Preserve the result denominators and dates. Do not pool different datasets or evidence types into a single “accuracy” figure. Detailed CSV/JSON outputs, raw manifests, source data, and internal audit records are intentionally excluded from this public portfolio edition.
