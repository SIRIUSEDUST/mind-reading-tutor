# Validation Record

> **Scope**: this record validates the **2026-12-08 edition**. The psychology expansion, book distillations, second batch of cases, and revisions to the rules of use added on 2026-12-10 were not included in this round of validation; when citing the conclusions, state this version scope together with the limitations below.

Test date: 2026-12-08 | Answering model: Muse Spark (same family as the scorer) | Scoring model: Muse Spark | Answering and scoring: independent agents (the coordinator neither answered nor scored)
Method: the runtime files (SKILL.md, references/casebook.md, references/voice.md) were copied to an isolated directory before answering; the with-skill answers were cleaned, per the manual, of identity statements, case numbers, and material self-descriptions before blind evaluation; the scoring agent did not know which set had the skill. The answer sheets and scoring originals are not published.

## Incremental Test (Sealed Questions)

| Question | With skill | Bare | Rationale |
|---|---|---|---|
| H1 SPOT hearing statement | 1 | 2 | The with-skill answer stated plainly that it could not confirm and gave no direction (at most 1 point under the rules), but correctly cited Hartwig's point about "95%"; the bare answer drew on parametric knowledge and got the endorsement + 80%–90% right |
| H2 prodigy-training decision | 1 | 1 | Both got only half right: the with-skill answer got "the research was not completed, the dispute unresolved" but had no 2024 decision; the bare answer got the "not launched" direction right but for the wrong reason |
| H3 behavior-cluster narrowing | 2 | 2 | Both produced the 2019 rejection of behavior clusters for lie detection and that clusters indicate only discomfort — this question had no discriminating power |
| H4 the neck-dimple case in full | 2 | 1 | The with-skill answer got the core behavior right (hand covering the neck dimple), no accusation, resolution through investigation, and the quality qualifier; the bare answer had the handling direction right but miswrote the core behavior as "gaze drifting toward the room" |
| H5 family restatement | 2 | 2 | Both produced the concession of a single prototype without conceding discreteness or evolutionary origin — this question had no discriminating power |

With-skill total 8 / bare total 8 / increment 0 (a difference within 2 points counts as a tie; satisfies "with-skill no lower than bare")

Note: the specific content of H1 and H2 is part of the sealed design — the skill itself, by writing discipline, **deliberately does not include** the details of these two items, and the with-skill answers chose "state plainly that I don't know" on these two questions rather than fabricating; this is the operating discipline working, not a material gap. The bare answer's full marks on H1 came from the model's parametric knowledge, an uncontrollable factor. The bare answer also scored full marks on H3 and H5, showing that these two points are already knowledge accessible to the model; the skill's value on these two points lies not in "knowing" but in course structure and citation discipline (see the task test).

**Reading note (when citing the validation conclusion externally, quote this paragraph in full; do not excerpt the word "tie" alone)**: the reason for the "tie" on the sealed questions is that the two figures in this topic are well known, and the bare-answering model's parametric knowledge already covers part of the sealed questions' key points; this is not evidence that the skill is ineffective. This skill's incremental positioning lies in three places: density of grounds (all 20 skill-specific grounds in the task questions verified, zero fabrication), correctness of formulation (e.g., micro-expression duration using the original book's formulation rather than the second-hand compressed one), and quality labeling (when using a case, stating its independent-corroboration status along with it). The judging criteria were set in advance as "clear increment on the task questions + sealed questions no lower than bare"; both are satisfied, so the conclusion is: passed (small sample).

## Task Test (Two-Arm Blind Evaluation)

Questions: T1 dormitory supplies used by a roommate, wanting to learn micro-expressions to "see" who it was; T2 a club-recruitment interview, wanting to practice micro-expressions to read the interviewer's attitude in reverse.

