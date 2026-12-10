# House Rent Prediction: Project Guide

## What the project does

The project uses the supplied Indian house-rent listings to estimate monthly rent in INR. It studies property size, rooms, city/locality, furnishing, area type, and parsed floor information. This is a learning project, not a professional property valuation.

## Folder map

```text
MLW Project1/
|-- data/
|   |-- raw/House_Rent_Dataset.csv        Original source; do not edit
|   |-- interim/rent_clean.csv            Basic cleaned copy
|   `-- processed/
|       |-- rent_model_ready.csv          Feature-engineered data
|       |-- training_data.csv             80% training split
|       `-- holdout_test.csv              Sealed 20% final test split
|-- docs/PROJECT_GUIDE.md                 This explanation
|-- notebooks/
|   |-- 00_eda_and_cleaning.ipynb         Inspect and clean the original data
|   |-- 01_preprocessing_and_outliers.ipynb Engineer features and screen outliers
|   |-- 02_prepare_train_test.ipynb       Make the repeatable train/test split
|   |-- models/
|   |   |-- 01_median_baseline.ipynb
|   |   |-- 02_linear_regression.ipynb
|   |   |-- 03_random_forest.ipynb
|   |   |-- 04_gradient_boosting.ipynb
|   |   |-- 05_svr.ipynb
|   |   `-- 06_knn.ipynb
|   `-- 03_compare_and_evaluate.ipynb     Compare candidates and test the winner
`-- reports/
    |-- eda/                               Charts from data exploration
    |-- predictions/                       Cross-validation prediction CSVs
    |-- outlier_summary.csv                Outlier counts by city
    |-- model_metrics.csv                  Model comparison table
    |-- final_test_metrics.csv             Final holdout scores
    |-- best_model.json                    Selected model and selection rule
    `-- figures/                           Comparison and interpretation charts
```

All analysis and model code stays in Jupyter notebooks. No Python modules or saved model files are required. The fitted winner exists in the final notebook's memory only; rerun that notebook to recreate it.

## Run order

1. Run `00_eda_and_cleaning.ipynb` to inspect data quality and save `data/interim/rent_clean.csv`.
2. Run `01_preprocessing_and_outliers.ipynb` to parse `Floor`, report city-specific rent outliers, and save `data/processed/rent_model_ready.csv`.
3. Run `02_prepare_train_test.ipynb` to create the training and holdout CSVs. Do not edit the holdout while comparing candidates.
4. Run the model notebooks inside `notebooks/models/` one at a time. Each makes out-of-fold predictions on the same training rows and saves one CSV in `reports/predictions/`. The set includes linear regression, random forest, gradient boosting, support vector regression, and K-nearest neighbors.
5. Run `03_compare_and_evaluate.ipynb` to rank candidates by cross-validation RMSE, select one, and evaluate that winner on the untouched holdout.

## Why the steps are separate

- **Raw, interim, and processed data** show what was received, what was cleaned, and what the models use. The original source is preserved.
- **Separate model notebooks** let a beginner inspect and run one algorithm at a time.
- **Out-of-fold predictions** compare models without using the final holdout for winner selection.
- **The holdout** is used once, after selection, for a more honest estimate of performance on unseen listings.
- **The preprocessing pipeline** learns missing-value handling, scaling, and category encoding only from the training fold to avoid leakage.
- **City-specific IQR outlier screening** accounts for different rent scales between cities. An unusual rent can still be real; inspect counts and plots before changing the rule.

## Metrics

- **MAE**: average absolute error in INR. Lower is better.
- **MSE**: average squared error; large errors count extra. Lower is better.
- **RMSE**: square-root MSE, also in INR. Lower is the selection rule.
- **R-squared**: variance explained compared with predicting the mean. Higher is better; it may be negative.

The dataset originally has 4,746 rows, no missing values, and no exact duplicates. The city-based IQR screen flagged 430 listings; these are excluded from the model-ready CSV. Review this choice before presenting results, since the high-rent listings may be valid examples.
