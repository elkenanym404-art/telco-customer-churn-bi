# Telco Customer Churn — Business Intelligence & Machine Learning Project

## Phase 1: Problem Definition
- **Title:** Telco Customer Churn Analysis & Prediction
- **Business Sector:** Telecommunications
- **Machine Learning Topic:** Classification (Binary Classification: `Churn` = `Yes` / `No`)
- **Machine Learning Techniques:** Logistic Regression, Random Forest, Gradient Boosting / XGBoost (3+ classification models compared)
- **Project Dataset Link:** [telco_churn_clean.csv](https://raw.githubusercontent.com/elkenanym404-art/telco-customer-churn-bi/main/data/processed/telco_churn_clean.csv)
- **GitHub Repository:** [https://github.com/elkenanym404-art/telco-customer-churn-bi](https://github.com/elkenanym404-art/telco-customer-churn-bi)
- **Problem Description:** Customer churn is a major revenue risk in the telecom industry. Retaining existing customers is significantly more cost-effective than acquiring new ones. This project analyzes customer demographics, contract types, service subscriptions, and billing behavior to identify key churn drivers and predict high-risk customers.
- **Project Dataset Description:** The dataset (`telco_churn_clean.csv`) contains **7,043** customer records and **21** columns covering customer demographics (`gender`, `SeniorCitizen`, `Partner`, `Dependents`), account details (`tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`), subscribed services (`PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`), and the target variable (`Churn`).

---

## Phase 2: Exploratory Data Analysis (EDA)
- **Notebook:** `notebooks/01_eda.ipynb`
- **Deliverables:**
  - Data loading, inspection, and cleaning (handling `TotalCharges` type conversion and missing values).
  - Analysis questions investigating churn distribution, contract types, tenure, monthly charges, internet service, and payment methods.
  - Analytical commentary summarizing key findings.

---

## Phase 3: Data Visualization (Power BI)
- **Dashboard File:** `dashboard/dashnorad.pbix`
- **Snapshot:** `images/Screenshot 2026-12-18 114754.png`
- **Key KPIs:**
  - **Total Customers:** 7,043
  - **Churned Customers:** 1,869
  - **Churn Rate:** 26.5%
  - **Avg Monthly Charges:** \$64.76
  - **Monthly Revenue Lost:** \$139,131
  - **Avg Tenure:** 32.4 months
- **Interactive Slicers:** `Contract`, `InternetService`, `SeniorCitizenLabel`
- **Key Insights:**
  - Month-to-month contracts experience the highest churn compared to one-year and two-year contracts.
  - Customers in their first 12 months (`0-12` tenure group) have the highest churn rate.
  - Fiber optic internet users and electronic check payers show elevated churn rates.

---

## Phase 4: Intelligence Part (Machine Learning)
- **Notebook:** `notebooks/02_modeling.ipynb`
- **Deliverables:**
  - Feature engineering and preprocessing for classification.
  - Training and evaluation of multiple classification models.
  - Model comparison using evaluation metrics (Accuracy, Precision, Recall, F1-Score, ROC-AUC).

---

## Phase 5: Repository Structure
- `data/` — Raw and cleaned datasets (`telco_churn_clean.csv`).
- `notebooks/` — `01_eda.ipynb` and `02_modeling.ipynb`.
- `dashboard/` — Power BI dashboard (`dashnorad.pbix`).
- `images/` — Dashboard visual snapshot.
- `docs/` — Project documentation.
- `README.md` — Project overview and setup instructions.