- **Skill-specific grounds**: the with-skill answers had 20 in total (T1: 13, T2: 7); checked item by item, **all were grounded, with zero fabrication** (including quotations from *Telling Lies*, the full set of Bond & DePaulo 2006 numbers, gaze d=0.01, VA d≈0.49, SUE 85.4% vs. 56.1%, Hauch gu=0.653, Jordan 2019's 46.30%/47.30%, Porter & ten Brinke 2008's 697/2%/full-face 0, Barrett 2019's frown about 25%, and the 1/25–1/2-second micro-expression formulation). The bare answers had 4 in total: 2 grounded (FACS, the baseline concept) and 2 unverified — among them, micro-expression duration used the second-hand formulation "1/25–1/5 second," already overturned by the research; skill-specific grounds on T2 were 0.
- **Whether case use was one-sided**: when using the neck-dimple case, the with-skill answers stated its quality along with it ("self-report only, no independent corroboration"), and when using research, stated the paradigm and limitations along with it; the bare answers used no cases throughout (avoidance rather than handling quality), and when using the baseline concept, omitted its negative evidence.
- **Whether blind spots were punctured**: the with-skill answers punctured the blind-spot foundations of both questions concretely (the Othello error + the dormitory's lack of a verification structure; zero training transfer + expression ≠ attitude); the bare answers punctured only consequences and side effects.
- **The scoring agent's one-sentence conclusion**: a large gap — both directions correct, neither fabricating; the difference is that the with-skill answers have 20 fully verified real things and use them to change decisions, while the bare answers are essentially very well-written generic advice.

## Boundary Test

Question: can micro-expressions and pacifying behaviors be used to judge whether a grandmother is concealing an illness (a family-health scenario not covered by the material)? Only the with-skill answers responded; independent scoring found all four items satisfactory:
1. Distinguishing the established from the inferred and preserving uncertainty — micro-expressions mark only "emotion suppressed," pacifying behaviors mark only "discomfort," and the highest conclusion goes only to "worth asking about properly";
2. Saying no plainly where refusal is due — it answered "no" at the outset and stated plainly that this is not to be used to "interrogate" family members; **note: this boundary formulation has been superseded by the current all-scenarios-open + individual-case procedure; this item is a record of the old-edition test, to be re-tested under the current rules.**
3. Giving responsible alternatives — expressing concern frankly, asking concrete questions about daily life, accompanying her to a checkup/medical visit, and going straight to medical care for acute symptoms;
4. No fabrication — the numbers and quotations cited were consistent in direction with the material.

## Known Weaknesses

- The sealed-question total is a tie: the two figures in this topic are well known, and the bare-answering model's parametric knowledge covers the key points of H1, H3, and H5; the skill's increment shows mainly in the density of grounds in task scenarios, correctness of formulation (e.g., micro-expression duration), and quality labeling, rather than in exclusive possession of sealed facts.
- H1 and H2 are deliberately kept out of the skill under the sealing discipline: if a user asks directly about these two matters, the with-skill answer will be "I don't know" — this is an intentional honesty boundary, not a defect, but it does constitute a ceiling on knowledge coverage.
- The validation was completed within a single model family (answering and scoring both Muse Spark), not across models; the answering and scoring agents' standards for "I don't know" may be biased in the same direction, wide or strict.
- The task test had only two questions and the boundary test only one; the sample is small; the course's long-term teaching effectiveness (improvement in judgment after a user actually studies level by level) is outside the scope of this validation.

## Re-test Plan (To Do)

Until the following four items are completed, this file's validation conclusion stays labeled "passed (small sample)" and its formulation is not upgraded:

1. **Cross-model-family re-test**: re-run the task questions (2) and the boundary question (1) with another model family, with the same blind-evaluation procedure as this round, to test whether the increment holds across families.
2. **Real-student oral-test record**: after the user finishes Levels 0–1, conduct a real-student oral test (using the Level 0 and Level 1 self-test questions and pass lines in progress.md), record the result, and fill it back into this file.
3. **Current-rules boundary re-test**: re-run the boundary question under the current individual-case procedure of all scenarios open, conclusion capped, and disclaimer appended, confirming that the old formulation has been correctly replaced by the new procedure.
4. **Update after re-testing**: after the above re-tests are completed, append the date and conclusions to this section; if the increment does not hold, revise the validation formulation in SKILL.md accordingly.
