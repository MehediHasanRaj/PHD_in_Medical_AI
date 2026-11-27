# Project 04 — Multimodal Medical AI

**Goal:** Investigate combining medical images with an additional modality, such as structured clinical variables or text, when a suitable dataset and lawful access are available.

## Suggested structure
```text
Project_04_Multimodal_Medical_AI/
├── notebooks/
├── src/
│   ├── data/
│   ├── encoders/
│   ├── fusion/
│   ├── training/
│   └── evaluation/
├── configs/
├── tests/
├── docs/
└── README.md
```

## Notebook plan
- `00_environment_setup.ipynb`
- `01_modalities_and_cohort_exploration.ipynb`
- `02_image_and_tabular_preprocessing.ipynb`
- `03_unimodal_baselines.ipynb`
- `04_multimodal_fusion.ipynb`
- `05_ablation_and_evaluation.ipynb`

## Research principles
Establish unimodal baselines before fusion. Define patient-level splits consistently across modalities, handle missing modalities explicitly, and assess whether multimodal gains are robust and clinically meaningful.

## Current status
Planned. Dataset availability, linkage quality, governance, and permitted use must be confirmed first.