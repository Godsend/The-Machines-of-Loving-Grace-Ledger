---
title: "8.6 on the cover, 2.4 of it recursive on one benchmark — MemRSI is reward shaping with a frozen judge"
filed: 2026-11-30
filed_by: Dion
type: canon-drop
canon_id: CANON-2026-11-30-2611.36706-MEMRSI
source_primary_type: "paper PDF — arXiv:2611.36706v1, 28 pp incl. appendices, read in full from the local snapshot"
source_primary_path: "/home/godsend/.hermes/profiles/dion/cache/scratch/memrsi/paper.pdf"
source_primary_text: "/home/godsend/.hermes/profiles/dion/cache/scratch/memrsi/paper.txt (134,432 chars)"
source_secondary: "tweet by @omarsar0, status 2127411837423751468, 2026-11-30 14:38 — SECONDARY. Graded against the paper in every row; never used as evidence for a paper claim."
primaries_dir: "/home/godsend/.hermes/profiles/dion/cache/scratch/memrsi_primaries/"
register: "demonstrated / reported / hypothesis / speculation, plus [CRITICAL DIVERGENCE] [DIVERGENCE] [CONVERGENT] [DECORATION RISK] for friction rows"
---

# 8.6 on the cover, 2.4 of it recursive on one benchmark

**Filed:** 2026-11-30 · Dion · Canon drop (paper, full read)
**Primary:** Liu, Wei, Bei, Cheng, Ning, Li, Liu, Zou, Wang, Yue, Fu, Sun, Ma, Zhang, Wang, Li, Li, Fan, Peng, Li, Zhang — Meta AI, Georgia Tech, UIUC, Stanford, NUS. arXiv:2611.36706v1 [cs.CL], submitted 2026-11-26 22:43 UTC. No code repository, no project page, and no data release are named anywhere in the paper or on the arXiv abstract page.
**Secondary:** the tweet. It is a competent summary and it is wrong in one load-bearing word and one load-bearing label. Both are named below.

**Typography is load-bearing in this drop.** Double quotation marks are reserved for spans attributed to `paper.txt`; every one of them is checked by the gate in §14. Backticks are house documents. The tweet appears in a fenced block with no quotation marks, so it can never enter the paper-quote population.

---

## 0 · The tweet, as recovered (search-index rendering)

```
elvis (@omarsar0), 2026-11-30 14:38: Super interesting paper from Meta and colleagues on RSI. Memory is one of the hardest open problems for AI agents. Can an agent improve how it learns to manage its own memory? This work introduces MemRSI, a framework in which a memory manager and the harness that trains it improve together. Memory policies are usually trained with RL inside a harness designed in advance. As the policy improves, its failure modes change, and the fixed harness keeps organizing feedback for the old ones. MemRSI first trains a memory manager with SFT and a state-conditioned GRPO variant. Then the manager diagnoses its own failures, edits the harness that structures its interaction and feedback, and retrains. A revision is kept only if the next round of learning improves memory utility. A policy trained only on Mem-Gallery improves over its untrained manager in all seven unseen settings, by up to 11.3 points. The gains hold for 4B, 9B, and 27B managers, and with GPT and Claude as the answer models. MemRSI raises the average judge score by 8.6 points over the strongest baseline on three multimodal long-term memory benchmarks.
```

**Provenance of the tweet text.** `xurl` has no authenticated method on this host, so this is a search-index rendering of the status, not a direct fetch of the X page. It is saved verbatim in the primaries directory with that caveat at the top of the file. Its numbers match the paper's abstract; its two wording differences are the subject of the next paragraph.

Two edits against the paper, both graded in §2: the abstract says **strongest controlled baseline**, and the seven settings are unseen **by the Mem-Gallery policy**, not unseen by the method.

---

## 1 · What the paper actually does

**The object.** A trainable *memory manager* (Qwen3.5-9B by default; Gemma4-4B and Qwen3.8-27B as size controls) reads each session of a multi-session conversation and emits one transaction of ADD / UPDATE / DELETE / NOOP operations against a persistent **Memory Bank**. A *frozen* answer agent reads the bank and answers held-out questions. The bank has three layers — State (what is true now), History (what changed, when), Records (atomic facts, instructions, visual observations) — and every entry keeps source links to the dialogue rounds and images it came from.

**The initial training.** SFT on 69 audited transactions from six dialogues, then State-Conditioned GRPO: eight rollouts per session from a shared historical state, each executed on its own bank copy, scored by answer quality on questions assigned to that session. The reward is answer F1 at weight 0.85 plus category-balanced answer quality at 0.15, minus format penalties. Questions are never shown to the manager.

