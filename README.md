# Portuguese Bank Marketing Analysis & Prediction

## Project Overview
This project focuses on analyzing the Portuguese Bank Marketing dataset and building machine learning models to predict whether a customer will subscribe to a bank term deposit.

The goal is to help the bank improve its marketing campaigns, identify potential customers, and increase subscription rates.

## Problem Statement
The bank conducts marketing campaigns through phone calls. However, not all customers subscribe to the offered term deposit.

This project aims to:
- Perform Exploratory Data Analysis (EDA).
- Understand customer behavior and subscription patterns.
- Build predictive machine learning models.
- Identify potential customers who are more likely to subscribe.
- Provide actionable recommendations to the bank marketing team.

## Dataset
Dataset: Portuguese Bank Marketing Dataset

The dataset contains customer information, campaign details, and economic indicators.

**Target Variable:** `y`
- `yes`: Customer subscribed to a term deposit.
- `no`: Customer did not subscribe.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- XGBoost

## Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Handling Class Imbalance
6. Model Building and Training
7. Hyperparameter Tuning
8. Model Evaluation and Comparison
9. Business Recommendations

## Machine Learning Models
The following classification algorithms were explored:

- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier

## Model Evaluation
Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Precision-Recall AUC

ROC-AUC is used to assess the models' ability to distinguish between subscribers and non-subscribers, particularly because the dataset is imbalanced.

## Business Recommendations

- Target customers based on age groups.
- Focus on customers with previous successful subscriptions.
- Reduce excessive marketing calls.
- Focus on customers who have not previously been contacted.

## Project File

`Portuguese-Bank-Analysis.ipynb`

The Jupyter Notebook contains the complete analysis, visualizations, preprocessing, model training, and evaluation.

## Author
**Kunal Kumar**

Data Science & Machine Learning Project
