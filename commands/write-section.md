---
description: Draft one section of the paper in LaTeX — dispatch draft-writer in an isolated subagent.
argument-hint: <paper-slug> <section-id>
---

Dispatch the `draft-writer` subagent.

Parse `$ARGUMENTS` as `<slug> <section-id>` (space-separated). If either is missing, ask the user.

Before dispatching:
1. Verify `papers/<slug>/working/outline.md` exists. If not, suggest `/outline-paper <slug>` first.
2. Verify the requested `<section-id>` appears in the outline.
3. Confirm with user this is the right section and outline version.

The subagent reads the outline section and produces `papers/<slug>/working/draft-sections/<section-id>.tex` (LaTeX).

When done, summarize what was written (3 bullets), list any `[CITE: ...]` / `[CLAIM-NEEDS-EVIDENCE]` markers the user needs to fill, and suggest the next section or `/review-paper <slug>` once `draft.tex` is assembled.
