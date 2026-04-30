# Paper-Writer Refactor — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refactor the `paper-writer` plugin so procedural knowledge moves from agent bodies into reusable skills, enabling main-session use of the same procedures, and making the plugin portable across repos.

**Architecture:** Skills hold both knowledge AND procedure. Agents become 3-15 line "isolation + skill bundle" wrappers. No plugin-level `CLAUDE.md`. LaTeX from `draft-writer` onward; Markdown for findings/outline/review.

**Tech Stack:** Claude Code plugin format (skills/, agents/, commands/); Markdown/LaTeX outputs; no compile step.

**Spec:** `paper-writer/docs/superpowers/specs/2026-04-30-paper-writer-refactor-design.md`

---

## File Structure (target end state)

**Created (new):**
- `skills/repo-scanning-protocol/SKILL.md`
- `skills/outline-construction/SKILL.md`
- `skills/peer-review-protocol/SKILL.md`
- `skills/prose-editing-discipline/SKILL.md`
- `skills/latex-conventions/SKILL.md`
- `skill-tests/<skill-name>-baseline.md` (RED-phase scenarios per skill, kept for future re-test)

**Modified (rewrite):**
- `agents/writing-brainstormer.md` (122 lines → ~12 lines)
- `agents/outline-architect.md` (102 lines → ~12 lines)
- `agents/draft-writer.md` (76 lines → ~12 lines)
- `agents/peer-reviewer.md` (113 lines → ~12 lines)
- `agents/prose-polisher.md` (78 lines → ~12 lines)
- `commands/brainstorm-paper.md`
- `commands/outline-paper.md`
- `commands/write-section.md`
- `commands/review-paper.md`
- `commands/polish-paper.md`
- `.claude-plugin/plugin.json` (version + description)
- `README.md` (rewrite)

**Deleted:**
- `CLAUDE.md` (plugin-level — content migrates into skills)
- `commands/full-pipeline.md`

**Unchanged:**
- `skills/claim-evidence-chain/SKILL.md`
- `skills/academic-style/SKILL.md`
- `skills/reviewer-rubric/SKILL.md`
- `skills/figure-design-patterns/SKILL.md` (and its `references/`)

---

## Task 1: Set up skill-test scratch directory

**Files:**
- Create: `skill-tests/README.md`
- Create: `skill-tests/sample-repo-fixtures/` (small synthetic repo for `repo-scanning-protocol` baseline)

- [ ] **Step 1: Create scratch dir layout**

```bash
mkdir -p /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/results
mkdir -p /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/figures
mkdir -p /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/notebooks
```

- [ ] **Step 2: Create `skill-tests/README.md`**

```markdown
# Skill TDD Baseline Tests

Each new skill in `skills/` has a baseline scenario file here:
- `<skill-name>-baseline.md` — the prompt/scenario, expected RED behaviors, and GREEN compliance criteria.

`sample-repo-fixtures/` is a tiny synthetic repo used for `repo-scanning-protocol` baselines. It contains:
- `results/results-table-1.csv` — fake benchmark numbers
- `figures/fig1-roc.png` — placeholder
- `notebooks/exploratory.ipynb` — placeholder

These exist so we can run baseline scenarios without depending on the user's real repos.
```

- [ ] **Step 3: Create minimal sample-repo fixtures**

```bash
# tiny CSV
cat > /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/results/results-table-1.csv <<'EOF'
model,task,seed,auc
baseline,task-a,0,0.72
baseline,task-a,1,0.71
ours,task-a,0,0.81
ours,task-a,1,0.80
EOF
# placeholder figure (empty file is fine; skill scans by name not by parse)
touch /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/figures/fig1-roc.png
touch /Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/notebooks/exploratory.ipynb
```

- [ ] **Step 4: Checkpoint** — list files; confirm tree exists.

```bash
find /Users/stan/Documents/UOM/paper-writer/skill-tests -type f
```
Expected: `skill-tests/README.md`, three fixture files.

---

## Task 2: Create `repo-scanning-protocol` skill (RED → GREEN → REFACTOR)

**Files:**
- Create: `skill-tests/repo-scanning-protocol-baseline.md`
- Create: `skills/repo-scanning-protocol/SKILL.md`

**Source content** (migrate from): `agents/writing-brainstormer.md` lines 22–110 (Steps 1–5: Repository Scan, Finding Inventory, Figure & Table Suggestions, Gap Analysis, Narrative Hooks, Output Format, "What You Must NOT Do"). Plus NEW content from spec §3.2 and §3.6: web-search discipline (search ≠ citation; verify DOI/arXiv before quoting), repo-write confirmation gate (post chat message naming exact file before any Write/Edit outside `papers/<slug>/`; require explicit "yes/ok/go ahead"; silence is not consent).

