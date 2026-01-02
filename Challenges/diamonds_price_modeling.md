# 1‑hour Python data analysis & modeling practice — "Diamonds price modeling sprint"

Goal
- In 60 minutes, perform a careful EDA, do thoughtful feature engineering, compare simple models (linear vs tree), evaluate with cross-validation and a held-out test set, inspect residuals and feature importances, and write a concise, evidence‑based conclusion.

Dataset (quick to load)
- Use seaborn's built-in "diamonds" dataset so there's no download friction:
  - Code to load:
    - import seaborn as sns
    - df = sns.load_dataset("diamonds")
- Original dataset reference (optional): https://ggplot2.tidyverse.org/reference/diamonds.html

Allowed tools / libraries
- Python with: pandas, numpy, matplotlib, seaborn, scikit-learn
- Optional: xgboost or lightgbm if already installed (keep small n_estimators to save time)
- Work in a Jupyter notebook or a single .py script (plots inline or saved).

Overall plan & timing (suggested)
- 0–10 min: Load data, inspect, and clean obvious issues.
- 10–25 min: Feature engineering and grouped summaries (derive and validate 3–5 features).
- 25–40 min: Exploratory visualizations and correlation checks; pick candidate predictors.
- 40–55 min: Build models (LinearRegression + Ridge and RandomForest), cross-validate, evaluate on test set.
- 55–60 min: Diagnostics, short written conclusions, and save notebook/plots.

Tasks (complete all; be concise but thorough)

1) Quick inspection (0–10 min)
- Print shape, df.head(), df.info(), df.describe(), and missing-value counts per column.
- Note data types and any obvious anomalies (e.g., zero or extreme values).

2) Cleaning & feature engineering (10–25 min)
- If there are missing values, handle them (drop or impute) and state your one-line reasoning.
- Create at least three engineered features. Examples:
  - price_per_carat = price / carat
  - volume_est = x * y * z (replace zeros or implausible dims with NaN before computing)
  - clarity_rank = ordered integer mapping of clarity (preserve order)
  - cut_rank = ordered integer mapping (e.g., Ideal > Premium > Very Good > Good > Fair)
  - log_price = np.log(price) or log_carat
- Encode categorical variables concisely (ordinal maps for cut/clarity/color where order exists; get_dummies for remaining small categories if needed).
- Print df.shape before/after cleaning, and show a sample of new features.

3) Focused EDA & feature selection (25–40 min)
- Group summaries: show mean price and mean price_per_carat by cut, color, and clarity (include counts).
- Correlation: compute numeric correlation matrix (include engineered features) and plot a heatmap. Note strongly correlated predictors (collinearity).
- Create at least three visualizations (each with labels and a one-line title). Examples:
  - Scatter: carat vs price with alpha and a log scale option.
  - Boxplot/violin: price_per_carat by cut (or clarity).
  - Scatter: volume_est vs price colored by clarity or cut.
- Based on EDA, pick a compact feature set of 4–8 features to feed models (document reasoning in one line).

4) Modeling & evaluation (40–55 min)
- Split into train/test (e.g., 80/20, random_state=42). Optionally set aside stratification by binned carat if you want more stable splits.
- Implement two baseline models:
  - Linear model: Pipeline([("scaler", StandardScaler()), ("model", Ridge(alpha=1.0))])
  - Tree model: RandomForestRegressor(n_estimators=100, max_depth=10, random_state=42) — keep parameters conservative for speed.
- Use cross_val_score (5-fold) on training set for each model to get CV RMSE and R^2 (report mean ± std).
- Fit final versions on training set and evaluate on test set: report RMSE, MAE, and R^2. Also compute a simple naive baseline: predict train mean on test and report baseline RMSE.
- Compare models and state which performed better on test metrics.

5) Diagnostics & interpretation (55–60 min)
- Plot predicted vs actual price (or log_price) on test set and a residuals vs predicted plot. Look for heteroscedasticity or systematic bias.
- For linear model, print coefficients (map names) and interpret one or two meaningful coefficients. For random forest, show top 8 feature importances and plot them.
- Write three short answers (1–3 sentences each):
  a) Which features most influence price and why (based on coefficients/importances)?
  b) Does the chosen model reliably beat the naive baseline (report numbers)?
  c) What are the main limitations (data issues, heteroscedasticity, non-linearities, feature leakage, edge cases)?

Deliverable
- A notebook (.ipynb) or script that runs end-to-end and either displays plots inline or saves them (png).
- A concise conclusions section (200–350 words) summarizing findings, final metrics (test RMSE/MAE/R^2), and caveats (e.g., price heteroscedasticity across carat sizes, data truncation, or measurement error in dims).

Constraints & self-checklist
- Total time: 60 minutes (follow suggested timing).
- Required outputs: dataset head + missing counts, cleaning & engineered features, group summaries and heatmap, at least three clear plots, two trained models with CV metrics and test metrics, diagnostics plots, and a short conclusions paragraph.
- Keep code readable and commented (aim for ~120 lines max across cells).
- Do not perform a long hyperparameter search; keep choices simple and document reasoning.

Hints (no solutions)
- Quick inspection helpers: df.isna().sum(), df.describe()
- Volume caveat: some diamonds have zero for x, y, or z; treat these as NaNs before volume = x * y * z.
- Ordinal mapping example: cut_map = {"Fair":1, "Good":2, "Very Good":3, "Premium":4, "Ideal":5}
- Metrics: from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score; RMSE = np.sqrt(mean_squared_error(y_test, y_pred))
- CV with negative MSE: use cross_val_score(estimator, X_train, y_train, scoring="neg_mean_squared_error", cv=5) and take sqrt of -scores.
- Keep tree model parameters conservative (n_estimators=100, max_depth=10) to balance speed and performance.

Stretch goals (if you finish early)
- Run a small randomized search or GridSearchCV for a couple of hyperparameters (Ridge alpha or RandomForest max_depth) but limit total candidates so it completes quickly.
- Fit models on log_price instead of price and back-transform predictions; compare RMSE in original price units.
- Create a partial dependence plot for the top numeric predictor (e.g., carat) to show marginal effect.

Good luck — this one-hour sprint gives you time to dig deeper into modeling choices, diagnostics, and interpretation while staying focused and reproducible.