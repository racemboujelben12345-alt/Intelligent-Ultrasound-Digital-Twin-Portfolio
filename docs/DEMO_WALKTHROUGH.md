# Demonstration Walkthrough

## Demonstration purpose

Present the Intelligent Ultrasound Digital Twin as an engineering research workflow: ingest an image, compute observable descriptors, compare evidence where eligible, and communicate uncertainty and limitations.

The original project contains a locally runnable Streamlit dashboard. The dashboard source and executable engine are not included in this public portfolio edition, and no public hosted deployment is claimed.

## Suggested presentation route

### 1. Introduce the engineering problem

Explain that ultrasound image appearance depends on anatomy, acquisition settings, probe, operator, scanner processing, and export. The project studies measurable image properties without assuming that one score identifies the cause of a change.

### 2. Explain the workflow

Show the system overview and describe provenance, image descriptors, reference-state comparison, monitoring, abstention, digital stress tests, and evidence reporting.

### 3. Demonstrate the Interactive Image Lab (source-project dashboard)

In an authorized local demonstration environment:

1. Open the single-image workflow.
2. Upload one permitted ultrasound image and run the analysis.
3. Inspect the grayscale preview, descriptor table, histogram, intensity profile, gradient visualization, and edge visualization.
4. Optionally define a user-selected rectangular ROI. Explain that it is not an anatomical segmentation.
5. Optionally compare a second image and inspect the descriptive feature differences.
6. Export the available single-image PDF and CSV reports.
7. For a batch demonstration, upload a small set of permitted images, inspect per-image previews and descriptor curves, and export the available batch reports.

### 4. Explain temporal and reference limitations

Batch curves follow uploaded-file order; they must not be presented as chronological drift unless timestamps/session order are verified. Reference comparison is meaningful only for a compatible, documented domain and a reference built under the declared protocol. An isolated upload must not be assigned a Twin state or failure probability without the required evidence.

### 5. Show research evidence

Use the selected AUS/RUS benchmark, digital stress-test results, ABME26 limitations, and external phantom characterization in [Verified Evidence](VERIFIED_EVIDENCE.md).

### 6. Close with scientific boundaries

State clearly that the project is a research prototype, not a clinical diagnostic system. Physical scanner validation is out of scope for this project version; clinical validation has not been performed.

## Media status

No dashboard screenshots, patient images, or video files are included in this draft. Approved screenshots may be added only after checking that they contain no patient-identifying information, restricted dataset content, credentials, local file paths, private research artifacts, or unapproved third-party material.
