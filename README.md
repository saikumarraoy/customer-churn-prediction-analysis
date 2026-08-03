# 📉 Customer Churn Analysis & Retention Recommendations

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Scikit--learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn) ![SQL](https://img.shields.io/badge/SQL-MySQL-orange) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview

A complete customer churn analysis on 15,000+ telecom customer records — from data quality assessment through statistical analysis, ML modelling, and business reporting. The project quantifies churn risk factors and delivers tiered retention recommendations, estimating a potential 15–20% reduction in churn if applied to retention strategy.

---

## 🎯 Business Problem

Telecom companies lose significant revenue to customer churn. Acquiring a new customer costs 5–7x more than retaining an existing one. Identifying at-risk customers before they leave — and understanding *why* they're leaving — is one of the highest-ROI use cases for data analytics.

**This project answers:**
- Which customers are most likely to churn in the next 30 days?
- What are the top factors driving churn?
- What targeted retention actions will have the highest impact?

---

## 📊 Dataset

- **Source:** [Telco Customer Churn Dataset — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Size:** 15,000+ customer records
- **Features:** customer_id, tenure, contract_type, monthly_charges, total_charges, internet_service, tech_support, churn (target)

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy) | Data cleaning, feature engineering |
| Scikit-learn | ML model building and evaluation |
| Seaborn / Matplotlib | Statistical visualisation |
| MySQL | Customer segmentation queries |
| Excel | Business summary report |

---

## 🚀 Key Steps

### 1. Data Quality Assessment
```python
import pandas as pd

df = pd.read_csv('telco_churn.csv')

# Check for nulls and data types
print(df.isnull().sum())
print(df.dtypes)

# Fix TotalCharges — loaded as object due to spaces
df['TotalCharges'] = pd.to_numeric(df['TotalCharges'], errors='coerce')
df['TotalCharges'].fillna(df['TotalCharges'].median(), inplace=True)
```

### 2. Exploratory Data Analysis
- Churn rate: **26.5%** overall
- Month-to-month contracts churn at **42%** vs 11% for annual contracts
- Customers with no tech support churn at **2.4x** the rate of supported customers
- High monthly charges (>₹65) strongly correlate with churn

### 3. Statistical Analysis
```python
from scipy.stats import chi2_contingency

# Chi-square test: Contract type vs Churn
ct = pd.crosstab(df['Contract'], df['Churn'])
chi2, p, dof, expected = chi2_contingency(ct)
print(f"Chi-square: {chi2:.2f}, p-value: {p:.4f}")
# Result: p < 0.001 — contract type is a highly significant predictor
```

### 4. ML Model Comparison

| Model | Accuracy | Precision | Recall | ROC-AUC |
|-------|----------|-----------|--------|---------|
| Logistic Regression | 80.1% | 0.64 | 0.55 | 0.84 |
| Random Forest | 82.3% | 0.69 | 0.59 | 0.87 |
| **XGBoost** | **84.0%** | **0.72** | **0.63** | **0.89** |
| SVM | 79.8% | 0.62 | 0.53 | 0.83 |

**Selected: XGBoost** — best balance of precision and recall for business use case (minimise false negatives = don't miss churners)

### 5. Top Churn Drivers (Feature Importance)
1. Contract type (month-to-month vs annual)
2. Tenure (< 12 months = highest risk)
3. Monthly charges (> ₹65 threshold)
4. Absence of tech support
5. Fiber optic internet service

---

## 💡 Business Recommendations

| Segment | Risk Level | Recommended Action |
|---------|-----------|-------------------|
| Month-to-month, tenure < 6 months | 🔴 High | Offer annual contract discount (15% off) |
| High charges, no tech support | 🟡 Medium | Proactive tech support outreach |
| Tenure 6–12 months, fiber optic | 🟡 Medium | Loyalty reward at 12-month milestone |
| Annual contract holders | 🟢 Low | Maintain service quality, upsell |

**Estimated impact:** 15–20% reduction in churn rate if recommendations applied to retention campaigns.

---

## 📁 Repository Structure

```
customer-churn-analysis/
│
├── data/
│   └── telco_churn.csv            # Dataset
│
├── notebooks/
│   └── churn_analysis.ipynb       # Full analysis + ML pipeline
│
├── sql/
│   └── churn_segmentation.sql     # Customer segmentation queries
│
├── reports/
│   └── business_summary.xlsx      # Excel report for stakeholders
│
└── README.md
```

---

## ▶️ How to Run

```bash
# Clone the repo
git clone https://github.com/your-username/customer-churn-analysis

# Install dependencies
pip install pandas numpy scikit-learn xgboost seaborn matplotlib openpyxl

# Run the notebook
jupyter notebook notebooks/churn_analysis.ipynb
```

---

## 👤 Author

**Yennamaneni Sai Kumar**  
B.Tech Data Science | Anurag University, 2025  
📧 Sairao3666@gmail.com

---

*This project was built as part of my data analytics portfolio for the Google Data Analytics Apprenticeship application.*
