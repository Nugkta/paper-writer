---
description: Line-level polish of a draft — dispatch prose-polisher in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `prose-polisher` subagent.

If `$ARGUMENTS` is non-empty, use it as the paper slug. If empty, ask the user for one.

Before dispatching:
1. Verify `papers/<slug>/working/draft.tex` exists (or `polished.tex` if iterating on a previous polish).
2. Check whether `papers/<slug>/working/review.md` exists; if so, ask the user which reviewer comments they want polished — line-level only. Structural feedback will be marked `[NEEDS-AUTHOR-DECISION: ...]`, not rewritten.
3. Confirm scope: full document or specific sections.
4. Warn: polisher refuses structural rewrites by design.

The subagent produces `papers/<slug>/working/polished.tex` and a `polish-changelog.md` (or in-file changelog block).

When done, summarize: edit count per category, anything deferred to the author via `[NEEDS-AUTHOR-DECISION]`.
