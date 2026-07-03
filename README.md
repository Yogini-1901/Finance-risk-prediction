# Finance Risk Prediction 💳

## Project Overview
A machine learning project to predict credit risk of customers
using the German Credit Dataset.

## Problem Statement
Predict whether a customer is a **good or bad credit risk**
based on their financial and personal details.

## Dataset
- 1000 customers
- 10 features including Age, Credit Amount, Duration, Purpose
- Source: German Credit Dataset (Kaggle)

## Steps Covered
1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Handling Imbalanced Data using SMOTE
4. Model Training using Random Forest
5. Model Evaluation (Accuracy, Precision, Recall, ROC-AUC)
6. Feature Importance Analysis

## Tools & Libraries Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

## Key Results
- Model Accuracy:  ~75% (trained on customer profile features)
- ROC AUC Score: ~0.80
- Most Important Feature: Duration of loan
- Note: Credit amount excluded from features as it was used to define risk labels

## How to Run
1. Clone this repository
2. Install requirements: pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
3. Open finance_risk_prediction.ipynb in Jupyter Notebook
4. Run all cells top to bottom
