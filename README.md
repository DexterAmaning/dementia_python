# Dementia Classification — Exploratory Notebook (Legacy)

**Status: exploratory analysis; validation incomplete.** This repository preserves an early machine learning notebook and is not a featured clinical prediction model.

## Research question

Can clinical and MRI-derived variables distinguish the three recorded cognitive-state categories in the OASIS longitudinal dataset? The original notebook explores support vector classification using demographic, clinical and MRI-derived features.

## Repository contents

- [Original exploratory notebook](Untitled31.ipynb)
- The notebook expects a local `dementia.csv` file that is not included here. A reproducible data-acquisition procedure and pinned environment have not yet been established.

## Evaluation audit

The archived notebook fits imputation and scaling before the train/test split, uses record-level rather than subject-level splitting, and resamples the training set before tuning cross-validation. The clinical rating variable (`CDR`) also requires a label-provenance review before its use as a predictor can be justified. These issues mean the original exploratory performance should not be interpreted as an independent patient-level estimate or as evidence of early detection.

A rigorous revision would require:

- A precisely defined prediction time, target, and permitted predictors.
- Subject-grouped validation, with preprocessing and resampling confined to training folds.
- A simple baseline and class-specific precision, recall, and uncertainty estimates.
- Reproducible data provenance and execution instructions.

No revised validation results are claimed in this repository.

> Educational research only. Not a diagnostic, screening, prognostic, or clinical decision-support tool.

## Current work

For documented, reproducible healthcare data science case studies, visit [my professional portfolio](https://dexteramaning.github.io/).

**Prince Kwarteng Amaning** — MS Data Science (in progress), University of Michigan–Dearborn; background in dentistry and global public health.
