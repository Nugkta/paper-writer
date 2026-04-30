# Ablation Table Templates

<!-- TODO: 主人填具体的 ablation 模式。本小姐先放占位骨架 -->

## Component Removal Ablation

The most common: each row removes one component, last row is full system.

```
| Configuration       | Metric A | Metric B | Δ vs. full |
|---------------------|----------|----------|------------|
| Full system         |   xx.x   |   xx.x   |     —      |
| - component X       |   xx.x   |   xx.x   |   -y.y     |
| - component Y       |   xx.x   |   xx.x   |   -y.y     |
| - components X+Y    |   xx.x   |   xx.x   |   -y.y     |
```

Rules:
- Always include "Δ vs. full" column or equivalent
- Mark significance of each delta if statistical tests are run
- Cumulative ablations (X+Y) should appear AFTER individual ones

## Hyperparameter Sensitivity

<!-- TODO -->

## Loss / Architecture Variant

<!-- TODO -->

## Anti-Patterns

- Ablating only components that matter (selection bias)
- Showing ablations on the easiest metric only
- Single-seed ablations (no error bars)
- Ablating components in different orders without reporting both
