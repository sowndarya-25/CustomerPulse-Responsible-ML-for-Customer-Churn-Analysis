# CustomerPulse – Responsible Data Card

## 1. Dataset Information

- Dataset name: Customer Churn Training Dataset
- Project: CustomerPulse
- Number of observations: 12
- Number of input features: 5
- Target variable: churned
- Problem type: Binary classification

## 2. Data Provenance

- Dataset source: RabTech Academy starter dataset.
- Collection method: Not provided.
- Original data owner: Not specified.
- Data collection date: Not provided.
- Consent information: Not provided.
- Permitted usage: Requires confirmation from the data provider.

## 3. Features and Target

| Feature | Description | Data type |
|---|---|---|
| tenure_months | Customer tenure | Numerical |
| support_tickets | Number of support tickets | Numerical |
| monthly_spend_inr | Monthly customer spending | Numerical |
| last_login_days | Days since last login | Numerical |
| plan_type | Subscription plan | Categorical |
| churned | Customer churn status | Binary target |

Customer ID is excluded from model inputs because it is an identifier.

## 4. Data Quality

- Total observations: 12
- Missing values: None detected.
- Duplicate rows: 0
- Constant features: None detected.
- Churned customers: 5
- Non-churned customers: 7

The dataset is extremely small and cannot establish reliable real-world model performance.

## 5. Sensitive Attributes and Fairness

No direct demographic sensitive attributes are present among the listed features.

However:
- Plan type may represent different customer segments.
- Monthly spending may act as a proxy for socioeconomic differences.
- Fairness across customer groups cannot be established using the current dataset.

## 6. Data Leakage Risks

Potential risks include:
- Using customer activity recorded after the prediction date.
- Using cancellation information as an input.
- Using financial information collected after churn.

The dataset does not provide sufficient timestamps to verify feature availability before prediction.

## 7. Intended Use

The proposed system is intended to support customer retention teams by identifying potentially at-risk customers.

Predictions should be reviewed by a human before any retention intervention.

## 8. Limitations and Unintended Use

The dataset must not be used to:
- Claim production-level prediction accuracy.
- Automatically issue discounts or penalties.
- Make irreversible customer decisions.
- Claim fairness across demographic groups without further evidence.

## 9. Responsible Deployment Requirements

Before real-world deployment:
- Obtain documented data provenance and consent information.
- Collect a larger, representative dataset.
- Verify prediction-time feature availability.
- Evaluate performance on independent data.
- Monitor fairness and model performance.
- Maintain human oversight and rollback procedures.