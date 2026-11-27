# Medical AI Research Hub

A central hub for my Medical AI learning, research projects, reproducible experiments, and PhD preparation. My initial research direction is **medical imaging with X-rays**, with a longer-term focus on classification, segmentation, explainable AI, trustworthy evaluation, and multimodal learning.

## Research workspace

| Platform | Responsibility |
|---|---|
| **Google Colab** | Run notebooks, explore datasets, and train models using available GPUs |
| **Google Drive** | Store permitted datasets, working notebooks, checkpoints, figures, and private documents |
| **GitHub** | Version-control source code, research documentation, configurations, and reproducible project materials |
| **MacBook** | Lightweight development, reading papers, writing, and Git operations |

## Repository structure

```text
PHD_in_Medical_AI/
│
├── 00-roadmap/
├── 01-literature-review/
├── 02-datasets/
├── 03-Projects/
│   ├── Project_01_Chest_XRay_Classification/
│   ├── Project_02_Chest_XRay_Segmentation/
│   ├── Project_03_Explainable_Medical_AI/
│   └── Project_04_Multimodal_Medical_AI/
├── 04_Shared_Resources/
├── 05_Research_Proposals/
├── 06_Publications/
├── 08-colab-guides/
└── templates/

```

Each project has its own documentation and, when appropriate, its own dedicated implementation repository. Large datasets and model checkpoints belong in Google Drive or an approved research storage location, not in Git.

## Project index

| Project | Focus | Status |
|---|---|---|
| [Project 01 — Chest X-ray classification](03-Projects/Project_01_Chest_XRay_Classification/README.md) | Image-level / multi-label classification baseline | Starting project |
| [Project 02 — Chest X-ray segmentation](03-Projects/Project_02_Chest_XRay_Segmentation/README.md) | Localisation and segmentation methods | Planned |
| [Project 03 — Explainable Medical AI](03-Projects/Project_03_Explainable_Medical_AI/README.md) | Grad-CAM, explanation evaluation, failure analysis | Planned |
| [Project 04 — Multimodal Medical AI](03-Projects/Project_04_Multimodal_Medical_AI/README.md) | Imaging with structured or clinical text data | Planned |

## Research workflow

1. Identify a research question and review relevant literature.
2. Document the dataset, licence, cohort, labels, and limitations.
3. Define patient-level train/validation/test splits where patient identifiers and study design permit.
4. Establish a reproducible baseline before trying more complex methods.
5. Record preprocessing, random seeds, package versions, hardware, and experiment configuration.
6. Evaluate with clinically relevant metrics, calibration, subgroup analysis, and error analysis where appropriate.
7. Save code and documentation in GitHub; save large outputs and checkpoints in Drive.
8. Report only results from experiments that have actually been run.

## Important research and data principles

- Never put patient-identifiable or restricted data in a public repository.
- Check dataset licences, access conditions, and redistribution rules before using or sharing data.
- Keep the test set untouched until final evaluation.
- Avoid data leakage, especially splitting images from the same patient across different sets.
- Do not treat model outputs as clinical diagnoses.
- Keep private PhD applications, CVs, referee details, and personal documents outside this public repository.

## Getting started

1. Read the [research roadmap](00-roadmap/README.md).
2. Review [existing projects](00-roadmap/related-projects.md).
3. Start with [Project 01 — Chest X-ray classification](03-Projects/Project_01_Chest_XRay_Classification/README.md).
4. Follow the [Colab setup guide](08-colab-guides/README.md).
5. Use the [experiment log](templates/experiment-log.md) and [dataset card](templates/dataset-card.md) for every study.

## Current status

This repository is the central index and documentation hub. Project-specific implementation code remains in its dedicated repository when that makes the work easier to maintain and reproduce. Empty project folders are not considered completed projects; progress is recorded as experiments are performed.
