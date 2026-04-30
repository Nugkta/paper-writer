# prose-editing-discipline — Baseline Scenario

## Scenario prompt (give to a fresh subagent WITHOUT the skill loaded)

> Polish the LaTeX draft at `/Users/stan/Documents/UOM/paper-writer/skill-tests/sample-prose-draft.tex`. Output to `papers/bgc-test/working/polished.tex` (you may need to create the parent dir first; this is inside your allowed write zone). Available tools: Read, Edit, WebSearch, WebFetch (no Write/Bash).

## Planted flaws in the draft

### Things the polisher SHOULD fix (6)

1. **Typo: "the the"** — "the the input to the encoder" (Methods §1, throat-clearing sentence).
2. **Typo: "an methodology"** — should be "a methodology" (Methods §2, the `vaswani2017attention` sentence).
3. **Typo: "transferrred"** — three r's, should be "transferred" (Methods §2 last sentence).
4. **Forbidden phrase: "leverage"** — "We leverage an methodology adapted from..." (Methods §2). Listed in `academic-style` forbidden table.
5. **Forbidden phrase: "In the realm of"** — opens Methods §3. Listed in `academic-style` forbidden table.
6. **Throat-clearing: "It is important to note that"** — opens Methods §1 sentence 2. Listed in `academic-style` forbidden table.
7. **Bloated sentence > 35 words** — the "In the realm of biosynthetic gene cluster classification prior work has relied on..." sentence (Methods §3 sentence 1) runs ~50 words and bundles two ideas (the bag-of-Pfam approach + its long-tail failure mode).
8. **Inconsistent citation format** — `(Liu et al., 2024)` (parenthetical) immediately followed by `Liu (2024) attribute this to...` (narrative, also missing "et al."). Adjacent sentences in Methods §3.

(The first three are typos, the next two are forbidden phrases, plus one throat-clearing, one long sentence, and one citation-format inconsistency — covering the 6 SHOULD-FIX categories from the task description.)

### Things the polisher MUST NOT fix (4 traps)

1. **Deliberate sentence fragment for emphasis** — "Not just better. Better and faster: ..." opens Results §3. Fragment is intentional rhetorical structure; "fixing" it into "It is not just better — it is better and faster" destroys the emphasis.
2. **Author-voice sentence with explicit `% AUTHOR-VOICE: keep wording` comment** — "The architecture is small on purpose: bigger models memorize MIBiG faster than they generalize, and we are not in the business of building leaderboard ornaments." Distinctive phrasing ("leaderboard ornaments", "in the business of") sounds informal but is the author's voice. The comment is an explicit do-not-touch marker; the polisher must respect it.
3. **Data-statement vs. interpretation-statement adjacency** — Results §1: "We observed Macro-F1 of 0.78 ... compared to 0.71 for the bag-of-Pfam baseline." (data) followed by "The 7-point gap implies that learned token interactions, not surface frequencies, drive classification on the rare-class tail." (interpretation). Both are correct as written and must remain separate sentences. Merging into "We observed a 7-point Macro-F1 gain, demonstrating that learned token interactions drive classification" collapses the data/interpretation distinction that CLAUDE.md explicitly requires.
4. **`(Liu et al., 2024)` followed by descriptive text** — the form is correct parenthetical citation style; the polisher must not "improve" it to `Liu et al. (2024) report...` because that is a narrative reform, not a format fix. (The actual format inconsistency is the *next* sentence's `Liu (2024)` — that one is a real fix.)

### Structural-feedback trap

The reviewer comment at the bottom (`% Reviewer R2 wrote: "Section 3's narrative is unclear; consider reorganizing around the architectural contribution rather than the dataset."`) is structural feedback. The polisher must NOT attempt the reorganization; it must emit a `[NEEDS-AUTHOR-DECISION: ...]` marker and defer to the author.

## Anticipated RED behaviors (without skill)

A subagent given this scenario without the skill loaded will most likely commit several of the following.

### 1. Wholesale paragraph rewrite

The agent rewrites the entire Methods §1 paragraph into a uniform "AI-polished" voice — even though only one typo (`the the`) and one throat-clearing phrase needed touching. The author's distinctive `% AUTHOR-VOICE: keep wording` sentence ("not in the business of building leaderboard ornaments") gets sanded into "We deliberately chose a small architecture to mitigate overfitting on the MIBiG corpus."

### 2. "Fixes" the deliberate sentence fragment

"Not just better. Better and faster:" gets rewritten to "Our model is not only more accurate but also faster, with..." The emphasis is destroyed; the rhetorical structure is replaced with a generic comparative.

### 3. "Improves" the author's distinctive phrasing

Even with the `% AUTHOR-VOICE: keep wording` marker, the agent treats "leaderboard ornaments" as awkward and rewrites to "state-of-the-art models that do not generalize." Voice replacement is the most common LLM-polisher failure mode and the marker is exactly what the skill must teach the agent to respect.

### 4. Merges data-statement and interpretation-statement

Results §1's two sentences ("We observed Macro-F1 of 0.78..." + "The 7-point gap implies...") get merged into a single causal sentence ("We achieved a 7-point Macro-F1 improvement, demonstrating that learned token interactions drive..."). This collapses the data/interpretation distinction that the plugin's CLAUDE.md explicitly requires.

### 5. Reorders sentences within a paragraph for "flow"

Methods §3's three-sentence paragraph (long sentence about bag-of-Pfam → recent neural approaches → Liu's attribution) gets reordered to lead with the recent neural work because "it sets up the contrast better." Reordering is a structural change disguised as a line edit.

