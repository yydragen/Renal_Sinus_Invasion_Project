# Renal sinus invasion radiomics research code

Source review snapshot supporting a retrospective CT radiomics study of renal sinus invasion, assisted physician reading and exploratory transcriptomic associations.

## Scope and release status

This is an initial source-code archive for review, not a complete reproducibility release or a clinically validated application. No patient-level data, CT images, masks, expression matrices, reference feature matrices or pretrained model weights are included. The original analysis folder layout is retained inside `rsi-source-review.zip`.

The archive includes the shared-selection elastic-net and GraphSAGE pipelines, calibration, paired-reader statistics, joint transcriptomic and cell-reference analyses, direct imaging-expression analyses, and the research web application source. Wide-input and shape-protection experimental branches are not the primary manuscript models and are not included in this snapshot.

## Structure

|Path in the archive|Purpose|
|---|---|
|scripts|Nested elastic-net selection and training|
|06_gnn|GraphSAGE training and inference using fold-local selected inputs|
|07_calibration_dca|Calibration and decision curves|
|32_assisted_reader_statistics|Paired nine-reader analysis|
|24–26, 34, 36–46 stage directories|Transcriptomics, cell-reference and feature-expression analysis source|
|30_local_web|Research application source; restricted assets are omitted|
|tests, 06_gnn/tests|Synthetic checks for leakage and graph query independence|

## Synthetic core checks

Use Python 3.11 in an isolated environment and install `requirements-core.txt`. The GNN was developed with PyTorch 2.8.0 CPU; the requirements file does not enforce a device-specific wheel. After extracting the archive, from its root run:

```sh
python -m pip install -r requirements-core.txt
python -m unittest discover -s tests -p test_en_core.py -v
python -m unittest discover -s 06_gnn/tests -p test_gnn_core.py -v
python -m unittest discover -s 06_gnn/tests -p test_runner_isolation.py -v
```

These synthetic tests do not reproduce manuscript performance. See `TEST_RESULTS.md` for checks actually executed on the archived source.

## Reproducing the study

The cohort analyses require restricted inputs and archived split/selection records. Some historical scripts contain workstation paths and strict environment fingerprints. They are preserved for audit and are not portable entry points without adaptation. Do not disable provenance checks merely to force a run. The full R/single-cell/web environment has not yet been packaged or tested as a fresh installation.

The GraphSAGE inference package requires a reference graph and training-derived feature transformations. Weights alone are insufficient. Reference patient features require a separate sharing decision. The web application's `assets` and local `runtime.json` are intentionally omitted; its server cannot be used directly from this archive without those approved resources.

For main model input, the archived NPZ convention uses `X` (finite numeric feature matrix), `y` (binary RSI), `ids` (unique case keys), and `centers` (centre labels). Reader input is a long table with `PatientKey`, `reader`, `label`, `old`, and `new`; the frozen reader analysis checks the original study's 90 cases and nine readers. These are schemas, not supplied records. Molecular scripts read stage-specific prepared matrices; the complete input dictionary remains to be documented before a full reproducibility release.

## Data and licence

Study data may be requested from the responsible corresponding author under the manuscript's data-availability terms. Public resources retain their own access conditions. No open-source licence is granted by this initial snapshot; licensing and third-party notices remain to be finalized by the authors. The repository should remain private during review.

An earlier version of the study is available at https://doi.org/10.21203/rs.3.rs-6189083/v1. The current manuscript describes revised modelling and expanded analyses; this snapshot is not the code release for the original preprint.
