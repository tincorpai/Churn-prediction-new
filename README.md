
# Explainable Customer Churn Prediction

## Project Overview

An end-to-end machine learning project for predicting
telecommunications customer churn, explaining customer
risk factors, and supporting retention decisions.

## Author

Dr. Taiwo Adetunji Famuyiwa

Ph.D. in Applied Statistics

Data Scientist | Applied Statistician | AI Researcher

## Technology Stack

Python, Pandas, NumPy, Scikit-learn, XGBoost,
SHAP, SciPy, Statsmodels, Matplotlib, Seaborn.

## Analytical Framework

1. Data acquisition and cleaning
2. Exploratory data analysis
3. Statistical hypothesis testing
4. Feature engineering
5. Machine learning model development
6. Stratified cross-validation
7. Classification threshold optimization
8. Independent test-set evaluation
9. Probability calibration assessment
10. Explainable AI using SHAP
11. Customer risk stratification
12. Business profitability analysis

## Model Performance

| Metric | Result |
|---|---:|
| Selected Model | Random Forest |
| Accuracy | 0.7743 |
| Precision | 0.5536 |
| Recall | 0.7727 |
| F1-score | 0.6451 |
| ROC-AUC | 0.8436 |
| Average Precision | 0.6554 |
| Brier Score | 0.1361 |

## Customer Churn Distribution

![Churn Distribution](figures/churn_distribution.png)

## Machine Learning Model Comparison

![Model Comparison](figures/model_comparison.png)

## Model Evaluation

![ROC and PR Curves](figures/roc_precision_recall.png)

## Explainable Artificial Intelligence

![SHAP Feature Importance](figures/shap_feature_importance.png)

![SHAP Summary Plot](figures/shap_beeswarm.png)

## Customer Risk Segmentation

![Customer Risk Segments](figures/customer_risk_segments.png)

## Business Value

The project provides a reproducible framework for
identifying high-risk customers and supporting
customer retention decisions.

## Dataset

IBM Telco Customer Churn sample dataset.

Source:
https://github.com/IBM/telco-customer-churn-on-icp4d

## Reproduction

Open the notebook in Google Colab and run all cells
sequentially.

For a local environment, install the required packages:

```bash
pip install -r requirements.txt
```
