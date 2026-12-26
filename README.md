# Predicting the Critical Temperature of Superconductors with Machine Learning

**Course:** EC-401 Econometric Methods, Assignment 2, Delhi School of Economics
**Authors:** Santhosh and Shourjyo Biswas
**Language:** Python (Jupyter notebook)

## Overview

No established theory determines a superconductor's critical temperature, so data-driven models are useful for predicting it. This project compares **linear** and **non-linear** prediction models on the UCI *Superconductivity Data*.

- **Sample:** the first 5,000 of 21,263 materials (because of limited computing power) and all 81 features
- **Design:** 80/20 train–test split (`random_state = 42`), features standardised using the training set only, tuning parameters chosen by 5-fold cross-validation
- **Metric:** in-sample and out-of-sample MSE/RMSE

### Results (test-set MSE, from the saved notebook outputs)

| Model | Test MSE |
|---|---|
| OLS | 321.8 |
| LASSO | 323.7 |
| OLS post-LASSO | 321.8 |
| Ridge | 323.4 |
| Elastic net (l1_ratio = 0.5) | 547.1 |
| Decision tree, tuned `max_depth` (= 10) | 284.7 |
| Decision tree, tuned `ccp_alpha` (= 0.1) | 240.8 |
| **Random forest** (`ccp_alpha` = 0.01) | **160.7** |
| Neural network (MLP, layers 32-16) | 199.7 |

The non-linear models clearly outperform the linear ones, and the random forest does best. The full write-up is in `04_output/EC401_assignment2_report.pdf`.

## Data

Download `train.csv` from the UCI repository into `01_data_raw/`. See [`01_data_raw/README.md`](01_data_raw/README.md) for the link, license and citation.

## Requirements

- Python 3.11 or later (originally run with Python 3.13)
- `pip install -r requirements.txt`
- **Runtime:** a few minutes. The neural-network grid search (16 combinations × 5 folds) is the slowest part.

## Folder structure

```
.
├── requirements.txt
├── 01_data_raw/                 # put train.csv here (not in git)
│   └── README.md
├── 03_scripts/
│   └── superconductivity_ml_models.ipynb
└── 04_output/
    ├── EC401_assignment2_report.pdf   # submitted report
    ├── EC401_assignment2_report.docx
    └── EC401_assignment2_report.md
```

## How to reproduce

```bash
pip install -r requirements.txt
# download train.csv into 01_data_raw/ (see above)
jupyter nbconvert --to notebook --execute --inplace 03_scripts/superconductivity_ml_models.ipynb
```

You can also open the notebook and run all cells.

## Changes made for reproducibility

- Added the missing imports `BaseEstimator`, `RegressorMixin` and `Lasso`. Without them, the OLS post-LASSO cell fails when the notebook is run from scratch.
- `train.csv` is now read from `01_data_raw/` with a relative path.
- Added an introduction cell describing the design and listing the models.
- Renamed files and folders to remove spaces (`03_script` → `03_scripts`, `13_Santhosh_Shourjyo_assgn2_code.ipynb` → `superconductivity_ml_models.ipynb`, `Assignment 2 EC 401_ Econometric methods.*` → `EC401_assignment2_report.*`).

## Points to check

- `LassoCV` in the OLS post-LASSO step uses `tol=10000`, and `ElasticNetCV` uses `tol=60000`. These very loose tolerances make the solvers stop almost immediately, which may explain the weak elastic-net result. On different data, LASSO can then select no variables, and the post-LASSO cell fails because `model.ols` does not exist.
- The `.Rproj` file is left over from RStudio and isn't needed for this Python project.
