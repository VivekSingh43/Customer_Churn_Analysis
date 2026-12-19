# 📊 Telecom Customer Churn Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview
Customer churn is one of the most critical revenue challenges in the telecom industry. This project performs an end-to-end **Exploratory Data Analysis (EDA)** on a telecom subscriber dataset to uncover the primary behavioral, demographic, service, and billing drivers behind customer attrition, followed by an actionable retention strategy.

---

## 📂 Dataset Summary
- **Source File:** `Telecom_customer_churn (1).csv`
- **Raw Dimensions:** 7,043 rows × 21 columns
- **Cleaned Dimensions:** 7,010 rows × 20 columns
- **Target Variable:** `Churn` (`Yes` / `No`)

### 🧹 Data Cleaning & Preprocessing
1. **Dropped Identifier:** Removed `customerID` as it holds no predictive value.
2. **Deduplication:** Identified and removed **22 duplicate records** (`keep='last'`).
3. **Type Conversion & Missing Values:** Replaced whitespace strings (`' '`) in `TotalCharges` with `NaN`, converted the column from `object` to `float`, and dropped the **11 resulting null rows**.

---

## 🔍 Key Insights & Findings

| Metric / Segment | Finding | Business Implication |
| :--- | :--- | :--- |
| **Overall Churn Rate** | **26.49%** (1,857 churned vs. 5,153 retained) | More than 1 in 4 customers leave—high revenue leakage. |
| **Contract Type** | **54.96%** (3,853) are on Month-to-Month contracts | Month-to-month users drive the vast majority of churn due to zero switching barriers. |
| **Internet Service** | **44.08%** (3,090) use Fiber Optic | Fiber Optic customers exhibit significantly higher churn than DSL users, indicating a pricing-value or service quality gap. |
| **Payment Method** | **33.65%** (2,359) pay via Electronic Check | Electronic check users churn at the highest rate compared to automatic bank transfers and credit cards. |
| **Paperless Billing** | **59.32%** (4,158) use Paperless Billing | Paperless billing users show elevated churn rates. |
| **Demographics** | **70.06%** have no dependents; **51.60%** have no partner | Solo accounts and Senior Citizens churn at a much higher rate; Gender (~50/50 split) shows no significant impact. |

---

## 🚀 Strategic Business Recommendations
1. **Contract Migration:** Incentivize Month-to-Month subscribers to upgrade to 1-year or 2-year plans using targeted loyalty discounts.
2. **Fiber Optic Experience Audit:** Investigate network reliability, speed, and pricing competitiveness for Fiber Optic users.
3. **Auto-Pay Transition:** Offer small monthly billing credits to shift Electronic Check users onto automated Credit Card or Bank Transfer payments.
4. **Targeted Bundling:** Promote `TechSupport` and `OnlineSecurity` add-ons to high-risk solo and senior citizen cohorts.

---

## 🛠️ Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / Google Colab

---

## ▶️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/telecom-customer-churn-eda.git
   ```
2. Navigate to the project directory and install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook and open `Telecom_Customer_Churn (1).ipynb`:
   ```bash
   jupyter notebook
   ```