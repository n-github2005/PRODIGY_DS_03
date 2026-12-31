# Task-03: Decision Tree on Bank Marketing data

Predicts whether a client will subscribe to a term deposit.

## Run
    pip install -r requirements.txt
    jupyter notebook bank_decision_tree.ipynb

## Method
- bank-additional-full.csv, 12 duplicate rows removed
- `duration` dropped (known only after the call, so it leaks the answer)
- One-hot encoding, stratified 80/20 split, balanced class weights
- Depth, leaf size and criterion tuned by 5-fold grid search on F1

## Test results
| Metric | Score |
|---|---|
| Accuracy | 0.876 |
| Precision (yes) | 0.462 |
| Recall (yes) | 0.600 |
| F1 (yes) | 0.522 |
| ROC AUC | 0.798 |

Always predicting "no" scores 0.887 accuracy but finds no buyers, so judge the model on recall, F1 and ROC AUC.

The strongest predictor is `nr.employed`, an economic indicator, ahead of any demographic feature. The split is random, so results on a future campaign may be worse.

Dataset: https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%203
