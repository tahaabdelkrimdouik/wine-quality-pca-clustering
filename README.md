# Wine Quality: PCA and spectral clustering

Unsupervised learning project (M1, Université Paris-Saclay, 2025). We reduce the 11 physicochemical variables of the white Wine Quality dataset with PCA, then look for natural groups of wines with spectral clustering and compare them with the quality labels.

## What the notebook does

- Cleans and standardizes the data (`data/raw` to `data/scaled`).
- Fits a PCA and keeps 4 components by the Kaiser criterion (eigenvalues 3.18, 1.60, 1.21 and 1.04). They preserve 63.93% of the variance, and the first two explain 43.45%.
- Reads the components through the correlation circle. PC1 opposes alcohol to density and residual sugar, so it tracks the "body" of the wine.
- Computes individual contributions and quality of representation on the first axes.
- Runs spectral clustering on the reduced data and compares the clusters with the quality class (adjusted Rand index).

## Repository layout

```text
wine-quality-pca-clustering/
├── data/raw/           # original dataset (winequality-white.csv)
├── data/scaled/        # cleaned and scaled versions
├── notebooks/          # analysis_pca_clustering.ipynb
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analysis_pca_clustering.ipynb
```

Dataset: [Wine Quality, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality) (Cortez et al., 2009).

Stack: Python, pandas, NumPy, scikit-learn, Matplotlib.
