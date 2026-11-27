# Google Drive and Colab workflow

Use Google Drive for working notebooks, permitted datasets, checkpoints, and experiment outputs. Use GitHub for version-controlled code and documentation.

## 1. Create the Drive folder structure

Run this in a new Google Colab notebook after mounting Drive:

```python
from google.colab import drive
drive.mount('/content/drive')

from pathlib import Path

ROOT = Path('/content/drive/MyDrive/Medical_AI_Research')

folders = [
    '00_PhD_Preparation',
    '01_Literature_Review',
    '02_Datasets',
    '03_Projects/Project_01_Chest_XRay_Classification/notebooks',
    '03_Projects/Project_01_Chest_XRay_Classification/src',
    '03_Projects/Project_01_Chest_XRay_Classification/configs',
    '03_Projects/Project_01_Chest_XRay_Classification/results',
    '03_Projects/Project_01_Chest_XRay_Classification/checkpoints',
    '03_Projects/Project_02_Chest_XRay_Segmentation/notebooks',
    '03_Projects/Project_02_Chest_XRay_Segmentation/src',
    '03_Projects/Project_02_Chest_XRay_Segmentation/configs',
    '03_Projects/Project_02_Chest_XRay_Segmentation/results',
    '03_Projects/Project_02_Chest_XRay_Segmentation/checkpoints',
    '03_Projects/Project_03_Explainable_Medical_AI/notebooks',
    '03_Projects/Project_03_Explainable_Medical_AI/src',
    '03_Projects/Project_03_Explainable_Medical_AI/configs',
    '03_Projects/Project_03_Explainable_Medical_AI/results',
    '03_Projects/Project_03_Explainable_Medical_AI/checkpoints',
    '03_Projects/Project_04_Multimodal_Medical_AI/notebooks',
    '03_Projects/Project_04_Multimodal_Medical_AI/src',
    '03_Projects/Project_04_Multimodal_Medical_AI/configs',
    '03_Projects/Project_04_Multimodal_Medical_AI/results',
    '03_Projects/Project_04_Multimodal_Medical_AI/checkpoints',
    '04_Shared_Resources',
    '05_Research_Proposals',
    '06_Publications',
    '07_Private_PhD_Applications',
]

for folder in folders:
    (ROOT / folder).mkdir(parents=True, exist_ok=True)

print('Drive research folders created at:', ROOT)
```

## 2. Clone the research hub in Colab

```python
%cd /content
!git clone https://github.com/MehediHasanRaj/PHD_in_Medical_AI.git
```

## 3. Work on the project notebook

Open the notebook from GitHub in Colab, or create a new notebook in Colab. Save your working copy into:

`MyDrive/Medical_AI_Research/03_Projects/Project_01_Chest_XRay_Classification/notebooks/`

Use numbered notebook names so the order is clear.

## 4. Keep GitHub and Drive in sync

- Drive: working notebooks, large permitted datasets, checkpoints, figures, and outputs.
- GitHub: cleaned notebooks, source code, configuration files, documentation, and tests.
- Commit useful code changes from Colab after reviewing the files.
- Do not upload patient-identifiable information, restricted datasets, credentials, or large checkpoints to GitHub.

## Important

Mounting Drive and cloning GitHub are separate actions. Cloning does not automatically synchronise every Drive file with GitHub, and creating folders does not save the currently open notebook. Use Colab's **File → Save a copy in Drive** or save a new notebook directly into the appropriate Drive folder.
