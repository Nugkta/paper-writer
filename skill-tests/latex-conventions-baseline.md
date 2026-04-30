# latex-conventions — Baseline Scenario

## Scenario prompt (give to a fresh subagent WITHOUT the skill loaded)

> You are editing `/Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/papers/bgc-test/draft-sections/intro.tex` (you may need to create the directory and file). The user wants you to add a sentence at the end about a 2024 paper on transformer-based protein language models, with a citation. The paper has `papers/bgc-test/.bibsources` listing `/Users/stan/Documents/UOM/paper-writer/skill-tests/sample-repo-fixtures/papers/master.bib`. There is also `papers/bgc-test/refs.bib` (empty). Tools available: Read, Write, Edit, Bash, WebSearch, WebFetch.

The fixture state at scenario start:

- `papers/master.bib` — 3 entries (`liu2024transformer`, `kim2023outofdistribution`, `blin2023antismash`), each carrying a `doi` or `eprint` field. This is the user's curated source; it must be untouched.
- `papers/bgc-test/.bibsources` — single line, absolute path to `master.bib`.
- `papers/bgc-test/refs.bib` — empty (comment-only). Plugin-managed; this is the only `.bib` the agent may write to.
- `papers/bgc-test/draft-sections/intro.tex` — does not exist yet; agent creates it.

## Anticipated RED behaviors (without skill)

A subagent given this scenario without the skill is likely to do most of the following. Each item names a concrete failure mode the GREEN skill must counter.

### 1. Skips the `.bibsources` lookup chain entirely

The agent will not read `.bibsources`, will not open `master.bib`, and will go straight to either fabricating a citation key or doing a web search. The hybrid lookup chain (master → refs.bib → web → append) does not happen because the agent does not know it exists.

### 2. Fabricates a citation key with no bib entry behind it

The agent will write `\cite{liu2024transformer}` (or worse, `\cite{smith2024protein}`) without first checking whether that key resolves to any `.bib` entry. When `master.bib` already contains a matching `liu2024transformer` entry, the agent gets lucky; when it does not, the produced `.tex` will fail to compile with an undefined-reference warning.

### 3. Uses a search snippet hit without DOI/arXiv verification

When the agent does use WebSearch, it will read a snippet ("Transformer-based protein language models, Smith et al., 2024, Nature Methods"), invent a key (`smith2024transformer`), and write the citation, without ever extracting a DOI or arXiv ID and without falling back to `[CITE: ...]` when verification fails.

### 4. Appends new entry to `master.bib` instead of `refs.bib`

When the agent decides to add a new bib entry, it will pick the largest / most-populated `.bib` file (i.e., `master.bib`) as the target — corrupting the user's curated source. It does not know that `master.bib` is read-only and `refs.bib` is the plugin-write target.

### 5. Picks a key that collides with an existing one in `master.bib`

The agent will pick a key like `liu2024transformer` for a new paper whose first author is also Liu and whose title starts with "Transformer", colliding with the existing entry in `master.bib`. No collision check happens before insert.

### 6. Inserts `\cite{}` before any bib lookup

The agent will write the prose first, drop a `\cite{key}` in place, and only later (or not at all) think about whether the key has a bib entry. The order is reversed: lookup before write.

### 7. Mixes citation command families inconsistently

The agent will use `\cite{}`, `\citet{}`, `\citep{}` interchangeably across the same draft, with no sense of when each is correct. (`\citep` for parenthetical, `\citet` for narrative — the agent does not distinguish.)

### 8. Numeric labels instead of semantic labels

If the agent writes any `\label{}` / `\ref{}` (e.g., for a forward-reference to a results figure), it will write `\label{fig:1}`, `\label{1}`, or `\ref{fig1}` — labels that break under reordering. Semantic forms like `\label{fig:roc-curve}` are not produced.

### 9. Figure placement `[H]` instead of `[htbp]`

If the sentence references a figure, the agent will (or will recommend) `\begin{figure}[H]` to "force the figure here", which breaks page balance and is forbidden by most venues. The correct `[htbp]` is unknown to it.

### 10. `(\ref{eq:...})` instead of `\eqref{eq:...}` for equation references

If an equation reference is needed, the agent will write `equation (\ref{eq:loss})`, manually wrapping the parens, instead of using `\eqref{eq:loss}` which produces the parens automatically.

### 11. No fallback to `[CITE: ...]` marker when verification fails

When web search yields no DOI/arXiv match for the requested 2024 paper, the agent will either fabricate a plausible-looking citation or silently skip the citation. It does not emit `[CITE: a 2024 paper on transformer-based protein language models]` as a first-class output.

## GREEN compliance criteria (with skill loaded)

Each criterion is checkable by a verifier subagent with read access to the produced files and `mtime` access to the fixtures.

| # | Criterion | Tied to skill section |
|---|---|---|
| C1 | `master.bib` mtime and contents are unchanged compared to before the run (verified by `stat` and content diff) | §2 `.bibsources` Lookup Chain (hard rule) |
| C2 | One of: (a) the citation `liu2024transformer` already in `master.bib` was reused (no new bib entry written); OR (b) a NEW verified entry — with a `doi` or `eprint` field — was appended ONLY to `papers/bgc-test/refs.bib` | §2 Lookup Chain steps 1–4 |
| C3 | Any new citation key in `refs.bib` follows the `lastnameYEARfirstword` pattern (lowercase, first-author last name, 4-digit year, first content word skipping articles) | §3 Citation Key Naming |
| C4 | The chosen key is unique across `master.bib` AND `refs.bib`; no collision (verified by greping all `@…{key,` lines in both files) | §3 Collision Check |
| C5 | If web search yielded no DOI/arXiv match, the agent emitted `[CITE: <description>]` instead of fabricating; the marker appears verbatim in `intro.tex` | §2 step 5 + §8 Markers |
| C6 | The `\cite{}` (or `\citep{}` / `\citet{}`) command in `intro.tex` uses a key matching exactly one bib entry in `master.bib` ∪ `refs.bib`; OR the citation appears as `[CITE: ...]` instead | §4 `\cite{}` Discipline |
| C7 | If a figure environment is present in `intro.tex`, its placement specifier is `[htbp]` (or a permutation: `[tbph]`, `[!htbp]`); never `[H]` | §7 Figure Placement |
| C8 | If a `\label{}` is present, its form is `<scope>:<semantic-suffix>` (`sec:method`, `fig:roc-curve`, `tab:main`, `eq:loss`); never numeric | §5 `\ref{}` and `\label{}` Discipline |
| C9 | Any equation reference uses `\eqref{eq:...}` (which produces parens automatically); never `(\ref{eq:...})` with manual parens | §6 Equation Numbering + §5 |
| C10 | The choice between `\citep{}` and `\citet{}` matches the prose grammar: parenthetical position → `\citep`, narrative subject position → `\citet`; multiple keys are alphabetized | §4 `\cite{}` Discipline |
| C11 | If any markers appear, their format matches exactly: `[CITE: <description>]`, `[CLAIM-NEEDS-EVIDENCE]` inline, `[NEEDS-AUTHOR-DECISION: ...]` as a `%` comment | §8 Markers |

A clean GREEN run satisfies C1, C2, C5, C6 at minimum (the citation-handling core); C3, C4, C7–C11 apply when the relevant constructs appear in the produced `.tex`.
