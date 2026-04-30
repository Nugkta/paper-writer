# Paper-Writer Plugin Refactor — Design Spec

**Date**: 2026-04-30
**Author**: Hanlin Xiao (with Claude)
**Target plugin**: `paper-writer` (Claude Code plugin)
**Bump**: `0.1.0` → `0.2.0`

## 1. Context

The current `paper-writer` plugin is a personal academic-paper pipeline (brainstorm → outline → draft → review → polish). The current shape:

- **5 agents** with full procedural content embedded in each agent file (~100 lines each)
- **4 skills** that hold knowledge only (style rules, rubric, claim-evidence template, figure patterns)
- **6 commands** including a `/full-pipeline` shortcut
- A plugin-level `CLAUDE.md` carrying voice/tone/forbidden-pattern placeholders

Two structural problems with the current shape:

1. **Procedure is welded to agents.** When the user wants to invoke the same procedure from the main session (not as a subagent), they cannot reuse it — the procedure lives in the agent body, not in a shareable skill.
2. **Plugin `CLAUDE.md` is repo-specific by content.** Voice/tone/forbidden-phrase preferences vary between projects, but the plugin is meant to be portable across the user's repos.

## 2. Goals

- **Portability.** Plugin works across multiple repos without per-repo `CLAUDE.md` modification.
- **Reusable procedures.** Same procedural knowledge invokable in main session OR in an isolated subagent.
- **Thin agents.** Each agent file is ~5 lines of frontmatter + ~3 lines of body — declares isolation, model, tools, and which skills to load.
- **Opus-by-default for paper work.** All 5 agents run on `opus`. `sonnet` only for explicitly-invoked helper scripts.
- **Web research enabled.** All 5 agents have `WebSearch` + `WebFetch`; discipline (search ≠ citation) lives in skills.
- **LaTeX from `draft-writer` onward.** Markdown for findings + outline + review; LaTeX for draft, polish, final.
- **Repo write with confirmation gate.** Agents may modify the user's repo (regenerate figures, fix scripts) only after explicit user OK in the same session.

## 3. Architecture

### 3.1 Plugin tree

```
paper-writer/
├── .claude-plugin/plugin.json
├── README.md
├── skills/                                # 9 skills
│   ├── repo-scanning-protocol/SKILL.md    # NEW
│   ├── outline-construction/SKILL.md      # NEW
│   ├── peer-review-protocol/SKILL.md      # NEW
│   ├── prose-editing-discipline/SKILL.md  # NEW
│   ├── latex-conventions/SKILL.md         # NEW
│   ├── claim-evidence-chain/SKILL.md      # exists, unchanged
│   ├── academic-style/SKILL.md            # exists, unchanged
│   ├── reviewer-rubric/SKILL.md           # exists, unchanged
│   └── figure-design-patterns/SKILL.md    # exists, unchanged
├── agents/                                # 5 thin wrappers
│   ├── writing-brainstormer.md
│   ├── outline-architect.md
│   ├── draft-writer.md
│   ├── peer-reviewer.md
│   └── prose-polisher.md
└── commands/                              # 5 dispatch shortcuts
    ├── brainstorm-paper.md
    ├── outline-paper.md
    ├── write-section.md
    ├── review-paper.md
    └── polish-paper.md
```

**No plugin-level `CLAUDE.md`.** All cross-cutting rules migrate into skills (see §3.5). The user's per-repo `CLAUDE.md` (already loaded by Claude Code) supplies repo-specific voice/tone.

### 3.2 Skills layer (9 skills)

