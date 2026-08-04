# Heart Disease Prediction

Predicting presence of heart disease using the UCI Heart Disease dataset (multi-hospital, 920 patient records).

## Dataset
- Source: UCI Heart Disease dataset (Cleveland, Hungary, Switzerland, VA Long Beach)
- 920 rows, 13 clinical features
- Target: binary classification — disease present (1) vs absent (0)

## EDA Findings
- Class distribution: ~45% no disease, ~55% disease present (reasonably balanced)
- Missing values concentrated in `ca` (66% missing), `oldpeak`, `trestbps`, `thalch`, `chol`
- `chol` and `trestbps` contain medically-impossible zero values (treated as missing)
- Strongest correlations with target: `ca` (0.52), `oldpeak` (0.44), `thalch` (-0.37)
- `id` column dropped (non-predictive identifier)

## Preprocessing
- Binarized target (0-4 severity → 0/1 disease presence)
- Handled missing values: median imputation for numeric columns, mode for binary, explicit "missing" category for high-missing columns (`ca`, `thal`)
- One-hot encoded categorical features, StandardScaler applied to numeric features (fit on train only, to avoid data leakage)

## Model Comparison
Trained and compared 5 baseline classifiers using 5-fold stratified cross-validation, evaluated on accuracy, precision, recall, F1, and ROC-AUC — not accuracy alone, given the medical context.

While all models achieved comparable accuracy (~82%), Logistic Regression showed the strongest overall discriminative ability (ROC-AUC 0.897), while Random Forest and KNN prioritized recall — catching more true positive cases at a small precision trade-off. Given the medical context, models with higher recall may be preferred to minimize missed diagnoses.

## Project Structure

heart-disease-prediction/
├── data/           # raw dataset
├── notebooks/      # EDA and experimentation
└── README.md

## Status
🚧 Baseline models trained and compared, XGBoost tuning in progress.
## Final Model & Test Results
Selected Logistic Regression as the final model (best ROC-AUC in cross-validation) and evaluated on a held-out test set (20%, never seen during training or tuning):

- **Test Accuracy:** 84%
- **Recall (disease class):** 90% — only 10 out of 102 actual disease cases missed
- **Precision (disease class):** 82%
- **Test ROC-AUC:** 0.922

Also tuned XGBoost via GridSearchCV (best CV ROC-AUC: 0.883), but it underperformed Logistic Regression — likely due to the relatively small dataset size (920 rows), where simpler linear models generalize better than gradient boosting.