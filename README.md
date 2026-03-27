# Machine Learning — Mid-Term (Loan Approval Prediction)

**Module:** CM3015 Machine Learning and Neural Networks
**Year:** 3 · Semester 1
**Assessment:** Mid-Term Assignment
**Programme:** BSc Computer Science — University of London

---

## Overview

A **binary classification project** predicting loan approval decisions based on applicant details (income, credit score, asset value, etc.). Two machine learning algorithms — **k-Nearest Neighbors (kNN)** and **Decision Tree Classifier** — are implemented, tuned, and compared. The Decision Tree outperformed kNN due to its ability to capture complex feature interactions.

---

## Key Findings

| Model | Accuracy | Notes |
|-------|----------|-------|
| k-Nearest Neighbors | Good | Simpler, sensitive to feature scaling |
| Decision Tree | Higher | Better generalisation, interpretable via feature importance |

- **Winner:** Decision Tree — higher accuracy and better cross-validation scores
- **Preprocessing:** Handled mixed numerical/categorical features, train/test split
- **Evaluation:** Accuracy, Precision, Recall, F1-score, cross-validation

---

## Repository Contents

| File | Description |
|------|-------------|
| `Machine-Learning-Mid-Term-Submission.ipynb` | Jupyter notebook with full analysis |
| `Machine-Learning-Mid-Term-Submission.pdf` | PDF export of the report |
| `loan_prediction_dataset.csv` | Loan applicant dataset |

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** scikit-learn, Pandas, NumPy, Matplotlib
- **Environment:** Jupyter Notebook

---

## How to Run

```bash
pip install scikit-learn pandas numpy matplotlib jupyter
jupyter notebook "Machine-Learning-Mid-Term-Submission.ipynb"
```
