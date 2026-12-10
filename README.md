# DS3000 Project: Predicting Student Exam Scores

**Group 8** · DS3000A Introduction to Machine Learning · Western University · Fall 2026
Liam Quach · Nathan Trinh · Isaac Cheng · Raymond Jarvis

## Problem
Predict a student's final exam score (`Exam_Score`, in points) from 12 study, school and home factors. This is a regression task. The notebook compares six models on one frozen 60/20/20 train/validation/test split: a mean baseline, multiple linear regression (MLR), k-nearest neighbours, a random forest, XGBoost and a multilayer perceptron (MLP). Every model is tuned on the validation set, and the locked finalist is evaluated once on the test set.

**Result.** The finalist is MLR. On the test set it scores RMSE 2.108, MAE 0.719 and R² 0.714, which is 46.5% lower RMSE than the mean baseline. Most of the remaining error comes from the nine test students who scored 80 or above (see the Failure Regime section of the notebook).

## Dataset
*Student Performance Factors*, Kaggle: https://www.kaggle.com/datasets/lainguyn123/student-performance-factors
6,607 rows and 20 columns. The data file is not committed to this repository; see `data/README.md` for how to get it and where to put it.

## Setup
The notebook is written for **Google Colab**, which already has every package in `requirements.txt`.

1. Download `StudentPerformanceFactors.csv` from the Kaggle link above.
2. Upload it to the top level of your Google Drive ("My Drive").
3. Open `DS3000_Project_Group8.ipynb` in Colab (File > Upload notebook, or open it from GitHub).

To run it locally instead: `pip install -r requirements.txt`, put the CSV in `data/`, and change the file path in the first code cell (the Setup cell), which currently mounts Google Drive.

## Run order
Run the notebook once from top to bottom: **Runtime > Restart session and run all**. Approve the Google Drive prompt when it appears.

The sections run in this order:
1. Setup, data cleaning and encoding
2. Exploratory data analysis (correlation matrix, feature selection)
3. Train/validation/test split (seed 42) and Stage 1 baselines (mean, MLR, KNN)
4. Stage 2 grid searches on the validation set: random forest (48 trials), XGBoost (27), MLP (18)
5. Model selection and PCA
6. Stage 3: final test evaluation (runs once; it stops with an error if run a second time without a restart), uncertainty and fairness, failure regime, robustness and sensitivity
7. Smoke test and environment record

The final test cell saves the finalist to `models/finalist.joblib`, and the smoke test reloads it from there.

## Expected runtime
About 3 to 5 minutes on a standard Colab CPU runtime. The grid searches take most of that time.

## Reproducibility
- Random seed: 42 for the split and every model.
- Tested with Python 3.13, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1 and xgboost 3.4.1 (printed in the last code cell).

## Final commit
Final notebook commit: `e4390e4efa01294673fa124e4c0e4facf4e7df68`
