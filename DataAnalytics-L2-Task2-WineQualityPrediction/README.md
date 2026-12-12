# Data Analytics - Level 2, Task 2: Wine Quality Prediction

This project predicts whether a Portuguese red wine is good or not good from its physicochemical measurements using a leakage-safe scikit-learn workflow.

## Dataset

The project uses the supplied UCI Wine Quality red-wine dataset:

- `data/winequality-red.csv`
- `data/winequality.names`

The original CSV has 1,599 rows and 12 columns: 11 numeric input measurements and `quality`, a sensory score from 3 to 8. It has no missing values and contains 240 exact duplicate rows. Duplicate rows are removed before splitting to reduce leakage and repeated observations.

Dataset citation:

P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis. Modeling wine preferences by data mining from physicochemical properties. Decision Support Systems, 47(4):547-553, 2009.

## Project Structure

```text
DataAnalytics-L2-Task2-WineQualityPrediction/
├── data/
│   ├── winequality-red.csv
│   └── winequality.names
├── notebooks/
│   └── Wine_Quality_Prediction.ipynb
├── output/
│   ├── quality_distribution.png
│   ├── correlation_heatmap.png
│   ├── model_comparison.csv
│   ├── model_comparison.png
│   ├── logistic_regression_confusion_matrix.png
│   ├── random_forest_confusion_matrix.png
│   ├── roc_curves.png
│   └── feature_importance.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies

- Python
- pandas and NumPy
- scikit-learn
- matplotlib and seaborn
- Jupyter Notebook

## Target

The binary target is defined explicitly:

- `1 / Good`: quality is 7 or 8
- `0 / Not Good`: quality is below 7

This threshold is a modeling choice, not an intrinsic category in the original dataset.

## Installation and Run

From this project directory:

```bash
python3 -m pip install -r requirements.txt
python3 -m jupyter notebook notebooks/Wine_Quality_Prediction.ipynb
```

You can also open the notebook in VS Code and run all cells.

## Workflow

1. Load the semicolon-separated CSV with a project-relative path.
2. Inspect missing values, duplicate records, quality balance, distributions, and correlations.
3. Remove exact duplicate rows before modeling.
4. Convert `quality >= 7` into the binary target.
5. Split data 80/20 with stratification and `random_state=42`.
6. Fit median imputation and StandardScaler inside pipelines using training data only.
7. Train Logistic Regression and Random Forest on the same split.
8. Compare accuracy, precision, recall, F1, and ROC-AUC.
9. Plot confusion matrices, ROC curves, and Random Forest feature importance.

## Evaluation

- **Accuracy**: proportion of all test predictions that are correct.
- **Precision**: among wines predicted good, the proportion actually good.
- **Recall**: among real good wines, the proportion found by the model.
- **F1**: balance of precision and recall.
- **ROC-AUC**: ability to rank good wines above not-good wines across thresholds.

The class imbalance makes precision, recall, F1, and ROC-AUC more informative than accuracy alone.

## Reproducibility

The notebook uses `random_state=42`, a fixed train/test split, and test-set-only final evaluation. Random Forest uses 300 trees and balanced class weights; Logistic Regression uses a maximum of 1,000 iterations. Hyperparameters are reasonable defaults and were not tuned on the test set.

## Limitations and Next Steps

The dataset is observational and the quality labels reflect expert sensory judgments. Individual coefficients and feature importances are associations, not causal effects. The model does not include grape type, brand, market price, or other factors absent from the public dataset.

Further work could include stratified cross-validation, threshold tuning, class-weight and hyperparameter searches, calibration analysis, and a numeric regression comparison for predicting the quality score itself.