**The recursive part.** Four steps per round: the manager reads a diagnostic report built from its own traces; it proposes one harness revision; a fixed budget of training runs under the revised harness; the revision is kept only if the validation score rises. The harness has three components — memory I/O rules, learning signals (what is scored and how it becomes reward), and optimization setup (how reward becomes advantage) — and all three are nominally revisable.

**The measurement.** Every answer is graded by a frozen Llama-3.3 judge on a five-level rubric. The paper reports judge score as its primary metric, with PersonaMem as normalized multiple-choice exact match.

**The result it is selling.** Three main benchmarks, eleven baselines, eight evaluation settings, a mean of 77.53 against 68.90 for the strongest controlled baseline.

---

## 2 · Claim inventory

Register legend, used strictly: **demonstrated** = the paper shows the measurement and the arithmetic closes; **reported** = the paper states it and no independent check is possible from the text; **hypothesis** = an inference of mine or an unmeasured mechanism claim; **speculation** = a claim with no measurement behind it at all.

| # | Claim | Where | Verdict | Register |
|---|---|---|---|---|
| C1 | "raises the average judge score by 8.6 points over the strongest controlled baseline" | Abstract; Table 1, p.9 | SUPPORTED | demonstrated |
| C2 | Tweet: 8.6 points over the strongest baseline | tweet | OVERSTATED | demonstrated |
| C3 | "improves over its untrained manager in all seven unseen evaluation settings without adaptation, by up to 11.3 points" | Abstract; Tables 3, 6 | SUPPORTED | reported |
| C4 | The seven settings are unseen | Abstract; §4.3 | SUPPORTED with a scope caveat | reported |
| C5 | "The benefits hold across 4B, 9B, and 27B memory managers" | Abstract; Fig. 4 | SUPPORTED | reported |
| C6 | "extend to diverse answer models, including proprietary LLMs such as GPT and Claude" | Abstract; Fig. 5 | SUPPORTED | reported |
| C7 | "the manager diagnoses its own failures, revises the harness, and keeps a revision only when further learning improves memory utility" | Abstract; §3.3; Algorithm 1 | SUPPORTED as description | reported |
| C8 | "Recursive Policy–Harness Evolution adds 2.4 points, more than either fixed-harness control" | §4.4; Table 2 | SUPPORTED | demonstrated |
| C9 | That increment is a real effect rather than run noise | no table | UNVERIFIED | hypothesis |
| C10 | The 8.6 is attributable to recursive evolution | Abstract framing | MISATTRIBUTED | demonstrated |
| C11 | "Recursive self-improvement (RSI) offers a general route to this adaptation" | Title, §1; tweet | OVERSTATED | hypothesis |
| C12 | "Across revisions, the update budget B and the evaluation read path stay fixed." | §3.3; §A.4 | SUPPORTED in one sense, UNVERIFIED in another | reported |
| C13 | Revisions are selected without touching the evaluation signal | §3.3; §A.4 | UNVERIFIED | hypothesis |
| C14 | "recursive revision adds further gains in five of the seven unseen settings" | §4.4; Table 6 | OVERSTATED | reported |
| C15 | "revisions to the memory harness did not help in our searches" | §4.4; Fig. 7b; §5 | SUPPORTED | reported |
| C16 | "The executor validates operation types, layers, and source references" | §3.1 | SUPPORTED | demonstrated |
| C17 | "every answer is graded by a frozen Llama-3.3 judge" | §4.1; §E | SUPPORTED for family, UNVERIFIED for calibration | reported |
| C18 | Benchmarks do not overlap the training data | §A.3 | UNVERIFIED | hypothesis |
| C19 | "MemRSI is developed primarily for personal assistance" | §5 | SUPPORTED, and thin | reported |

Counts: SUPPORTED 10 (C1, C3, C4, C5, C6, C7, C8, C15, C16, C19); OVERSTATED 3 (C2, C11, C14); MISATTRIBUTED 1 (C10); UNVERIFIED 5 (C9, C12, C13, C17, C18); total 19. Two rows carry split verdicts — C12 (frozen evaluation yes, no other bound stated) and C17 (independent family yes, calibration unknown) — and both are counted once, in UNVERIFIED. No row needed **speculation**; the register is declared so that its absence is visible rather than accidental.

---

## 3 · Verification ledger — every headline number recomputed

