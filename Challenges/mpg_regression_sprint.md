# 30-minute Python data analysis practice — "MPG regression sprint (quick predictive EDA)"

Dataset (quick to load)
- Use seaborn's built-in "mpg" dataset (no download friction):
  - Code to load:
    - import seaborn as sns
    - df = sns.load_dataset("mpg")
- Dataset source (optional reference): https://github.com/mwaskom/seaborn-data/blob/master/mpg.csv

Goal
- In 30 minutes, perform a focused EDA, create a few derived features, build a simple regression to predict mpg, and run quick diagnostic checks. Emphasize reproducibility and concise interpretation.

Allowed tools / libraries
- Python with: pandas, numpy, matplotlib, seaborn, scikit-learn
- Work in a Jupyter notebook or a single .py script (plots inline or saved).

Tasks (complete all; be concise)
1. Quick inspection (0–5 min)
   - Print shape, df.head(), df.info(), and missing-value counts per column.
   - Note any non-numeric columns and obvious data issues.

2. Cleaning & small feature engineering (5–12 min)
   - Handle missing values (drop or impute) and show how many rows were removed/changed; state your one-line reasoning.
   - Create 2–3 new features (choose at least two), e.g.:
     - power_to_weight = horsepower / weight (handle zero/NaN safely)
     - log_weight = np.log(weight)
     - age = (max_model_year - model_year) or simply use model_year as numeric
   - Convert categorical features to usable form (origin, cylinders as category or dummies). Keep encoding simple (one-hot or ordinal when small).

3. Quick EDA / summary stats (12–18 min)
   - Print group summaries: mean mpg by cylinders and by origin (include counts).
   - Show correlation matrix (numeric features including new ones) and a small heatmap.
   - Plot a scatterplot of your best single predictor vs mpg with a regression line (e.g., sns.regplot).

4. Small predictive model (18–26 min)
   - Form a compact feature set (3–6 features including engineered ones and categorical encodings).
   - Split into train/test (e.g., 80/20, random_state=42).
   - Fit a simple linear model (LinearRegression) OR a regularized model (Ridge with a small alpha).
   - Evaluate on test: report RMSE and R^2. Also compute a naive baseline RMSE using the train mean predicted on test.
   - Optional if time: run a quick 5-fold cross-val on training set to check stability (scikit-learn cross_val_score).

5. Model diagnostics & interpretation (26–30 min)
   - Plot predicted vs actual mpg for test set and a residuals vs predicted plot (look for heteroscedasticity).
   - Print model coefficients (or feature importances) and briefly state which features most influence mpg.
   - Write 3 short answers (2–4 sentences each) addressing:
     a) Which engineered or raw features appear most predictive for mpg?
     b) Does the model meaningfully beat the naive baseline (report the numbers briefly)?
     c) Any glaring model limitations or data issues (heteroscedasticity, small groups, outliers)?

Deliverable
- A notebook (.ipynb) or script that runs end-to-end and either displays plots inline or saves them (png).
- A concise summary (150–250 words) with main findings, metrics (RMSE, R^2), and caveats about data quality or model assumptions.

Constraints & checklist (self-check)
- Total time: 30 minutes (suggested time blocks above).
- Provide: dataset head + missing counts, cleaning step, engineered features, group summary, correlation heatmap, at least two plots, a trained model with RMSE and R^2 on test, and a short conclusions paragraph.
- Keep code concise and commented (aim for ~60 lines of analysis code).
- Do not try to overfit; keep the pipeline simple and reproducible.

Hints (no solutions)
- Use df.isna().sum(), df.describe(), and df.info() for inspection.
- Example feature: df["power_to_weight"] = df["horsepower"] / df["weight"]
- Encoding: pandas.get_dummies(df["origin"], prefix="orig", drop_first=True)
- Pipeline idea: sklearn.pipeline.Pipeline([("scaler", StandardScaler()), ("model", Ridge(alpha=1.0))])
- Metrics: from sklearn.metrics import mean_squared_error, r2_score; RMSE = np.sqrt(mean_squared_error(y_test, y_pred))
- For residuals: residuals = y_test - y_pred; plot residuals vs y_pred (plt.scatter(y_pred, residuals, alpha=0.6))
- If dropping rows due to missing horsepower, print df.shape before/after.

Stretch goals (if you finish early)
- Try a tiny tree-based model (RandomForestRegressor) and compare test RMSE to linear model.
- Report coefficient signs and magnitudes; interpret one coefficient in real-world terms.

Good luck — this adds quick predictive work and diagnostics while still being feasible in 30 minutes.