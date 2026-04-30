# Skill TDD Baseline Tests

Each new skill in `skills/` has a baseline scenario file here:
- `<skill-name>-baseline.md` — the prompt/scenario, expected RED behaviors, and GREEN compliance criteria.

`sample-repo-fixtures/` is a tiny synthetic repo used for `repo-scanning-protocol` baselines. It contains:
- `results/results-table-1.csv` — fake benchmark numbers
- `figures/fig1-roc.png` — placeholder
- `notebooks/exploratory.ipynb` — placeholder

Other fixtures (sample weak draft, sample prose draft, etc.) live alongside as flat files.

These exist so we can run baseline scenarios without depending on the user's real repos.