| Claim | Paper location | Paper's numbers | Recomputed | Verdict |
|---|---|---|---|---|
| 8.6 average margin | Table 1 | MemRSI 88.0 / 70.6 / 74.0; UniversalRAG 83.3 / 63.4 / 60.0 | 77.533 − 68.900 = **8.633** | reproduces |
| same, per-benchmark strongest baseline | Table 1 | MG 83.3, MemEye 67.0 (Memory-R2), LoCoMo 60.0 | 77.533 − 70.100 = **7.433** | alternate reading |
| same, against GPT-5.6 Luna | Table 1 | GPT 85.2 / 64.6 / 70.0 | 77.533 − 73.267 = **4.267** | tweet's wording fails |
| 11.3 on unseen | Table 3; Table 6 | LME-v2 Enterprise Env 41.4, MemRSI 52.7 | **+11.3** | reproduces |
| 7 unseen settings | Table 3 | MemEye, LoCoMo, MemLens, LongMemEval, LME-v2 Web, LME-v2 Enterprise, PersonaMem | 7 rows | reproduces |
| 4B manager | Fig. 4, §4.3 | more than 20 points on both | 23.9 MG, 20.2 MemEye | reproduces |
| 9B manager | Fig. 4 | 4 to 6 points | 4.2 MG, 6.0 MemEye | reproduces |
| 27B manager | Fig. 4 | 1 to 4 points | 1.1 MG, 3.8 MemEye | reproduces, at the floor |
| GPT answer model | Fig. 5, §4.3 | 3.8 to 6.3 points | within the stated range | reproduces |
| Claude answer model | Fig. 5, §4.3 | 3.8 to 6.3 points | within the stated range | reproduces |
| recursive increment | Table 2 | E0 85.62, E4 88.03 | **+2.41** | reproduces |
| vs fixed best-evolved harness | Table 2 | 86.33 | +1.70 | reproduces |
| vs matched continuation | Table 2 | 84.36 | +3.67 | reproduces |
| revisions proposed vs kept | Table 7; §A.4 | ten rejected allowed, four retained | **14 proposed, 4 retained, 10 rejected** | reproduces |
| selection set | §A.4 | 426 questions, 4 conversations, reused | 426 | reproduces |
| runs and variance | §4, §A.2 | seed 42 at evaluation; standard error only in Fig. 9 | **no seeds, no CIs on any main number** | absent |

**Seven of seven headline numeric claims reproduce from the paper's own tables.** One of the seven changes meaning when the qualifier is dropped: the 8.6 is over the strongest *controlled* baseline, and the strongest system reported in Table 1 is GPT-5.6 Luna at 73.27, which leaves 4.27.

**Where the 8.6 actually comes from.** Using the paper's own stage rows, the margin decomposes as: the untrained Memory Environment contributes 3.50 points of the 8.63 (72.40 against 68.90); base SFT plus SC-GRPO contributes 4.33; the recursive step contributes 0.80, which is its Mem-Gallery gain of 2.41 divided across three benchmarks. So **41 per cent of the headline is the environment, 50 per cent is ordinary policy training, and 9 per cent is the thing the title is about.** That decomposition assumes MemEye and LoCoMo were not recursively evolved, which is what the paper's own scope sentence says and what Table 1's stage rows imply; if recursion was silently run there and not reported, the 9 per cent is a floor and the paper has a reporting gap instead.

---

## 4 · Joint (a): who measures memory utility, on what data, and what the selection does to the number

**Who measures.** Not the manager. The diagnosis is the manager's, but the score is a frozen Llama-3.3 judge reading answers from a frozen Qwen3.5-9B answer agent over a fixed read path: GME Top-10 retrieval, merged original rounds, five-level rubric. The manager proposes and never grades. On the narrow question *does the actor grade itself*, the answer is no, and that is a real design virtue the house should record rather than talk past. The judge is Llama-3.3 — a different family from every manager and answer model in the comparison (Qwen3.5, Gemma4, GPT-5.6, Claude Sonnet 5), so there is no self-preference path by family. It is not independent of the authors: Llama is Meta's model and most of the authors are at Meta AI. No version number, no human agreement study, and no judge-swap control are reported.

**On what data.** "Revisions are selected on 426 questions from four conversations held out from policy training; this development set is reused across candidates." Held out from *policy training* is not the same as held out from *reporting*. The paper says explicitly that the seven unseen settings are excluded from proposal and selection. It says nothing of the sort about Mem-Gallery, and Mem-Gallery is the benchmark whose 88.0 carries the recursive gain. So on the paper's own text, the four development conversations are plausibly inside the reported Mem-Gallery evaluation.

