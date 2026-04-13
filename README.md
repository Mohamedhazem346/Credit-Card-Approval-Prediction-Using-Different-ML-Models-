# Predict-Churning-customers

## Table of Contents
1. [Overview](#overview)
2. [Data](#data)
3. [Preprocessing](#preprocessing)
4. [Modeling](#modeling)
5. [Evaluation](#evaluation)
6. [Results](#results)

## Overview
This project focuses on predicting customer churn in the banking sector. It involves:
* Exploring customer data to understand patterns related to attrition.
* Applying various machine learning models for prediction.
* Utilizing **SMOTE** to handle class imbalance.
* Comparing model performance to select the optimal solution.

## Data
* **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers/data)
* **Description:** Includes customer demographic data, transaction history, and account details.
* **Key Features:**
    * `CLIENTNUM`: Unique customer identifier.
    * `Attrition_Flag`: Target variable (Existing / Attrited Customer).
    * `Customer_Age`, `Gender`, `Income_Category`, etc.

## Preprocessing
1. **Data Cleaning:** * Handled missing values.
    * Encoded categorical variables and scaled numerical features.
2. **SMOTE:** Applied to balance classes in the training dataset.

## Modeling
1. **Models Used:**
    * Logistic Regression, Decision Tree, Random Forest.
    * Gradient Boosting, SVM, and Deep Learning Models.
2. **Optimization:**
    * Evaluated models using Accuracy, Precision, Recall, and F1-score.
    * Hyperparameter tuning for optimal performance.

## Evaluation
* **Metrics:** Accuracy, Precision, Recall, F1-Score, and ROC AUC.
* **Results:** Detailed comparison showing insights into effective churn prediction. 
