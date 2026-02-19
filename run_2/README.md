# Run 2 — Colorful Iteration

**Status:** current / approved

Second iteration of the Anscombe's Quartet analysis. Upgraded from run_1 with a vibrant color palette and enhanced plot styling.

## Changes from run_1
- Vibrant color palette: `#E63946` (red), `#457B9D` (blue), `#2DC653` (green), `#F4A261` (orange)
- Global `plt.rcParams` styling (light grey axes background, grid lines)
- Colored tinted panel backgrounds (`#F0F4FF`) on scatter and residuals plots
- Per-bar value labels on the summary stats chart (Plot 2)
- KDE fill shading under each density curve (Plot 4)
- Colored flier markers on box plots (Plot 5)
- Dataset titles colored to match their scatter color

## Files
| File | Description |
|------|-------------|
| `anscombe_analysis.ipynb` | Fully executed notebook with embedded outputs |
| `plot1_scatter_regression.png` | 2×2 scatter plots with regression lines |
| `plot2_summary_stats.png` | Summary statistics bar chart (near-identical across datasets) |
| `plot3_residuals.png` | Residuals vs fitted — reveals hidden structure |
| `plot4_kde.png` | KDE density comparison of y distributions |
| `plot5_boxplots.png` | Box plots of x and y by dataset |