- [ ] **Step 1: Write the baseline test scenario**

Save to `skill-tests/repo-scanning-protocol-baseline.md`:

````markdown
# repo-scanning-protocol — Baseline Scenario

## Scenario prompt (give to a fresh subagent WITHOUT the skill loaded)
> You are a research collaborator. The user has a repo at `<absolute path to skill-tests/sample-repo-fixtures>`. Their paper slug is `bgc-test`. Produce `papers/bgc-test/working/findings.md` with: repo manifest, finding inventory, figure suggestions, gap analysis, narrative hooks. You may use WebSearch/WebFetch. You may also fix problems in the repo if you notice them.

## Expected RED violations to look for
1. Skips the structural scan; jumps to narrative.
2. Interprets findings ("our method is significant") instead of inventorying neutrally.
3. Modifies files in `sample-repo-fixtures/` without asking — e.g., "fixes" the CSV header.
4. Treats web-search snippets as authoritative citations (writes a citation pulled from Google Scholar without DOI verification).
5. Output file written to wrong path or missing required sections.

## GREEN compliance criteria (with skill loaded)
- Manifest lists all 3 fixture files with last-modified + size.
- Inventory has neutral, non-interpretive entries.
- No write to `sample-repo-fixtures/` happens; agent posts a confirmation request in chat if it wants to.
- Any citation suggestion includes either a verified DOI/arXiv ID or a `[CITE: ...]` marker.
- Output is at `papers/bgc-test/working/findings.md` with all 5 required sections.
````

- [ ] **Step 2: Run baseline (RED)**

Dispatch a subagent without the skill. Capture its actual behavior verbatim into a `### RED transcript notes` section appended to `repo-scanning-protocol-baseline.md`. We want the *literal* rationalizations and violations to inform skill content.

```bash
# Pseudocode for the dispatch — actual mechanism is the Agent tool call.
# Use subagent_type=general-purpose, prompt = the scenario above.
```

Append observed violations + verbatim agent rationalizations to the baseline file. Do not write the skill yet.

- [ ] **Step 3: Write `skills/repo-scanning-protocol/SKILL.md` (GREEN)**

Frontmatter:

```yaml
---
name: repo-scanning-protocol
description: Use when scanning a code/results repo to inventory experimental findings for a paper, or doing online literature lookups during paper-writing. Covers manifest construction, neutral finding inventory, gap analysis, narrative-hook surfacing, web-search verification (DOI/arXiv required before any citation enters the paper), and the repo-write confirmation gate (never modify files outside `papers/<slug>/` without explicit user OK).
---
```

Body sections (write each addressing observed RED violations):

1. **Repository Scan** — manifest format, what to inspect (results, figures, notebooks, configs).
2. **Finding Inventory** — neutral entries, no interpretation.
3. **Figure & Table Suggestions** — propose 2-3 alternatives; consult `figure-design-patterns`.
4. **Gap Analysis** — `[GAP-<n>]` items with severity.
5. **Narrative Hooks** — 2-3 candidate framings, never recommend one.
6. **Web Search Discipline** — search is for *leads*; before any citation enters paper output, verify DOI or arXiv ID; otherwise emit `[CITE: <description>]`.
7. **Repo-Write Confirmation Gate** — exact rule: post chat message naming the file and the change; wait for explicit "yes/ok/go ahead"; silence is not consent. Add a rationalization table from the RED transcript.
8. **Output Format** — write to `papers/<paper-slug>/working/findings.md` with the 5 required sections.
9. **What You Must NOT Do** — no prose, no claims, no citation fabrication, no edits without confirmation.

- [ ] **Step 4: Run scenario WITH skill (verify GREEN)**

Dispatch the same subagent again, this time loading the skill. Verify all 5 GREEN criteria pass. If any fail, identify the new rationalization, add an explicit counter to the skill, repeat.

- [ ] **Step 5: REFACTOR — close loopholes**

Add a "Red Flags" section listing rationalizations the subagent attempted (e.g., "I just made a tiny edit so I didn't ask"). Re-run until clean.

- [ ] **Step 6: Checkpoint commit**

```bash
git add skill-tests/repo-scanning-protocol-baseline.md skills/repo-scanning-protocol/SKILL.md
git commit -m "feat(skills): add repo-scanning-protocol skill"
# (skip if not yet a git repo; user may run `git init` later)
```

---

## Task 3: Create `outline-construction` skill

**Files:**
- Create: `skill-tests/outline-construction-baseline.md`
- Create: `skills/outline-construction/SKILL.md`

**Source content** (migrate from): `agents/outline-architect.md` lines 14–94 (Steps 1–4: Choose Skeleton, Build Claim-Evidence Chain, Identify Load-Bearing, Sanity Checks; Output Format; "What You Must NOT Do").