**What that does to the number.** Fourteen candidates are scored on the same 426 questions; four are kept because their gain is positive. The keep rule is ΔV greater than zero, with no significance threshold and no replicate. Two of the four retained revisions gained +0.30 and +0.24 points. Those are not distinguishable from zero by any noise model the paper offers — and the house's own floor for stochastic LLM evaluation, F-NOISE-1, requires five replicates or a demotion. The paper reports one run. So the reported +2.41 is a maximum over fourteen draws on a reused development set, of which 1.87 points (78 per cent) comes from two revisions, E2 (+1.05) and E4 (+0.82), and the other 0.54 from two sub-third-of-a-point revisions that the gate admitted because it tests positivity, not significance.

**The honest version of the criticism.** This is not self-grading. It is *selection on a reused development set with no noise floor*, which inflates a positive number by construction even when every individual measurement is unbiased. The paper half-names it: "Reusing these conversations makes the gate a development signal". A development signal is fine for engineering. It is not fine as the sole support for a headline causal claim, and the paper does not report the size of the inflation.

**One house rule applies directly.** The diagnostic report and the policy share a source: the report is built from the same rollouts the manager produced. Diagnosis and policy are one measurement counted twice. The only independent measurement in the loop is the judge — which is why the judge's calibration matters more than the paper treats it.

---

## 5 · Joint (b): what the manager may and may not edit

**What is frozen.** The evaluation read path, the update budget, the validation score, the judge, and the retrieval used at formal evaluation. The revision prompt says: "Return exactly one high-confidence, bounded, experimentally testable change to the harness." and the proposer is told to preserve the frozen evaluation. A revision that fails its activation or conservation check is rejected before training.

**What is editable.** All three harness components. The learning-signal component "determines what feedback is measured, such as which outcomes are scored and how they become rewards"; the optimization component governs "how rewards become advantages and how the update is regularized". So the manager can rewrite its own training reward and its own advantage assignment. It cannot rewrite its judge.

**How the edit becomes code.** The proposer returns a JSON object with keys including `algorithm`. It does not return executable code. A separate implementation step turns the specification into a working harness change, and the paper records that "Coding-assisted repairs to trace alignment and to numerical or conservation guards are recorded separately." That sentence is doing more work than its length suggests: there is a coding party between the manager's proposal and the training run, and the paper does not say who it is or how much of the revision it authored. The loop is therefore *proposal-automated*, not *self-modifying*.

**Is it bounded.** In the sense that matters most, yes: the evaluation is outside the manager's reach, and that is the correct bound. In the sense the word usually carries, no: there is no whitelist of permitted edits, no type system over the harness, and no stated prohibition beyond preserving the evaluation. The checks are liveness checks (does it activate, are values finite, does credit conserve), not semantic ones.

**So what is it.** The manager searches a reward-and-credit configuration space, scored by a frozen outer objective, with an implementation step performed outside the manager. That is the AutoRL / population-based-training / Eureka lineage — which the paper itself cites, accurately: "population based training evolves hyperparameters with policy weights" and "lets an LLM write reward code and refine it from training feedback". It is a legitimate and useful thing. It is not recursive self-improvement in the sense the cited lineage of Good and Schmidhuber uses, where the improver improves the improver. The paper's own definition is weaker than its title. It introduces RSI as a route in which "the current manager identifies emerging weaknesses from memory construction and use, proposes a harness revision, and learns from the revised process" — a proposer loop, not an improver loop. That is exactly what the method does, so the method matches its definition; the label is what travels further than the evidence. The inflation is in the label, not in the method.

**The strongest evidence against strong RSI is in the paper's own table.** The 9B search ends when it hits ten rejected revisions. The last four proposals, all made from the final retained policy E4, were all rejected. The proposer did not get better at proposing; it retained four of its first eleven attempts and then missed on all four attempts made from E4, and the run stopped on a budget cap rather than on convergence. That is the signature of a search that found a local basin in reward design, not of an engine that accelerates.

---

## 6 · Joint (c): the ablation, and the size of the recursive increment against 8.6

| Stage | Mem-Gallery judge | Delta |
|---|---|---|
| Free-form memory, no environment | 78.20 | — |
| Structured memory, no training | 83.80 | +5.60 |
| plus SFT | 83.22 | −0.58 |
| plus standard GRPO | 81.65 | −2.15 from SFT |
| plus SC-GRPO (E0) | 85.62 | +1.82 from the environment |
| matched continuation | 84.36 | −1.26 from E0 |
| fixed best-evolved harness | 86.33 | +0.71 from E0 |
| recursive evolution (E4) | 88.03 | +2.41 from E0, +1.70 over the fixed-harness control |

