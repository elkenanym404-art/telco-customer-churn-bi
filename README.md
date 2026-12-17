# Predicting Customer Churn in a Telecom Company

A complete end-to-end **Business Intelligence & Machine Learning** project that analyzes telecom customer behavior, visualizes key churn drivers in **Power BI**, and predicts customer churn using **Logistic Regression**, **Random Forest**, and **Gradient Boosting**.

---

## Project Structure

```text
telco-customer-churn-bi/
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Original Kaggle dataset (7,043 x 21)
│   └── processed/
│       └── telco_churn_clean.csv                  # Cleaned dataset exported from Phase 2
├── notebooks/
│   ├── 01_eda.ipynb                               # Phase 2: EDA, cleaning & 5 business questions
│   └── 02_modeling.ipynb                          # Phase 4: Pipelines, CV, 3 ML models & evaluation
├── powerbi/
│   └── PowerBI_Dashboard_Guide.md                 # Phase 3: DAX measures, visuals & layout guide
├── docs/
│   └── Project_Documentation.md                   # Phase 1 problem definition & project summary
├── images/                                        # Saved EDA, ML & Power BI PNG charts
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Results Summary

### 1. Exploratory Data Analysis (Phase 2)
- **Overall Churn Rate:** **26.54%** (1,869 churned vs. 5,174 retained).
- **Data Cleaning:** 11 rows had blank `TotalCharges`; all 11 had `tenure = 0` (new customers), so `TotalCharges` was imputed as `0.0`. Zero duplicates and zero statistical outliers were found.
- **Top Churn Drivers:**
  - **Month-to-month contracts:** 42.71% churn (vs. 2.83% for Two-year).
  - **Electronic check payments:** 45.29% churn (vs. 15.24% for Credit card auto-pay).
  - **Fiber optic internet:** 41.89% churn (vs. 18.96% for DSL).
  - **Tenure:** Churned customers have a median tenure of **10 months** vs. **38 months** for retained customers.

### 2. Machine Learning Models (Phase 4, `random_state=42`)
All models were trained using `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`) inside a `Pipeline` with class-imbalance handling and selected via **5-Fold Stratified Cross-Validation (ROC-AUC)** on the training set:

| Model | 5-Fold CV ROC-AUC | Accuracy | Precision | Recall | F1-Score | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| **Logistic Regression** | **0.8460** | 0.7381 | 0.5043 | **0.7834** | 0.6136 | **0.8416** |
| **Gradient Boosting** | 0.8435 | 0.7495 | 0.5188 | 0.7754 | **0.6217** | 0.8396 |
| **Random Forest** | 0.8206 | **0.7828** | **0.6189** | 0.4733 | 0.5364 | 0.8232 |

- **Best Model (by CV ROC-AUC):** **Logistic Regression** (`0.8460` CV ROC-AUC, `0.8416` Test ROC-AUC, `0.7834` Recall), closely followed by **Gradient Boosting** (`0.8435` CV ROC-AUC, `0.6217` F1-Score).

---

## How to Run Locally

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run Phase 2 EDA notebook
jupyter notebook notebooks/01_eda.ipynb

# 3. Run Phase 4 ML notebook
jupyter notebook notebooks/02_modeling.ipynb
```

---

## GitHub Upload Commands (Phase 5)

```bash
git init
git add .
git commit -m "Initial commit: Complete Telco Customer Churn BI & ML project"
git branch -M main
git remote add origin https://github.com/<your-username>/telco-customer-churn-bi.git
git push -u origin main
```
