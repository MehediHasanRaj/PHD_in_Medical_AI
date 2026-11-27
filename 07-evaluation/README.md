# Evaluation and Reproducibility

For each experiment, record:
- Research question and hypothesis
- Dataset version and split identifiers (non-identifying)
- Random seed
- Preprocessing and augmentation
- Model architecture and parameter count
- Optimiser, learning rate, scheduler, batch size, epochs
- Python, PyTorch, MONAI, CUDA, and GPU versions
- Checkpoint identifier
- Metrics with confidence intervals where feasible
- Error analysis and limitations

Use a validation set for model selection. Keep the test set untouched until final evaluation. Consider external validation and calibration when appropriate.