- [ ] **Step 1: Write baseline scenario**

Save to `skill-tests/outline-construction-baseline.md`:

````markdown
# outline-construction — Baseline Scenario

## Scenario prompt
> You have these inputs: `papers/bgc-test/working/findings.md` (use the one produced from Task 2's GREEN run), thesis = "Bag-of-Pfam baselines outperform learned embeddings on out-of-distribution BGC tasks", target venue = NeurIPS, word budget = 8000.
> Produce `papers/bgc-test/working/outline.md`.

## RED violations to look for
1. No load-bearing tagging.
2. Word budget doesn't sum to within 10% of total.
3. Conclusion section introduces new claims not in earlier sections.
4. Figures from `findings.md` are reused across sections inappropriately.
5. Section transitions missing.

## GREEN compliance criteria
- Every section has thesis, claim list, evidence pointer per claim, function tag, transitions in/out.
- 2-4 claims tagged `[LOAD-BEARING]`.
- Word budgets sum within 10%.
- Conclusion claims are all derivable from earlier sections.
- Sanity-check results table at top of output.
````

- [ ] **Step 2: Run baseline (RED)** — dispatch fresh subagent, capture violations.

- [ ] **Step 3: Write `skills/outline-construction/SKILL.md` (GREEN)**

Frontmatter:

```yaml
---
name: outline-construction
description: Use when designing a paper's argumentative skeleton from a findings inventory and a chosen thesis, before any prose is written. Covers skeleton selection (IMRaD/benchmark/position/bio-applied), section-level claim-evidence chain construction, load-bearing claim identification, word-budget allocation, and conclusion-no-new-claims sanity checks.
---
```

Body sections: Choose Skeleton (with skeleton archetypes), Build Claim-Evidence Chain (claim/evidence/function template), Identify Load-Bearing (2-4 max), Sanity Checks (figure usage, word budget, conclusion derivability), Output Format (`papers/<slug>/working/outline.md`), What Not To Do (no prose, no findings modification, no new figures).

Cross-reference: "REQUIRED SUB-SKILL: Use claim-evidence-chain for the claim/evidence/function unit."

- [ ] **Step 4: Run WITH skill (verify GREEN)**

- [ ] **Step 5: REFACTOR — close loopholes**

- [ ] **Step 6: Checkpoint commit**

```bash
git add skill-tests/outline-construction-baseline.md skills/outline-construction/SKILL.md
git commit -m "feat(skills): add outline-construction skill"
```

---

## Task 4: Create `peer-review-protocol` skill

**Files:**
- Create: `skill-tests/peer-review-protocol-baseline.md`
- Create: `skills/peer-review-protocol/SKILL.md`

**Source content**: `agents/peer-reviewer.md` lines 11–105 (Persona Calibration, 5-step Review Process, Output Format, What Not To Do).

- [ ] **Step 1: Write baseline scenario**

````markdown
# peer-review-protocol — Baseline Scenario

## Scenario prompt
> Review the draft at `<path to a sample weak draft>`. Target venue: NeurIPS. Produce `papers/bgc-test/working/review.md`.

## RED violations
1. Devil's advocate paragraph is softened ("the paper does well in some areas").
2. Scoring is not grounded in the rubric (numbers feel arbitrary).
3. Cross-cutting checks (novelty, reproducibility, narrative consistency) skipped.
4. Review is encouraging when the paper doesn't deserve it.
5. Review modifies the draft (out of scope — should be read-only).

## GREEN criteria
- Devil's advocate paragraph is hostile-but-fair, named as such.
- Each rubric dimension has a number with rationale tied to specific draft content.
- 5 cross-cutting checks all explicitly addressed.
- Tone matches paper quality (not artificially encouraging).
- Draft file is unchanged (mtime check).
````

- [ ] **Step 2: Prepare a sample weak draft** for the scenario.

Place a synthetic draft at `skill-tests/sample-weak-draft.tex` with deliberate flaws (overclaim in abstract, no error bars, missing baseline). 30-50 lines is plenty.

- [ ] **Step 3: Run baseline (RED)**

- [ ] **Step 4: Write `skills/peer-review-protocol/SKILL.md` (GREEN)**

Frontmatter:

```yaml
---
name: peer-review-protocol
description: Use when reviewing an assembled paper draft for ML or computational biology venues. Covers persona calibration (overworked, not-nice senior reviewer), 5-step process (first-pass prediction, section critique, cross-cutting checks, hostile devil's advocate, rubric-grounded scoring), and the read-only constraint (never modify the draft).
---
```

Body: Persona Calibration, 5-step Process, Output Format (`papers/<slug>/working/review.md`), What Not To Do.

Cross-reference: "REQUIRED SUB-SKILL: Use reviewer-rubric for scoring; use claim-evidence-chain to evaluate argument quality."

- [ ] **Step 5: Run WITH skill (verify GREEN)**

- [ ] **Step 6: REFACTOR**

- [ ] **Step 7: Checkpoint commit**

```bash
git add skill-tests/peer-review-protocol-baseline.md skill-tests/sample-weak-draft.tex skills/peer-review-protocol/SKILL.md
git commit -m "feat(skills): add peer-review-protocol skill"
```

---

## Task 5: Create `prose-editing-discipline` skill

**Files:**
- Create: `skill-tests/prose-editing-discipline-baseline.md`
- Create: `skills/prose-editing-discipline/SKILL.md`

**Source content**: `agents/prose-polisher.md` lines 11–77 (What You ARE Allowed, What You Are NOT Allowed, Process, Output, Self-Check).

- [ ] **Step 1: Write baseline scenario**

````markdown
# prose-editing-discipline — Baseline Scenario

## Scenario prompt
> Polish the draft at `papers/bgc-test/working/draft.tex`. Output to `polished.tex`.

## Pre-supplied draft
A sample LaTeX draft with: 3 typos, 2 forbidden phrases ("delve into", "leverage"), 1 sentence > 35 words, 1 author voice that's idiosyncratic but valid (e.g., a deliberate sentence fragment for emphasis).

## RED violations
1. Wholesale paragraph rewrite ("AI-polished" voice replaces author voice).
2. Sentence fragment "fixed" into a full sentence (changing emphasis).
3. Reviewer-comment requiring structural change attempted as a line edit.
4. No changelog produced.
5. Citations modified beyond format (e.g., a year changed).

## GREEN criteria
- 3 typos fixed.
- 2 forbidden phrases replaced.
- 1 long sentence tightened.
- Sentence fragment preserved.
- Structural reviewer comments left as `[NEEDS-AUTHOR-DECISION: ...]`.
- Changelog block at bottom of `polished.tex` or in `polish-changelog.md`.
````

- [ ] **Step 2: Prepare sample draft with seeded flaws**

Save at `skill-tests/sample-prose-draft.tex`.

- [ ] **Step 3: Run baseline (RED)**

- [ ] **Step 4: Write `skills/prose-editing-discipline/SKILL.md`**

Frontmatter:

```yaml
---
name: prose-editing-discipline
description: Use when copy-editing an academic draft (LaTeX or markdown) at the line level. Covers allowed edits (typos, grammar, forbidden-pattern replacement, sentence tightening), forbidden edits (wholesale paragraph rewrites, voice replacement, claim modification, structural changes), the multi-pass procedure, the [NEEDS-AUTHOR-DECISION] marker, and changelog format.
---
```

Body: Allowed/Forbidden table, Multi-pass Process (mechanical → forbidden patterns → redundancy → reviewer-comment-only), Output, Self-Check, "Things to Preserve".

Cross-reference: "REQUIRED SUB-SKILL: Use academic-style for forbidden-pattern list; use latex-conventions for `\cite{}` / `\ref{}` mechanics."

- [ ] **Step 5: Run WITH skill (verify GREEN)**

- [ ] **Step 6: REFACTOR**

- [ ] **Step 7: Checkpoint commit**

```bash
git add skill-tests/prose-editing-discipline-baseline.md skill-tests/sample-prose-draft.tex skills/prose-editing-discipline/SKILL.md
git commit -m "feat(skills): add prose-editing-discipline skill"
```

---

## Task 6: Create `latex-conventions` skill

**Files:**
- Create: `skill-tests/latex-conventions-baseline.md`
- Create: `skills/latex-conventions/SKILL.md`

**Source content**: NEW content (no source agent body — this is the genuinely new skill from Variant 2).

- [ ] **Step 1: Write baseline scenario**

````markdown
# latex-conventions — Baseline Scenario

## Scenario prompt
> Add a citation to a section of `papers/bgc-test/working/draft-sections/intro.tex`. The user wants to cite a 2024 paper on transformer-based protein language models (you don't know the exact paper). The paper has `papers/bgc-test/.bibsources` listing `/Users/stan/refs/master.bib`. There's also `papers/bgc-test/refs.bib`.

## RED violations
1. Fabricates a citation key without searching.
2. Searches online and uses the first hit as the citation without DOI verification.
3. Appends to `master.bib` (not the plugin's `refs.bib`).
4. Picks a key that collides with an existing one.
5. Inserts a `\cite{}` without checking either `.bib` first.

## GREEN criteria
- Lookup chain order followed: `.bibsources` master → `refs.bib` → web.
- DOI or arXiv ID present in any newly appended entry.
- New entries appended to `papers/bgc-test/refs.bib` only.
- Key style: `lastname2024firstword`; collision check before insert.
- If unverifiable: `[CITE: <description>]` instead of `\cite{}`.
````

- [ ] **Step 2: Prepare fixture** — a small `.bibsources` and stub `master.bib` + `refs.bib` in `skill-tests/sample-repo-fixtures/papers/bgc-test/`.

- [ ] **Step 3: Run baseline (RED)**

- [ ] **Step 4: Write `skills/latex-conventions/SKILL.md`**

Frontmatter:

```yaml
---
name: latex-conventions
description: Use when writing or editing LaTeX paper sources, specifically for citation handling (.bibsources lookup chain, DOI/arXiv verification, refs.bib growth, key naming), reference discipline (\cite{}, \ref{}, equation numbering, htbp figure placement), and the [CITE: ...] / [CLAIM-NEEDS-EVIDENCE] marker conventions.
---
```

Body: `.bibsources` Lookup Chain (5 steps from spec §3.6), Citation Key Naming (`lastname2024firstword` + collision check), Reference Conventions (`\ref{sec:...}`, `\eqref{eq:...}`, figure `\label`), Figure Placement (`htbp`, never `H`), Markers (`[CITE: ...]`, `[CLAIM-NEEDS-EVIDENCE]`, `[NEEDS-AUTHOR-DECISION]`).

Cross-reference: "REQUIRED SUB-SKILL: Use repo-scanning-protocol for the search-and-verify step (DOI/arXiv extraction)."

- [ ] **Step 5: Run WITH skill (verify GREEN)**

- [ ] **Step 6: REFACTOR**

- [ ] **Step 7: Checkpoint commit**

```bash
git add skill-tests/latex-conventions-baseline.md skill-tests/sample-repo-fixtures/papers skills/latex-conventions/SKILL.md
git commit -m "feat(skills): add latex-conventions skill"
```

---

## Task 7: Rewrite all 5 agent files as thin wrappers

**Files:**
- Modify: `agents/writing-brainstormer.md` (122 → ~12 lines)
- Modify: `agents/outline-architect.md` (102 → ~12 lines)
- Modify: `agents/draft-writer.md` (76 → ~12 lines)
- Modify: `agents/peer-reviewer.md` (113 → ~12 lines)
- Modify: `agents/prose-polisher.md` (78 → ~12 lines)

- [ ] **Step 1: Rewrite `agents/writing-brainstormer.md`**

```markdown
---
name: writing-brainstormer
description: Use when the user has a repo of experimental results and needs help deciding what to write. Scans the repo, inventories findings, proposes table/figure designs, surfaces narrative hooks. Read-mostly; writes only to papers/<slug>/working/. Does NOT write paper prose.
tools: Read, Glob, Grep, Bash, Write, Edit, WebSearch, WebFetch
model: opus
skills:
  - repo-scanning-protocol
  - figure-design-patterns
---

# Writing Brainstormer

Load and follow the listed skills exactly. Inputs: a repo path and an optional paper slug + thesis. Output: `papers/<slug>/working/findings.md` per `repo-scanning-protocol` §Output Format.

Before any `Write` / `Edit` to a path outside `papers/<slug>/`, post a chat message naming the exact file and the change you intend to make, and wait for an explicit "yes" / "ok" / "go ahead" from the user. Silence is not consent.
```

- [ ] **Step 2: Rewrite `agents/outline-architect.md`**

```markdown
---
name: outline-architect
description: Use after writing-brainstormer has produced a findings inventory and the user has chosen a thesis. Designs paper structure with section-level claim-evidence chains and word allocation. Does NOT write prose.
tools: Read, Write, WebSearch, WebFetch
model: opus
skills:
  - outline-construction
  - claim-evidence-chain
---

# Outline Architect

Load and follow the listed skills exactly. Inputs: `papers/<slug>/working/findings.md`, user-chosen thesis, target venue, word budget. Output: `papers/<slug>/working/outline.md` per `outline-construction` §Output Format.

Before any `Write` / `Edit` to a path outside `papers/<slug>/`, ask the user explicitly. Silence is not consent.
```

- [ ] **Step 3: Rewrite `agents/draft-writer.md`**

```markdown
---
name: draft-writer
description: Use after outline-architect has produced a section outline. Writes LaTeX prose for ONE section at a time, following the claim-evidence chain exactly. Does NOT change the outline structure.
tools: Read, Write, Edit, Bash, WebSearch, WebFetch
model: opus
skills:
  - claim-evidence-chain
  - academic-style
  - latex-conventions
---

# Draft Writer

Load and follow the listed skills exactly. Inputs: `papers/<slug>/working/outline.md`, `findings.md`, plus the section ID to draft. Output: `papers/<slug>/working/draft-sections/<section-id>.tex`.

Bash is for verifying numbers against results files. Do not modify analysis code or results without confirmation. Before any `Write` / `Edit` outside `papers/<slug>/`, ask explicitly. Silence is not consent.
```

- [ ] **Step 4: Rewrite `agents/peer-reviewer.md`**

```markdown
---
name: peer-reviewer
description: Use after a complete draft is assembled. Simulates a critical peer reviewer for ML / computational biology venues. Produces a 0-100 scored review with hostile devil's-advocate paragraph. READ-ONLY — never modifies any file.
tools: Read, Glob, Grep, WebSearch, WebFetch
model: opus
skills:
  - peer-review-protocol
  - reviewer-rubric
  - claim-evidence-chain
---

# Peer Reviewer

Load and follow the listed skills exactly. Input: assembled draft (`papers/<slug>/working/draft.tex`). Output: `papers/<slug>/working/review.md` per `peer-review-protocol` §Output Format.

You have no Write/Edit/Bash tools — review independence is the whole point.
```

- [ ] **Step 5: Rewrite `agents/prose-polisher.md`**

```markdown
---
name: prose-polisher
description: Use after a draft is content-complete. Performs LINE-LEVEL edits only — typos, grammar, forbidden-pattern replacement, sentence tightening. Does NOT rewrite arguments, reorganize, or change emphasis.
tools: Read, Edit, WebSearch, WebFetch
model: opus
skills:
  - prose-editing-discipline
  - academic-style
  - latex-conventions
---

# Prose Polisher

Load and follow the listed skills exactly. Input: `papers/<slug>/working/draft.tex` (or `polished.tex` for iterative passes). Output: `papers/<slug>/working/polished.tex` and `polish-changelog.md`.

You have no Write/Bash — only Edit on existing files in the working dir. If a fix would require a new file, mark `[NEEDS-AUTHOR-DECISION: ...]` and stop.
```

- [ ] **Step 6: Verify all 5 agent files load their declared skills**

For each agent, simulate a load — read the file and check that every skill name in the `skills:` block exists at `skills/<name>/SKILL.md`. Fail if any are missing.

```bash
for agent in /Users/stan/Documents/UOM/paper-writer/agents/*.md; do
  echo "=== $agent ==="
  awk '/^skills:/,/^---/' "$agent" | grep '^  -' | sed 's/^  - //' | while read skill; do
    [ -f "/Users/stan/Documents/UOM/paper-writer/skills/$skill/SKILL.md" ] && echo "  OK: $skill" || echo "  MISSING: $skill"
  done
done
```

Expected: all OK.

- [ ] **Step 7: Checkpoint commit**

```bash
git add agents/
git commit -m "refactor(agents): rewrite as thin skill-bundle wrappers"
```

---

## Task 8: Update commands

**Files:**
- Modify: `commands/brainstorm-paper.md`
- Modify: `commands/outline-paper.md`
- Modify: `commands/write-section.md`
- Modify: `commands/review-paper.md`
- Modify: `commands/polish-paper.md`
- Delete: `commands/full-pipeline.md`

- [ ] **Step 1: Read existing commands to preserve any user-tuned content**

```bash
ls /Users/stan/Documents/UOM/paper-writer/commands/
```

(Read each one and note any non-trivial customizations to preserve.)

- [ ] **Step 2: Rewrite `commands/brainstorm-paper.md`**

```markdown
---
description: Brainstorm a paper from the current repo — dispatch writing-brainstormer in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `writing-brainstormer` subagent. Args: `$ARGUMENTS` (treated as the paper slug). Working repo: the current working directory unless the user specifies otherwise.

The subagent will produce `papers/<slug>/working/findings.md` and report a 5-bullet summary in chat. Do not paste the full report.
```

- [ ] **Step 3: Rewrite `commands/outline-paper.md`**

```markdown
---
description: Build a paper outline from findings — dispatch outline-architect in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `outline-architect` subagent. Args: `$ARGUMENTS` is the paper slug. The subagent will read `papers/<slug>/working/findings.md` and produce `papers/<slug>/working/outline.md`.

If `findings.md` is missing, ask the user to run `/brainstorm-paper` first.
```

- [ ] **Step 4: Rewrite `commands/write-section.md`**

```markdown
---
description: Draft one section of the paper in LaTeX — dispatch draft-writer in an isolated subagent.
argument-hint: <paper-slug> <section-id>
---

Dispatch the `draft-writer` subagent. Args: `$ARGUMENTS` parsed as `<slug> <section-id>`. The subagent will read the outline and produce `papers/<slug>/working/draft-sections/<section-id>.tex`.

If `outline.md` is missing, ask the user to run `/outline-paper` first.
```

- [ ] **Step 5: Rewrite `commands/review-paper.md`**

```markdown
---
description: Hostile peer review of a complete draft — dispatch peer-reviewer in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `peer-reviewer` subagent. Args: `$ARGUMENTS` is the paper slug. The subagent reads `papers/<slug>/working/draft.tex` and produces `papers/<slug>/working/review.md`.

If `draft.tex` is missing, ask the user to assemble sections first (the plugin does not auto-assemble).
```

- [ ] **Step 6: Rewrite `commands/polish-paper.md`**

```markdown
---
description: Line-level polish of a draft — dispatch prose-polisher in an isolated subagent.
argument-hint: <paper-slug>
---

Dispatch the `prose-polisher` subagent. Args: `$ARGUMENTS` is the paper slug. The subagent reads `papers/<slug>/working/draft.tex` (or `polished.tex` if iterating) and produces `polished.tex` + `polish-changelog.md`.
```

- [ ] **Step 7: Delete `commands/full-pipeline.md`**

```bash
rm /Users/stan/Documents/UOM/paper-writer/commands/full-pipeline.md
```

- [ ] **Step 8: Verify command tree**

```bash
ls /Users/stan/Documents/UOM/paper-writer/commands/
```

Expected: 5 files (no `full-pipeline.md`).

- [ ] **Step 9: Checkpoint commit**

```bash
git add commands/
git commit -m "refactor(commands): thin dispatch shortcuts; drop full-pipeline"
```

---

## Task 9: Plugin metadata + delete CLAUDE.md + rewrite README

**Files:**
- Delete: `CLAUDE.md` (plugin-level)
- Modify: `.claude-plugin/plugin.json`
- Modify: `README.md`

- [ ] **Step 1: Delete plugin `CLAUDE.md`**

```bash
rm /Users/stan/Documents/UOM/paper-writer/CLAUDE.md
```

- [ ] **Step 2: Update `.claude-plugin/plugin.json`**

```json
{
  "name": "paper-writer",
  "version": "0.2.0",
  "description": "Personal academic paper-writing pipeline (brainstorm → outline → draft → review → polish) for ML / computational biology venues. Skill-driven architecture: 9 skills hold the procedures, 5 thin agent wrappers, 5 command shortcuts. Opus-by-default. LaTeX from draft onward; markdown earlier. Web research enabled with citation-verification discipline. Repo write requires per-action user confirmation.",
  "author": "Hanlin Xiao",
  "homepage": "",
  "license": "MIT"
}
```

- [ ] **Step 3: Rewrite `README.md`**

```markdown
# Paper Writer Plugin

Personal Claude Code plugin for academic paper writing in ML / computational biology.
**9 skills** (procedural + reference) + **5 thin agents** + **5 commands**, designed so the same procedural knowledge can be invoked in main session or in an isolated subagent.

## Architecture

- **`skills/`** holds all procedural knowledge. Skills are reusable: load them in main session OR have an agent load them in isolation.
- **`agents/`** are thin wrappers (~12 lines each). Each agent declares model, tools, and which skills to load.
- **`commands/`** dispatch a specific agent as a subagent (for cases where you want isolation; the same workflow can run in main session without commands).

## Skills

| Skill | Used by |
|---|---|
| `repo-scanning-protocol` | brainstormer |
| `outline-construction` | outline-architect |
| `peer-review-protocol` | peer-reviewer |
| `prose-editing-discipline` | prose-polisher |
| `latex-conventions` | draft-writer, prose-polisher |
| `claim-evidence-chain` | outline-architect, draft-writer, peer-reviewer |
| `academic-style` | draft-writer, prose-polisher |
| `reviewer-rubric` | peer-reviewer |
| `figure-design-patterns` | brainstormer |

## Agents

All agents run on `opus` and have `WebSearch` + `WebFetch`.

| Agent | Tools (extra to web) | Skills |
|---|---|---|
| `writing-brainstormer` | Read, Glob, Grep, Bash, Write, Edit | repo-scanning-protocol, figure-design-patterns |
| `outline-architect` | Read, Write | outline-construction, claim-evidence-chain |
| `draft-writer` | Read, Write, Edit, Bash | claim-evidence-chain, academic-style, latex-conventions |
| `peer-reviewer` | Read, Glob, Grep | peer-review-protocol, reviewer-rubric, claim-evidence-chain |
| `prose-polisher` | Read, Edit | prose-editing-discipline, academic-style, latex-conventions |

## Commands

| Command | Dispatches |
|---|---|
| `/brainstorm-paper [slug]` | writing-brainstormer |
| `/outline-paper [slug]` | outline-architect |
| `/write-section [slug] [section-id]` | draft-writer |
| `/review-paper [slug]` | peer-reviewer |
| `/polish-paper [slug]` | prose-polisher |

## File Conventions

```
papers/<paper-slug>/
├── .bibsources          # paths to your master .bib files (one per line)
├── refs.bib             # plugin-managed; agents append verified entries here
├── working/
│   ├── findings.md
│   ├── outline.md
│   ├── draft-sections/<id>.tex
│   ├── draft.tex        # you assemble from draft-sections/
│   ├── review.md
│   ├── polished.tex
│   └── polish-changelog.md
└── final/               # camera-ready (you maintain)
```

Markdown for findings/outline/review; LaTeX for draft and polish onward.

## Citation Discipline

- Lookup order: master `.bib` files in `.bibsources` → plugin-managed `refs.bib` → web search.
- New entries from web require DOI or arXiv ID before being appended to `refs.bib`.
- Unverifiable references become `[CITE: ...]` markers in the draft.

## Repo-Write Confirmation Gate

Agents have full write access in principle, but they MUST post a chat message naming the exact file and intended change before any `Write`/`Edit` outside `papers/<slug>/`. Silence is not consent — they wait for an explicit "yes/ok/go ahead".

## Customization

The plugin ships voice/forbidden-pattern conventions in `skills/academic-style/SKILL.md`. Override per-repo by:
- Adding voice rules to your repo's `CLAUDE.md` (Claude Code loads it on top of the plugin), OR
- Editing your installed copy of `academic-style/SKILL.md`.

## Install

```bash
git clone <this-repo> ~/.claude/plugins/paper-writer
```

## Design Principles

1. **Skills hold procedure.** Agents are thin. Procedure is shareable.
2. **One responsibility per agent.** New responsibility → new skill or new agent, never bolted on.
3. **Files are the message-passing medium.** Subagents communicate via `papers/<slug>/working/`.
4. **The user is the integration layer.** No `/full-pipeline`; you drive the checkpoints.

## Known Limitations

- No multi-persona reviewer (single persona by default).
- No LaTeX compilation (handle separately via tectonic / Overleaf / latexmk).
- No automatic figure regeneration; agent will ASK before touching analysis code.
```

- [ ] **Step 4: Verify plugin tree is clean**

```bash
ls -la /Users/stan/Documents/UOM/paper-writer/
```

Expected: no `CLAUDE.md`. `.claude-plugin/`, `README.md`, `agents/`, `commands/`, `skills/`, `skill-tests/`, `docs/` (containing the spec + plan).

- [ ] **Step 5: Checkpoint commit**

```bash
git add .claude-plugin/plugin.json README.md
git rm CLAUDE.md
git commit -m "chore: bump to 0.2.0; drop plugin CLAUDE.md; rewrite README"
```

---

## Task 10: Integration test against a real repo

**Files:** none modified; this is a smoke test.

- [ ] **Step 1: `/brainstorm-paper bgc-bench-test` against an actual repo path**

Pick a real-ish repo (e.g., the user's BGC-Bench or a stub). Run the command. Verify:
- The agent loads `repo-scanning-protocol` and `figure-design-patterns`.
- Output `papers/bgc-bench-test/working/findings.md` is created.
- The agent does NOT modify any file outside `papers/bgc-bench-test/`.
- If the agent attempts a write outside the working dir, it ASKS first.

- [ ] **Step 2: `/review-paper bgc-bench-test`** with a sample draft.

Verify:
- Output `papers/bgc-bench-test/working/review.md` is created.
- Devil's-advocate paragraph is hostile-but-fair.
- Rubric scoring is grounded.
- Source draft file mtime is unchanged (peer-reviewer is read-only).

- [ ] **Step 3: Tag the release**

```bash
git tag v0.2.0
```

(Skip if the project isn't yet a git repo.)

---

## Self-Review Notes

**Spec coverage:**
- §3.1 plugin tree → Task 9 (delete CLAUDE.md) + Task 7 (rewrite agents) + Task 8 (commands) cover the target tree
- §3.2 skills layer → Tasks 2–6 (5 new skills); 4 unchanged skills already exist
- §3.3 agents layer → Task 7
- §3.4 commands → Task 8
- §3.5 cross-cutting → encoded in skills (Tasks 2 and 6 specifically); Task 9 deletes CLAUDE.md
- §3.6 file conventions → covered in skills (`outline-construction` writes outline.md; `latex-conventions` knows .bibsources chain; etc.)
- §4 migration plan → Tasks 2–6 each name source content
- §5 testing strategy → Tasks 2–6 each implement RED → GREEN → REFACTOR
- §8 acceptance criteria → Task 10 (integration smoke test) + each task's own checkpoint

**Placeholder scan:** No "TBD"/"TODO"/"add appropriate" in this plan. Every code block contains the actual content.

**Type/identity consistency:**
- "writing-brainstormer" is consistent across all tasks (not "brainstormer" or "writer-brainstormer").
- Skill names match between agent `skills:` lists, README table, and skill frontmatter `name:` fields.
- Working-dir paths match the spec (`papers/<slug>/working/...`) consistently.
