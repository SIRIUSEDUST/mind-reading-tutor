# Mind-Reading Tutor

> English edition; Chinese edition to follow.

This repository is the finished edition. It is an AI tutor skill that teaches you, step by step, to "read other people's emotions and behavior." It does not make you memorize a dictionary of signals; instead, it takes you level by level through real observation and judgment, graded by strength of evidence: first calibrating your illusions about lie-detection accuracy, then observation discipline, reading the body, reading the face, reading the voice, and finally questioning techniques — the level with the strongest evidence, and the one most neglected by popular "mind reading."

## What It Teaches

**A seven-level course** (including Level 4.5 and an appendix lesson):

0. **Dismantle before building** — the real accuracy of lie detection (the 54% ledger), debunking nine popular misreadings (gaze aversion ≠ lying, misreadings of the 7-38-55 rule, etc.), and cultural calibration
1. **Observation discipline** — baseline, behavior clusters, context first (with the empirical warning about the baseline method: it may have negative gain for ordinary observers)
2. **Reading the body** — comfort/discomfort signals, pacifying behaviors, feet/hands/torso/face, with a 427-entry dictionary-grade body-observation appendix
3. **Reading the face and emotion** — FACS thinking, macro- and micro-expressions, the boundaries of the basic-emotions debate, and the current state of evidence on micro-expression training (METT)
4. **Emotion ≠ lying** — the Othello error, the hotspot method, and the institutional lessons of SPOT and threat assessment; with the module "Inferring the Person from Behavior" and the psychopathy topic · personality layer
4.5. **Voice and speech** — paralinguistic cues, and the gap between reading emotion from the voice (about 70%) and reading deception from it
5. **Questioning techniques** — the level with the strongest evidence: the SUE evidence strategy, verifiable details, unexpected questions, plus the other half supplied by interrogation relationship dynamics (ORBIT)
6. **Integrated practice** — reviewing real cases, the cost of misjudgment, and the professional-scenario extension (recognizing manipulation processes and self-protection)
- Appendix lesson: judging the other party's state in **text communication** (behavioral signals in chat records)

**Teaching method**: driven by the companion "Learning-Method Tutor" skill (evidence-based learning science: retrieval practice, the spacing effect, desirable difficulties). Each level proceeds through a six-step protocol — opening pretest (guess first, then learn; record confidence) → content learning → closed-book retrieval self-test → case worked-example fading (the tutor first dissects a case in full, then gradually withdraws the prompts) → explanatory feedback (explaining why an answer is wrong, not just marking it right or wrong) → spaced review queue (+1/+3/+7-day rolling re-tests). The full teaching protocol is embedded in the "Teaching Protocol" section of `SKILL.md`, so this repository runs standalone; the "Learning-Method Tutor" is a separate companion skill and is not in this repository. Examples prioritize real cases; in classroom narration, people are referred to by stand-in descriptions, without naming the persons involved.

## Contents

| File | Content |
|---|---|
| `SKILL.md` | The course proper: Tutor Rules, evidence grading, the seven-level map, core moves, mental models, misreading debunking, case index, Iron Rules and rules of use |
| `references/appendix-body-observation.md` | Body-observation appendix: all 407 entries of Navarro's *Dictionary of Body Language* checked against the original text, expanded to 427 entries, each labeled with its empirical status |
| `references/appendix-face-emotion.md` | Face-and-emotion appendix: FACS, the micro-expression evidence chain, METT products and the current state of their validity |
| `references/appendix-questioning.md` | Questioning-techniques appendix: SUE, verifiable details, interrogation relationship dynamics |
| `references/appendix-psych-expansion.md` | Psychology-expansion appendix: 19 grade-A/B items from criminal psychology and related fields, in ten clusters (profiling evidence, psychopathy and emotion recognition, forensic statements, neurocriminology, thin-slice judgments, clinical boundaries, etc.) |
| `references/appendix-book-distillations.md` | Book-distillation appendix: system extractions from five groups (six books) of monographs — Canter's *Investigative Psychology*, Alison's *ORBIT* + *Rapport*, Turvey's *Criminal Profiling*, Cleckley's *The Mask of Sanity*, and Babiak & Hare's *Snakes in Suits* |
| `references/casebook.md` | Casebook: 51 case cards (including real, downgraded-discussion, and constructed cards) + 4 film/TV case cards, each with sources and verification status |
| `references/voice.md` | Quotation library: short quotations with sources |
| `references/progress.md` | Learning progress and self-test tables (blank template) |
| `references/gap-registry.md` / `references/update-log.md` | Known-blind-spot registry and a reader-facing update log |
| `FIDELITY.md` | Validation report: results and limitations of the two-arm blind evaluation and the sealed-question test (the version validated was the 2026-12-08 edition) |
| `LICENSE` | CC BY 4.0 license (attribution: Alex Iean and Muse; third-party quoted material excluded) |

