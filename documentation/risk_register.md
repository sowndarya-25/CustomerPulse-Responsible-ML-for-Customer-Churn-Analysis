# CustomerPulse – Risk Register

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | Very small dataset (12 records) | Critical | Collect a larger, representative dataset before deployment. |
| R2 | Unknown data provenance and consent | High | Verify data ownership, collection methods and permitted usage. |
| R3 | Potential data leakage | High | Verify that all features are available before prediction time. |
| R4 | False-positive predictions | High | Use human review before retention interventions to avoid unnecessary discounts or contact. |
| R5 | False-negative predictions | Medium | Monitor recall and investigate missed churn cases. |
| R6 | Potential proxy bias in spending and plan type | Medium | Evaluate performance across relevant customer groups when appropriate data is available. |
| R7 | Model performance degradation | High | Monitor prediction quality and define retraining or rollback triggers. |
| R8 | Overreliance on model predictions | High | Train retention staff and maintain human accountability for decisions. |

## Monitoring Plan

- Monitor precision, recall and F1-score.
- Track false positives and false negatives.
- Monitor changes in customer data distributions.
- Review prediction outcomes periodically.
- Investigate unexpected performance changes.
- Evaluate performance across relevant customer groups when sufficient data is available.

## Abstention and Human Review

- Low-confidence predictions should be referred for additional review rather than automatic action.
- Missing or invalid input data should trigger abstention.
- Confidence thresholds must be defined and validated before deployment.
- Retention decisions must remain under human control.
- Model predictions must be treated as decision-support signals, not guaranteed outcomes.

## Rollback Conditions

Suspend model-assisted recommendations if:

1. Data leakage is discovered.
2. Input data becomes unreliable or invalid.
3. Performance falls below an approved validation threshold.
4. Significant unexplained fairness issues are detected.
5. Monitoring or human-review controls fail.

After suspension, return to a human-led retention process until the issue is investigated and resolved.

The existing rule-based baseline should only be used if it has been independently validated and approved. Its current performance on the 12-record educational dataset is insufficient evidence of real-world reliability.