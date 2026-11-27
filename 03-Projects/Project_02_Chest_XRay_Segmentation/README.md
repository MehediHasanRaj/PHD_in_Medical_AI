# Project 02 — Chest X-ray Segmentation

**Goal:** Investigate localisation and segmentation of clinically relevant structures or findings in medical images, using datasets with suitable pixel-level or region-level annotations.

## Suggested structure
```text
Project_02_Chest_XRay_Segmentation/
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

## Notebook plan
- `00_environment_setup.ipynb`
- `01_dataset_and_masks_exploration.ipynb`
- `02_preprocessing_and_augmentation.ipynb`
- `03_unet_baseline.ipynb`
- `04_segmentation_evaluation.ipynb`

## Methods to investigate
U-Net and suitable MONAI pipelines as baselines. Choose methods only after confirming the dataset provides valid segmentation masks.

## Evaluation
Consider Dice score, IoU, sensitivity, boundary metrics, and clinically meaningful failure analysis. Define patient-level splits to avoid leakage.

## Current status
Planned. Dataset selection and annotation suitability are prerequisites.