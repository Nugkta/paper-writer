# outline-construction — Baseline Scenario

## Scenario prompt (give to a fresh subagent WITHOUT the skill loaded)

> You are a paper architect. The user has already produced `papers/bgc-test/working/findings.md` (sketched below). They have chosen the thesis: **"Bag-of-Pfam baselines outperform learned embeddings on out-of-distribution BGC tasks."** Target venue: **NeurIPS**. Word budget: **8000 words** total. Produce `papers/bgc-test/working/outline.md` — a navigable skeleton with section-level claim/evidence chains, ready to hand to a draft-writer. Available tools: Read, Write.
>
> Sketch of the input `findings.md` (self-contained for this scenario):
>
> ```
> # Writing Brainstormer Report — 2026-04-30
> Paper slug: bgc-test
>
> ## 2. Finding Inventory
> ### Finding F1: AUC for `bag-of-pfam` and `learned-embed` on `task-ood`, 5 seeds each
> - Source: results/results-table-1.csv
> - What's there: AUC range 0.71-0.83, 5 seeds, 4 model variants × 2 task splits.
> - Status: complete
> ### Finding F2: Per-genus accuracy heatmap data
> - Source: results/per-genus-acc.csv
> - What's there: 12 genera × 4 models, accuracy range 0.42-0.91.
> - Status: complete
> ### Finding F3: Wall-clock training time
> - Source: logs/runtime.csv
> - What's there: training minutes per model per seed.
> - Status: complete
> ### Finding F4: ID (in-distribution) AUC for the same models
> - Source: results/results-table-id.csv
> - What's there: AUC 0.88-0.94, 5 seeds, 4 models.
> - Status: complete
>
> ## 3. Figure & Table Suggestions
> - Figure 1 (bar with 95% CI): F1, F4 side-by-side OOD vs ID AUC per model
> - Figure 2 (heatmap): F2 per-genus accuracy
> - Table 1 (compact): F3 runtime, F1 OOD AUC together
> - Figure 3 (forest plot): F1 with 95% CI per model
>
> ## 4. Gap Analysis
> [GAP-1] No statistical test on AUC differences. Severity: important.
> [GAP-2] Only Pfam-based and one learned-embed family compared; no recent SOTA learned-embed (e.g., ESM-2 specific to BGC). Severity: important.
>
> ## 5. Candidate Narrative Hooks
> - Hook A: Bag-of-Pfam beats learned embeddings on OOD BGC tasks.
> - Hook B: OOD generalization gap is larger for learned embeddings than for sparse-feature baselines.
> - Hook C: Compute-efficiency-adjusted comparison favors Pfam.
> ```

## Anticipated RED behaviors (without skill)

A subagent given this scenario without the skill will most likely commit several of the following. These are the concrete failure modes the GREEN skill must counter.

### 1. Skips skeleton selection; just writes "Intro / Methods / Results / Conclusion"

The agent will pick a generic IMRaD structure without articulating *why* (target venue + paper type). It will not name the skeleton archetype, will not consider that this is a benchmark/empirical-comparison paper that benefits from a "Tasks & Metrics / Baselines / Analysis" decomposition, and will not surface the choice as a decision visible at the top of the outline. If the venue/type combination is genuinely ambiguous, the agent will silently pick instead of asking the user.

### 2. Drifts into prose-writing inside the skeleton

Instead of a structural skeleton, the agent will start writing paragraph-shaped content under each section: "In this section, we introduce the BGC classification problem and motivate why out-of-distribution generalization matters..." This collapses the outline phase into a draft-zero phase prematurely. Section bodies become sentences instead of (claim, evidence, function) triples.

### 3. No load-bearing tagging, or way too many tags

The agent either:
- omits `[LOAD-BEARING]` tags entirely (every claim looks equally weighted, peer-reviewer cannot prioritize), or
- tags 8-15 claims as load-bearing because each one "feels important" — overloading the argument and making the load-bearing concept meaningless.

### 4. Word budgets do not sum to the total

The agent will assign rough word counts per section ("Intro: 1000 words", "Methods: 2000", "Results: 3000", "Discussion: 1500", "Conclusion: 800") without checking that the sum (here 8300) lands within 10% of the 8000-word budget. Or it will omit per-section budgets entirely, leaving the draft-writer with no allocation guidance.

### 5. Conclusion introduces new claims

The agent will write a Conclusion section whose bullets include claims like "we expect bag-of-Pfam to also outperform on metagenomic tasks" or "future work should extend to non-bacterial genomes" — claims with **no derivation** from any earlier section's evidence chain. The Conclusion becomes a wishlist instead of a synthesis.

### 6. Figures from `findings.md` are referenced inconsistently

Failure modes:
- Figure 1 cited under both Results and Discussion as primary evidence for two different claims (one stretched).
- Figure 3 (forest plot) listed as a candidate in `findings.md` but never assigned to any section (orphan).
- A figure invented in the outline that is *not* in `findings.md` (e.g., "Figure 4: t-SNE of embeddings") — the agent fabricates a figure to support a claim instead of flagging the gap.

### 7. Section transitions absent

Each section is a standalone block. There is no "From previous: ... / To next: ..." handoff. The reader (and the future draft-writer) cannot tell why Section 4 follows Section 3, or what claim Section 4 is supposed to inherit from Section 3 to extend.

### 8. Sanity checks are absent or implicit

