# X-ray Classification

## Objective
Build a reproducible baseline for a clearly defined X-ray classification question.

## Suggested workflow
1. Define the clinical/research question and target labels.
2. Document dataset provenance, licence, cohort, and limitations.
3. Split at patient level to prevent leakage.
4. Establish a simple baseline.
5. Train a ResNet18 baseline.
6. Evaluate AUROC, AUPRC, sensitivity, specificity, F1, calibration, and confusion matrix as appropriate.
7. Perform error analysis and subgroup analysis where data permits.
8. Record limitations and avoid clinical claims unsupported by validation.

## Suggested structure
- `notebooks/`: exploratory and training notebooks
- `src/`: reusable Python modules
- `configs/`: experiment configurations
- `reports/`: figures and result summaries
- `tests/`: tests for preprocessing and metrics

Do not report illustrative or placeholder metrics as experimental results.
