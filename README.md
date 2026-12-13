# Task 2: Exploratory Data Analysis (EDA)

Exploring the Titanic dataset with statistics and visualizations.

## What is covered
1. Summary statistics (mean, median, std, skew).
2. Histograms and boxplots of numeric features.
3. Correlation matrix and pairplot.
4. Survival patterns by sex, class, port, age group and family size.
5. Anomalies and feature-level inferences.

## Key findings
- Women survived far more often than men (about 74% vs 19%).
- Survival falls with class: about 63% (1st), 47% (2nd), 24% (3rd).
- `Fare` is strongly right-skewed; `Cabin` is mostly missing.

## Files
- `Task2_EDA.ipynb`: code, outputs and inferences
- `Titanic-Dataset.csv`: data

## Run
`pip install pandas matplotlib seaborn plotly jupyter`, then open the notebook and run all cells.
The Plotly charts are interactive in Jupyter or VS Code but do not show in GitHub's notebook preview.
