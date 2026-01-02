# Quick Data Science Practice — Predicting Restaurant Tips (1-hour challenge)

Estimated completion time: ~60 minutes

Overview
- Objective: In one hour, build a compact, reproducible modeling workflow that predicts tip amount (or tip percentage) using the small, real dataset available from seaborn (`tips`).
- Focus skills exercised: quick EDA, lightweight feature engineering, simple baseline and model comparison, cross-validation, metric reporting, and a short interpretability summary (feature importance / one local explanation).
- This is intentionally scoped for a short, practical exercise you can finish in ~1 hour using common Python packages.

Dataset
- Use seaborn's built-in dataset: `seaborn.load_dataset("tips")`.
- Core columns (available): total_bill, tip, sex, smoker, day, time, size
- Suggested target variables:
  - tip (absolute dollars) — regression
  - tip_pct = tip / total_bill — regression (watch for divide-by-zero)

Challenge (deliver in one notebook or single script)
- End-to-end: data loading → quick EDA → preprocessing/feature engineering → baseline → model(s) → evaluation → short interpretability write-up.
- Keep code compact and readable; use a single notebook section per step and include a short written conclusion.

Minimum required deliverables
1. A single notebook or script that runs end-to-end when seaborn is installed and internet access is not required.
2. A short report (markdown cell or README) with:
   - 1–2 sentence summary of approach
   - Key metrics vs baseline
   - Top 3 features and a brief interpretation of their effect on predictions
3. Output artifacts (display or saved files):
   - A small evaluation table with metrics (MAE, RMSE, R²) for baseline and final model.
   - A feature importance chart (bar chart) and one local explanation (e.g., text describing why a single prediction was higher/lower than expected).

Suggested approach (doable in an hour)
- Data load & quick checks (5–8 min): load the dataset, confirm shape and dtypes, check nulls.
- Quick EDA (8–10 min): distribution of target, relationship target vs total_bill, categorical group means (day/time).
- Preprocessing & features (10–12 min): a few simple engineered features, e.g. tip_pct, log-total_bill, categorical encodings (one-hot or ordinal), and interaction(s) if desired.
- Baseline (5 min): simple baseline such as predicting mean tip (or median) or predicting tip_pct times total_bill using mean tip_pct.
- Modeling (15–20 min): train one fast model (e.g., scikit-learn RandomForestRegressor or GradientBoostingRegressor) using a single train/validation split or simple KFold (CV).
- Evaluation & interpretability (8–10 min): compute MAE, RMSE, R²; show feature importances and a one-paragraph local explanation for one example prediction (why model predicted high or low tip).
- Short conclusion (5 min): concise summary and next steps.

Required evaluation metrics (report all)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² (coefficient of determination)
- For tip_pct target: also report median absolute error or explain MAPE caveats if used

Success criteria (practical, for this short task)
- The chosen model yields lower MAE than the baseline mean predictor on the validation split.
- Feature importance identifies intuitive predictors (e.g., total_bill, size, time/day).
- A one-paragraph local explanation for a chosen high-tip or low-tip example that uses model outputs and feature values.

Constraints and rules
- Use only commonly available Python packages: pandas, numpy, scikit-learn, seaborn/matplotlib for plots. Optional: shap for explanation if you have time.
- Keep the notebook compact — aim for clarity and reproducibility rather than exhaustive tuning.
- Do not leak future information into training features (for example, avoid using post-transaction data).

Suggested tests to include in the notebook (functional checks)
- Data loader: returns a pandas DataFrame with columns at least ["total_bill","tip","sex","smoker","day","time","size"].
- Preprocessing pipeline: returns X (features) and y (target) with no unexpected NaNs.
- Baseline check: compute baseline predictions and corresponding MAE.
- Model output: predictions shape matches y and an evaluation table is produced.
- Interpretability artifact: a feature importance object / plot is produced; one local explanation is present in Markdown.

Optional stretch items (if you finish early)
- Try predicting tip percentage (tip / total_bill) and compare model stability.
- Create a small bootstrap estimate of prediction uncertainty (resampling residuals).
- Include a short grid-search for two hyperparameters (max_depth, n_estimators) using time budget ≤ 10 minutes.

Suggested notebook structure
- 01_quick_tips_predictor.ipynb
  - 00: Objectives & dependencies
  - 01: Load data & quick checks
  - 02: EDA (plots + one-sentence takeaways)
  - 03: Preprocessing & feature engineering
  - 04: Baseline & modelling
  - 05: Evaluation table + feature importance
  - 06: Short interpretation & conclusion

Helpful notes (high-level — no step-by-step solutions)
- The dataset is small — prefer simpler, fast models and keep CV/lightweight to fit the time budget.
- Feature engineering here is simple but effective: transformations of total_bill and using size/time/day as informative categorical features typically explain a lot of variation in tip.
- Explainability: global importances are quick to compute; a single local explanation (e.g., feature values for one prediction and how they align with importances) illustrates interpretability without extra libraries.
- If you use shap, compute a small explanation for one observation only (compute time can grow).

Recommended imports (just for planning — not a solution)
- pandas, numpy, seaborn, matplotlib, sklearn (model, metrics, train_test_split), optional shap

Notes on reproducibility
- Set a random seed for splits and models.
- Keep any heavy computations minimal — the goal is clarity and execution within an hour.

Have fun — this challenge is intended to be a focused, practical drill combining the core skills a data scientist uses daily while remaining small enough to finish quickly. If you’d like, I can:
- produce a blank notebook skeleton for this challenge (no solution),
- add unit-test scaffolding for the suggested checks,
- or generate a slightly larger variant using the `penguins` dataset for a classification-style short task.