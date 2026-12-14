# 02 · Why the design changed / 迭代论证

[Paper home](README.md) · [Source IDs](01-sources.md)

## I. Where access needs disappear · S01

The October working paper considered how international students with support needs navigate unfamiliar services. The NHS concept traced contact, waiting and handover. A mini app and tactile companion were candidate responses. The useful question was where a request became invisible and how its author might verify receipt. The population and setting later changed. Do not use this earlier material as evidence about stroke.

## II. Who controls a message? · S02–S05

In the early aphasia pitch, a fluent generated message could turn a request for more time into apparent readiness. The next pitch centred on everyday breakdowns with a familiar partner. Checking, rejecting and correcting became observable actions. The November proposal added tangible controls alongside AAC and optional generation.

The V2 PRD prioritised a home misunderstanding about a drink. Going outside versus staying and arm movement versus pain were secondary scenarios. The user could select Water, Tea or Neither, inspect a preview, change it, explicitly share and return to repair if misunderstood. Optional suggestions had no authority to speak. A three-button concept and later palm or squeeze alternatives explored how to reach these states.

By 18 November the review listed a pitch, low-fidelity UI, system diagram, three scenarios, V2 requirements and test cases. The planned Figma revision, functional prototype and user research were still outstanding in that record. Preserve this distinction in Fig. 5. The CSV specifies fifteen expectations, not fifteen successful tests.

## III. What if the correction itself is inaccessible? · S06–S08

A user might recognise that “Tea?” is wrong yet be unable to press a small target or generate a stable squeeze. The progress update separated five questions.

| Layer | Design decision | Evidence still required |
|---|---|---|
| Ability | Consider voluntary activation with limited overt movement | Establish repeatability without assuming a universal capacity |
| Sensing | Consider a single surface channel | Establish baseline stability and signal quality |
| Processing | Separate activation, release and re-arming | Count misses and unintended events |
| Interaction | Start with one visible correction | Establish whether displayed response matches the selected action |
| Physical form | Consider repeatable fitting, housing and cable management | Document actual configuration before discussing fit or comfort |

The reflection used a single rejection of an incorrect suggestion to connect repair to alternative access. Prior switches weaken a novelty claim based solely on producing an EMG event. Keep the early ACM argument: ability → access constraint → measurable event → visible consequence.

**Terminology change.** In November, REJECT meant deliberate refusal of the partner's suggestion. In today's EMG classifier, REJECT means invalid or unusable input. The latter must never express refusal, select No or re-arm the system. A semantic refusal requires deliberate selection. REST is a signal state and BACK is navigation. Keep these distinctions in captions and logs.

## IV. Is one event reliable enough? · S09–S10

The November guide asked how individual calibration affects single-action forearm input. A fixed threshold provides an interpretable comparator. A session-specific threshold should be evaluated on the same held-out opportunities. This became H2. The Gantt chart split acquisition, calibration, event handling, AAC and evaluation into workstreams.

On 1 December the proposal asked whether opening and closing attempts could be distinguished at one site and mapped into existing AAC. Direct commands might reduce waiting but depend on separability. One activation selecting a scanning target remained a fallback. Keep waiting time and missed focus in the comparison.

## V. Why build the terminal? · S11–S12

Report #2 substituted a minimal CoreS3 terminal for Grid 3 or Cboard. This exposed focus, confirmation and feedback to inspection and removed a separate controller from the required build. It introduced timing, storage, display and transport constraints. It did not change the intended population or demonstrate interoperability.

The architecture proposed independently powered acquisition and terminal nodes. Python was the reference implementation. V1 desktop recognition, V2 Python-assisted AAC and V3 direct embedded operation describe integration milestones, distinct from software tags. Retain V2 as a fallback. The 3 December manuscript already reflects this change despite its v0.1.0 label.

## VI. Why two research questions? · S13–S16

An input classifier may be measurable before an application is usable. A simulator can expose a broken cancellation path before a sensor is connected. The December framework separated recognition reliability from compact AAC design. The tracks converge at an event contract, where the system must honour the final choice. AI, additional gestures and voice variety remain supporting options.

Use the same example throughout Fig. 5. First show how a wrong suggestion could be corrected. Then show the reduced Yes/No task with selectable cancellation. Finally show the terminal response to a labelled synthetic sequence if verified. A focus change does not demonstrate recogniser accuracy, a speech request does not establish audible output, and neither establishes target-user benefit.
