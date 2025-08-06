# Model Card

## Model Description

**Input:** The model has 10 numerical features that describe a borrower's financial situation and demographic characteristics:
    - Age
    - Number of times past due (30-59 days, 60-89 days, 90+ days)
    - Debt ratio
    - Monthly income
    - Number of open credit lines
    - Number of real estate loans
    - Number of dependents
    - Revolving use of unsecured credit lines

**Output:** The model outputs a single binary classification:
    - '1' = The borrower is predicted to experience a serious delinquency within the next 2 years.
    - '0' = The borrower is predicted to not experience any serious delinquency.

**Model Architecture:** The final model selected is a **LightGBM Classifier**
The key hyperparameters include:

| Hyperparameter | Value |
|----------------|-------|
| Number of Estimators | 52 |
| Learning Rate | 0.064 |
| Maximum Depth | 10 |
| Number of Leaves | 33 |
| Minimum Child Samples | 22 |
| Subsample | 0.9283 |
| Feature Subsampling per Tree | 7437 |

## Performance

| Metric     | Value   | Interpretation |
|------------|---------|----------------|
| **Accuracy**  | 0.8815  | Overall, 88.15% of predictions were correct. However, this is **misleading** due to heavy class imbalance (P(0) = 93% & P(1) = 7%). This means that a classifier which always outputs 0 would have a 93% accuracy. Therefore, this metric isn't very meaningful here. |
| **Precision** | 0.2723  | Of all the people predicted to default, only 27.23% actually did. This means that there were quite a bit of false positives. |
| **Recall**    | 0.4211  | The model correctly identified 42.11% of all actual defaulters. Over half of defaulters were not identified.  |
| **F1-Score**  | 0.3307  | This score balances precision and recall. I used this as the score that I attempted to optimize |

## Limitations

1. The model is still catching 42% of defaulters, even with the high level of decorrelation. This means that it could still be used to help flag risky borrowers.
2. However, only 27% of people flagged were actually defaulters. This means that even if the model flags someone to default, there is still a 73% chance they will not. This may be acceptable to very conservative and risk averse lenders, but probably not to most others.
3. The model effectively performs much better than the random guesser, which means it was able to extract some meaningful information from the highly decorellated data.

## Trade-offs

1. **Severe Class Imbalance:** 93% of the data is of class 0, and only 7% of class 1. Training any model on such a skewed dataset would be very difficult. I attempted to mitigate this problem first by using oversampling to try to balance the dataset before training. Secondly, I didn't use the accuracy metric at all to measure the efficacy of any model, since it didn't make sense. Instead, I tried to make use of the F1-Score.
2. **Low Correlation:**  From the correlation analysis, it was very obvious that none of the features were correlated with the output at all. The highest correlations we had were Age (0.1) and NumberOfTimes90DaysLate (0.11) and even these were quite low. This seems to indicate that maybe none of these metrics can provide useful information to make a good prediction.
 
