# PCA – Dimensionality Reduction (Task 13)

## Objective
To understand how Principal Component Analysis (PCA) reduces dimensionality while retaining maximum variance.

## Dataset
Sklearn Digits Dataset (8x8 handwritten digit images)

## Steps Performed
1. Loaded digits dataset and flattened images
2. Scaled features using StandardScaler
3. Applied PCA with multiple components (2, 10, 30, 50)
4. Plotted cumulative explained variance
5. Reduced dataset using PCA
6. Trained Logistic Regression model
7. Compared accuracy before and after PCA
8. Visualized 2D PCA scatter plot

## Results
- PCA significantly reduces dimensions with minimal accuracy loss
- Best trade-off observed around 30 components

## Files
- pca_digits.py → Source code
- explained_variance.png → Variance plot
- pca_2d_scatter.png → PCA visualization

## How to Run
```bash
python task13_pca_dimensionality_reduction_.py
```
*(No printed accuracy outputs are committed since the repository stores the Python script and generated plots only; run locally to print before/after PCA accuracy. Completed as part of the Elevate Labs AI & ML Internship.)*
