# econ5200-lab19-random-forests
# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

I compared different machine learning models for housing value prediction and used feature importance and SHAP values to understand their predictions.

## Methodology

- Identified and corrected an error in model evaluation by evaluating all models on the test set.
- Compared the performance of a single decision tree, Ridge regression, and random forest using R².
- Compared MDI and permutation importance to understand feature importance.
- Tuned the random forest using cross-validation and compared its performance with XGBoost.
- Used SHAP values to understand feature contributions to XGBoost's predictions.
- Used AI to generate a reusable SHAP summary function and checked its results against my own calculations.

## Key Findings

The original random forest R² was 0.9735 because it was evaluated on the training set. After correcting the error, its test R² was 0.8046, compared with 0.6228 for the single decision tree and 0.5759 for Ridge.

The tuned random forest achieved a test R² of 0.8094, while XGBoost performed best with a test R² of 0.8339.

The feature importance rankings showed that importance depends on the model and the measurement method. Latitude had the highest SHAP importance in XGBoost. However, feature importance does not establish causal effects and cannot directly support policy recommendations.

The AI-generated SHAP summary function passed all checks in the first round. All 16 numbers matched in each of the three runs, and the feature order was correct in all three runs.
