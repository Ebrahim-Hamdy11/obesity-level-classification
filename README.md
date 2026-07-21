# Obesity Level Classification

Predicting obesity level (`NObeyesdad`) from eating habits, physical condition,
and demographic features, comparing Logistic Regression, Random Forest, and
XGBoost (each tuned with grid search).

## What's inside

- `obesity_classification.ipynb` – the analysis and modeling notebook
- `data/ObesityDataSet.csv` – the dataset (place your CSV here)
- `requirements.txt` – Python dependencies

## Getting started

```bash
git clone https://github.com/<your-username>/obesity-level-classification.git
cd obesity-level-classification
pip install -r requirements.txt
jupyter notebook obesity_classification.ipynb
```

Make sure the dataset CSV is placed at `data/ObesityDataSet.csv` relative to the
notebook, and update the file path in the data-loading cell to match
(the notebook currently points at a Google Colab path, `/content/...`).

## Pipeline covered

- Missing value and duplicate checks
- Correlation heatmap of numeric features
- Label encoding of the target and categorical features
- Min-max scaling of numeric features
- Logistic Regression, Random Forest, and XGBoost, with the latter two tuned via `GridSearchCV`
- Accuracy comparison across the three models
