---
description: Hostile peer review of a complete draft — dispatch peer-reviewer in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `peer-reviewer` subagent.

If `$ARGUMENTS` is non-empty, use it as the paper slug. If empty, ask the user for one.

Before dispatching:
1. Verify `papers/<slug>/working/draft.tex` exists (the assembled LaTeX draft, not individual section files in `draft-sections/`). If only sections exist, ask whether to assemble first — this plugin does not auto-assemble.
2. Confirm with user: target venue (affects rubric calibration), review depth (`quick` single-pass vs `full` with Devil's Advocate). Optionally ask for a reviewer-persona focus (methodology / domain / cross-disciplinary).

The subagent produces `papers/<slug>/working/review.md` with rubric-grounded scoring and a hostile devil's-advocate paragraph.

When done, summarize: overall score, recommendation (Accept / Minor / Major / Reject), top 3 major concerns. Highlight the Devil's Advocate Attack — do not skip it; that's the most important part. Point user to the file.
