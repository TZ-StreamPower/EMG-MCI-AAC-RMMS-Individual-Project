# 03 · Manuscript architecture / 章节与旧稿迁移

[Paper home](README.md) · [Sources](01-sources.md) · [Evidence](04-evidence.md)

## Question hierarchy

**Protocol anchor, S11.** How reliably can a single-channel surface electromyography (sEMG)-based muscle-computer interface translate voluntary muscle activity into binary commands for augmentative and alternative communication?

The author's S13/S14 questions organise the paper. Keep their operational scope to one channel and a minimal binary task. A formal protocol change requires separate review.

**RQ1 — access.** How reliably can single-channel surface electromyography (sEMG) translate limited voluntary muscle activation into binary interaction commands for accessible human–computer interaction?

**RQ2 — terminal.** How can a low-cost, portable ESP32-based AAC system be designed and iteratively developed to support basic communication tasks through minimal-input interaction?

Treat low cost and portability as objectives until comparison and measurements exist. Working title: *MuscleTalk: Designing a Single-Switch Pathway to Portable AAC*. Only claim integrated muscle control if demonstrated.

## Editorial crosswalk

| Earlier passage | Action | New destination |
|---|---|---|
| S01 service journey and S02 AI-led repair | Condense | One motivation sentence if useful. Older populations cannot support the clinical context. |
| S04 Water flow and S06 single refusal | Retain and redraw | §§1 and 3.1. Show why the ability to change a choice before speech matters. |
| S07 precedents and S08 concept pipeline | Split | Prior approaches in §2 and proposed activation-to-event transformation in §3.2. |
| S09 calibration comparison | Retain | §4.2 H2. Define the comparison unit without outcome language. |
| S10 external AAC connection | Supersede | §3.3 explains why an embedded terminal was chosen. Keep one sentence on the rejected alternative. |
| S11 Report #2 milestones | Reconcile | §§3.2–3.4 distinguish desktop, assisted, standalone and actual evidence. |
| S12 §§1–3 Introduction, Related Work, System Design | Restructure | Separate input reliability from terminal design. Introduce both gaps before either implementation. |
| S12 §4 Method | Change tense | §4 Evaluation Plan. Future methods conditional on ethics. |
| S12 §§5.1–5.4 Results | Remove empty results heading | §5.1 signal quality → quality checks. §5.2 H1/H2 → recognition measures. §5.3 H3 → task plan. §5.4 deployment → evidenced refinements in §3 or future work. |
| S12 §§6–7 | Rewrite | State what the prototype demonstrates, what evaluation would test and which generalisations remain unsupported. |
| S13 §04 software snapshot | Date and update | Use for iteration comparison. Verify later features against pinned source or device evidence. |

## Paragraph plan · S14

| Section | Words | Writing sequence and evidence |
|---|---:|---|
| Abstract | 150 | Context 30, gap 30, questions 30, approach 40, scope 20. Name the demonstrated mode precisely. |
| 1 Introduction | 220 | 80 for expression and physical access, 80 for a wrong drink suggestion and correction, 60 for the bounded aim. |
| 2 Literature Review and Problem Statement | 680 | 2.1 supported choice and motor access 140. 2.2 residual activation versus reliable events 200. 2.3 small-screen access and cost comparators 200. 2.4 gaps, RQs and joint test 140. Fig. 1. |
| 3 Design of a Novel Solution | 790 | 3.1 autonomy, minimal action and recovery 100. 3.2 sensing, calibration and events 240. 3.3 vocabulary, focus, explicit confirmation and device iterations 300. 3.4 contract and dependencies 150. Figs 2–6. |
| 4 Evaluation Plan | 480 | Ethics 80, recognition 170, interaction and cost 170, integration 60. Relate denominators to Table 1. |
| 5 Discussion | 260 | Contribution 100, limitations 100, future work 60. Address waiting, confirmation burden, recognition errors, cost and uncertainty of transfer. |
| 6 Conclusion | 90 | Bounded response to each question. Do not convert an evaluation target into a finding. |
| 7 AI Use Transparency | 180 | Before References. Actual tools and models where known, uses, affected materials, verification, revision and author contribution. |

The saved allocation totals 2,850. Reserve 150 for other counted text and reduce body sections if needed. A conversational v0.3.1 alternative redistributed words. No matching saved manuscript was located, so use S14 as the documented baseline.

## Submission checks · S15

- ACM Master Article Template, single report PDF, maximum 3,000 words. Include titles, footnotes, tables, contents and words in figures. References and appendices excluded. State the count at the end.
- Literature review and problem statement must lead to the questions. Include design figures, planned collection and analysis, limitations and 15–50 research articles. Check the original papers before citing.
- Research 40%, making and refinement 40%, presentation 20%. Provide at least one consequential decision backed by an artefact in each research strand.
- No participant data collection for this assignment. Historical self-test plans grant no exemption.
- Moodle deadline in the brief is 21 December 2026, 16:00 UK. Record a demonstration of at most three minutes with the author's own narration. Cover report, presentation, video and supplements in the AI declaration. Keep a redacted interaction record where needed.
