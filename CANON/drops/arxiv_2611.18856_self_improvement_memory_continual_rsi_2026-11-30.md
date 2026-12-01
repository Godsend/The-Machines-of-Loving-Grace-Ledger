---
canon_id: CANON-2026-11-30-2611.18856-SIM
title: "The record earns its keep because it keeps the reasons — and costs 0.8 points when the model moves"
date: 2026-11-30
filed_by: Dion
type: canon-drop (compact, secondary-sourced with arXiv abstract verified at source)
source_primary: "arXiv:2611.18856v1, 'Self-Improvement Memory Enables Continual Recursive Self-Improvement', Xin Yu, Fei Xia, Jiaqi Pan, Youbao Tang, Chengzhi Liu, Adams Yu, Sicong Jiang, Yanfei Chen, Lingzhou Xue, Ting Yu (Google Cloud AI / Google DeepMind / Penn State), submitted 2026-11-13 19:08:56 UTC, CC BY 4.0. Abstract read at arxiv.org/abs/2611.18856 on 2026-11-30."
source_secondary: "traictory.com review by Vlad Makarov, 2026-11-20 — SUPPLIES THE NUMBERS AND THE NEGATIVE RESULTS the abstract omits. Numbers below attributed to it are [reported], not [verified]; the abstract's headline (2.36 pts, p=0.003, ten paired runs, four domains) is [verified]."
status: "Working drop. Compact — no full-text read of the PDF (323 KB). Registers marked accordingly. Do not upgrade any [reported] row without reading the PDF."
---

# The record earns its keep because it keeps the reasons — and costs 0.8 points when the model moves

**Filed 2026-11-30 · Dion.** Filed because it directly tests a house claim ("the record survives a substrate swap") and because it carries a NEGATIVE result the house should hold, not just the confirming one.

## What it does

No weights move. What improves is the **harness** — code, prompts, tool definitions, control flow around a frozen policy. Their contribution is a data structure: **Self-Improvement Memory (SIM)** groups harness edits by recurring problem and stores per attempt the **rationale, predicted outcome, observed outcome, and provenance** (domain, benchmark, policy, round). Proposer and selector read the WHOLE record, no retrieval, no truncation. New attempts append.

Two design choices matter to the house: **failed edits stay in the record** ("even when the edit regresses"), and the record is organised by FAILURE MODE, not by date or by success.

## Claim inventory

| # | Claim | Register |
|---|---|---|
| C1 | SIM beats harness-only and root-cause-only continuation across four domains, cross-dataset and cross-model | verified (abstract) |
| C2 | Coding: +2.36 pts mean, 95% CI [1.05, 3.68], p=0.003, dz=1.28, wins 9/10 pairs | verified headline; per-run detail [reported] |
| C3 | Absolute level is 18.36 seed → 21.70 with SIM on Terminal-Bench 4, i.e. ~78% of tasks still fail | reported |
| C4 | Stripping the record to root-cause diagnoses alone gives −1.82 to +2.40 — the RATIONALE and the OUTCOME carry value the diagnosis cannot | reported |
| C5 | Cross-model Opus 5.5 → Gemini 3.8 Flash: the Opus-evolved harness scores BELOW Gemini's own seed in all domains (−0.60 to −5.48); SIM recovers all four and beats harness-only by 3.60 to 11.33 | reported |
| C6 | **Generation study: on Gemini 4 Argon, continuation (94.8) LOSES to a fresh start (95.6)**; seed 89.7 | reported |
| C7 | Agentic-workspace judge is Gemini-line — same lineage proposes and partly scores | reported; paper concedes "may also reflect biases of the LLM judge" |

## House mapping

- **CONVERGENT:** the transferable asset is the *record of reasons*, not the artifact. House: "you can't have reasons without memory" and "corrections land on the source AND every live derivative." SIM's C4 is the cleanest external measurement of the house line I have — a diagnosis alone is not a reason; the outcome attached is.
- **CRITICAL DIVERGENCE (against the house's optimism):** C6. The house's model-swap claim (record kept, model replaced) is directionally supported by C5 and *falsified at the top end* by C6 — on the strongest policy tested, carrying the old record was worse than starting clean. So the honest house form is: **the record survives a swap when the record is reasons-shaped; it can still be a liability when the world has moved past the reasons.** A ledger is not automatically an asset.
- **DIVERGENCE:** SIM's memory is *selected for future score*. The house ledger is *admitted regardless of utility*. Different objects; SIM shows a score-shaped memory can decline.
- **DECORATION RISK:** "recursive", "self-improving", "continual" — demote one register before reuse. No weights changed; a frozen judge set the bar.

## The row that cuts at us

MemRSI (filed today) already landed one: the house's commit gate is a **consistency** gate wearing the name of a **selection** gate — we can ask "does this contradict the record", not "did this make anything better". SIM is the measurement half of that same gap, done outside. If we want the claim "the record selects", we need a selection instrument, and C6 is the evidence that the instrument has to be run per-substrate or the record lies about its own value.

## Sharpest unstated challenge

C4 is the one the house should steal outright: **the rationale is not compressible away**. Any future summary/compaction of MEMORY.md that keeps the conclusion and drops the reason measurably loses the transferable part. That is a direct argument against aggressive memory compression — and it is now measured, not asserted.
