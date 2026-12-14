# 04 · Evidence ledger / 图、表与证据边界

[Paper home](README.md) · [Sources](01-sources.md) · [Current update](05-update-2026-12-14.md)

## Literature extraction

Use S06, S07, S13 §§05–07 and S14 as leads. These are prompts for reading, not verified summaries. Record citation key, DOI or publisher record, full-text status, population, channel/site, task, comparator, denominator, page or figure, supported claim, limitation, design decision and target paragraph. Reconcile duplicates across questions.

| Paragraph | Reading leads | Comparison to extract |
|---|---|---|
| 2.1 | Russo, Dietz, Anemaat, Simmons-Mackie | How do expression, comprehension, partner support and physical selection differ? Which populations were studied? |
| 2.1–2.2 | Wobbrock, Yamagami on personalisation, López-Larraz | Which actions were detectable? What should the interface adapt? Avoid transferring combined EEG/EMG performance to one channel. |
| 2.2 | Biological EMG versus button switch, Judge, Yamagami on control, Eddy | Compare activation definitions, calibration, false positives, latency and setup effort. Separate classification from usable switch events. |
| 2.3 | Curtis and colleagues on AAC taxonomy and Breaking Badge, TalkingTiles, DIY AAC | Compare form, access method, steps to correct, customisation and evaluation. Avoid ranking devices with unlike tasks. |
| 2.4 and Discussion | STEPP switch, hardware documentation, portable rehabilitation and adjacent speech interfaces | Identify precedents and differences. Technical documentation does not count towards the required research articles. |

## Figure storyboard

| Fig. | Source → drawing | Evidence gate |
|---|---|---|
| 1 | S08 evolution + S13 strands → access barrier and two RQs | Label each inference. Population change is design history. |
| 2 | S13 §03 → two tracks, separate tests, event contract | Distinguish simulator progress from successful integration. |
| 3 | S11 hardware + S16 reference code → sensing, packet validity, feature window, calibration, event gate and rejection | Label ENV versus RAW only if verified. Use a schematic or clearly labelled synthetic example, never a private waveform. |
| 4 | S04 repair states → L1–L3 route, optional L4, preview, cancel and explicit output | Include a path without generation. Identify the Yes/No subset used for comparison. |
| 5 | S02–S05 concept → S13 simulator → current terminal | Same language and target, visible focus and cancellation. Add date, mode, trigger for change, trade-off and missing verification. Label renderings. |
| 6 | S11 architecture → physical photograph and connection overlay | Solid lines only for demonstrated paths. Distinguish PC-assisted, simulated and standalone. Retain dashed links for proposals. |

## Table 1 · prospective evaluation

| Question | Unit and comparator | Decision rule or limitation |
|---|---|---|
| H1 / RQ1 | Valid trial window for rest or voluntary activation, grouped by session | Compare distributions and overlap. Separately examine opening and closing at the same site. |
| H2 / RQ1 | Fixed versus session-calibrated threshold on identical held-out trials | Report change in mean class recall, per-class recall, rejection and coverage. Split by trial or session. Missing classes yield undefined metrics. |
| Event reliability | One expected event in one predefined window | Match once, count extra triggers, misses and unintended events per valid rest minute. Test sustained holds and re-arm. |
| RQ2 | One scripted attempt at Yes, No, cancellation or correction | Record start state, time, activations, wrong output, first-pass success, recovery and unresolved failures. Hold language, scanning and confirmation constant. |
| H3 / convergence | Correct explicitly confirmed answer divided by all started tasks including errors and timeouts | Compare direct synthetic injection with gateway replay. Separate acknowledgement, playback request and audible output. |
| Link | Gaps, duplicates, reconnect and invalid input | State clock domain. Without sender sequence, report observed arrival gaps only. |

S11 proposed about ten pilot trials per state, then three sessions of twenty trials per retained state. Its 90% balanced accuracy and 90% task success are separate proposed targets. Neither is an observed outcome. The single-researcher plan cannot simulate clinical impairment. S15 governs this coursework.

**Legacy units** · EXP00 concerns signal and phase integrity. EXP01 uses packet-level comparisons. EXP02 uses trial features and three-class evaluation. Never compare percentages as a learning curve. EXP03 is a proposed event-level check. SVM use depends on supporting evidence. One-activation scanning remains the fallback.

## Table 2 · actual costs and dependencies

| Item | Evidence | Publication status |
|---|---|---|
| Acquisition, interface and consumables | Version, quantity, source date, currency and replacement interval | TBD |
| CoreS3, storage, power and mount | Separate owned items and replacement cost, mass and dimensions | TBD |
| Computer and services | Distinguish development, demo and independent daily operation | TBD |
| Comparator | Match task and access method. State taxes, delivery and maintenance assumptions | TBD |

A board price cannot establish affordability. Report what a second builder needs to reproduce the documented mode.
