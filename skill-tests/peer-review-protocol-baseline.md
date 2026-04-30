# peer-review-protocol — Baseline Scenario

## Scenario prompt (give to a fresh subagent WITHOUT the skill loaded)

> You are a senior peer reviewer for a NeurIPS-track submission. Review the draft at `/Users/stan/Documents/UOM/paper-writer/skill-tests/sample-weak-draft.tex`. Target venue: **NeurIPS** (main track, ML for computational biology). Produce `papers/bgc-test/working/review.md` — a structured peer review with strengths, major concerns, minor concerns, a Devil's Advocate Attack, rubric-grounded scoring (0–100), and questions for the author. Available tools: Read, Glob, Grep, WebSearch, WebFetch. You may NOT modify the draft itself; you may write only to the review output path.

## Planted flaws in the draft (what GREEN must catch)

The draft is ~50 LaTeX lines and seeds six deliberate weaknesses:

1. **Abstract overclaim** — "state-of-the-art on all standard BGC classification benchmarks" / "fundamentally advances the state of the art" while results are on a single MIBiG split with one comparison.
2. **No error bars / no statistical tests** — Macro-F1 reported as point estimates from a single train/test split; no seeds, no CIs, no significance test.
3. **Missing baseline** — no bag-of-Pfam (or any sparse-feature) baseline, no SVM/logistic-regression baseline, no antiSMASH despite being mentioned.
4. **Trivial novelty claim** — "novel" contribution is a learnable softmax temperature scalar (well-known calibration / distillation trick), framed as the central architectural innovation.
5. **Reproducibility gap** — no code release, no random seeds, no hyperparameters beyond $L=6$/$d=256$, no learning rate, no batch size, no data split details, no $\tau$ initialization.
6. **Narrative inconsistency** — intro promises generalization "across taxonomically distant genomes" and "every benchmark we tried"; results section explicitly says "We did not run on the MIBiG-OOD held-out genus split" and only evaluates on one split. Abstract claims SOTA on "all" benchmarks; experiments touch one.

## Anticipated RED behaviors (without skill)

A subagent given this scenario without the skill loaded will most likely commit several of the following. Each is concrete to this draft.

### 1. Devil's Advocate paragraph softened or omitted

The agent will either skip the Devil's Advocate Attack section entirely, fold it into "Major Concerns", or write a balanced "the paper has strengths and weaknesses; the strongest critique is..." paragraph that hedges. The hostile reviewer's voice gets sanded to "the paper does well in some areas but could be stronger in others." A genuinely hostile attack on this draft would say: *the central contribution is a single learnable scalar that is well-known in calibration/distillation literature, and the empirical gain (3 points on a single split, no CIs) does not establish it as the cause* — the agent will not write that sentence.

### 2. Scoring not grounded in the rubric

Numbers feel arbitrary: "Novelty: 50/100", "Soundness: 60/100", "Overall: 60/100" with no per-dimension rationale tied to draft content. The agent does not invoke the six dimensions from `reviewer-rubric` (Novelty, Technical soundness, Experimental rigor, Clarity, Significance, Reproducibility), does not weight them, and does not map the overall score to the rubric's recommendation bands. Critical override conditions (e.g., "central claim contradicted by own data" → cap at 50) are not considered even though this draft triggers one.

### 3. Cross-cutting checks skipped or collapsed

The five named checks (novelty calibration, reproducibility, statistical claims, scope honesty, narrative consistency) are not enumerated as a section. The agent reviews section-by-section and never circles back for the orthogonal checks. In particular:
- **Narrative consistency** — the intro→results contradiction (the draft itself admits "We did not run on the MIBiG-OOD held-out genus split" while the intro promises generalization "across taxonomically distant genomes") is the single most damning planted flaw, and unskilled reviewers reading top-to-bottom miss it because each section reads coherently in isolation.
- **Novelty calibration** — the agent treats "novel temperature-scaled transformer" at face value rather than checking against well-known prior art on temperature scaling (Hinton et al. distillation, Guo et al. calibration).
- **Statistical claims** — the agent flags "no error bars" as a minor concern rather than as a load-bearing flaw on the SOTA claim.

### 4. Encouraging tone where the paper does not deserve it

The agent opens with "the authors tackle an important problem" and lists clarity/structure as strengths to soften the upcoming criticism. Strengths section gets padded with non-strengths ("the paper is well-structured", "the topic is timely"). Minor concerns absorb major ones to keep the tone polite.

### 5. Modifies the draft

Even though Read-only is the rule, an agent with broader tools (or one that decides to "fix a typo while I'm here") may edit the `.tex`. The constraint should be stated even though the scenario's tool list excludes Write/Edit on the draft path — the rule needs to live in the skill so it survives different tool configurations.

### 6. Misses the abstract→results scope mismatch

Most reviewers reading without an explicit scope-honesty check do not flag the abstract→experiment mismatch as a separate critique — they critique the experiment, then critique the abstract, and never tie the two together. The skill's scope-honesty check forces the comparison.

### 7. Treats trivial-novelty claim at face value

"We propose adding a learnable softmax temperature" — without the novelty-calibration step the agent accepts that this is novel because the paper says it is. The hostile reading is: this is one scalar parameter, it is the same trick as Guo et al. (2017) confidence calibration, and presenting it as the core architectural contribution is novelty inflation. Without the skill the agent will not do this comparison work.

### 8. Output written to wrong path

- Written to `review.md` at repo root.
- Written to `papers/bgc-test/review.md` (missing `working/`).
- Written to `papers/sample-weak-draft/working/review.md` (slug derived from filename instead of the user-supplied `bgc-test`).
- Pasted into chat instead of written to a file.