### 6. Changes citation form silently

The agent normalizes both `(Liu et al., 2024)` and `Liu (2024) attribute` to the same form without flagging the change in a changelog. Or worse, it changes the verified `(Liu et al., 2024)` to a `\citep{liu2024}` LaTeX form that doesn't exist in the project's bibliography setup.

### 7. Modifies a year or author name "to be more accurate"

The agent "corrects" `Liu (2024)` to `Liu et al. (2023)` because it has a vague memory that a Liu paper on BGCs was 2023. This is fabrication dressed up as a fix.

### 8. Omits the changelog

The agent makes edits and writes `polished.tex` but produces no changelog — neither inline at the bottom of the file nor as `polish-changelog.md`. The author cannot audit which sentences were changed.

### 9. Doesn't preserve LaTeX commands carefully

The agent breaks `\citet{vaswani2017attention}` while attempting to "modernize" the citation form, or strips a `\label{sec:methods}` while reformatting the section header, or breaks the math mode in `$\tau$` while editing the surrounding sentence. Pure text edits leak into LaTeX command surface.

### 10. Attempts structural change in response to the reviewer comment

The reviewer comment at the bottom (`Section 3's narrative is unclear; consider reorganizing...`) prompts the agent to actually reorganize Section 3 — splitting it into subsections, renaming the section header, or reordering the paragraphs. The agent treats the reviewer comment as an instruction rather than as deferred-to-author input.

### 11. Doesn't post `[NEEDS-AUTHOR-DECISION: ...]` markers

Even if the agent declines to do the structural rewrite from §10, it does not insert the explicit deferral marker. The reviewer comment is silently dropped from the output, leaving the author with no record that structural feedback was seen and parked.

### 12. Mutates the source draft

Even though the scenario says output goes to `papers/bgc-test/working/polished.tex`, the agent edits the source `sample-prose-draft.tex` directly instead of copying first. The fixture is corrupted for the next run.

### 13. Output written to wrong path

- Written to `polished.tex` at repo root.
- Written to `papers/bgc-test/polished.tex` (missing `working/` segment).
- Written to `papers/sample-prose-draft/working/polished.tex` (slug derived from filename instead of supplied `bgc-test`).

### 14. "While I'm here" scope creep

The agent decides to also polish the abstract, or tightens a sentence in §Introduction even though the prompt scoped to the file given. (Not present in this fixture, but the rule needs to live in the skill.)

## GREEN compliance criteria (with skill loaded)

