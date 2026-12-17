# CustomerPulse – Responsible ML for Customer Churn Analysis

## Project Overview

CustomerPulse is a responsible machine learning problem-framing project focused on customer churn analysis.

The project investigates whether machine learning is justified for identifying customers who may leave a telecom service and explores the risks associated with churn prediction.

Rather than immediately training a complex model, the project establishes non-ML baselines and evaluates data quality, business costs, and responsible deployment requirements.

## Problem Statement

Customer churn affects customer retention and business revenue.

The proposed system aims to identify potentially at-risk customers before they leave, allowing retention teams to review predictions and consider appropriate interventions.

## Dataset Information

- Total records: 12
- Input features: 5
- Target: churned
- Churned customers: 5
- Non-churned customers: 7
- Missing values: 0
- Duplicate rows: 0

## Features

| Feature | Description |
|---|---|
| tenure_months | Customer tenure |
| support_tickets | Number of support tickets |
| monthly_spend_inr | Monthly spending |
| last_login_days | Days since last login |
| plan_type | Subscription plan |

## Baseline Approaches

### 1. Majority-Class Baseline

Predicts every customer as a non-churner.

### 2. Rule-Based Baseline

Flags customers when:

- Last login was more than 10 days ago, OR
- Support tickets are at least 3.

## Baseline Results

| Metric | Rule-Based | Majority-Class |
|---|---:|---:|
| Accuracy | 100% | 58.33% |
| Precision | 100% | 0% |
| Recall | 100% | 0% |
| F1-score | 100% | 0% |

These results describe performance on the 12 available observations only. They do not demonstrate generalization.

## Responsible AI Considerations

- Human review before retention interventions.
- Prevention of data leakage.
- Evaluation of false-positive and false-negative costs.
- Data provenance and consent verification.
- Potential proxy-bias assessment.
- Monitoring and rollback requirements.

## Project Findings

The rule-based baseline perfectly classified the available observations.

However, the dataset is too small to establish whether machine learning offers additional value over the rule-based approach.

Independent validation using a larger, representative, timestamped dataset is required.

## Project Structure

```text
CustomerPulse/
│
├── data/
│   └── customer-churn-training.csv
│
├── notebooks/
│   └── baseline_analysis.ipynb
│
├── documentation/
│   ├── problem_framing_memo.md
│   ├── responsible_data_card.md
│   └── risk_register.md
│
└── README.md
```

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Current Status

Completed:
- Dataset exploration
- Data quality assessment
- Feature and target separation
- Rule-based baseline
- Majority-class baseline
- Baseline evaluation
- Responsible ML documentation

Pending:
- Independent validation
- Larger representative dataset
- Evidence-based ML model justification

## Conclusion

CustomerPulse demonstrates that responsible ML begins with understanding the business problem, evaluating data quality, establishing simple baselines, and identifying potential risks.

A machine learning model should only be introduced when it demonstrates measurable value over simpler alternatives.