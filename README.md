# Telecom Customer Churn Prediction – India & Southeast Asia

## Overview
In the competitive telecom industry, retaining high-value customers is more cost-effective than acquiring new ones.  
This project focuses on predicting **customer churn** in prepaid telecom markets of India and Southeast Asia, using customer-level data over four months.  
The goal is to identify high-risk churners and uncover the main indicators of churn.

---

## Business Problem
- Average churn rate in the industry: 15–25% annually.  
- Cost to acquire a new customer: 5–10 times higher than retaining an existing one.  
- Objective: Predict high-value customers likely to churn and recommend strategies to retain them.

---

## Dataset
- Customer-level data for four consecutive months (June–September, encoded as 6, 7, 8, 9).  
- Features include call usage (incoming/outgoing), mobile internet usage, recharge amount, and other behavioral metrics.  
- High-value customers: Average recharge ≥ 70th percentile in the first two months.  
- Churners: Customers with zero usage in the fourth month (month 9).  

[Download Dataset](./train.csv)  
[Data Dictionary](link-to-data-dictionary)

---

## Data Preparation
1. **Feature Engineering:** Derived new features based on domain knowledge to improve model performance.  
2. **Filter High-Value Customers:** Selected customers meeting the high-value criteria (~29.9k rows).  
3. **Tag Churners:** Customers with no incoming/outgoing calls and no mobile internet usage in month 9.  
4. **Remove Churn Phase Attributes:** All features with `_9` suffix removed after tagging churners.

---

## Modelling Approach
1. **Preprocessing:** Handled missing values and converted columns to appropriate formats.  
2. **Dimensionality Reduction:** Applied PCA to reduce feature dimensionality for predictive modeling.  
3. **Predictive Modelling:**  
   - Built classification models (Random Forest, Gradient Boosting, etc.) to predict churn.  
   - Addressed class imbalance using techniques such as SMOTE or class weighting.  
4. **Feature Importance:**  
   - Built interpretable models (Logistic Regression or tree-based models) to identify key predictors of churn.  
   - Visualized important features using plots and summary tables.

---

## Evaluation Metrics
- Focus on metrics suitable for imbalanced datasets:  
  - **Recall** for identifying churners.  
  - **Precision**, **F1-score**, and **AUC** for overall model performance.  
- Goal: Accurately identify churners while maintaining a reasonable false-positive rate.

---

## Tools & Libraries
- Python (pandas, numpy, scikit-learn, matplotlib, seaborn)  
- Jupyter Notebook or Python script for analysis  

