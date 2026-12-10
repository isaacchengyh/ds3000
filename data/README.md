# Data

The dataset is **not** committed to this repository.

**Source:** *Student Performance Factors*, Kaggle
https://www.kaggle.com/datasets/lainguyn123/student-performance-factors

**File:** `StudentPerformanceFactors.csv` (6,607 rows, 20 columns; the target is `Exam_Score`).

## How to get it
1. Download `StudentPerformanceFactors.csv` from the Kaggle page above (a free Kaggle account is needed).
2. **In Google Colab** (how the notebook is set up): upload the file to the top level of your Google Drive ("My Drive"). The first code cell mounts Drive and reads `/content/drive/MyDrive/StudentPerformanceFactors.csv`.
3. **Running locally:** put the file in this `data/` folder as `data/StudentPerformanceFactors.csv`, and change the path in the notebook's first code cell to match.

## Preprocessing (done in the notebook, not here)
- Rows with any missing value are dropped (6,607 → 6,378 rows).
- Ordered columns (Low/Medium/High, Near/Moderate/Far, Negative/Neutral/Positive) are encoded as 0/1/2; Yes/No and the other categorical columns are one-hot encoded.
- One score of 101, above the 100-point maximum, is kept.
