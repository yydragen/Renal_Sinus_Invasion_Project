# Source review validation

Executed on 10 November 2026 against this extracted source tree, using the existing Python 3.11 GNN environment (not a clean installation).

|Suite|Result|
|---|---|
|EN core synthetic regression tests|4 passed|
|GNN core synthetic numerical tests|5 passed|
|GNN runner isolation test|1 passed|

Checks cover disjoint outer partitions, training-only scaling, held-out label isolation, zero-feature fallback, graph topology, prediction independence from query order/batch, early stopping and deterministic refitting. No patient data were used in these tests. All included Python files also passed AST syntax parsing.

Not executed: full cohort refitting, manuscript result regeneration, fresh environment installation, full R/single-cell pipeline, and application inference without restricted assets. Passing these tests does not validate clinical performance or establish complete reproducibility.

The source-only allowlist excludes all patient data directories, model weights, expression matrices, images, runtime configuration and logs. A targeted source scan found workstation paths and runtime-generated token code; these are not credentials. Two public case identifiers in report prose were removed and the edit is recorded in SOURCE_MANIFEST.json. This is a limited source review, not an exhaustive security certification.