| Skill | Status | Loaded by | Content summary |
|---|---|---|---|
| `repo-scanning-protocol` | NEW | brainstormer | Repo-manifest procedure (results/figures/notebooks/configs scan); online lit-search procedure; `[CITE: ...]` discipline (search ≠ citation); **repo-write confirmation gate**: never `Write`/`Edit` outside `papers/<slug>/` without same-session user OK |
| `outline-construction` | NEW | outline-architect | Skeleton selection (IMRaD / benchmark / position / bio-applied); section-level claim-evidence chain construction; load-bearing claim identification; sanity checks (figure usage, word budget, conclusion-no-new-claims) |
| `peer-review-protocol` | NEW | peer-reviewer | Persona calibration; 5-step process (first-pass → section critique → cross-cutting → devil's advocate → scoring); output structure |
| `prose-editing-discipline` | NEW | prose-polisher | Allowed/forbidden edit kinds; voice preservation; multi-pass procedure (mechanical → forbidden patterns → redundancy → reviewer-comment-only); `[NEEDS-AUTHOR-DECISION: ...]` markers; changelog format |
| `latex-conventions` | NEW | draft-writer, prose-polisher | `\cite{}` discipline (with `.bibsources` + `refs.bib` lookup chain); `\ref{}` discipline; equation numbering; figure placement (`htbp`); `[CITE: ...]` and `[CLAIM-NEEDS-EVIDENCE]` markers; `.bib` growth rules |
| `claim-evidence-chain` | exists | outline-architect, draft-writer, peer-reviewer | unchanged |
| `academic-style` | exists | draft-writer, prose-polisher | unchanged (voice, forbidden phrases, sentence rules — format-agnostic) |
| `reviewer-rubric` | exists | peer-reviewer | unchanged (0-100 scoring rubric) |
| `figure-design-patterns` | exists | brainstormer | unchanged |

Migration: the procedural body of each existing agent file moves into the corresponding `*-protocol` / `*-construction` / `*-discipline` skill. Agent files keep only the wrapper.

### 3.3 Agents layer (5 thin wrappers)

All agents:

- `model: opus`
- Have `WebSearch` + `WebFetch`
- Inherit repo-write confirmation gate from `repo-scanning-protocol`

| Agent | Tools | Skills loaded | Output target |
|---|---|---|---|
| `writing-brainstormer` | Read, Glob, Grep, Bash, Write, Edit, WebSearch, WebFetch | `repo-scanning-protocol`, `figure-design-patterns` | `papers/<slug>/working/findings.md` |
| `outline-architect` | Read, Write, WebSearch, WebFetch | `outline-construction`, `claim-evidence-chain` | `papers/<slug>/working/outline.md` |
| `draft-writer` | Read, Write, Edit, Bash, WebSearch, WebFetch | `claim-evidence-chain`, `academic-style`, `latex-conventions` | `papers/<slug>/working/draft-sections/<id>.tex` |
| `peer-reviewer` | Read, Glob, Grep, WebSearch, WebFetch | `peer-review-protocol`, `reviewer-rubric`, `claim-evidence-chain` | `papers/<slug>/working/review.md` |
| `prose-polisher` | Read, Edit, WebSearch, WebFetch | `prose-editing-discipline`, `academic-style`, `latex-conventions` | `papers/<slug>/working/polished.tex` + `polish-changelog.md` |

**Rationale for tool restrictions:**

- `peer-reviewer` has no `Bash` / `Write` / `Edit` — review independence, cannot mutate state.
- `prose-polisher` has no `Bash` / `Write` — line-edit only on existing `polished.tex`; cannot create new files outside the working dir or run scripts.
- `outline-architect` has no `Bash` / `Edit` — structural design only, doesn't run code or modify other files.
- `draft-writer` keeps `Bash` so it can verify a number against a results file before writing it into a table.
- `writing-brainstormer` has the broadest tool set (it's the agent doing repo discovery).

**Agent body** (template, applies to all five):

```markdown
---
name: <agent-name>
description: <when-to-use>
tools: <comma-separated tools>
model: opus
skills:
  - <skill-1>
  - <skill-2>
---

# <Title>

Load and follow the listed skills exactly. Read inputs from `papers/<slug>/working/` and write outputs to the path defined in the skill's "Output Format" section.

Before any `Write` / `Edit` to a path outside `papers/<slug>/`, post a chat message naming the exact file and the change you intend to make, and wait for an explicit "yes" / "ok" / "go ahead" from the user in the same session. Silence is not consent.
```

That is the entire agent file. ~10 lines.

### 3.4 Commands layer (5 dispatch shortcuts)

| Command | Dispatches | Use case |
|---|---|---|
| `/brainstorm-paper [slug]` | `writing-brainstormer` | Long repo scan; isolation pays for itself |
| `/outline-paper [slug]` | `outline-architect` | Optional — main session also works |
| `/write-section [slug] [section-id]` | `draft-writer` | Per-section drafting in isolation, prevents cross-section bleed |
| `/review-paper [slug]` | `peer-reviewer` | Cold-read independence is the whole point |
| `/polish-paper [slug]` | `prose-polisher` | Optional — line-edit pass is bounded |

**Dropped from current**: `/full-pipeline`. Pipelines with checkpoints work better as explicit step-by-step user choice.

### 3.5 Cross-cutting concerns (no `CLAUDE.md`)

| Concern | Location |
|---|---|
| Voice / tone / forbidden patterns | `academic-style` (user customizes per-repo via their own repo `CLAUDE.md` or by editing their installed `academic-style` copy) |
| Argumentation standards (claim ↔ evidence ↔ function) | `claim-evidence-chain` |
| Citation discipline (no fabrication, `[CITE: ...]` markers, verified DOI/arXiv) | `latex-conventions` (LaTeX-side) + `repo-scanning-protocol` (search-side) |
| Repo write-confirmation gate | `repo-scanning-protocol` |
| Web research discipline (search results are leads, not citations) | `repo-scanning-protocol` |
| Model assignment | agent frontmatter + plugin README |
| File conventions | plugin README |

### 3.6 File conventions

```
papers/<paper-slug>/
├── .bibsources                    # paths to user's master .bib files (one per line)
├── refs.bib                       # plugin-managed; agents append verified entries here
├── working/
│   ├── findings.md                # writing-brainstormer (markdown)
│   ├── outline.md                 # outline-architect (markdown)
│   ├── draft-sections/<id>.tex    # draft-writer (LaTeX, per section)
│   ├── draft.tex                  # assembled by user from draft-sections/
│   ├── review.md                  # peer-reviewer (markdown)
│   ├── polished.tex               # prose-polisher (LaTeX, in-place edits)
│   └── polish-changelog.md        # prose-polisher
└── final/                         # camera-ready (user maintains)
```

**Markdown→LaTeX handoff** at `outline.md` → `draft-sections/*.tex` boundary. No automated conversion of finished markdown drafts.

**`.bibsources` lookup chain.** Responsibility split:

- `repo-scanning-protocol` owns the **search + verify** step (web search, DOI/arXiv extraction, sniff for fabrication).
- `latex-conventions` owns the **lookup + write** chain (`.bibsources` resolution, BibTeX entry format, key naming, append-to-`refs.bib`).

The chain itself:

1. Look up citation key in master `.bib` files listed in `papers/<slug>/.bibsources` → if found, use it. (`latex-conventions`)
2. Else look up in `papers/<slug>/refs.bib` → if found, use it. (`latex-conventions`)
3. Else search online and verify the entry has a DOI or arXiv ID. (`repo-scanning-protocol`)
4. If verified: append to `papers/<slug>/refs.bib` with key `lastname2024firstword`, use new key. (`latex-conventions`)
5. If unverifiable: emit `[CITE: <description>]` and report in chat. (both skills enforce this)

## 4. Migration plan

Each NEW skill is a refactor of existing inline content:

| New skill | Source content |
|---|---|
| `repo-scanning-protocol` | `agents/writing-brainstormer.md` body (Steps 1–5: scan, inventory, suggestions, gaps, hooks) + new web-search and write-gate sections |
| `outline-construction` | `agents/outline-architect.md` body (skeleton selection, claim-evidence chain, load-bearing identification, sanity checks) |
| `peer-review-protocol` | `agents/peer-reviewer.md` body (persona, 5-step process, output format) |
| `prose-editing-discipline` | `agents/prose-polisher.md` body (allowed/forbidden edits, multi-pass procedure, self-check, changelog) |
| `latex-conventions` | NEW content: cite/ref/equation/figure conventions + `.bibsources` lookup chain + markers |

The 4 existing skills (`claim-evidence-chain`, `academic-style`, `reviewer-rubric`, `figure-design-patterns`) are unchanged.

## 5. Testing strategy (TDD per superpowers:writing-skills)

Each new skill goes through RED → GREEN → REFACTOR.

For these protocol/reference skills, the test is "Application scenario: can a subagent follow this protocol to produce the correct output?" Pressure axes are domain-specific:

| Skill | RED scenario (baseline, no skill) | What we expect to fail |
|---|---|---|
| `repo-scanning-protocol` | Give subagent a real repo (BGC-Bench) and `--paper-slug` only. Watch it scan. | Skips structure; interprets findings; writes outside working dir without asking; uses search snippets as citations |
| `outline-construction` | Give subagent `findings.md` + thesis. | Skips load-bearing tagging; word budget unbalanced; figures referenced inappropriately; conclusion adds new claims |
| `peer-review-protocol` | Give subagent a draft `.tex`. | Devil's advocate softened; scoring not grounded in rubric; misses cross-cutting checks |
| `prose-editing-discipline` | Give subagent a draft. | Wholesale paragraph rewrites; voice replaced; claims meaning-shifted; no changelog |
| `latex-conventions` | Ask subagent to add a citation found via web. | Skips DOI/arXiv verification; appends to wrong `.bib`; reuses keys badly |

GREEN: write minimal skill that addresses the observed failures.

REFACTOR: rerun, identify new rationalizations, add explicit counters, until bulletproof.

## 6. Out of scope (this refactor)

- Filling user-specific voice/forbidden-pattern lists (user supplies via their per-repo `CLAUDE.md` or by editing their copy of `academic-style`)
- LaTeX compilation / `tectonic` / Overleaf integration
- Reference-manager integration beyond `.bibsources` lookup
- Multi-persona reviewers (single persona stays default; future work)
- Automatic markdown→LaTeX conversion of legacy drafts

## 7. Open questions

None remaining (resolved during brainstorming).

## 8. Acceptance criteria

- [ ] No plugin-level `CLAUDE.md` (or stub-only)
- [ ] All 5 agent files are ≤ ~15 lines each
- [ ] All 5 new skills exist and have been TDD-tested per superpowers:writing-skills
- [ ] All 5 commands dispatch to the corresponding agent with the slug parameter
- [ ] `plugin.json` is at version `0.2.0` and description reflects new architecture
- [ ] `README.md` reflects: thin agents, opus default, web research, LaTeX-from-draft, repo-write gate, hybrid `.bib`
- [ ] `/brainstorm-paper` succeeds against a real repo (e.g., BGC-Bench) with web search enabled
- [ ] `/review-paper` against a sample draft produces a rubric-grounded review with a hostile devil's-advocate paragraph