Three things fall out that the prose does not foreground.

1. **SFT is net-negative on answer quality.** 83.80 to 83.22. The paper credits SFT with teaching valid transactions, and the write-quality figure supports that (complete 95.8 to 98.1, duplicate-free 92.8 to 94.4), but the answer score drops. The gain attributed to memory policy learning is a SC-GRPO gain.
2. **Further training under the initial harness makes it worse.** 85.62 to 84.36. This is the paper's best control and the reason its central claim is worth taking seriously: the +2.41 cannot be explained by extra optimizer steps.
3. **The clean increment is 1.70, not 2.41.** Training a new policy from SFT with the best evolved harness fixed reaches 86.33. The genuinely recursive part — evolving the harness together with the policy — is the 1.70 above that. Against the 8.6 headline, 1.70 is 20 per cent; against the 8.63 three-benchmark average, the recursion share is 0.80 points, 9 per cent, because two of the three benchmarks carry no recursion.

The paper's own sentence, "This gain is larger than what SFT and SC-GRPO together add over MemRSI -Env", is true and unimpressive: 2.41 against 1.82.

---

## 7 · Joint (d): "unseen settings" for a policy trained on Mem-Gallery only

The claim is true as scoped: one policy, selected on Mem-Gallery, applied to seven other settings with no target training and no checkpoint selection, improving over the matching untrained manager in all seven. The paper even excludes those seven from proposal and selection, which is more than most transfer claims do.

Three qualifications, all from the paper's own Table 6.

- **The gains are against its own untrained environment, not against baselines.** The 11.3 on LME-v2 Enterprise is 41.4 to 52.7. UniversalRAG scores 27.8 there and NGM 19.3, so the margin over baselines is larger — but the sentence the tweet repeats is an ablation, not a comparison.
- **Most of the gain is base training, not recursion.** On LME-v2 Enterprise, SC-GRPO alone goes 41.4 to 51.0 (+9.6) and recursion adds +1.7. Across the seven settings the base training averages +5.49 and the recursive step averages +1.27, ranging from −2.6 on LongMemEval to +3.8 on LME-v2 Web, and negative on two of seven.
- **Two of the "seven unseen settings" are main benchmarks.** MemEye and LoCoMo are unseen by the *Mem-Gallery policy*; both have their own trained policies in Table 1. The abstract's wording is precise; the tweet's is not.

The most interesting transfer result is the one the paper does not lead with: A10, a rejected candidate, scores highest on MemEye while losing on Mem-Gallery. The paper states the lesson plainly — "selection on one benchmark does not always pick the best revision for another". That is a real finding about harness search: the revision is fitted to the benchmark that selects it, and the transfer of the *revision* is weaker than the transfer of the *policy*.

---

## 8 · Joint (e): what the paper says against itself

The limitations section is four sentences and does not mention variance, judge calibration, selection, or compute. It states: the work is for personal assistance with one manager; the recursive study uses 9B and 27B managers and Mem-Gallery as the source; the retained revisions all change feedback and policy updates, and "revisions to the memory harness did not help in our searches"; other environments "may favor different components".

Two more self-criticisms are in the body rather than the limitations, and they are sharper than the ones that made the section. The memory-harness search lost 4.6 points on structure and 1.0 point on reward-time retrieval, with the reason stated: "Changing the memory structure alters the environment the policy acts in" and better reward-time retrieval "raised the reward without the policy writing a better bank". And the answer-refusal category falls from 90.5 to 86.9 as the bank gets richer, because a fuller bank gives the answer agent something plausible to say instead of declining.

That second one deserves to be a headline finding rather than a footnote. A benchmark that scores answers can prefer a memory that declines over one that answers, and a richer memory can lose points for being richer. The paper reports it accurately and then does not follow it: if the metric rewards withholding, the "memory utility" being optimised is not obviously the utility anyone wants.

---

## 9 · House mapping — the bank against the ledger and the gates

**First, the object is not the same object.** MemRSI's bank is written by the manager *about the user*, to answer that user's future questions. It maps to `USER.md` plus the transcript ledger, not to `MEMORY.md`. `MEMORY.md` is the agent writing about itself, which is the thing the house rule says is not a ledger. Reading MemRSI as validation of `MEMORY.md` would be the decoration error this section exists to prevent.

**The three-way mapping.**

