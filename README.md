# DS3000: Predicting Student Exam Scores

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/isaacchengyh/ds3000/blob/main/StudentPerformanceFactors.ipynb)

DS3000 group project: predict a student's `Exam_Score` from 12 study, family, and school-environment features using the **StudentPerformanceFactors** dataset (public Kaggle dataset). We build and compare six models and select a final one using a strict train / validation / test workflow.

**Final model: Multiple Linear Regression (MLR)**. It is the simplest model we tried (13 parameters) and also the most accurate.

## Repository contents

| File | Description |
| --- | --- |
| `StudentPerformanceFactors.ipynb` | Full pipeline: cleaning, EDA, baselines, hyperparameter search, final test, uncertainty/fairness, robustness, reproducibility check |
| `README.md` | This file |

> **Note:** The dataset CSV (`StudentPerformanceFactors.csv`) and the saved model (`models/finalist.joblib`) are **not** stored in this repo. See [Running the notebook](#running-the-notebook).

## Data and preprocessing

- Rows with missing values are dropped (6,378 rows remain).
- Ordinal columns (e.g. `Parental_Involvement`, `Motivation_Level`, `Family_Income`, `Teacher_Quality`, `Peer_Influence`, `Distance_from_Home`) are mapped to integers (0/1/2).
- Remaining categorical columns are one-hot encoded.
- **Split:** 60% train / 20% validation / 20% test, `random_state=42`. The test set is untouched until the final stage.

### Features used (12)

`Hours_Studied`, `Attendance`, `Previous_Scores`, `Tutoring_Sessions`, `Parental_Involvement`, `Access_to_Resources`, `Motivation_Level`, `Family_Income`, `Teacher_Quality`, `Peer_Influence`, `Distance_from_Home`, `Learning_Disabilities_Yes`

Chosen from the correlation heatmap. Parental education columns were dropped because they overlap with parental involvement.

## Models compared

| Model | Tuning |
| --- | --- |
| Mean baseline | none |
| Multiple Linear Regression | none |
| KNN (scaled) | `k` chosen on validation (k = 21) |
| Random Forest | grid search, 48 combinations |
| XGBoost | grid search, 27 combinations |
| MLP Regressor | grid search, 18 combinations |

All hyperparameters were selected by lowest **validation RMSE**.

## Results

**Validation (used for model selection)**

| Model | Val RMSE | Val MAE | Val R² | Parameters |
| --- | --- | --- | --- | --- |
| **MLR** | **2.502** | **0.798** | **0.634** | 13 |
| XGBoost | 2.559 | 0.930 | 0.617 | 1,400 |
| MLP | 2.571 | 0.939 | 0.613 | 1,401 |
| Random Forest | 2.693 | 1.188 | 0.576 | 390,572 |
| KNN (k=21) | 2.866 | 1.470 | 0.519 | 45,912 |
| Mean baseline | 4.138 | 2.931 | -0.002 | 1 |

**Final test set (evaluated once)**

| Model | Test RMSE | Test MAE | Test R² | RMSE improvement vs. baseline |
| --- | --- | --- | --- | --- |
| **MLR** | **2.108** | **0.719** | **0.714** | 46.5% |
| XGBoost | 2.170 | 0.845 | 0.697 | 44.9% |
| MLP | 2.218 | 0.865 | 0.683 | 43.7% |
| Random Forest | 2.319 | 1.109 | 0.654 | 41.2% |
| KNN | 2.541 | 1.415 | 0.584 | 35.5% |
| Mean baseline | 3.943 | 2.906 | 0.000 | 0.0% |

### Key takeaways

- **Linear beats complex.** Exam score responds to these features in a mostly additive, linear way, so the tree models and MLP add cost without adding accuracy. Random Forest also overfits (train RMSE 0.825 vs. validation RMSE 2.693).
- **The ranking is stable.** Across 5 different random splits, MLR ranked first every time. In a 2,000-sample bootstrap of the test set, MLR beat the other models in 99.9% to 100% of resamples.
- **Strongest predictors** (Random Forest importance): `Attendance` (0.496) and `Hours_Studied` (0.309), followed by `Previous_Scores` (0.068).

## Limitations

- **High scorers are the failure regime.** The 9 test students scoring 80 or above are badly under-predicted (mean error about 23 points). Everywhere else the model is accurate (RMSE roughly 0.65 to 0.87 per score band).
- The data is **observational**, so the model shows associations, not causes.
- We do not know how the data was collected, so results may not transfer to other schools or years.
- Rows with missing values were dropped, and one score above 100 was kept.
- Group (fairness) results are descriptive and based on small groups.
- **Next steps:** validate on data from another school or term, and model the high-score tail separately.

## Running the notebook

The notebook was written for Google Colab and reads the data from Google Drive.

1. Click the **Open in Colab** badge above.
2. Download `StudentPerformanceFactors.csv` from Kaggle and place it at `MyDrive/StudentPerformanceFactors.csv` in your Google Drive (or edit the `pd.read_csv(...)` path in the setup cell).
3. Run all cells top to bottom. Restart the runtime first if you re-run the final test cell (it asserts the test set is only evaluated once).

To run locally instead, remove the `google.colab` / `drive.mount` lines and point `pd.read_csv` at your local CSV.

### Environment

| Package | Version |
| --- | --- |
| Python | 3.13 |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.6.1 |
| xgboost | 3.4.1 |
| matplotlib / seaborn | any recent version |

Random seed: `42`.

## Team

Isaac, Liam, Nathan, Raymond