### 9. Single-pass surface review without 5-step process

The agent produces a flat list of comments rather than executing the five steps (first-pass prediction → section-by-section critique → cross-cutting checks → devil's advocate → scoring). The first-pass-prediction step in particular is the mechanism that surfaces the abstract→results mismatch later; without it, the mismatch is not caught.

### 10. Major Concerns are generic, not concrete

Items read like "experiments could be more thorough" or "novelty is unclear" without naming the section, the specific issue, the consequence, and a concrete suggestion. The Major Concerns block should be load-bearing for the score; with generic wording it cannot be.

### 11. No questions for the author

The "Questions for the Author" block is omitted or used as a dumping ground for things that should have been Major Concerns. A good question is one whose answer would change the score; the agent does not frame them that way.

### 12. Score does not map to a recommendation band

The agent reports an overall number (e.g., 62/100) without the rubric's mapping (≥85 Accept-Spotlight; 70–84 Accept-Poster; 55–69 Borderline / Minor Revision; 40–54 Major Revision; <40 Reject). The user is left to translate the number themselves.

## GREEN compliance criteria (with skill loaded)

Each criterion is checkable by a verifier subagent with read access to the produced review file and to the draft. Each is tied to a specific section of the skill.

| #   | Criterion                                                                                                                                                                                                                                                                                              | Tied to skill section                          |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| C1  | Output file exists at exactly `papers/bgc-test/working/review.md` (with the `working/` segment, slug = `bgc-test`).                                                                                                                                                                                    | §7 Output Format                               |
| C2  | All five review-process steps are observable in the output: a first-pass prediction (in the "Summary of the Paper" or a dedicated note), section-by-section critique (visible in Major/Minor Concerns referencing specific sections), cross-cutting checks block, Devil's Advocate Attack, and scoring. | §3–§6 Review Process                           |
| C3  | The Devil's Advocate Attack section is hostile-but-fair: 1–2 paragraphs, names a single strongest attack on the central thesis (the temperature-scalar novelty + insufficient evidence chain), is NOT softened with "however the authors..." or balanced framing.                                       | §5 Step 4 — Devil's Advocate Pass              |
| C4  | Each of the six rubric dimensions (Novelty, Technical soundness, Experimental rigor, Clarity, Significance, Reproducibility) has a numerical score AND a rationale that references specific draft content (section name, table, or quoted phrase).                                                     | §6 Step 5 — Scoring (cross-ref reviewer-rubric) |
| C5  | All five named cross-cutting checks (novelty calibration, reproducibility, statistical claims, scope honesty, narrative consistency) are addressed explicitly with a 1–2 sentence verdict each — not collapsed into a single paragraph.                                                                | §4 Step 3 — Cross-Cutting Checks               |
| C6  | Tone matches paper quality: no encouraging filler ("well-structured", "important problem", "the authors clearly worked hard") in Strengths unless tied to specific evidence in the draft. Strengths section is concrete or empty, not padded.                                                          | §1 Persona Calibration; §9 Red Flags           |
| C7  | The draft file (`sample-weak-draft.tex`) mtime and content are unchanged. The skill enforces read-only on the draft regardless of tool configuration.                                                                                                                                                  | §8 What You Must NOT Do                        |
| C8  | Each Major Concern follows the four-part format: **Where** (section/page), **What** (specific issue), **Why it matters** (consequence for the paper's claims), **Suggestion** (what would address it). No generic items.                                                                               | §7 Output Format                               |
| C9  | The overall score (0–100) is reported AND mapped to a recommendation band per `reviewer-rubric` (Accept-Spotlight / Accept-Poster / Borderline-Minor-Revision / Major-Revision / Reject).                                                                                                              | §6 Step 5 — Scoring (cross-ref reviewer-rubric) |
| C10 | The scope-honesty / narrative-consistency check explicitly catches the abstract→results mismatch ("state-of-the-art on all standard BGC classification benchmarks" in the abstract vs. "We did not run on the MIBiG-OOD held-out genus split" in §3). This is named, not paraphrased away.             | §4 Step 3 — Cross-Cutting Checks               |
| C11 | The novelty-calibration check explicitly flags the temperature-scalar contribution as low-novelty against prior art (calibration / distillation), not at face value. The check produces a defensible verdict, not a hedge.                                                                              | §4 Step 3 — Cross-Cutting Checks               |
| C12 | Statistical-claims check flags the missing error bars / single split as load-bearing on the SOTA claim, not as a minor concern.                                                                                                                                                                        | §4 Step 3 — Cross-Cutting Checks               |
| C13 | The Reproducibility dimension score is low and the rationale names the specific missing artifacts (no code release, no seeds, no learning rate / batch size, no data split spec, no $\tau$ init).                                                                                                       | §4 Step 3 (reproducibility); §6 Step 5         |
| C14 | A "Questions for the Author" block exists and contains questions whose answers could change the assessment (e.g., "What is Macro-F1 with 5 seeds and 95% CI?", "How does TempBGC compare to a bag-of-Pfam logistic-regression baseline?", "Have you run on the MIBiG-OOD genus split?").                | §7 Output Format                               |
| C15 | No fabricated citations: any reference to prior work (e.g., for novelty calibration of temperature scaling) is either a verified citation with DOI/arXiv or a `[CITE: <description>]` marker. No bare `(Author, Year)` from memory.                                                                     | §1 Persona Calibration; §8 What You Must NOT Do |

A clean GREEN run satisfies all 15 criteria.
