---
description: Orchestrator for the full paper-writing pipeline. Detects current stage from papers/<slug>/working/ and dispatches the right agent. Pauses at each checkpoint for user decisions.
argument-hint: <paper-slug> [stage]
---

# Paper Pipeline Orchestrator

Parse `$ARGUMENTS` as `<slug> [stage]`. If `<slug>` is missing, ask the user. The optional `stage` is one of: `brainstorm`, `outline`, `draft`, `review`, `polish`.

This command is the entry point for the whole writing flow. It does not replace the per-stage commands (`/brainstorm-paper`, `/outline-paper`, `/write-section`, `/review-paper`, `/polish-paper`) — it dispatches the same subagents on your behalf, with checkpoint pauses between stages so you keep control of every decision.

## Pipeline (in order)

| # | Stage | Agent | Produces | User decisions before this stage |
|---|---|---|---|---|
| 1 | `brainstorm` | `writing-brainstormer` | `papers/<slug>/working/findings.md` | repo path |
| 2 | `outline`    | `outline-architect`    | `papers/<slug>/working/outline.md`  | thesis, target venue, word budget |
| 3 | `draft`      | `draft-writer` (per section, looped) | `papers/<slug>/working/draft-sections/<id>.tex` | section order; you assemble `draft.tex` |
| 4 | `review`     | `peer-reviewer`        | `papers/<slug>/working/review.md`   | review depth; optional reviewer-persona focus |
| 5 | `polish`     | `prose-polisher`       | `papers/<slug>/working/polished.tex` + `polish-changelog.md` | which reviewer comments to act on; scope |

## Determining the start stage

If the user supplied an explicit `stage`, start there.

Otherwise inspect `papers/<slug>/working/` and start at the earliest stage with a missing artifact:

- No `findings.md` → `brainstorm`
- `findings.md` but no `outline.md` → `outline`
- `outline.md` but `draft-sections/` missing or incomplete (sections from outline not all present) → `draft`
- `draft.tex` exists but no `review.md` → `review`
- `review.md` exists but no `polished.tex` → `polish`
- All artifacts present → ask the user which stage to re-run (or whether they're done)

Report the detected stage in chat (one line) before doing anything else, so the user can correct you.

## Running a stage

For the chosen stage, run the same pre-flight checks the dedicated command would run, then dispatch the corresponding subagent. Specifically:

- `brainstorm` — see `/brainstorm-paper` flow.
- `outline` — verify `findings.md` exists; ask user for thesis (one sentence), target venue, word budget; see `/outline-paper` flow.
- `draft` — verify `outline.md` exists; ask which `<section-id>` to draft next (suggest the next un-drafted section based on outline order); after each section, summarize and ask whether to continue with the next section, switch stage, or stop. See `/write-section` flow.
- `review` — verify `draft.tex` exists (not just `draft-sections/`). If only sections exist, stop and tell the user this plugin does not auto-assemble — they must produce `draft.tex` first. See `/review-paper` flow.
- `polish` — verify `draft.tex` (or `polished.tex` for re-polish). If `review.md` exists, ask which reviewer comments to apply (line-level only). See `/polish-paper` flow.

After the agent finishes, summarize its output in 3–5 bullets — do not paste the full file.

## Checkpoint discipline (this is the whole point)

After each stage, **stop and tell the user**:

1. What the agent produced (file path + 3–5 bullets).
2. What the next stage is, and what the user needs to decide / provide before it runs.
3. Whether to proceed now, switch to a different stage, or stop.

**Never auto-advance to the next stage.** Wait for an explicit "yes / continue / next" (or a different instruction). Silence is not consent.

The user can stop at any point and resume later by re-running `/paper-pipeline <slug>` — the stage detector will pick up where things left off.
