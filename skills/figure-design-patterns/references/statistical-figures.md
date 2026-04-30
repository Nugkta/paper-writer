# Statistical Figures

<!-- TODO: 主人填具体偏好。骨架如下 -->

## Showing Uncertainty

| Type of uncertainty | Default representation |
|---------------------|------------------------|
| Run-to-run variance (different seeds) | Error bars (95% CI from t-dist if N small) or bootstrap |
| Sampling uncertainty | Confidence interval shading |
| Distribution of values | Box plot or violin |
| Multiple comparisons | Critical Difference diagram |

## Effect Sizes

Always report effect size alongside p-values. Common choices:
- Two-group: Cohen's d
- Multi-group: η² or ω²
- Classification: AUC difference, with bootstrap CI
- Information retrieval: NDCG@k difference

## Significance Markers

- `*` p < 0.05
- `**` p < 0.01
- `***` p < 0.001
- `n.s.` not significant (preferred over leaving blank, which is ambiguous)

## Anti-Patterns

- "Mean ± SD" bar charts hiding bimodal distributions — show the distribution
- Asterisks without specifying the test used
- "p = 0.06" labeled "marginally significant" — be honest, it's not significant at α=0.05
- Bonferroni correction omitted when running many comparisons
