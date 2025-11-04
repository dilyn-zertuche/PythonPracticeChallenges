# 30-minute Python data analysis practice — "Penguins EDA sprint"

Goal
- Complete a focused exploratory data analysis (EDA) in 30 minutes using Python.
- Practice quick data inspection, cleaning decisions, summary statistics, and 2–3 clear visualizations that support short conclusions.

Dataset (quick to load)
- Use seaborn's built-in "penguins" dataset so there's no download friction:
  - Code to load: 
    - import seaborn as sns
    - df = sns.load_dataset("penguins")
- Original dataset repository (optional reference): https://github.com/allisonhorst/palmerpenguins

Allowed tools / libraries
- Python with: pandas, numpy, matplotlib, seaborn (optional: scikit-learn for a tiny model or imputation)
- Work in a Jupyter notebook or a single .py script that produces plots and prints results.

Tasks (do all; be concise)
1. Quick inspection (show in code):
   - Print dataset shape, head (first 5 rows), and missing-value counts per column.
2. Cleaning decision (brief, one or two lines of code + comment):
   - Either drop or impute missing values. State your reasoning in a short comment.
3. Summary statistics:
   - Compute and print group-level summary: mean and standard deviation of body_mass_g by species and by island.
4. Visualizations (create at least two):
   - Scatterplot of bill_length_mm vs bill_depth_mm colored by species (with marker alpha).
   - Boxplot or violin plot showing body_mass_g distribution by species (or island).
   - Optional: small correlation heatmap or histogram of body_mass_g.
   - Each plot must include axis labels and a concise title (one sentence).
5. Short answers (in markdown cell or printed):
   - Based on your stats/plots, answer these 3 questions in 2–3 sentences each:
     a) Which species is heaviest on average?
     b) Is there an apparent relationship between bill dimensions and body mass?
     c) Which island shows the most variability in body mass?
6. Deliverable:
   - A notebook (.ipynb) or script that runs end-to-end and saves the plots (or displays them inline).
   - A 150–250 word conclusion summarizing your findings and any caveats about missing data or sample size.

Constraints & scoring checklist (self-check)
- Total time: 30 minutes (use the time breakdown below)
- Output includes: dataset head + missing counts, cleaning step, group summary table, at least two plotted figures, and a short conclusions paragraph.
- Keep code concise and commented (no more than ~60–80 lines total).
- No machine-learning training required — this is an EDA sprint.

Time breakdown (suggested)
- 0–5 min: Load dataset, inspect head/shape/missing values.
- 5–15 min: Decide and apply simple cleaning; compute summary statistics.
- 15–25 min: Create visualizations and refine labels/titles.
- 25–30 min: Write the short conclusions and save notebook/plots.

Hints (no solutions)
- Use df.describe(), df.info(), df.isna().sum() for quick inspection.
- Grouping: df.groupby("species")["body_mass_g"].agg(["mean", "std", "count"])
- For plotting: seaborn functions (sns.scatterplot, sns.boxplot, sns.heatmap) are fast and readable.
- If you drop rows with missing values, show how many rows were removed.
- Keep plots readable: use figsize, set alpha for overlapping points, and add a legend for species.
- If time allows, try a very small linear fit (sns.regplot) to check a relationship — keep it optional.

Stretch goals (only if you finish early)
- Fit a tiny linear regression to predict body_mass_g from bill_length_mm and bill_depth_mm and report R^2 (scikit-learn).
- Compare median body mass across sexes (but note missing/unknown sex entries).

Good luck — aim for clarity and reproducibility rather than exhaustive exploration!