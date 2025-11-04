# Colorectal Histology Classification (8 classes)

This repo provides a clean, reproducible structure for classifying colorectal histology tiles (TFDS `colorectal_histology`) into 8 classes.
It includes:
- `src/` Python modules for data loading, feature extraction (Resize/PCA/VGG16), models (LR/SVM/CNN), evaluation, and utilities.
- `notebooks/` Colab-friendly notebooks that orchestrate experiments.
- `results/` Logging of runs to `results/runs.csv` + artifacts (confusion matrices, saved models).

**Primary metric**: F1-macro. Secondary: accuracy, per-class F1, confusion matrix.

> Tip: Run notebooks on Google Colab with GPU enabled. Install requirements, then execute cells top-to-bottom.
