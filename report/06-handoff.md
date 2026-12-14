# PAPER-001 · Claude writing handoff

[Paper home](README.md) · Status **ready for evidence review**, not ready for final claims.

> 读取本仓 CLAUDE.md 和 report/README.md，接手 PAPER-001。先按证据核对论文迭代，再输出章节修订表。中文汇报，英文论文用 British English。

## First session

1. Read AGENTS.md, RESEARCH_SCOPE.md and docs/research/v0.2.0/README.md. Read [the current update](05-update-2026-12-14.md) and [manuscript map](03-manuscript.md). Open the source register and design history for each claim needing context.
2. Check [AAC-001](https://github.com/TZ-StreamPower/MuscleTalk-AAC/pull/1) and [EMG-001](https://github.com/TZ-StreamPower/MuscleTalk-EMG/pull/1). Record the commits consulted. Installation PRs contain task definitions. Do not mark tasks complete from their existence.
3. Trace SYNTHETIC-MT-001 across the assignments. Identify where valid activation becomes an event, which layer re-arms it, how invalid input differs from refusal, and which confirmation produces speech. Mark each step as proposed, source-inspected, replayed or demonstrated. Without replay evidence retain an evaluation plan.
4. Produce a bilingual revision table with columns for source ID and section, previous claim, decision to keep/change/drop, English replacement outline, rationale, evidence or missing check, figure and owner. Cover S06, S07, S08 and S11–S14 separately.
5. Return missing assets for Figs 5–6, a word count including table and figure text if available, and verification tasks for the citation matrix. No participant collection, raw-data inspection or automatic publication.

## Next authorised paper PR

Add a dated update rather than rewriting the previous one. Include the trigger, previous interpretation, proposed revision, rejected alternative, linked evidence and remaining uncertainty. Record AI tool, model if known, purpose, affected outputs, human verification and modifications. Update the index and decision log. Cross-reference engineering PRs without changing the protocol.

Acceptance requires that both RQs link to a design decision and evaluation unit, every outcome has admissible evidence or remains explicitly pending, and the manuscript distinguishes participant study proposals from verified engineering behaviour. Keep the final analysis and authorship with the researcher.
