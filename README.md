DSA 2050A — Week 9: Model selection and defensible evaluation

NAME: SHAWN KAMUYU ID NO:675405
  |
# Study objective
A fictional Kenyan internet provider wants to flag customers who may cancel, so that staff can follow up. Models are compared and chosen on development data only. If test scores influence the choice, the test set stops being an unbiased estimate of performance on unseen customers.

# Data statement
Synthetic fictional customer data created for teaching. No real customer records.

# Prediction-time features and excluded fields
- Target: `churn` (1 = left; 0 = stayed).
- Excluded: `customer_id` (identifier), `cancellation_confirmed` (post-outcome leakage).
- Allowed features: `tenure_months`, `monthly_charges_kes`, `support_tickets_90d`, `service_calls_90d`, `plan_type`, `region`, `autopay`, `customer_segment`. We assume each is recorded before the churn outcome window.
- Unit of analysis: one customer.
- `cancellation_confirmed` is only known after cancellation and matches `churn` exactly in the development data.

# Experiments and model selection
- Primary metric chosen before comparison: **F1**.
- CV: **5-fold stratified, shuffle=True, seed=42**.
- Selection rule: highest mean CV F1; logistic regression is preferred if within 0.005.

| Best per family | Mean F1 | SD | Folds 1–5 F1 | Precision | Recall |
|---|---|---|---|---|---|
| Logistic regression, C=1 | 0.470 | 0.053 | 0.391, 0.534, 0.472, 0.434, 0.519 | 0.624 | 0.378 |
| Decision tree, depth 3 | 0.398 | 0.049 | 0.392, 0.457, 0.316, 0.437, 0.391 | 0.566 | 0.318 |
| Dummy (majority class) | 0.000 | – | – | – | 0.000 |

All settings tried are in `reports/experiment_log.csv`.
- **Chosen model:** Logistic regression
- **Tuned hyperparameters:** C=1
- **Mean/SD CV F1:** 0.470 / 0.053
- **Why this choice:** We select logistic regression (C=1). Using the same five stratified folds, its mean F1 was 0.470 (SD 0.053), compared with 0.398 (SD 0.049) for the best decision tree (depth 3) and 0.000 for the dummy baseline. The 0.072 gain is well above our 0.005 tie margin, with similar variation. The model is also simple to explain. Its main weakness is missed churners: out of fold it produced 566 false negatives against 344 true positives (recall 0.378), and 205 false positives. Performance is very uneven: recall was 0.782 for new customers (261 churners among 452) but only 0.216 for established customers (649 churners among 2,268). It could support human-reviewed retention outreach, but it should not be relied on to find established customers at risk.

Would a 0.005 gain be convincing if the other model varied more across folds? No. It is small next to fold-to-fold differences of about 0.05, so we would keep the steadier, simpler model.

# Error and subgroup analysis
Out-of-fold results: 1,605 true negatives, 205 false positives, 566 false negatives, 344 true positives.

![Confusion matrix](reports/confusion_matrix.png)

| Segment | Customers | Churners | Recall | Precision | False negatives |
|---|---|---|---|---|---|
| New | 452 | 261 | 0.782 | 0.652 | 57 |
| Established | 2,268 | 649 | 0.216 | 0.593 | 509 |

A false negative is a churner who gets no follow-up. A false positive is outreach to someone who would have stayed. Most misses are established customers, so the business should not treat an unflagged established customer as safe. The default 0.5 threshold was used.

# Permutation importance
Mean F1 drop on a 25% development hold-out (20 shuffles): `tenure_months` 0.120 (SD 0.025), then `plan_type` 0.037 (SD 0.017). Second place is uncertain, because `service_calls_90d` (0.032) and `monthly_charges_kes` (0.031) are close.

![Permutation importance](reports/permutation_importance.png)

This shows what the model relies on, not what causes churn: changing a customer's plan would not necessarily change their risk. Correlated features can share importance, which may be why `customer_segment` shows none (-0.011) alongside tenure.

# Final test (run once only)
- F1: [Fill] ; precision: [Fill] ; recall: [Fill]
- CV F1 was 0.470 (SD 0.053). Test comparison: [Write after the single test run]

# Limitations and ethics
- The data are synthetic, so results say nothing about real customers.
- Low recall, especially for established customers.
- There are no dates, so we cannot check change over time. Causes such as competitor offers or outages are not recorded.
- Hyperparameters were chosen on the same folds used for error analysis, so those figures may be slightly optimistic.
- Before real use: human review of flagged customers, monitoring of recall by segment, and periodic revalidation.

# Reflection
1. Why share folds? Each model faces the same train and validation splits, so differences are not caused by a luckier split.
2. What does F1 measure? The harmonic mean of precision and recall for churners. It ignores true negatives.
3. Where do errors concentrate? In false negatives among established customers (509 of 566).
4. Highest-reliance feature? `tenure_months`.
5. Why not tune on the final test? Choices would adapt to that data and the score would no longer be unbiased.

# Evidence checklist
-  Executed notebook with explanations
- `reports/experiment_log.csv`
- `reports/subgroup_metrics.csv`
- `reports/permutation_importance.csv`
- `reports/frozen_selection.json` created before test
- `reports/final_metrics.json` generated once
-  Two generated PNG charts
-  Meaningful commits or co-authorship evidence 