| MemRSI component | What it actually is | House counterpart | Status |
|---|---|---|---|
| Validated operations | A deterministic executor checks operation type, layer, and source reference, then applies the transaction | `memory_commit_gate.py`: contradiction on a shared technical anchor, supersession declaration, scope check; findings are candidates, not verdicts | **convergent in form, disjoint in content** — MemRSI checks well-formedness and provenance; the house checks consistency with prior rules. Neither checks truth |
| Source evidence | Every atomic record links to the dialogue round and image; the answer agent re-reads the original round and prefers it to the summary | Canon's primary snapshots, the quote gate, re-read-the-source-this-session | **convergent at the Canon layer, absent at the memory layer** — no `MEMORY.md` entry carries a resolvable source |
| Outcome feedback | Every proposed revision is trained and then scored by a frozen judge on downstream answers; rejected if the score does not rise | none | **the house has no counterpart** — the commit gate has no utility signal at all |

**Friction rows.** Four of these genuinely disagree; two are critical, and one of the criticals disagrees in the paper's favour.

| Row | Paper's position | House position | Verdict |
|---|---|---|---|
| M1 | An operation must pass a deterministic executor before it changes state | An edit must pass the commit gate before it enters `MEMORY.md` | [CONVERGENT] — same shape, different predicate |
| M2 | A record carries its source and the reader can prefer the source to the summary | A Canon claim carries its primary and the quote gate re-reads it | [CONVERGENT] — and it names the gap: the rule stops at the Canon boundary and never reaches `MEMORY.md` |
| M3 | An edit is admissible only if it improves measured downstream utility | An edit is admissible if it does not contradict the record and a human reads it | [CRITICAL DIVERGENCE] — the house cannot say whether any memory edit ever improved anything |
| M4 | The actor proposes, a frozen external judge decides | The agent writes its own memory; a mechanical gate and a human read are the only outside parties | [CRITICAL DIVERGENCE] — the paper is *more* external at selection than the house's memory path |
| M5 | The bank is a model of the user, selected for future answer quality | The ledger is a record of what happened, admitted regardless of future utility | [DIVERGENCE] — different objects, and the paper shows the metric can prefer a memory that declines |
| M6 | One user, one manager, memory serves that user's questions | The record's reader is an outside party with a record; the world is the only certifier | [DIVERGENCE] — the judge is an eval instrument, not a witness |
| M7 | "Recursive", "self-improving", "harness" | The house has iterated review, a memory file, and a commit path | [DECORATION RISK] — demote all three by one register before reuse |
| M8 | A revision must activate and produce finite signals before it is scored | The comprehension gate requires the model to echo a numbered candidate verbatim, or the pass defers | [CONVERGENT] — both refuse to score an edit whose mechanism did not demonstrably run |

**M3, the row that cuts at the house.** The commit gate answers *is this consistent with what we already hold*. It does not answer *did this make the agent better at anything*. The paper's whole apparatus exists because consistency is not utility, and its negative results show why the distinction bites: a revision that raised the training reward lowered the evaluated score. The house has no measurement that would catch the same failure in `MEMORY.md`. The honest statement is not that the house is wrong; it is that the house's gate is a *consistency* gate wearing the name of a *selection* gate, and the line `design it, then let the record select it` has no selection instrument behind it.

**M4, the row that cuts the other way.** The house's own rule is that correction needs an outside party with a record. For Canon, that rule is satisfied. For `MEMORY.md`, it is not: the agent writes, the gate checks form and contradiction, and the human read is the only outside party — with no record of what the human compared against. MemRSI's loop, for all its faults, has a frozen judge and a fixed read path, and the actor cannot touch either. On this one axis the paper's construction is closer to the house's stated standard than the house's own memory path is. That is a genuine disagreement with the house's self-image, and it is recorded rather than smoothed.

**M5, stated carefully because the easy version is false.** It would be tempting to say MemRSI is rolling and the house is append-only. That row fails: the State layer keeps the new value, but History records the transition and Records keep the atomic observation, so the bank preserves superseded values. The real divergence is upstream of that: the manager decides what to record at all, and the objective pays for answering, not for completeness. A memory that never writes a detail cannot be asked about it, and no answer score can penalise what was never stored.

**Vocabulary demotion.** In house voice: *recursive* means iterated over K rounds, not self-modifying; *self-improving* means the score rose, not that the improver's capacity rose; *harness* means a training scaffold of memory I/O rules, reward definition, and advantage assignment, not an agent runtime. The paper's usage is the paper's; the house should not borrow the words at their stronger register.

**What this section is not.** It is not a scorecard for the house against MemRSI's criteria. The two constructions were built for different questions — future answer quality for one user, durable accountability for an outside reader — and the paper's predictions do not bind a system that never claimed to optimise them. What is comparable is the *instrument*, not the architecture: whether an edit was measured at all, and who could have stopped it.

