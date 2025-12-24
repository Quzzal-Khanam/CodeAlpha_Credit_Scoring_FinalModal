You can view the full technical implementation, including data preprocessing, model training, and performance visualizations, directly through the interactive link below:
https://colab.research.google.com/drive/1VUcadViP2G1yAaE_LXJPZELI8a4gyDUf#scrollTo=XEd1ot6hySWV

# CodeAlpha_Credit_Scoring_FinalModal

## 1. Project Overview

This project predicts the creditworthiness of loan applicants using the Statlog (German Credit Data). By analyzing 20 financial and personal attributes, the model classifies customers into two categories:

* Good Risk (0): Likely to repay the loan.
* Bad Risk (1): Likely to default.

---

## 2. Technical Methodology

### Data Preprocessing & Engineering

* Target Encoding: Converted 1/2 risk labels into standard 0/1 binary format.
* Categorical Handling: Applied Label Encoding to transform text features like Housing and Purpose into numerical data.
* Custom Features: Created new ratios to capture deeper insights, such as Credit_per_Duration (monthly debt intensity) and Age_per_Credit (relationship between life stage and loan size).

### Class Imbalance (SMOTE)

To prevent bias toward the majority "Good Risk" class, I implemented SMOTE (Synthetic Minority Over-sampling Technique). This balances the training data, ensuring the model is highly sensitive to potential defaults.

### Modeling

* Algorithm: Random Forest Classifier.
* Configuration: 400 estimators, max depth of 12, and balanced class weights.

---

## 3. Model Performance Summary

The model demonstrates high reliability for financial decision-making:

* Overall Accuracy: 77.50%
* Top Predictor: Checking Account Status
* Secondary Predictors: Credit Amount and Age.

---

## 4. Key Findings

1. Status is King: Existing checking account status is the strongest indicator of repayment ability.
2. Debt Density: The Credit_per_Duration feature shows a high correlation with risk, proving repayment speed is as vital as the loan amount.
3. Stability: Age and Employment duration serve as secondary safety signals.
