# Sarcomere organization — MATH 465

This project looks at whether numerical texture measurements from heart muscle cells reflect how organized their sarcomeres are. We compare clustering with expert ratings, then use PCA and ridge regression to see how much predictive performance is retained when the feature space is reduced.

The analysis is in two Jupyter notebooks. The microscopy images, cell measurements, and expert ratings were collected by the original researchers; we work with their published CSV files.

## Files

```text
sarcomere_simple/
├── 01_data.ipynb
├── 02_experiments.ipynb
├── README.md
├── data/
│   ├── fish_1_features.csv.gz
│   ├── fish_2_features.csv.gz
│   └── cells.csv
└── outputs/
    ├── clustering_results.csv
    ├── ridge_results.csv
    ├── pca_summary.csv
    ├── field_summary.csv
    └── fig1_...png, fig2_...png, fig3_...png
```

The uploaded project includes both original CSVs in gzip format, the cleaned `cells.csv`, and the saved outputs. The first notebook reads the compressed CSVs directly. Running the notebooks again will regenerate the cleaned table and overwrite the results and figures.

## Running the notebooks

1. Open the `sarcomere_simple` folder in VS Code or JupyterLab.
2. Select the **`math465-sarcomere`** Conda environment/kernel for both notebooks. The code uses NumPy, pandas, SciPy, scikit-learn, matplotlib, and Jupyter.
3. Run `01_data.ipynb` from top to bottom.
4. Run `02_experiments.ipynb` from top to bottom.

Run Jupyter from the project folder so relative paths such as `data/cells.csv` work correctly.

## What the notebooks do

**`01_data.ipynb` — Data preparation**

- Combines the two feature tables (11,892 cell records).
- Keeps cells with valid 1–5 scores from both experts (5,771 cells), then excludes failed images and cells touching image borders.
- Checks the score distribution, agreement between experts, and plate counts.
- Selects 156 texture features from the structural fluorescence channel and saves `data/cells.csv`.

The final main dataset has **3,099 cells from four plates and 802 microscopy fields**. The clustering labels are derived from the primary expert's scores: 1–2 = low, 3 = middle, 4–5 = high. Ridge regression uses the original 1–5 scores.

**`02_experiments.ipynb` — Clustering and PCA**

- Compares k-means, k-means after PCA (10 or 50 components), and spectral clustering (15-nearest-neighbor graph). Each method uses three clusters on five random samples of 900 cells. Agreement with the expert categories is measured using adjusted Rand index (ARI).
- Compares ridge regression on the full feature set with ridge on 2, 5, 10, 20, 50, 100, or 150 principal components. Ridge uses `alpha=10`.
- Evaluates score predictions by leaving out one entire plate at a time. It reports Spearman rank correlation and mean absolute error (MAE), alongside a training-median baseline.
- Runs an additional check using five random splits that hold out entire microscopy fields (25% test size), comparing full-feature ridge, PCA with 20 components, and the median baseline.
- Saves the CSV summaries and three figures in `outputs/`.

For each split, feature selection, missing-value imputation, scaling, and PCA are fitted on the training data only. Regression predictions are clipped to the 1–5 score range. The plate results in the main figures are **averages across the four held-out plates**, not a single pooled score.

## Main results

On the included dataset, the clustering methods have ARI values around **0.03** against expert-derived groups. PCA with 10 components retains about **97.87%** of feature variance and reaches **0.402** mean cross-plate Spearman correlation; with 20 components, those values are **99.66%** and **0.553**. Full-feature ridge reaches **0.563** Spearman, but its MAE (**0.443**) is higher than the median baseline (**0.426**).

These results show that preserving most of the variance does not necessarily preserve performance on this prediction task. They do not imply that clustering found no biological structure, or that the model is suitable for clinical use. This is an exploratory analysis of four plates from one study, not independent external validation.

## Data source

Gerbin et al. (2021), *Cell States beyond Transcriptomics: Integrating Structural Organization and Gene Expression in hiPSC-Derived Cardiomyocytes*, *Cell Systems*. https://doi.org/10.1016/j.cels.2021.05.001

Public Allen Institute dataset: https://open.quiltdata.com/b/allencell/packages/aics/integrated_transcriptomics_structural_organization_hipsc_cm
