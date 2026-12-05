# House Rent Prediction

A notebook-first machine-learning project for estimating monthly residential rent from property and location attributes. The supplied `data/raw/House_Rent_Dataset.csv` stays unchanged.

## Project map

```text
MLW Project1/
|-- data/
|   |-- raw/House_Rent_Dataset.csv       # Original input data; never overwritten
|   |-- interim/rent_clean.csv           # Output of notebook 00
|   `-- processed/
|       |-- rent_model_ready.csv         # Output of notebook 01
|       |-- training_data.csv            # Output of notebook 02
|       `-- holdout_test.csv             # Sealed test data from notebook 02
|-- docs/PROJECT_GUIDE.md                # Plain-language workflow guide
|-- notebooks/
|   |-- 00_eda_and_cleaning.ipynb        # Inspect and clean
|   |-- 01_preprocessing_and_outliers.ipynb # Engineer features and screen outliers
|   |-- 02_prepare_train_test.ipynb       # Create repeatable data split
|   |-- models/
|   |   |-- 01_median_baseline.ipynb
|   |   |-- 02_linear_regression.ipynb
|   |   |-- 03_random_forest.ipynb
|   |   `-- 04_gradient_boosting.ipynb
|   `-- 03_compare_and_evaluate.ipynb    # Compare, select, and evaluate
`-- reports/
    |-- eda/                              # EDA charts
    |-- predictions/                     # Out-of-fold prediction CSVs by model
    |-- figures/                          # Evaluation and interpretation charts
    |-- outlier_summary.csv               # Outlier counts by city
    |-- model_metrics.csv                 # Validation metrics
    |-- final_test_metrics.csv            # Final holdout metrics
    `-- best_model.json                  # Selection rule and model name
```

Generated folders/files are created when the relevant notebook runs.

## Run the project

Run these commands from this project folder using your existing Python installation:

```powershell
python -m pip install -r requirements.txt
jupyter notebook
```

Open and run notebooks in numeric order, from top to bottom. In VS Code, select the same Python environment as the notebook kernel.

## What each stage does

1. `00_eda_and_cleaning`: checks data quality, summarizes features, plots the rent distribution and city patterns, then saves a cleaned CSV. The source remains in `data/raw/` unchanged.
2. `01_preprocessing_and_outliers`: parses floor information and screens rent outliers within each city using the 1.5 x IQR fences, then saves model-ready data.
3. `02_prepare_train_test`: writes one repeatable 80/20 split. Model notebooks share the training CSV; the holdout is reserved for the final evaluation.
4. Run the model notebooks inside `notebooks/models/`. Each notebook:
   - loads the same processed training data;
   - handles missing values and encodes categorical features;
   - uses the same five shuffled cross-validation folds;
   - saves out-of-fold rent predictions in `reports/predictions/`.
5. `03_compare_and_evaluate`: compares MAE, MSE, RMSE, and R-squared, selects the lowest-RMSE model, retrains that model on the full training split, and evaluates it on the untouched holdout. It saves reports and plots, not a model file.

## Models used

| Notebook | Model | Brief explanation | When it is useful |
| `02_linear_regression.ipynb` | Linear regression | Learns a weighted, approximately linear relationship between the prepared property features and monthly rent. Numeric values are scaled and categorical values are one-hot encoded. | Gives a straightforward, interpretable starting model for detecting broad trends. |
| `03_random_forest.ipynb` | Random forest | Builds and averages many decision trees trained on random subsets of the data and features. | Captures nonlinear relationships and interactions without requiring an explicit feature formula. |
| `04_gradient_boosting.ipynb` | Gradient boosting | Builds shallow decision trees sequentially, where each new tree corrects errors made by the previous trees. | Often produces strong predictive performance on structured tabular data. |

All four model stages use the same five shuffled training folds, so differences in predictions are mainly due to the model rather than to a different split.

## Evaluation guide

- **MAE**: average absolute error in rent units (the dataset's monthly rent, in INR). Lower is better.
- **MSE**: average squared error; large misses receive much more weight. Lower is better.
- **RMSE**: square root of MSE, in rent units. Lower is better and this is the selection metric.
- **R-squared**: proportion of target variance explained relative to predicting the mean. Higher is better; it can be negative.

Cross-validation metrics are used to choose a candidate. The final test score is reported only for the selected model to avoid choosing a winner using the test set. The test score is the best estimate of performance on unseen data in this workflow.

## Reproducibility and interpretation

Random seeds are fixed in the split and estimators. Locality is retained as a categorical feature and rare categories are grouped by the encoder's minimum-frequency setting. `Posted On` is excluded because this snapshot covers only a short posting period and is not a stable property attribute. No model is serialized. Run the notebooks in order to recreate the selected model and results.
