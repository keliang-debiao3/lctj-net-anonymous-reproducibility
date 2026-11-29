LCTJ-Net: Code Package
This repository contains a Python implementation of a workflow for NBA game occupancy estimation and high-occupancy risk classification. It includes input-format documentation, model and evaluation code, command-line scripts, tests, and a synthetic-data workflow check.
Package contents
Path	Contents
src/lctj/features.py	Input validation, season-based splits, occupancy and risk labels, and features constructed from information available before each game.
src/lctj/augmentation.py	Conditional augmentation of training rows.
src/lctj/network.py	A trainable shared encoder with occupancy and risk prediction heads.
src/lctj/experiment.py	Training and evaluation orchestration, preprocessing, calibration, and comparator models.
src/lctj/metrics.py	Evaluation and probability-calibration utilities.
src/lctj/synthetic.py	Synthetic game-record generation.
scripts/make_synthetic_data.py	Command-line entry point for generating synthetic input records.
scripts/run_experiment.py	Command-line entry point for the two-head workflow.
scripts/run_tabicl_diagnostic.py	Optional diagnostic using the official TabICL regression and classification estimators as separate models.
tests/test_protocol.py	Checks for temporal feature cutoffs, split boundaries, label construction, and probability scaling.
data/synthetic_games.csv	Synthetic input records for checking the workflow.
logs/synthetic_run/ and logs/synthetic_run.log	Files and console log from a synthetic-data run. The directory contains metrics.json, predictions.csv, training.jsonl, model.npz, and preprocessor.joblib.
DATA_SCHEMA.md	Required input columns, optional fields, and source-audit requirements.
PROVENANCE.md	Correspondence between manuscript components and repository modules, with implementation boundaries.
requirements.txt	Dependencies for the main workflow.
requirements-optional.txt	Additional packages for optional diagnostics or backends.
MANIFEST.sha256	Checksums for packaged files.


Input and output files
The main workflow accepts a UTF-8 game-level CSV. Its required columns and validation rules are specified in DATA_SCHEMA.md. A run writes its artifacts to the directory supplied through --output, including metrics.json, predictions.csv, training.jsonl, model.npz, and preprocessor.joblib.

The included CSV and run logs use synthetic records. The package does not contain original NBA game records or the authors' original training artifacts. The shared encoder in src/lctj/network.py is implemented locally; the optional TabICL diagnostic runs separate estimators and is a distinct entry point.
