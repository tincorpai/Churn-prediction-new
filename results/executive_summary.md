
# Executive Summary

This project developed an explainable machine learning
framework for customer churn prediction using the IBM
Telco Customer Churn sample dataset.

## Dataset Overview

- Total customers: 7,043
- Overall churn rate: 26.54%
- Training observations: 5,634
- Testing observations: 1,409

## Model Development

Logistic Regression, Random Forest, and XGBoost were
evaluated using five-fold stratified cross-validation,
with a dummy classifier as the baseline.

The selected model was Random Forest.

## Final Test Performance

- Accuracy: 0.7743
- Precision: 0.5536
- Recall: 0.7727
- Specificity: 0.7749
- F1-score: 0.6451
- ROC-AUC: 0.8436
- Average precision: 0.6554
- Brier score: 0.1361
- Classification threshold: 0.3193

## Explainable AI Findings

The five most influential encoded features based on
mean absolute SHAP values were:

- categorical__Contract_Month-to-month
- numeric__tenure
- categorical__InternetService_Fiber optic
- categorical__OnlineSecurity_No
- categorical__Tenure_Group_0-12 Months

## Business Applications

The framework identified 287
high-risk and critical-risk customers in the held-out
test dataset.

Customer risk stratification can support targeted
retention campaigns, customer engagement strategies,
and prioritization of customer service interventions.

## Limitations

The dataset is a fictional telecommunications sample
and represents a cross-sectional customer snapshot.

The model has not been validated using future-period
customer data. SHAP values explain model predictions
rather than causal relationships.

The retention profitability analysis uses hypothetical
business assumptions and requires experimental validation.

## Conclusion

This project demonstrates how statistical analysis,
machine learning, explainable AI, and business
decision modeling can be integrated into an end-to-end
customer retention analytics framework.
