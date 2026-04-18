# Credit Risk Prediction (Kaggle Competition)

This project focuses on predicting the probability of financial distress within the next two years using structured credit data.

---

## Objective

Build a machine learning model that predicts whether a customer will face serious financial delinquency (`SeriousDlqin2yrs`).

---

## Dataset Features

Key features include:
- Age
- MonthlyIncome
- DebtRatio
- NumberOfDependents
- Past due payment history
- Credit lines information

Target:
- `SeriousDlqin2yrs` (0 = No risk, 1 = Risk)

---

## Data Preprocessing

- Missing values handled using median imputation
- Feature engineering:
  - Debt-to-income ratio
  - Total late payments
  - Loan-related aggregations
- Outlier handling using quantile clipping
- Label encoding / mapping for categorical-like features

---

## Model

- XGBoost Classifier (final model)
- Train/validation split for evaluation

---

## Performance

- Validation AUC Score: **0.862**
- Kaggle Public Score: **0.86**

---

## Key Insights

- Feature engineering significantly improved performance
- Proper handling of missing values was critical
- XGBoost performed strongly on tabular financial data
- Avoiding data leakage between train and test was essential

---

## Tools Used

- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost

---

## Files

- `train.csv` / `test.csv`
- `model training notebook`
- `submission.csv`

---