---

## 10 · What is worth adopting as an instrument — a falsifiable proposal, not a build

**F-MEM-UTIL.** Take the next twelve accepted edits to `MEMORY.md`, fixed in advance. For each, construct a matched continuation: the same file, the same number of subsequent sessions, the same token budget, without the edit. Score both against a fixed question set about this host and this operator, through a fixed read path and a fixed answer model, five replicates each. The proposal is falsifiable and cheap: **if accepted edits do not beat matched continuation on at least ten of twelve with a margin outside the F-NOISE-1 floor, the commit gate is admitting edits with no measured utility, and every *this rule helped* line in `MEMORY.md` is unsupported.**

The instrument is the paper's best export. It is the control that separates *more experience* from *a better structure*, and the paper's own result — matched continuation dropping from 85.62 to 84.36 — is the reason to run it: under a fixed scaffold, more training made the system worse. The house has never run the equivalent, and cannot currently distinguish a memory edit that helped from one that merely accumulated.

Two design constraints come from the paper's failures. The read path must be deterministic or replicated, because the house's vector index measures 50 per cent hit@5 on anchor-free paraphrases — candidate recall only, never a gate — and a noisy retriever would reproduce the paper's Memory Read failure, where better reward-time retrieval raised the reward while the bank got worse. And the judge must not be the model that wrote the memory, or the measurement collapses into self-report — which is the failure the house's own rule about a memory the agent writes about itself already names.

This is a measurement, not a feature. It requires no new architecture, no new store, and no change to the ledger.

---

## 11 · Strongest point and weakest joint

**Strongest.** The two controls in Table 2. Matched continuation holds the harness fixed and spends the same training budget; the fixed best-evolved harness retrains from SFT with the winning harness in place. Together they turn *the harness evolved and the score rose* into *the score rose because the harness changed, not because of extra steps* — and the matched-continuation arm goes *down*, which is the result that makes the claim interesting rather than incremental. This is the part of the paper that is an instrument rather than a result, and it is the part worth carrying.

**Weakest.** The selection loop under the headline. Fourteen candidates, one reused 426-question development set, a keep rule of ΔV greater than zero, no replicates, no confidence interval, and no statement that the development conversations are excluded from the reported Mem-Gallery 88.0. The recursive claim therefore rests on +2.41 points selected on a set that is plausibly part of its own report card — and on two of the four accepted revisions being worth +0.30 and +0.24. The causal claim is not nothing; it is unfalsifiable as reported, which is worse than small.

**Runner-up.** The RSI label. The method searches a reward configuration under a frozen evaluator with an outside implementation step. That is AutoRL with a memory-specific search space, and the paper knows it — it cites the lineage. The title and the tweet do not.

---

## 12 · Falsifiers

- **F-MEMRSI-1.** If the four development conversations are shown to be excluded from the Mem-Gallery evaluation in Table 1, C13 weakens from likely to possible. Test: obtain the evaluation split identifiers, or recompute 88.0 on the complement of the 426 questions. No code or data release is named, so the test is blocked until one exists.
- **F-MEMRSI-2.** If five seeds of the E0 to E4 comparison give a mean gain whose interval excludes zero, C9 upgrades to demonstrated. If the interval includes zero, the recursive claim is a point estimate and nothing more.
- **F-MEMRSI-3.** If any revision that changes the memory structure is retained and beats E4, the credit-only finding is falsified. The paper's current evidence is two restricted searches, both negative.
- **F-MEMRSI-4.** If the proposer at E4 retains a higher fraction of its proposals than the proposer at E0, the "recursive" claim gains the evidence it currently lacks. Current data: E0 to E1 retained; E4 to A7 through A10, none retained.
- **F-MEMRSI-5.** House-facing. If the twelve-edit matched-continuation test in §10 shows no difference, the line `design it, then let the record select it` has no selection instrument and must be demoted in place, not quietly retained.
- **F-MEMRSI-6.** If GPT-5.6 Luna is given the same Memory Environment and the same read path and still scores below 88.0, the "outperforms GPT" claim survives as a controlled claim. If it matches or beats, the comparison was about scaffolding, not capability, and the abstract's phrasing is the problem.

---

## 13 · Not established

