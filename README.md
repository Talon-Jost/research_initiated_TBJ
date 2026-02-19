# research_initiated_TBJ
Talon Jost lesson 12

---

# Anscombe's Quartet — Analysis

An exploratory analysis of [Anscombe's Quartet](https://en.wikipedia.org/wiki/Anscombe%27s_quartet), a classic dataset constructed by statistician Francis Anscombe in 1973 to demonstrate that summary statistics alone can be deeply misleading.

---

## Background

The quartet consists of four datasets (I, II, III, IV), each with 11 observations of two variables (x, y). All four datasets share nearly identical descriptive statistics:

| Statistic | Value (all datasets) |
|-----------|----------------------|
| x mean | 9.0 |
| x std | 3.317 |
| y mean | ~7.50 |
| y std | ~2.03 |
| Pearson r | ~0.816 |
| Regression line | y ≈ 3.00 + 0.50x |

Yet when plotted, the datasets look completely different — making this one of the most compelling arguments for always visualising your data.

---

## Repository Structure

```
.
├── anscombe_quartet.tsv         # Source data (4 datasets, tab-separated)
├── anscombe_analysis.ipynb      # Main analysis notebook (fully executed)
├── plot1_scatter_regression.png
├── plot2_summary_stats.png
├── plot3_residuals.png
├── plot4_kde.png
├── plot5_boxplots.png
├── plan.md                      # Planning notes
└── README.md
```

---

## Notebook Contents

### 1. Data Loading & Descriptive Statistics
Loads `anscombe_quartet.tsv`, computes per-dataset means, standard deviations, Pearson r, and OLS regression coefficients, and displays them in a summary table.

### 2. Plot 1 — Scatter Plots with Regression Lines
2×2 grid showing each dataset's raw (x, y) scatter with the shared regression line overlaid. This is the canonical Anscombe visualisation and the most important plot in the notebook.

- **Dataset I** — linear relationship with random noise; regression is appropriate
- **Dataset II** — clearly curved (quadratic) relationship; a linear model is a poor fit
- **Dataset III** — nearly perfect linear fit with one high-leverage outlier skewing the line
- **Dataset IV** — degenerate x distribution (all x = 8 except one outlier at x = 19) driving all apparent correlation

### 3. Plot 2 — Summary Statistics Comparison
Side-by-side bar chart of x mean, x std, y mean, y std, and Pearson r across all four datasets. Visually confirms how indistinguishable the statistics are, setting up the contrast with Plot 1.

### 4. Plot 3 — Residuals vs Fitted Values
Standard regression diagnostic plots (one per dataset). Reveals the non-random structure hidden by aggregate statistics:

- **Dataset I** — random scatter (good fit)
- **Dataset II** — U-shaped curve (missed nonlinearity)
- **Dataset III** — flat with one extreme outlier
- **Dataset IV** — single vertical cluster (no useful variance in x)

### 5. Plot 4 — Y Distribution Comparison (KDE)
Overlapping kernel density estimates of y for all four datasets on a single axis. Despite the same mean and std, the shapes of the distributions differ noticeably.

### 6. Plot 5 — Box Plots
Side-by-side box plots of x and y grouped by dataset. Compact summary view that highlights the outlier in Dataset III and the degenerate x distribution in Dataset IV.

---

## Requirements

```
pandas
numpy
matplotlib
scipy
```

Install with:

```bash
pip install pandas numpy matplotlib scipy
```

---

## Running the Notebook

```bash
jupyter notebook anscombe_analysis.ipynb
```

Or execute all cells non-interactively:

```bash
jupyter nbconvert --to notebook --execute --inplace anscombe_analysis.ipynb
```

---

## Key Takeaway

> "The data may not contain the information you want, or may not contain enough information, but visualisation is still the first step." — Anscombe (1973)

Summary statistics are necessary but not sufficient. Always plot your data.
