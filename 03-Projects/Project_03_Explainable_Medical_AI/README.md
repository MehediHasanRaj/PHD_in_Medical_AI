# Project 03 — Explainable Medical AI

**Goal:** Evaluate whether model explanations are meaningful, stable, and useful for understanding model behaviour in medical imaging tasks.

## Suggested structure
```text
Project_03_Explainable_Medical_AI/
├── notebooks/
├── src/
│   ├── explanations/
│   ├── evaluation/
│   └── visualisation/
├── configs/
├── tests/
├── docs/
└── README.md
```

## Notebook plan
- `00_environment_setup.ipynb`
- `01_baseline_model_review.ipynb`
- `02_gradcam.ipynb`
- `03_explanation_comparison.ipynb`
- `04_explanation_sanity_checks.ipynb`

## Methods to investigate
Grad-CAM, Integrated Gradients, and other methods appropriate to the selected model and task.

## Evaluation principles
Visual plausibility alone is not evidence of explanation quality. Include suitable sanity checks, perturbation or faithfulness analyses, stability checks, and clinical limitations where feasible.

## Current status
Planned. This project should build on a documented baseline model.