# Project 01 — Chest X-ray Classification

**Goal:** Develop and evaluate reproducible deep-learning baselines for chest X-ray classification.

**Starting implementation:** [Existing Chest X-ray project repository](https://github.com/MehediHasanRaj/Project-1-Chest-X-Ray-Medical-Diagnosis-with-Deep-Learning)

## Suggested structure
```text
Project_01_Chest_XRay_Classification/
├── notebooks/
├── src/
│   ├── data/
│   ├── models/
│   ├── training/
│   └── evaluation/
├── configs/
├── tests/
├── docs/
└── README.md
```

## Workflow
1. Identify the dataset, licence, cohort, labels, and intended prediction task.
2. Explore class balance, image dimensions, missing labels, and patient identifiers.
3. Create patient-level train/validation/test splits where supported by the dataset.
4. Build a simple baseline, then compare a ResNet-based model.
5. Evaluate AUROC, AUPRC, sensitivity, specificity, calibration, and per-class performance as appropriate.
6. Perform error analysis and document limitations.

## Notebook plan
- `00_environment_setup.ipynb`
- `01_dataset_exploration.ipynb`
- `02_preprocessing_and_splits.ipynb`
- `03_baseline_model.ipynb`
- `04_resnet_training.ipynb`
- `05_evaluation_and_error_analysis.ipynb`

## Current status
Planning / repository review. Do not report performance until experiments have been run and recorded.

## Reproducibility
Record dataset version, split manifest, preprocessing, random seed, model configuration, package versions, hardware, and experiment date. Never commit patient-identifiable data or restricted datasets.