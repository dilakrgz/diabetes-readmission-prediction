# Predicting 30-Day Diabetes Readmission

Predicting whether a patient with diabetes will be readmitted within 30 days of discharge, using records from 130 US hospitals (1999–2008).

## Approach
- Data cleaning and exploratory analysis of 101,766 encounters
- Removal of encounters ending in death or hospice (99,343 remain)
- ICD-9 diagnosis grouping and medication summary features
- Patient-grouped train/test split to prevent data leakage
- Comparison of Logistic Regression, Random Forest and Histogram Gradient Boosting

## Results (test set)
| Metric | Value |
|---|---|
| ROC-AUC | 0.675 |
| PR-AUC (random baseline: 0.111) | 0.227 |
| Precision (threshold 0.542) | 0.206 |
| Recall (threshold 0.542) | 0.477 |

Predictive power is modest. The most important features are the number of prior inpatient visits and the discharge disposition.

## Tools
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn

## Data
[Diabetes 130-US Hospitals](https://www.kaggle.com/datasets/brandao/diabetes)
