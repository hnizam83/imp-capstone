# Capstone Project - Give Me Some Credit


## SUMMARY
This project attempts to predict whether a borrower will default on a load using objective historical financial and demographic data.
By analyzing features such as age, monthly income, past delinquencies and credit use the model helps identify risky borrowers. The aim is to assist lenders and financial institutions in making better decisions on loan applications. The model was trained on real data that was completely anonymized and used optimized machine learning.

## DATA
The dataset is from the Kaggle competition "Give Me Some Credit": https://www.kaggle.com/c/GiveMeSomeCredit

It contains 150,000 training samples, 10 numeric features, 1 binary output. The output is '1' if the borrower has experienced a serious repayment delinquency in the past 2 years and '0' otherwise.

Because of the nature of the problem, the dataset is heavily class imbalanced. 93% of records are '0'. For that reason, I used SMOTE oversampling on the training set before doing any training.

## MODEL
After experiment with several classifiers, the **LightGBM** performed the best.

**LightGBM** is a gradient boosting model optimized for speed and performance. It handles large datasets and class imbalance well, and it often outperforms traditional models in structured data tasks. It also supports parallel computation, making it ideal for fast experimentation and high accuracy.

## HYPERPARAMETER OPTIMSATION
Due to the heavy class imbalance, the accuracy metric doesn't make much sense, since a simple classifier that always output '0' will have a 93% accuracy. Instead, I relied on the F1-Score metric, which balances between precision and accuracy.

I initially performed a grid search to get the ten best sets of hyperparameters from over 2000 possible combinations.

Subsequently, I fed those ten sets as initial data for a Bayesian Optimizer in order to get an even better optimal set of hyperparameters.

Below are the optimal hyperparameters I found:

| Hyperparameter | Value |
|----------------|-------|
| Number of Estimators | 52 |
| Learning Rate | 0.064 |
| Maximum Depth | 10 |
| Number of Leaves | 33 |
| Minimum Child Samples | 22 |
| Subsample | 0.9283 |
| Feature Subsampling per Tree | 7437 |

## RESULTS
Below is the summary of the performance of the optimal model against the test set:

| Metric     | Value   | Interpretation |
|------------|---------|----------------|
| **Accuracy**  | 0.8815  | Overall, 88.15% of predictions were correct. However, this is **misleading** due to heavy class imbalance (P(0) = 93% & P(1) = 7%). This means that a classifier which always outputs 0 would have a 93% accuracy. Therefore, this metric isn't very meaningful here. |
| **Precision** | 0.2723  | Of all the people predicted to default, only 27.23% actually did. This means that there were quite a bit of false positives. |
| **Recall**    | 0.4211  | The model correctly identified 42.11% of all actual defaulters. Over half of defaulters were not identified.  |
| **F1-Score**  | 0.3307  | This score balances precision and recall. I used this as the score that I attempted to optimize |

