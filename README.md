# Predicting Customer Churn and Identifying Retention Opportunities in E-Commerce | Python (Machine Learning)

## 📑 Table of Contents  
1. [Background & Overview](#1-background--overview)  
2. [Dataset Description](#2-dataset-description)
3. [Data Cleaning & Preprocessing](#3-data-cleaning--preprocessing)
4. [Exploratory Data Analysis (EDA)](#4-exploratory-data-analysis-eda)
5. [Machine Learning (Churn Prediction)](#5-machine-learning-churn-prediction)
6. [Unsupervised Learning (Customer Segmentation)](#6-unsupervised-learning-customer-segmentation)
7. [Final Conclusion & Recommendations](#7-final-conclusion--recommendations)

## 1. Background & Overview

This project analyzes E-commerce customer behavior to:
- Understand why customers leave (churn)
- Predict which customers are likely to leave
- Suggest data-driven actions to reduce churn

### 🎯 Objectives
- Exploratory Data Analysis (EDA): Identify the main "drivers" of churn
- Machine Learning (Prediction): Build models to catch "at-risk" customers early
- Customer Segmentation: Group churned customers to create personalized recovery plans

## 2. Dataset Description

### 📌 Data Source
- Source: Kaggle (Churn Prediction Dataset)
- Size: ~5,600 rows × 20+ columns
- Format: .xlsx
- Target: Churn (1 = Left, 0 = Stayed)
- Key Features: Tenure (Loyalty time), Complaints, Satisfaction Score, Cashback Amount, Device, and Distance from Warehouse.

## 3. Data Cleaning & Preprocessing
### 3.1 Data Cleaning
- Missing Values: Handled missing data using Median Imputation to maintain data distribution and reduce the impact of outliers.
- Data Standardization: Cleaned and unified categorical labels (e.g., converting "COD" to "Cash on Delivery") to ensure consistency.

### 3.2 Feature Engineering
- TenureGroup: Segmented customers based on their lifecycle to identify high-risk periods (e.g., 0-6 months, 6-12 months).
- RecencyGroup: Created groups based on the days since the last order to capture recent engagement levels.

### 3.3 Encoding & Scaling
- Label Encoding: Converted categorical variables into numerical format for model compatibility.
- Feature Scaling: Applied StandardScaler to normalize features, ensuring optimal performance for distance-based algorithms like Logistic Regression.

## 4. Exploratory Data Analysis (EDA)

- The "Newbie" Risk: Customers with <6 months tenure have the highest churn rate (~26%).
- Complaints matter: Customers who complain are 3x more likely to leave.
- Cashback Gap: Low cashback rewards correlate strongly with higher churn.
- Payment Friction: Users using COD (Cash on Delivery) or E-wallets churn more often than Credit Card users.

## 5. Machine Learning (Churn Prediction)

### Model Performance

| Model               | AUC       | F1       | Recall   | Precision |
| ------------------- | --------- | -------- | -------- | --------- |
| Logistic Regression | ~0.87     | Medium   | High     | Low       |
| Random Forest       | **~0.99** | **Best** | **Best** | **Best**  |
| Gradient Boosting   | ~0.94     | Good     | Medium   | High      |

Why Random Forest? It had the highest Recall, meaning it successfully identified almost all customers who were actually going to churn.

### 🔍 Top Important Features:
- Tenure (How long they've been with us)
- Cashback Amount
- Complaints
- Day Since Last Order

👉 Insight: Churn depends heavily on customer lifecycle + experience

## 6. Unsupervised Learning (Customer Segmentation)
Applied clustering (KMeans concept) on churn users

### Purpose:
- Understand different types of churned customers
- Enable targeted marketing strategies
  
### Key Segments Identified:

| Segment         | Behavior        | Strategy           |
| --------------- | --------------- | ------------------ |
| New Users       | Low tenure      | Improve onboarding |
| Complain Users  | Poor experience | Fix service        |
| Low Engagement  | Low app usage   | Re-engagement      |
| Price-sensitive | Low cashback    | Promotions         |


## 7. Final Conclusion & Recommendations
### Strategic Recommendations
🔴 High Priority (Immediate Action)

Save the Newbies: Improve the onboarding process for the first 90 days with special welcome rewards.

Fix Complaints: Resolve customer issues in less than 24 hours. A happy resolution can stop a churn.

🟡 Medium Priority (Engagement)

Personalized Cashback: Increase rewards for "Price-sensitive" segments.

App Engagement: Send push notifications to users who haven't logged in for 3+ days.
