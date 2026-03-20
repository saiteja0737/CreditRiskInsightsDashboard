# 📊 Credit Risk Insights Dashboard

A machine learning–driven credit risk analysis system designed to support data-driven lending decisions through probability-of-default modeling, explainability, and threshold-based portfolio optimization.

---

## 🚀 Overview

This project analyzes **27M+ loan records** from the Home Credit dataset to predict default risk and simulate lending strategies.

It combines:
- Machine Learning (LightGBM)
- Explainable AI (SHAP)
- Business decision frameworks
- Interactive dashboarding (Streamlit)

to help financial institutions **optimize approvals, manage risk, and maximize returns**.

---

## 🎯 Business Objective

Traditional credit approval systems rely on static rules.

This project introduces a **dynamic, data-driven decision system** that:
- Evaluates applicants across **all risk levels**
- Explains *why* an applicant is risky
- Simulates **approval vs default trade-offs**
- Supports **Approve / Reject / Manual Review decisions**

---

## 🧠 Key Features

### 📌 1. Risk Prediction Model
- Trained on **27M+ records**
- LightGBM model for probability-of-default (PD)
- Achieved strong predictive performance (AUC-ROC ~0.78)

---

### 📊 2. Threshold-Based Decision Framework
- Adjustable PD threshold (0 → 1)
- Decision logic:
  - ✅ Auto-Approve (Low Risk)
  - ⚠️ Manual Review (Moderate Risk)
  - ❌ Auto-Reject (High Risk)

- Enables **real-time policy simulation**

---

### 📈 3. Portfolio Impact Analysis
- Tracks:
  - Approval Rate
  - Expected Default Rate
  - Total Credit Exposure

- Helps optimize lending strategy at scale

---

### 🔍 4. Explainable Features (SHAP)
- Identifies **top drivers of risk**
- Explains predictions at:
  - Individual applicant level
  - Global feature level

- Improves transparency and trust in decisions

---

### 📉 5. Risk vs Exposure Visualization
- Scatter analysis of:
  - Loan Amount vs Default Probability
- Segments applicants into:
  - Safe
  - Moderate
  - Risky

---

## 🛠️ Tech Stack

- **Python** (Pandas, NumPy, Scikit-learn)
- **LightGBM**
- **CatBoost**
- **XGBoost**
- **RandomForest**
- **SHAP**
- **Streamlit**
- **Matplotlib / Seaborn**

---

## 📊 Sample Dashboard Insights

- Adjustable threshold changes:
  - Approval rate
  - Default rate
  - Portfolio composition

- SHAP insights highlight:
  - External credit score
  - Previous loan behavior
  - Income-related factors

---

## 💡 Key Insights

- Identified optimal threshold balancing **risk and profitability**
- Segmented applicants into actionable decision groups
- Enabled **interpretable ML decisions** for financial use cases

---

## 📌 Future Improvements

- Deploy as production-grade API
- Integrate real-time data pipelines
- Add model monitoring and drift detection

---

## 🔗 Dataset

- Home Credit Default Risk Dataset (Kaggle)
