#  SACCO Loan Approval Prediction Using Machine Learning

##  Project Overview

This project develops a Machine Learning model capable of predicting whether a SACCO loan application will be approved based on an applicant's financial and credit-related information.

The goal is to demonstrate how data-driven decision-making can support SACCO loan officers in evaluating loan applications more consistently, efficiently, and objectively.

This project covers the complete Machine Learning workflow, from business understanding and exploratory data analysis to model development, evaluation, and business recommendations.

---

#  Business Problem

Loan approval decisions are among the most important activities in any SACCO or financial institution.

Traditionally, loan officers manually evaluate applications based on factors such as:

* Income
* Credit Score
* Existing Loans
* Debt Burden
* Loan Affordability

Manual review processes can be:

* Time-consuming
* Inconsistent
* Prone to human bias
* Difficult to scale

The objective of this project is to build a machine learning model that predicts loan approval outcomes using historical applicant data.

---

#  Dataset Description

Each row in the dataset represents a loan application.

The dataset contains financial and credit-related variables that influence loan approval decisions.

## Features Used

| Feature              | Description                         |
| -------------------- | ----------------------------------- |
| income               | Applicant's monthly income          |
| credit_score         | Credit score of applicant           |
| existing_loans       | Number of active loans              |
| loan_amount          | Requested loan amount               |
| interest_rate        | Interest rate of loan               |
| monthly_emi          | Monthly repayment amount            |
| dti_ratio            | Debt-to-Income ratio                |
| emi_to_income_ratio  | EMI as a percentage of income       |
| credit_utilization   | Percentage of credit currently used |
| loan_to_income_ratio | Loan amount relative to income      |

### Target Variable

| Variable | Description                                       |
| -------- | ------------------------------------------------- |
| approved | Loan approval status (0 = Rejected, 1 = Approved) |

---

#  Project Workflow

## 1. Data Loading

* Imported dataset using Pandas
* Examined dataset structure
* Reviewed feature data types

## 2. Data Quality Assessment

* Checked for missing values
* Verified dataset consistency
* Confirmed data readiness for analysis

## 3. Exploratory Data Analysis (EDA)

Performed analysis to understand:

* Loan approval distribution
* Income distribution
* Credit score distribution
* Loan amount distribution
* Relationships between features and approval status

Visualizations were created using:

* Matplotlib
* Seaborn

---

## 4. Feature Engineering

Categorical variables were transformed into numerical representations suitable for machine learning algorithms.

Techniques used:

* Label Encoding
* Feature Selection

---

## 5. Data Leakage Investigation

During initial model development, the model achieved:

* Accuracy: 100%
* Precision: 100%
* Recall: 100%

Although these results appeared excellent, further investigation revealed a feature named:

`approval_probability_seed`

Feature importance analysis showed that this variable contributed nearly 50% of the model's predictive power.

This raised concerns about potential target leakage.

### What is Data Leakage?

Data leakage occurs when a feature contains information that would not be available during real-world prediction, causing unrealistically high model performance.

To prevent misleading results:

* The leakage feature was removed.
* The model was retrained.
* Performance was re-evaluated.

This produced a more realistic and trustworthy model.

---

#  Machine Learning Model

## Algorithm Used

Random Forest Classifier

Reasons for selection:

* Handles non-linear relationships
* Resistant to overfitting
* Works well with structured tabular data
* Provides feature importance scores

---

#  Model Performance

## Final Results (After Removing Data Leakage)

| Metric    | Score  |
| --------- | ------ |
| Accuracy  | 93.81% |
| Precision | 78%    |
| Recall    | 48%    |
| F1-Score  | 59%    |

### Classification Report

| Class        | Precision | Recall | F1 Score |
| ------------ | --------- | ------ | -------- |
| Rejected (0) | 95%       | 99%    | 97%      |
| Approved (1) | 78%       | 48%    | 59%      |

---

#  Confusion Matrix Interpretation

| Outcome              | Count |
| -------------------- | ----- |
| Correctly Rejected   | 779   |
| Incorrectly Approved | 11    |
| Incorrectly Rejected | 43    |
| Correctly Approved   | 39    |

### Business Interpretation

The model is highly effective at identifying risky applications.

However, it tends to be conservative and may reject some applicants who could have been approved.

This behavior is often acceptable in lending environments where minimizing financial risk is a priority.

---

#  Feature Importance Analysis

The most influential factors affecting loan approval were:

| Rank | Feature                    | Importance |
| ---- | -------------------------- | ---------- |
| 1    | Debt-to-Income Ratio (DTI) | 30.93%     |
| 2    | Credit Utilization         | 13.61%     |
| 3    | Existing Loans             | 12.34%     |
| 4    | Credit Score               | 7.78%      |
| 5    | Interest Rate              | 6.57%      |
| 6    | Income                     | 6.50%      |
| 7    | EMI-to-Income Ratio        | 5.75%      |
| 8    | Loan-to-Income Ratio       | 4.01%      |
| 9    | Monthly EMI                | 2.86%      |
| 10   | Loan Amount                | 2.23%      |

### Key Insight

The analysis revealed that debt-related indicators are significantly more important than income alone when determining loan approval outcomes.

---

#  Business Recommendations

## 1. Prioritize Debt-to-Income Ratio

DTI emerged as the strongest predictor of approval decisions.

Recommendation:

* Introduce DTI risk thresholds.
* Flag high-DTI applicants for additional review.

---

## 2. Monitor Credit Utilization

High credit utilization may indicate financial stress.

Recommendation:

* Implement utilization-based risk scoring.
* Establish warning thresholds above 70%.

---

## 3. Assess Existing Loan Obligations

Applicants with multiple active loans present higher risk.

Recommendation:

* Limit excessive loan exposure.
* Conduct enhanced affordability assessments.

---

## 4. Focus on Affordability

Debt burden proved more important than income alone.

Recommendation:

* Incorporate affordability metrics into approval frameworks.
* Monitor repayment capacity before approval.

---

## 5. Use Machine Learning as a Decision Support Tool

Recommendation:

* Support loan officers with predictive analytics.
* Maintain human review for borderline applications.

---

#  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

#  Future Improvements

Potential enhancements include:

* Hyperparameter optimization
* Handling class imbalance using SMOTE
* XGBoost implementation
* LightGBM implementation
* Loan default prediction
* Real-time deployment using Streamlit
* Model monitoring and retraining pipelines

---

#  Key Skills Demonstrated

This project showcases:

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Machine Learning
* Random Forest Classification
* Model Evaluation
* Feature Importance Analysis
* Data Leakage Detection
* Business Intelligence
* Credit Risk Analytics

---

#  Conclusion

This project successfully developed a machine learning solution for predicting SACCO loan approval decisions.

After identifying and removing a data leakage feature, the model achieved a realistic accuracy of 93.81%, demonstrating strong predictive capability while maintaining real-world applicability.

The findings indicate that debt burden, credit utilization, and existing loan obligations are the most important factors influencing loan approval decisions.

The project highlights how machine learning can support SACCOs in improving risk management, reducing processing time, and making more consistent lending decisions.
