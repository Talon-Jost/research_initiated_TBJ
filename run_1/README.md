# Run 1 — Initial Analysis

**Status:** superseded by run_2

This was the first iteration of the Anscombe's Quartet analysis. It produced the same five plots and descriptive statistics table as run_2 but used a muted color palette (steelblue, darkorange, seagreen, firebrick) and had no per-bar value labels or background fill on plots.

The notebook was executed in-place and overwritten during run_2. The final colorful version is preserved in `../run_2/`.

## What was produced
- `anscombe_analysis.ipynb` — executed notebook
- `plot1_scatter_regression.png` — 2×2 scatter + regression
- `plot2_summary_stats.png` — summary stats bar chart
- `plot3_residuals.png` — residuals vs fitted
- `plot4_kde.png` — KDE density comparison
- `plot5_boxplots.png` — box plots

## Key differences from run_2
- Muted matplotlib default-ish colors
- No value annotations on bars (Plot 2)
- No background fill on scatter/residual panels
- No `plt.rcParams` global styling
