# Data Analytics — Level 2, Task 1: House Price Prediction

An end-to-end house-price regression project built with pandas, NumPy, scikit-learn, matplotlib, seaborn, and Jupyter. It uses the supplied Ames Housing training dataset to predict `SalePrice`, compares Linear Regression with Ridge Regression, and saves reproducible evaluation outputs.

## Dataset

The project includes the user-provided `train.csv` and its accompanying `data_description.txt` from the Ames Housing / Kaggle House Prices: Advanced Regression Techniques dataset. The training file has 1,460 rows and 81 columns. `SalePrice` is the target. The original download was copied into `data/`; it was not edited.

The CSV uses `NA` in two different ways. In numeric columns such as `LotFrontage`, `MasVnrArea`, and `GarageYrBlt`, it marks a missing measurement. For categorical columns such as `Alley`, it can mean that the feature is absent. The notebook handles numeric `NA` markers as missing values and preserves categorical `NA` as a meaningful level, following the data description.

## Technologies

- Python
- pandas and NumPy
- scikit-learn
- matplotlib and seaborn
- Jupyter Notebook

## Project structure

```text
DataAnalytics-L2-Task1-HousePricePrediction/
├── data/
│   ├── data_description.txt
│   └── train.csv
├── notebooks/
│   └── House_Price_Prediction.ipynb
├── output/
│   ├── actual_vs_predicted.png
│   ├── coefficient_analysis.png
│   ├── correlation_heatmap.png
│   ├── model_comparison.csv
│   ├── model_comparison.png
│   ├── residual_plot.png
│   └── target_distribution.png
├── README.md
└── requirements.txt
```

## Installation and running

From the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook notebooks/House_Price_Prediction.ipynb
```

Alternatively, open `notebooks/House_Price_Prediction.ipynb` in VS Code, select the environment where `requirements.txt` is installed, and run all cells from top to bottom. The notebook locates `data/train.csv` relative to the project folder; it does not depend on a machine-specific download path.

## Workflow

1. Load and inspect the supplied data and feature description.
2. Report missing values, duplicates, descriptive statistics, target distribution, and numeric/categorical features.
3. Keep the target separate; exclude the row identifier `Id` and treat integer-coded `MSSubClass` as categorical.
4. Split the rows into 80% training and 20% test sets with `random_state=42`.
5. Fit median/mode imputers, numeric scaling, and one-hot encoding inside scikit-learn pipelines, using training data only.
6. Train Linear Regression and Ridge Regression on the same split.
7. Evaluate predictions, inspect residuals and coefficients, and save plots and model comparison results in `output/`.

No observations are deleted to handle missing values. One-hot encoding is configured to tolerate categories that appear only in the held-out test data; the notebook reports when that happens. Rare categorical contrasts are excluded from the coefficient ranking when either the encoded level or its reference level has fewer than 20 training examples, but those features remain in the model.

## Evaluation metrics

- **MSE**: average squared error, reported in squared dollars; larger errors receive greater weight.
- **RMSE**: square root of MSE, reported in dollars and on the target's scale.
- **R²**: comparison with predicting the test-set mean; it can be negative.

These are holdout metrics for this split, not a guarantee of accuracy on future sales. The model comparison is saved in `output/model_comparison.csv`.

## Findings from the supplied data

- `SalePrice` ranges from **$34,900** to **$755,000**; its median is **$163,000** and mean is **$180,921**. The higher mean is consistent with a right tail in the observed prices.
- There are **348 numeric missing values** across `LotFrontage` (259), `GarageYrBlt` (81), and `MasVnrArea` (8). There are **no duplicate rows**.
- The strongest positive numeric Pearson correlations with `SalePrice` are `OverallQual` (**0.791**), `GrLivArea` (**0.709**), `GarageCars` (**0.640**), `GarageArea` (**0.623**), and `TotalBsmtSF` (**0.614**). These are associations, not evidence of causation.
- On the reproducible 20% test split:

  | Model | MSE | RMSE | R² |
  | --- | ---: | ---: | ---: |
  | Linear Regression | $1,805,426,247.30 | $42,490.31 | 0.7646 |
  | Ridge Regression (`alpha=1.0`) | $945,199,354.30 | $30,744.09 | 0.8768 |

  Ridge has the lower RMSE on this test split. Its regularization strength was not tuned, and a single holdout does not establish that it will outperform on other samples.
- Residuals are not purely random around zero across the prediction range: binned mean residuals change sign, and residual spread varies between bins. This suggests price-range-specific bias and possible unequal error variance, which are visible in `output/residual_plot.png`.

## Limitations and next steps

This project uses historical sales from one market and one random holdout. Linear models may not capture nonlinear effects or interactions, and correlated predictors can make individual coefficients unstable. The coefficient ranking is therefore support-filtered and should be interpreted as model association rather than causation.

Potential improvements include cross-validation and hyperparameter tuning on training data, testing nonlinear models, validating on newer or geographically distinct sales, and monitoring model performance before any practical deployment. Predictions are decision-support estimates, not formal appraisals or guarantees.
