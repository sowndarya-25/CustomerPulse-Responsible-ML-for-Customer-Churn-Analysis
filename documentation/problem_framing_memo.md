## Business Cost Assumption

For this project, we initially assume that false-positive churn predictions are more costly than false-negative predictions.

A false positive occurs when the model predicts that a customer will churn, but the customer actually stays. This may result in unnecessary retention offers, discounts, and customer-contact expenses.

Therefore, precision will be an important evaluation metric because it measures how many customers predicted to churn actually churned.

However, recall will also be monitored to understand how many actual churners the model successfully identifies.

This cost assumption is provisional and requires validation using real business cost information.

## Human-in-the-Loop Policy

CustomerPulse will use a human-in-the-loop approach rather than automatically sending discounts or retention offers based on model predictions.

When the model identifies a customer as potentially at risk of churning, the prediction will be sent to a human retention team member for review.

The team member will evaluate the available customer information and decide whether an intervention is appropriate.

The model's prediction will be treated as decision-support information, not as a guaranteed outcome.

This approach aims to reduce unnecessary retention expenses, prevent inappropriate automated actions, and maintain human accountability.

## Prediction Timing and Data Leakage

CustomerPulse is designed to identify customers who may churn before the churn event occurs.

The proposed prediction window is the next 30 days.

All input features must be collected before the prediction date. Information recorded after a customer has churned must not be used as a model input.

Potential data leakage risks include:
- Using customer activity recorded after the prediction date.
- Using cancellation information as an input feature.
- Using financial or behavioural information collected after the churn event.

The dataset does not currently provide sufficient timestamp information to verify whether all features were collected before churn. This limitation must be investigated before the model can be considered suitable for real-world use.

## Baseline Comparison

Two non-ML baselines were evaluated.

1. Majority-class baseline: Predicts every customer as a non-churner.
2. Rule-based baseline: Flags customers with more than 10 days since their last login or at least 3 support tickets.

### Results

| Metric | Rule-based | Majority-class |
|---|---:|---:|
| Accuracy | 100% | 58.33% |
| Precision | 100% | 0% |
| Recall | 100% | 0% |
| F1-score | 100% | 0% |

The rule-based baseline performed better on the available 12 observations.

### ML Justification

The current dataset is too small to establish whether machine learning provides additional value over the rule-based approach.

Although ML could potentially identify more complex customer behaviour patterns using larger datasets, its necessity has not yet been demonstrated.

Further evaluation using a larger, representative, timestamped dataset is required before recommending an ML model for real-world use.

The current baseline results must not be interpreted as evidence of generalization or deployment readiness.