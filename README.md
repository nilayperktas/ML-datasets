# Machine Learning | Breast Cancer & Wine

A comparative machine learning study using two scikit-learn datasets to evaluate supervised classification and unsupervised clustering. The project investigates how feature scaling, hyperparameter choices, and random seeds affect model performance.

**Project type:** Individual academic project · **Status:** Completed experiments  
**Stack:** Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Dataset overview

| Dataset | Observations | Features | Classes |
|---|---:|---:|---:|
| Breast Cancer Wisconsin (Diagnostic) | 569 | 30 | 2 |
| Wine | 178 | 13 | 3 |
| **Total** | **747** | | |

## Experimental design

- Classification: K-Nearest Neighbors (KNN), Decision Tree, and Gaussian Naive Bayes.
- Clustering: K-Means with 2 clusters for Breast Cancer and 3 for Wine.
- Compared scaled and unscaled feature representations across random seeds 42, 52, and 62.
- Used stratified train/validation/test splits (approximately 70%/10%/20%), with a fixed held-out test set for each dataset.
- Fitted StandardScaler only on training data and selected the classifier using mean validation macro-F1, not test performance.
- Recorded 132 classification model fits and 12 K-Means fits, with CSV summaries and 22 visualizations.

## Held-out classification results

The selected models and metrics below are from [classifier_test.csv](results/classifier_test.csv).

| Dataset | Selected configuration | Test observations | Accuracy | Macro-F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|
| Breast Cancer | KNN, k=7, scaled | 114 | 97.37% | 0.9713 | 0.9888 |
| Wine | KNN, k=11, scaled | 36 | 100.00% | 1.0000 | 1.0000 |

These scores describe the specific held-out splits, not guaranteed performance on new populations. The Wine test set is small.

## Clustering results

Adjusted Rand Index (ARI) and silhouette score capture different aspects of clustering. Scaling improved agreement with the dataset labels (ARI) on both held-out sets, while silhouette scores decreased.

| Dataset | Unscaled ARI | Scaled ARI | Unscaled silhouette | Scaled silhouette |
|---|---:|---:|---:|---:|
| Breast Cancer | 0.5585 | 0.7354 | 0.7120 | 0.3251 |
| Wine | 0.3733 | 0.9088 | 0.4929 | 0.2711 |

[View clustering results](results/kmeans_test.csv) · [All result tables](results/)

## Visualizations

| Breast Cancer | Wine |
|---|---|
| ![Breast Cancer ROC curve](figures/breast_cancer_roc_curve.png) | ![Wine ROC curves](figures/wine_roc_curves.png) |

[Confusion matrices and further figures](figures/)

## Reproduce the analysis

```bash
git clone https://github.com/nilayperktas/ML-datasets.git
cd ML-datasets
python -m pip install -r requirements.txt
jupyter notebook
```

Run [breast_cancer.ipynb](breast_cancer.ipynb) and [wine.ipynb](wine.ipynb) from top to bottom. The datasets are loaded through scikit-learn; no separate dataset download is needed. The notebooks contain the experimental workflow, outputs, and visualizations.

## Repository contents

| Path | Purpose |
|---|---|
| `breast_cancer.ipynb` | Breast Cancer experiments |
| `wine.ipynb` | Wine experiments |
| `figures/` | Exploratory and evaluation figures |
| `results/` | Per-run, summary, and test CSVs |
| `requirements.txt` | Python dependencies |

## Walkthrough and AI disclosure

- [Video walkthrough](https://youtu.be/wrGKTAp3cp0)
- [AI disclosure](AI_DISCLOSURE.md): ChatGPT assisted with code development, debugging, explanations, and documentation. The experiments were executed and the results reviewed in VS Code.
