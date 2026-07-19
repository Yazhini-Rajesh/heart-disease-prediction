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

## Project Structure

heart-disease-prediction/
├── data/           # raw dataset
├── notebooks/      # EDA and experimentation
└── README.md


## Status
🚧 In progress — EDA complete, preprocessing next.