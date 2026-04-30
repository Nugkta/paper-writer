---
description: Brainstorm a paper from the current repo — dispatch writing-brainstormer in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `writing-brainstormer` subagent.

If `$ARGUMENTS` is non-empty, use it as the paper slug. If empty, ask the user for a slug before dispatching.

The subagent receives: repo path = current working directory; paper slug = the slug above. It produces `papers/<slug>/working/findings.md` and reports a 5-bullet summary in chat. Do not paste the full report.

When done, suggest the next step: `/outline-paper <slug>` once the user has chosen a thesis.
