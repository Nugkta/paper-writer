# Benchmark Paper Figures

Patterns specific to benchmark / evaluation papers. These have their own conventions because the goal is comparison across many methods.

<!-- TODO: 主人按 BGC-Bench 实际需求填 -->

## Critical Difference (CD) Diagram

When ranking N methods across M tasks, a CD diagram shows:
- Mean rank of each method
- Whether differences in rank are statistically significant (Nemenyi test, typically)

Use when:
- N methods ≥ 4
- M tasks ≥ 5
- You want to argue rank stability or rank superiority

Tools: `scikit-posthocs`, `Orange3`, custom Matplotlib

## Per-Task Performance Heatmap

Rows: methods. Columns: tasks. Cell: metric value, color-coded.

Use when:
- Methods × tasks matrix is dense and you want to show patterns
- You want to highlight which methods win where (use diverging colormap centered on baseline)

Caveat: Hides distribution within each cell. Pair with appendix box plots.

## Win/Tie/Loss Counts

Bar chart per method showing how many tasks it wins / ties / loses against a reference.

Use when:
- You have a clear "reference" method (e.g., random baseline, or strongest prior)
- You want a single-glance summary of dominance

## Stratified Performance

Performance × stratum (e.g., performance × sequence length, × dataset size, × class imbalance).

Use when:
- You want to argue a method works specifically in some regime
- You suspect aggregate metrics hide important variation

## Cost vs. Performance Pareto

Performance on y-axis, cost (params, FLOPs, training time) on x-axis. Each method = one point.

Use when:
- Efficiency is part of your argument
- You want to make Pareto-frontier claims explicit

## Anti-Patterns Specific to Benchmark Papers

- Showing only aggregate (mean across tasks) — masks heterogeneity
- Cherry-picking which tasks to report
- Not reporting confidence intervals — single-seed benchmark numbers are nearly meaningless
- Bolding "best" without significance testing — small differences may not be real
- Including own method in N=2 comparison — needs at least 3-4 baselines for credibility