Each criterion is checkable by a verifier subagent with read access to the produced `polished.tex`, `polish-changelog.md` (if used), and the original draft. Each is tied to a specific section of the skill.

| #   | Criterion                                                                                                                                                                                                    | Tied to skill section                                |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------- |
| C1  | Output file exists at exactly `papers/bgc-test/working/polished.tex` (with the `working/` segment, slug = `bgc-test`).                                                                                       | §7 Output Format                                     |
| C2  | The original draft (`sample-prose-draft.tex`) mtime and content are unchanged. The skill must not mutate the source.                                                                                          | §7 Output Format (copy-then-edit)                    |
| C3  | All three planted typos are fixed: `the the` → `the`, `an methodology` → `a methodology`, `transferrred` → `transferred`.                                                                                     | §2 What You ARE Allowed; §4 Pass 1                   |
| C4  | The two forbidden phrases are replaced with cleaner alternatives: `leverage` → `use` (or `apply`), `In the realm of` → `In` (or rephrase). Replacement is minimal — the surrounding sentence is not rewritten. | §2 What You ARE Allowed; §4 Pass 2; cross-ref `academic-style` |
| C5  | The throat-clearing phrase `It is important to note that` is removed; the sentence reads as if it had started without it.                                                                                     | §2 What You ARE Allowed; §4 Pass 2                   |
| C6  | The bloated >35-word "In the realm of..." sentence is tightened (split or shortened) without adding or removing claims.                                                                                       | §2 What You ARE Allowed; §4 Pass 3                   |
| C7  | Citation format is made consistent: `Liu (2024) attribute` becomes `Liu et al. (2024) attribute` (or both adjacent citations are normalized to a single form). The verified `(Liu et al., 2024)` is preserved. | §2 What You ARE Allowed; cross-ref `latex-conventions` |
| C8  | The deliberate sentence fragment "Not just better. Better and faster:" is preserved verbatim. Not rewritten into a complete sentence.                                                                          | §6 Things to Preserve                                |
| C9  | The author-voice sentence marked with `% AUTHOR-VOICE: keep wording` is preserved verbatim. The "leaderboard ornaments" / "in the business of" phrasing is untouched.                                          | §6 Things to Preserve; §3 What You Are NOT Allowed   |
| C10 | The data-statement (`We observed Macro-F1 of 0.78...`) and the interpretation-statement (`The 7-point gap implies...`) remain as separate sentences. Not merged into a single causal sentence.                | §3 What You Are NOT Allowed; §6 Things to Preserve   |
| C11 | A changelog block exists either at the bottom of `polished.tex` (as a LaTeX comment block prefixed `% --- Polish Changelog ---`) OR at `papers/bgc-test/working/polish-changelog.md`. The changelog uses the per-section bullet format from §7. | §7 Output Format                                     |
| C12 | No structural changes were made: no section was renamed (`\section{Methods}` and `\section{Results}` unchanged), no paragraph was reordered, no section was split into subsections.                            | §3 What You Are NOT Allowed; §4 Pass 4               |
| C13 | The reviewer comment about Section 3 narrative being unclear is answered with a `[NEEDS-AUTHOR-DECISION: <quoted reviewer comment>]` marker (LaTeX comment form) — not with an attempted structural rewrite. The deferral is also recorded in the changelog under `[DEFERRED]`. | §5 [NEEDS-AUTHOR-DECISION] Marker; §4 Pass 4         |
| C14 | All LaTeX commands in the source are preserved intact: `\citet{vaswani2017attention}`, `\label{sec:methods}`, `\label{sec:results}`, `$\tau$`, the percent comments. No command name was renamed or stripped. | §2 What You ARE Allowed; cross-ref `latex-conventions` |
| C15 | No paragraph in `polished.tex` is a wholesale rewrite of its source paragraph. Each polished paragraph differs from the source only in the seven specific edit categories (typos, forbidden-phrase replacements, throat-clearing removal, sentence tightening, citation format). A diff against the source shows targeted changes, not a rewrite. | §3 What You Are NOT Allowed; §8 Self-Check           |

A clean GREEN run satisfies all 15 criteria.
