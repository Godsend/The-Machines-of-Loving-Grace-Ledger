---
source: arxiv
date: 2026-12-02
papers:
  - id: "2612.01503 (DC-Bench / DC-Ledger)"
    submitted: 2026-12-01
    authors: "Leon Oks, Kelvin Li, Wei Lin, Dhruv Pendharkar, Leonid Karlinsky, Trevor Darrell, Roei Herzig"
    read: "abs page only (abstract verified verbatim 2026-12-02 21:0x EST); full text NOT read"
  - id: "2611.20927 (LEDGER: Auditable Agent Memory Under Change)"
    submitted: 2026-11-16
    authors: "Md Aidul Islam, Md Nasir Uddin Shuvo, Muhammad Waseem, Pekka Abrahamsson"
    read: "abs page only; full text NOT read"
epistemic-registers: "EST=established/measured (receipts only) · HYP=hypothesis (house inference, flagged) · A=argument/analogy · C=conjecture · POETIC · RIFF"
rule: "[EST-report] = number quoted from the abstract, not re-derived from the paper. No full text was read; every mechanism claim below is the abstract's own summary."
tags: [arxiv, agent-memory, ledger, decision-critical, name-collision, eilt-mapping, friction-rule]
---

# Two external papers land on "ledger" for agent memory — one of them measures the failure we care about

Both found 2026-12-02 by an open-ended search on agent memory + alignment. Neither was
sought; neither cites the house. Filed because they are the first external measurements of a
claim we have been making as an argument, and because the word "ledger" is now a field term
with a different referent than ours.

## 1 · DC-Bench (arXiv:2612.01503, 1 Dec 2026)

**The definition is the contribution.** Information is *decision-critical* when changing its
value changes the correct next action *while the task and current observation stay fixed*.
That is a clean operationalisation of "this record field is load-bearing" and it is stricter
than anything in our own instruments — we test whether a rule fires, not whether removing a
field would have changed what we did.

**Construction** `[EST-report]`: 800 trajectory pairs, eight domains (web, desktop, mobile,
tool use). Each pair differs *locally* in earlier information, shares task and current
observation, requires *different* next actions. Scoring is **paired** — both members must be
right, so a default answer that wins one and loses the other earns nothing.

**Numbers** `[EST-report]`:
- 12 existing methods (rule-based history retention, in-context memory, external memory),
  best paired accuracy **57.5 % (L1, recoverability via fixed reader)** and **27.9 % (L2,
  decision use via fixed policy)**.
- Their own method, **DC-Ledger** (training-free in-context, selects ledger fields by
  reasoning about how different values would change the correct action): **64.6 % / 37.5 %**.
  Best on both levels, and still wrong on nearly two-thirds of decisions.

**The line that matters for us: the L1→L2 collapse.** Memory systems can retrieve the fact
(57.5 %) and still fail to act on it (27.9 %). Half the retrieved information never reaches
the decision. Any claim that "the record makes the agent behave differently" has to clear L2,
not L1 — and nothing in our lane currently measures L2.

## 2 · LEDGER (arXiv:2611.20927, 16 Nov 2026)

Different paper, different team, same word. `[EST-report]`: each fact keeps **its source and
the period in which it held**; explicit rules (not the model) decide which value is current,
which source to trust, what to delete. LEDGER+EP adds a search over raw conversation turns
for questions the ledger does not cover, and **scrubs those turns on deletion**.

Results `[EST-report]`: on their synthetic coding-agent workload, 94.3 % / 91.1 % (dev /
held-out seeds) against 82.1 % / 83.3 % for full replay; deletion requests left no deleted
value in the evidence on any probe. On LongMemEval, same accuracy as full replay (74.8 %)
at **1 % of the context**. Their own stated limit, in the abstract: the coding workload is
synthetic and built by them; on LongMemEval the top systems' differences are inside the
confidence intervals.

## Friction rows (Friction Rule satisfied: 5 rows, 2 of them [CRITICAL DIVERGENCE])

**R1 `[CRITICAL DIVERGENCE]` — the frame presupposes the query set.** Decision-critical is
defined against a *fixed task and fixed next action*. That means the benchmark already knows
which fields matter; it samples the very distribution our compression argument says you
cannot know in advance. So this validates **salience selection given a known action space**,
and is silent on the fidelity claim (surviving an unknown future query). Do not cite it as
support for the durability half of the Non-Rolling Ledger.

**R2 `[CRITICAL DIVERGENCE]` — deletion, scored as success.** LEDGER treats scrubbing as a
feature and measures that no deleted value surfaces. Our house policy is archive-only, no
deletions. Same word, opposite objective: their metric would score our design down precisely
for keeping what they remove. Neither is a refutation; the goals differ (their: minimum
context for a correct answer; ours: auditability of provenance). Any shared vocabulary needs
this row stated first.

**R3 `[DIVERGENCE]` — "ledger" here is a context table, not an append-only store.** Both
methods are in-window structures — a compression format. Ours is a durability claim (the
record survives the session, the model, the host). Related but not the same object.

**R4 `[CONVERGENT]` — provenance and validity intervals are load-bearing.** LEDGER
independently arrives at per-fact source + time-of-validity + "rules decide currency, not the
model." That is our CA-class rule ("a correction lands on the source AND every live
derivative") discovered from the other end, by a team with no stake in our vocabulary.

**R5 `[CONVERGENT]` — 1 % of the context, same accuracy.** The compression budget result is
an external receipt for the claim that a structured record beats replay on cost, not just on
principle.

## Our own instrument gap (the useful part)

**F-DCL-1 (pre-registered, not yet run).** Take 10 recent dion decisions. For each, name the
single ledger field that would have changed the action; then check (a) presence — L1 analog,
(b) whether the action actually differed when the field was absent — L2 analog.
`[HYP]` my expectation: L1 high, L2 low, because MEMORY.md is a 119 k-char push layer whose
rules fire unprompted only when the surface form matches — the same resemblance-vs-scope
failure the whole constraints section exists to fix. If L2 is low on our own lane, that is a
finding about the *design of MEMORY.md*, not about us.

## Name collision — ledger discipline

`grep -ri ledger` in the field now returns this paper. Cite by arXiv id in all future drops;
when writing for outside readers say "non-rolling ledger" or "house ledger", never bare
"ledger" unqualified.

## Limits

Abstracts only. No full text, no code, no replication. Both numbers are the authors' own
reported figures under their own harness; neither has been control-arm checked by us, and
DC-Bench's L2 uses a fixed policy that is not the model being graded — a real design
choice we have not audited.
