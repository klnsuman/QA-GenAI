# A Fraud Model Shows 99% Accuracy. Your Manager Is Thrilled—Should You Be?

Not yet. Fraud is often rare, so a model that predicts “not fraud” for every transaction can achieve very high accuracy while catching no fraud at all. Accuracy alone hides the errors that matter.

## Ask what the number means

- What was the fraud prevalence in the evaluation data?
- Was the test set kept separate from training and model selection?
- Were customers, cards, or transactions split in a way that prevents leakage?
- Does the evaluation reflect the future deployment period, or is it a random split that leaks time patterns?
- What is the confusion matrix at the actual operating threshold?

## Metrics that matter

- **Precision:** Of the transactions flagged, how many were fraud? Low precision can create costly false alarms and customer friction.
- **Recall (sensitivity):** Of actual fraud cases, how many were caught? Low recall means fraud escapes.
- **PR-AUC:** Summarizes the precision-recall trade-off and is often more informative than ROC-AUC for rare positives. Compare it to the base fraud rate.
- **False-positive rate and workload:** How many legitimate transactions are blocked or sent for review, and can the team handle that volume?
- **Expected cost or utility:** Weigh fraud losses, review costs, chargebacks, and customer harm under a realistic threshold.

A threshold should reflect operational costs and risk tolerance, not be chosen simply to maximize accuracy. Report performance by time period, customer segment, transaction type, and other relevant slices while respecting privacy and fairness requirements.

## A responsible validation plan

1. Compare against a simple baseline, including an always-negative classifier.
2. Use a chronological holdout to test on later transactions and avoid using future information in features.
3. Check for label delay, duplicates, leakage, and changes in fraud patterns.
4. Choose thresholds using business costs and review capacity; report the resulting confusion matrix.
5. Evaluate calibration and stability, then run a monitored pilot with human review and a rollback plan.
6. Monitor precision, recall proxies, false-positive burden, drift, and realized losses after launch.

The right management question is not “Is accuracy 99%?” but “At the chosen operating point, how much fraud do we catch, how many legitimate customers do we disrupt, and does that trade-off remain acceptable over time?”

## Practice

Suppose only 1 in 1,000 transactions is fraudulent. A model predicts no fraud for all transactions. What is its accuracy, recall, and usefulness? What additional results would you request before approving deployment?