## Sources and Stance

- **Paul Ekman**: micro-expressions, FACS, *Telling Lies*
- **Joe Navarro**: the behavior-observation system, *The Dictionary of Body Language*
- **The empirical frame**: meta-analyses and peer-reviewed research such as Bond & DePaulo (2006), DePaulo et al. (2003), Porter & ten Brinke (2008), and Barrett et al. (2019), used to calibrate the two practitioners' claims item by item
- **Criminal psychology and forensic psychology**: empirical tests of criminal profiling (Snook et al.), meta-analyses of psychopathy and emotion recognition, CBCA statement analysis, ORBIT interrogation research, and neurocriminology imaging meta-analyses
- **Book distillations**: five groups (six books) of monographs extracted under the rule "grade the framework and its validity separately" — a book with strong critical power does not mean its own method works; each comes with external criticism and a "must not be taught as a conclusion" list

**Evidence discipline** (throughout the course):

- Every signal carries a dual label — "whose claim / evidence grade (A meta-analysis · B single study · C practitioner self-report · D refuted)" — and is labeled with its empirical status (meta-analysis overlap / experimental data / contested / experience-only / refuted)
- Key numbers are verified against the original text; what cannot be verified is downgraded in labeling or left blank, never padded out to look complete
- Where a practitioner's public statements diverge from their academic position, the two are presented separately by occasion, without whitewashing
- Iron Rule: no single signal can prove lying; the ceiling on this course's conclusions is "worth asking about"
- Known blind spots are managed in three classes: material blind spots go through the self-update mode (search → candidate → review → merge), sealed blind spots are not touched, and the evidence ceiling does not count as a gap

**Scope**: the course addresses life scenarios across society as a whole (campus, workplace, intimate relationships, transactions, public events, fraud prevention, etc.; see the scenario table in SKILL.md). When analyzing a specific real person, the tutor first restates the evidence ceiling, caps the conclusion at "worth asking about," and appends a disclaimer. Clinical labels (psychopathy, autism spectrum, depression, etc.) must never be used as conclusions about a person.

## How to Use

This is a Muse skill (compatible with AI-assistant environments that support SKILL.md):

1. Put this repository's contents into your skills directory
2. Say "teach me mind reading," "start learning to read people," or "practice micro-expressions" to your assistant to start the course (Chinese trigger phrases also work: 「教我读心术」「开始学读人」「练微表情」)
3. Learning progress is recorded in `references/progress.md`; check off each level as you finish it

## Validation

The **2026-12-08 edition** of this skill underwent independent two-arm validation (with-skill answers vs. bare answers, blind evaluation, small sample) and a sealed-question test; the content added on 2026-12-10 was not included in that round of validation. See [FIDELITY.md](FIDELITY.md) for results and limitations. Read the conclusion as "passed (small sample)"; do not extrapolate it into proof of long-term teaching effectiveness.

## What Is Not Published

- Research notes: study notes containing transcriptions from the original books, not published for copyright reasons
- Sealed test questions: independent questions used for validation; publishing them would invalidate them

## Disclaimer

A personal learning project. The original content of this repository is released under [CC BY 4.0](LICENSE), with attribution to Alex Iean and Muse; quotations and third-party material in the text remain the copyright of their original authors and publishers, are outside the scope of the CC BY 4.0 license, and are cited here for learning purposes only. "Mind reading" is not a lie detector: this course's conclusions go no further than "worth finding out more," and must not serve as the basis for any personnel, security-screening, judicial, or other decision. Whether to accept them and how to act are for the user to judge, at the user's sole responsibility.
