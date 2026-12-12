# Credit Card Fraud Detection

An end-to-end, reproducible fraud-detection project for highly imbalanced
transaction data. The notebook explores the supplied dataset, prevents
training/test leakage, compares three classification pipelines, selects
operating thresholds using validation data, and evaluates the final models on
an untouched, stratified test set.

## Dataset

This project uses the user-provided `creditcard.csv`, a copy of the
[Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
associated with European card transactions from September 2013. The dataset
contains anonymized PCA components (`V1`-`V28`), elapsed transaction time
(`Time`), transaction amount (`Amount`), and the binary target `Class` (`0` =
legitimate, `1` = fraud).

The original CSV is not included in version control. It is relatively large
and contains transaction data; obtain it from the dataset source and place it
at `data/creditcard.csv`. The notebook reads but does not modify that file.

## Project structure

```text
Level_2_Task_3_Fraud_Detection/
├── data/
│   └── creditcard.csv                 # local input; excluded by .gitignore
├── notebooks/
│   └── Fraud_Detection.ipynb
├── output/
│   ├── class_distribution.png
│   ├── transaction_amount_analysis.png
│   ├── transaction_time_analysis.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_random_forest.png
│   ├── roc_curve.png
│   ├── precision_recall_curve.png
│   ├── feature_importance.png
│   ├── model_comparison.png
│   └── model_comparison.csv
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies

Python, pandas, NumPy, scikit-learn, imbalanced-learn, Matplotlib, Seaborn,
Jupyter Notebook, and IPython.

## Setup and run

From this project directory, create and activate a virtual environment, then
install dependencies:

```bash
python -m venv .venv
```

macOS/Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Put the dataset at `data/creditcard.csv`, then start Jupyter:

```bash
python -m jupyter notebook
```

Open `notebooks/Fraud_Detection.ipynb` and run all cells from top to bottom.
Run it with the project root as the working directory; the notebook also
searches parent directories for `data/creditcard.csv`. Generated charts and
the comparison CSV are written to `output/`.

## Workflow

1. Validate the dataset dimensions, schema, target values, missing values,
   non-finite values, duplicates, class balance, and descriptive statistics.
2. Explore class distribution, transaction amounts, elapsed-time intervals,
   and numeric correlations. `Time` is elapsed seconds, not time of day.
3. Remove exact duplicate rows from an in-memory modeling copy only; the source
   CSV remains unchanged. The notebook reports duplicate counts and their
   class distribution.
4. Split the data with stratification into 80% training and 20% held-out test
   data (`random_state=42`), then split off validation data from the training
   partition. Only model-fit training data is used for preprocessing fits and
   SMOTE; validation and test data preserve their natural class distribution.
5. Compare Logistic Regression with training-only SMOTE, class-weighted
   Logistic Regression, and a class-weighted Random Forest. `Amount` is
   `log1p`-transformed and scaled; the remaining numeric predictors are
   standardized.
6. Choose decision thresholds on validation predictions against a target
   recall of at least 80% and false-positive rate of at most 1%, where
   feasible. Refit on the training partition and report final results on the
   untouched test set.
7. Save confusion matrices, ROC and precision-recall curves, feature
   importance, and model metrics to `output/`.

## Evaluation metrics

- **Precision:** among transactions flagged as fraud, the fraction that were
  fraud.
- **Recall:** among actual frauds, the fraction detected.
- **F1:** harmonic mean of precision and recall.
- **ROC-AUC:** ranking quality across false-positive-rate thresholds.
- **Average Precision (AP):** summary of precision-recall performance, useful
  when the positive class is rare.
- **Specificity:** fraction of legitimate transactions correctly left
  unflagged.

Accuracy is included for completeness but is not sufficient on its own for
this highly imbalanced problem. Test-set metrics depend on the validation-
selected decision threshold; threshold selection must not use test labels.

## Findings from the current run

The supplied file has **284,807 rows**, **31 numeric columns**, no missing
values, and 492 fraud transactions (**0.1727%**). It contains 1,081 exact
duplicate rows, including 19 fraud-class rows. After removing duplicates from
the modeling copy, there are 283,726 rows and 473 fraud cases. The CSV itself
is unchanged.

`Amount` is strongly right-skewed; applying `log1p` reduces the observed
skewness from 16.978 to 0.163. The dataset's PCA features are anonymized, so
individual `V` components cannot be assigned direct business interpretations.
In the current Random Forest fit, `V14`, `V12`, `V10`, `V4`, and `V17` are the
leading impurity-based feature importances. Importance and coefficient values
describe model associations, not causal effects.

| Model | Precision | Recall | F1 | ROC-AUC | AP | False positives | Missed frauds |
|---|---:|---:|---:|---:|---:|---:|---:|
| Random Forest (class-weighted) | 0.9200 | 0.7263 | 0.8118 | 0.9586 | 0.7994 | 6 | 26 |
| Logistic Regression (class-weighted) | 0.8675 | 0.7579 | 0.8090 | 0.9625 | 0.7213 | 11 | 23 |
| Logistic Regression (SMOTE) | 0.8765 | 0.7474 | 0.8068 | 0.9586 | 0.7179 | 10 | 24 |

The validation-selected Random Forest has the highest test precision and AP
among these models, and the fewest false positives. Its test recall is 72.6%,
below the 80% validation target: a validation target is not a guarantee of
test-set performance. The class-weighted Logistic Regression has the highest
test recall and ROC-AUC in this run. Which trade-off is preferable depends on
operational costs for missed fraud, false alerts, and investigation capacity.

## Limitations and next steps

- The dataset is historical and its PCA variables are anonymized; findings
  may not transfer to current transactions or explain specific customer
  behaviors.
- Exact duplicate removal is a modeling choice; repeated rows could represent
  repeated records or legitimate repeated events. The notebook quantifies
  their impact rather than altering the source.
- A single random split does not establish stability over time. Evaluate
  temporal validation, repeated splits, calibration, and threshold stability
  before deployment.
- The validation recall/FPR guardrails are illustrative and should be replaced
  with thresholds based on business costs, review capacity, and monitoring
  requirements.
- A production system would need drift monitoring, privacy controls, secure
  data handling, and human review for uncertain or high-impact decisions.

## Outputs

All required figures and `model_comparison.csv` are generated by the notebook.
The CSV records the validation-selected threshold and test metrics, including
the confusion-matrix counts, for each model.
