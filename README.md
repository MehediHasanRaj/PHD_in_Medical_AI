# Medical AI Research Workspace

A structured workspace for medical imaging AI learning, reproducible experiments, research development, and PhD preparation.

## Research focus
- Medical imaging, with an initial focus on X-ray imaging
- Image classification and segmentation
- Multimodal medical AI
- Explainable and trustworthy AI
- Reproducible deep-learning experiments

## Workspace architecture
- **MacBook:** lightweight development, notes, Git, and literature review
- **Google Colab:** GPU-backed experiments and model training
- **Google Drive:** datasets (where licensing permits), checkpoints, experiment outputs, and working documents
- **GitHub:** source code, documentation, experiment configurations, and reproducibility records

## Repository map
| Directory | Purpose |
|---|---|
| `00-roadmap` | Research goals, milestones, and project planning |
| `01-literature-review` | Paper summaries and research gaps |
| `02-datasets` | Dataset cards, provenance, and split documentation (not raw datasets) |
| `03-classification` | X-ray classification experiments |
| `04-segmentation` | Medical image segmentation experiments |
| `05-explainability` | Grad-CAM and model explanation experiments |
| `06-multimodal` | Image-text and multimodal experiments |
| `07-evaluation` | Metrics, error analysis, and robustness |
| `08-colab-guides` | Colab setup and notebook instructions |
| `templates` | Reusable experiment and paper templates |

## Research principles
1. Split data at patient level whenever patient identifiers and study design permit.
2. Keep test data untouched until final evaluation.
3. Record dataset versions, preprocessing, seeds, software versions, and hardware.
4. Report clinically relevant metrics, not accuracy alone.
5. Never publish patient-identifiable data, credentials, private application documents, or restricted datasets.
6. Check dataset licences and terms before downloading, processing, or redistributing data.

## Getting started
1. Read [the roadmap](00-roadmap/README.md).
2. Set up the MacBook and Colab using [the environment guide](08-colab-guides/README.md).
3. Start with the [X-ray classification project](03-classification/README.md).
4. Use the templates for every experiment.

## Status
This is an evolving research workspace. Results are only reported after the corresponding experiments have actually been run and documented.