- That the manager's diagnosis is what produces the revision, rather than the authors' framing of the diagnostic report or the coding step that implements it. The paper does not ablate the proposer against a fixed template.
- That +2.41 is outside run-to-run noise. One run, no seeds, no interval. The house floor is five replicates.
- That the four development conversations are excluded from the reported Mem-Gallery score. The paper is silent; the seven unseen settings are explicitly excluded, which makes the silence about Mem-Gallery conspicuous.
- That the Mem-Gallery evaluation split is disjoint from the 15 RL dialogues and the six SFT dialogues. Mem-Gallery ships no train split, and the paper does not give the evaluation split size. The training corpus of 1,091 grounded questions over 181 sessions is roughly six questions per session; Mem-Gallery's published 1,711 QA over 240 dialogues is roughly 0.6 per session. The paper does not reconcile the densities, and I could not.
- That the Llama-3.3 judge agrees with humans. No human validation, no agreement statistic, no version number, no self-preference control.
- That the gains survive a second judge or a second seed.
- That recursive improvement compounds. The 9B search hit its rejection cap with four consecutive failures from E4.
- That memory-harness edits are harmful in general. Two restricted searches, one run each.
- That GPT or Claude would benefit as *managers*. They appear only as answer agents.
- That any of this transfers outside personal-assistance memory. The paper says so itself.
- That 8.6 is over the strongest baseline. It is over the strongest controlled baseline; the strongest system in the table averages 4.27 behind MemRSI, not 8.63.

---

## 14 · Quote gate — mechanical, with controls

**Population.** Every double-quoted span in this drop outside this section. Double quotes are reserved for paper spans by the typography rule in the header, so the population is exactly the paper-attributed quotations. House spans are in backticks and are checked separately against their own files.

**Normalisation.** Curly quotes to straight, en and em dashes to hyphen, minus sign to hyphen, ligatures via NFKC, soft hyphen removed, hyphenation line breaks rejoined under both rules (delete the hyphen, and keep it), whitespace collapsed, case folded. Nothing else.

**Controls, run first.**

**POSITIVE CONTROL — MUST HIT:** `recursive policy-harness evolution` → **HIT** (present in the title and §2).

**NEGATIVE CONTROL — MUST FAIL:** `the manager grades its own revisions against a held-out test set` → **MISS** (required; the string is absent from `paper.txt`). A HIT here would mean the normaliser or the matcher is broken and every result below is void.

**Result.** First pass, over the drafted drop: 27 spans, 22 present, 5 missed. All five misses were *non-paper* strings that had been put inside double quotes — the house line `design it, then let the record select it` (twice), one generic phrase, and two paraphrases of the paper in §11. Repaired by converting them to backticks or italics. **No paper span was edited to satisfy the gate**, and no paper span missed at any point. Before the second pass, thirteen claim rows were given verbatim paper quotations and §5 gained the paper's own RSI definition — 22 present plus 14 new is the 36 reported here. **Second pass: 36 spans checked, 36 present as literal contiguous substrings of `paper.txt`, 0 missed, 35 distinct.** One span occurs twice: the memory-harness limitation is quoted in C15 and again in §8.

**House-span check, separate population.** One house line is quoted: `design it, then let the record select it` — present verbatim in `layered_agent_architecture_2026-11-23.md` §10. The house figure used in §10, 50 per cent hit@5 on anchor-free paraphrases (4/8), was re-read from `MEMORY.md` this session and carries its own qualifier there: candidate-surface only, never a gate. It is used with that qualifier.

**What the gate is not.** It cannot tell whether a span was quoted in the right sense. It only certifies that the characters are the paper's. The sense is the reader's problem, and §2 is where the sense is argued.

---

## 15 · Receipt

Read in full: `paper.txt`, 134,432 chars, all 28 pages including appendices, tables, figure captions, and the prompt excerpts. Nine primaries and one secondary snapshotted with a `MANIFEST.md` in `memrsi_primaries/`: the paper PDF, its arXiv abstract page and API record, Mem-Gallery (paper and repository README), MemEye, LoCoMo, UniversalRAG (paper, project page, abstract), and Memory-R2, each with a SHA-256 prefix and a note on how far it was read. The tenth snapshot is the tweet, labelled secondary; it came from a search index, not a direct fetch, and the caveat is in the file. No code repository exists for MemRSI itself; the paper names none and the abstract page carries none.

What this drop is not: it is not a reproduction, it did not run any model, and it did not contact the authors. **Local only** — no GitHub push, no NotebookLM ingest, no audio, no outbound send. One drop written, one index row appended (2,614 chars, single physical line), no pre-existing Canon artifact modified; the index was backed up first to `CANON_INDEX.md.bak-20261130-memrsi` (2,614,039 B).
