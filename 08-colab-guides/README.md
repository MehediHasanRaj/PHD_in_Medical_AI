# MacBook and Google Colab Workflow

## MacBook (M1, 8GB)
Use for lightweight coding, Git, literature review, small image inspection, and project documentation. Avoid keeping large datasets or training jobs in local memory.

## Google Colab
Use for GPU-backed training. At the start of each session:
1. Select a GPU runtime if available.
2. Record GPU, CUDA, Python, PyTorch, and MONAI versions.
3. Install only missing/incompatible packages.
4. Copy active data to runtime storage when appropriate.
5. Save checkpoints, logs, and results to persistent storage.
6. Save notebook changes to Drive/GitHub.
7. Disconnect the runtime when finished.

## Reproducibility
Keep notebooks focused. Move reusable code into Python modules when projects grow. Store environment files and configuration files in GitHub. Do not commit credentials, tokens, patient data, or large datasets.
