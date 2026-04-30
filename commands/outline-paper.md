---
description: Build a paper outline from findings — dispatch outline-architect in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `outline-architect` subagent.

If `$ARGUMENTS` is non-empty, use it as the paper slug. If empty, ask the user for one.

Before dispatching:
1. Verify `papers/<slug>/working/findings.md` exists. If not, suggest `/brainstorm-paper <slug>` first.
2. Ask the user for: thesis (one sentence), target venue (affects skeleton choice), word budget.

The subagent produces `papers/<slug>/working/outline.md`.

When done, summarize section breakdown + `[LOAD-BEARING]` claims in chat. Highlight any "Open Decisions for User" the architect surfaced. Suggest the next step: `/write-section <slug> <section-id>`.