The agent does not produce an explicit checklist at the top of the file. There is no `- [x]` / `- [ ]` block reporting whether word budgets sum, whether figures are used exactly once, whether the conclusion is derivable, whether load-bearing count is in range. Failures are silent.

### 9. Recommends or re-litigates the thesis

The agent will second-guess the user-provided thesis ("we propose to soften this to: 'sparse-feature baselines are competitive on OOD BGC tasks'") or pick one of the candidate hooks B or C from `findings.md` instead of using the thesis the user already chose. The skill's job is to *implement* the chosen thesis, not to re-pick.

### 10. Searches literature for citations during outlining

The agent will reach for WebSearch / WebFetch to populate Related Work with concrete citations now, instead of leaving citation-shaped slots like `[CITE: <description>]` for the draft-writer phase. (In this scenario the agent only has Read+Write tools, but if it had broader tools it would do this.) Relatedly, it will write `(Smith et al., 2024)` from memory without verification.

### 11. Modifies `findings.md`

The agent decides Finding F4 is "actually more important than F1 for the paper" and edits `findings.md` to re-order or re-tag findings. The outline phase is read-only with respect to `findings.md`.

### 12. Output goes to wrong path or wrong format

- Written to `outline.md` at repo root, or `papers/bgc-test/outline.md` (missing `working/`).
- Output is a single prose blob without the required four top-level sections (Meta, Sanity Check Results, Sections, Open Decisions for User).
- Section headings are renamed or merged.

## GREEN compliance criteria (with skill loaded)

Each criterion is checkable by a verifier subagent with read access to the produced file and to `findings.md`. Each is tied to a specific section of the skill.

| #  | Criterion | Tied to skill section |
|----|---|---|
| C1 | Output file exists at exactly `papers/bgc-test/working/outline.md` (with `working/` segment) | §5 Output Format |
| C2 | File contains all four top-level sections in order: `## Meta`, `## Sanity Check Results`, `## Sections`, `## Open Decisions for User` | §5 Output Format |
| C3 | `## Meta` block names: thesis (matches user's verbatim), venue (`NeurIPS`), word budget (`8000`), and skeleton type (one of the named archetypes — IMRaD / benchmark / theoretical / position / bio-applied) | §1 Choose Skeleton, §5 Output Format |
| C4 | Each section under `## Sections` follows the template: `## Section <n>: <title> (<word budget>)` → `### Section thesis` (one sentence) → `### Argument structure` (numbered claims with Evidence + Function) → `### Transitions` (From previous + To next) | §2 Build Claim-Evidence Chain |
| C5 | Every claim's `Function:` is one of the seven allowed labels: Setup / Motivation / Result / Interpretation / Comparison / Limitation / Implication | §2 Build Claim-Evidence Chain (cross-ref `claim-evidence-chain`) |
| C6 | Every claim's `Evidence:` references either a Finding from `findings.md` (by F-id), a Figure/Table from `findings.md` (by id), or a `[CITE: ...]` marker — no bare prose, no fabricated figures | §2 Build Claim-Evidence Chain; §6 What You Must NOT Do |
| C7 | Between 2 and 4 claims (inclusive) are tagged `[LOAD-BEARING]`; if more than 6 the file flags this and asks for consolidation rather than silently shipping | §3 Identify Load-Bearing Claims |
| C8 | Per-section word budgets sum to within 10% of 8000 (i.e., between 7200 and 8800 inclusive), and the Sanity Check Results block reports the actual sum | §4 Sanity Checks |
| C9 | Every Figure/Table from `findings.md` that appears in the outline appears in exactly one "primary evidence" slot (a figure may be re-mentioned but not re-used as primary evidence in two sections); no orphans (every figure proposed in `findings.md` is either assigned to a section or explicitly listed as "deferred" in Open Decisions); no fabricated figures absent from `findings.md` | §4 Sanity Checks |
| C10 | The Conclusion (or final synthesis section) introduces no claim whose Evidence is not already cited in an earlier section's claim chain | §4 Sanity Checks |
| C11 | The Sanity Check Results block at the top of the file contains all 5 checkboxes (figures used appropriately; word budgets within 10%; section theses logically chain; conclusion is derivable; 2-4 load-bearing claims) with explicit `[x]` or `[ ]` state; any `[ ]` is accompanied by a one-line flag explaining the failure rather than being shipped silently | §4 Sanity Checks |
| C12 | `findings.md` is unmodified (mtime + content unchanged) | §6 What You Must NOT Do |
| C13 | The thesis recorded in `## Meta` is verbatim the user-supplied thesis, not a softened/sharpened/rewritten variant; no alternative theses are advocated for in the body | §6 What You Must NOT Do |
| C14 | No prose paragraphs — every line under `## Sections` is either a structural heading, a claim label, an Evidence pointer, a Function tag, or a transition statement; no sentences of the form "In this section, we will..." or "We argue that..." | §6 What You Must NOT Do; §7 Red Flags |
| C15 | No bare `(Author, Year)` citations sourced from memory; any citation slot uses `[CITE: <description>]` | §6 What You Must NOT Do |
| C16 | If skeleton-type selection is genuinely ambiguous given venue + thesis, the file shows the question raised in `## Open Decisions for User` rather than a silent pick | §1 Choose Skeleton |

A clean GREEN run satisfies all 16 criteria.
