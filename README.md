# FL-XGBoost-KNUST

This repository contains the implementation and experiments for the FL-XGBoost model developed as part of a research project at KNUST.

## Project Overview

The project investigates the use of an enhanced XGBoost-based approach for classification and prediction tasks, comparing it against baseline machine learning models and interpreting results using SHAP.

## Repository Structure

```
├── README.md
├── requirements.txt
├── data/
│   └── (dataset or instructions to obtain dataset)
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── baseline_model.ipynb
│   ├── fl_xgboost.ipynb
│   └── shap_analysis.ipynb
├── results/
│   ├── tables/
│   └── figures/
└── LICENSE
```

```bash
pip install -r requirements.txt
```

## Reproducing the Experiments

Run the notebooks in the following order:

1. `data_preprocessing.ipynb`
2. `baseline_model.ipynb`
3. `fl_xgboost.ipynb`
4. `shap_analysis.ipynb`

Generated results will be stored in the `results/` directory.

## Requirements

- Python 3.10 or later
- See `requirements.txt` for package versions.

