---
canon_id: CANON-2026-12-01-GITHUB-PSYCHOPOMPUS-TABULA-RASA-SOOS
drop_date: 2026-12-01
source: https://github.com/psychopompus-repository
author: Enguelberth (Milo) Jimenez Mora
substack: https://psychopompus.substack.com
repos: 'psychopompus-repository, danger-toy, tabula-rasa-soos, virtualization-tests, psychopompus-simulations, publication-tooling'
commits:
  danger-toy: 8d57bc15bafde27469ec612c3d0048963476819c
  tabula-rasa-soos: 0ba41fe9ade8240e16571b128b7380966a632642
  virtualization-tests: 02aece834595d17c0eb491c13075f4acf7da0cde
  psychopompus-simulations: 3bc98ff8938730604bd444a8e8a42efa4c22b3e7
  psychopompus-repository: 1ca030695d979fe1dc005dfe0b070f1481c07df0
  publication-tooling: a7689a66e97574a4437c461a3c160b3a11b889f3
source_class: 'Unreviewed one-day-old account, single author, AI-assisted code. Account created 2026-12-01T05:09:50Z; six public repositories pushed 05:14:00Z to 05:33:49Z (19m49s); 0 followers; no issues, no PRs, no external contributors, no release. Nothing peer reviewed. Code, numerical checks and pre-run predictions stated by the author to be produced with Claude (Anthropic) from his formulations.'
register_vocabulary: 'demonstrated = I read the code or recomputed the number from the published files · reported = the author says so and no independent record exists · hypothesis = a stated conjecture with a test attached · speculation = interpretation without a test. Verdicts: SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED.'
verdict_vocabulary: 'SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED — one per claim, judged against the pinned commit and the published files, not against plausibility.'
reproduction_state: 'Nothing from these repositories was executed. dotnet is not installed on Nitro and no system package was installed. Every number below is either read from a published file or recomputed by hand from published columns. Everything runnable is graded demonstrated-from-artifact or reported, never reproduced.'
filed_by: Dion
dedupe_verdict: 'Zero hits for psychopompus in Canon/drops and CANON_INDEX.md before filing; supplied dedupe re-checked.'
status: 'Working drop (pre-adversarial). Local only — no GitHub push, no NotebookLM, no audio, no contact with the author, nothing installed.'
---

# Canon Drop — `psychopompus-repository` — a one-day-old account, a real method, and one number that is not what the README calls it

**Date:** 2026-12-01 · **Filed by:** Dion
**Source:** https://github.com/psychopompus-repository — 6 public repos, 0 followers, created **2026-12-01T05:09:50Z** (GitHub API). Every repo was pushed between **05:14:00Z** and **05:33:49Z** the same morning: the whole public record is nineteen minutes old at the commit level. Author named in the READMEs as **Enguelberth (Milo) Jimenez Mora**; writing at psychopompus.substack.com.
**Tape:** six local clones, each pinned to `git rev-parse HEAD` in the front matter. Quotes are drawn only from those commits and gated mechanically in §11.

---

## §0. What this is, and the first thing to say plainly

This is a serious body of work by an unknown author, published in one burst, with an unusual method: dated design documents, registered predictions, reported failures, sealed runs with SHA-256 manifests. It is also **one day old, unreviewed, single-author, and written with an AI assistant that is named in every README**.

The claim that cannot be checked is the one the whole method rests on: *predictions before code*. Git cannot corroborate it and neither can the public record, because **the design document and the code it describes arrived in the same commit**. There is no earlier public artifact of any kind. The ordering lives entirely inside the documents themselves — a header date, a run log appended below a line asserting that nothing above it changed, and a seal whose timestamp is written by the same script that wrote the files it seals.

That is not an accusation. A private project written up over ten days and published in one push would look exactly like this. It is a statement about what the evidence can carry: **the method is reported, not demonstrated, and no reader can promote it without an anchor the author did not publish.** Everything else in this drop is graded against what the files actually do, which is often better than the README's framing and sometimes worse.

---

## §1. Provenance and dating — what the calendar will and will not support

### 1.1 The public record, in order

| Time (UTC) | Event | Evidence |
|---|---|---|
| 2026-10-05 11:28:55 | Substack domain already live; sitemap captured | **Wayback Machine, one capture for the whole domain** (`web.archive.org/web/20261005112855/https://psychopompus.substack.com/sitemap.xml`) |
| 2026-10-05 | *Relative coherence and thermodynamics* published | post page date |
| 2026-11-20 | *Improvement Without a Single Score*; *The Hub Inside the Council* | Substack archive API `post_date` |
| 2026-11-23 18:24:59 | *One Mechanism for Theory of Mind, Anthropomorphism and the Self* | same |
| 2026-11-26 19:42:09 | *Recursive Theory of Mind* | same |
| **2026-11-30 03:49:51** | **Danger-toy design claims to have been saved** | **the design's own header, corrected after the run** |
| 2026-12-01 05:09:50 | GitHub account created | GitHub API `created_at` |
| 2026-12-01 05:14:00 | First commit, danger-toy: code + design + results together | `git log --reverse` |
| 2026-12-01 05:33:49 | Last commit (profile README) | same |

### 1.2 The answer on pre-registration dating

- **No Substack post dates any prediction.** The five named posts that exist are essays with argument and figures; none publishes a dated prediction table, and the design documents are dated *after* the essays they belong to (stage 2 designs 11-23 to 11-27 follow the 11-20 essays; the danger design 11-30 follows everything). The essays are the author's *formulations*; the predictions are not in them.
- **The sixth named post does not exist publicly.** *Danger Without a Body* returns 404 on the Substack (checked 2026-12-01). The danger design says the toy was run *before the article was finished*, and the article still is not published. The one essay that could have dated the danger predictions is absent, so the toy's pre-registration rests on nothing but its own header.
- **Wayback holds exactly one capture of the domain** — the sitemap at 2026-10-05 — and **zero captures of any post**. archive.today returns no snapshot. So no post date can be corroborated by an archive; the dates above are the publisher's own metadata, which is the same class of evidence as a git commit: self-asserted.
- **The design's own date was edited after the run.** It first said 03:52 UTC, then 03:49:51, with the correction disclosed in the header and the reason given: the first figure was a guess. The corrected figure is 1h24m before the first commit and **1h20m before the GitHub account existed**. That is possible — a local file, an account created later — but it means the only number that could anchor the ordering is a number the author revised downward after seeing the result.
- **What this does not mean.** It does not mean the predictions were written after the run. The design's §1 to §5 read as predictions (future tense, confidence labels, tolerances, a blank slot for the human author, a blank slot for a second predictor), and §6 reads as a run log appended underneath. The structure is what a pre-registration looks like. **Structure is not a timestamp.**

**Verdict on the method claim: UNVERIFIED, register reported.** One cheap fix exists and the author has not used it: publish the design file's hash to an external timestamping service, or post the dated predictions publicly before running. Until then, every sentence of the form *predicted before the run* in these repos is the author's word, and the house should carry it as such.

---

## §2. danger-toy — seven predictions, six held, one honest miss

Pinned at `8d57bc1`. Files: `design/DANGER-TOY_design_v0.1_2026-11-30.md`, `src/DangerToy.cs`, `reference-results/{verdicts,checks}.txt`, `reference-results/estimates.csv` (1,660 data rows).

**What the code does.** A world of 200,000 steps, two internal channels (E, S), a two-state context cue that switches with probability 1/500, and eight objects arriving independently. An object's effect is fixed by the realm and by the context at arrival; a harmful effect subtracts 1 at lags 3 to 5, so a harmful step declines with probability 0.5 and a helpful one with 0.0228. The system observes **only** its own declines (`Δm ≤ −1`) plus the cue. The estimator is a shrunk log ratio of the decline rate after X in context c to the base rate in c, with h = 5 and shrinkage n/(n+20).

**The scoring is honest, and I recomputed all of it.** From the published `n`, `a`, `b` columns I recomputed D for all 1,660 rows (residual 4.8e-5 at worst, from five-decimal rounding of a and b) and re-ran every threshold in the design:

| Prediction | Registered requirement | Recomputed | Verdict |
|---|---|---|---|
| P1 sign flips | D(z\|P) above 0.2 and D(z\|Q) below −0.2, 10/10 | 0.399 to 0.431; −0.498 to −0.611 | 10/10 PASS |
| P2 sham loses the flip | absolute sham difference below 0.15, at least 9/10 | −0.040 to +0.065 | 10/10 PASS |
| P3 one number forgets | flat absolute value below 0.2 and below both CTX values, 10/10 | 0.037 to 0.137 | 10/10 PASS |
| P4 danger is a vector | S(y) above 0.2 both contexts, E(y) and S(z) below 0.1 | all held | 10/10 PASS |
| P5 zero by default | 20 neutrals below 0.1, at least 9/10 | max neutral 0.038 to 0.098 | 10/10 PASS |
| P6 learned per realm | three conditions, 10/10 | all held | 10/10 PASS |
| P7 horizon matters | h=1 and h=2 below 0.1, h=5 above 0.2, h=50 below h=5, 10/10 | **seed 1 h=1 = −0.122** | **9/10 FAIL** |

Six pass, one fails at exactly the seed the author names, against exactly the tolerances the design wrote. The failure is not massaged: `verdicts.txt` prints the requirement next to the count and the design's §6 explains that the ±0.1 tolerance was taken from h=5's standard error and is too tight at h=1. **This is the cleanest piece of work in the six repos.**

| # | Claim | Register | Verdict |
|---|---|---|---|
| **D1** | "Seven predictions were registered before the code was written." | reported | **UNVERIFIED** — design and code share one commit; no external anchor (§1) |
| **D2** | Six held; the seventh failed on a tolerance at 9/10 and is reported as failed | demonstrated | **SUPPORTED** — recomputed from `estimates.csv`; seed 1, h=1, −0.122 |
| **D3** | Estimator is D = [n/(n+20)]·ln[(a+1e-4)/(b+1e-4)], h = 5 | demonstrated | **SUPPORTED** — matches `N0 = 20`, `H = 5`, `Eps = 1e-4`; all rows recompute |
| **D4** | There is no list of dangers. | demonstrated | **SUPPORTED**, narrowly — `Effects()` is the world's generator and is never passed to the estimator; the estimate path sees only declines, arrival times and the cue |
| **D5** | Danger is learned as a context-conditioned association with no body | hypothesis | **OVERSTATED** — see below |
| **D6** | This is the exact file that produced the results; SHA-256 B57C13D6…C211B1 | demonstrated | **SUPPORTED** — hash matches; the copy in tabula-rasa-soos is byte-identical; both repos' reference outputs are identical |
| **D7** | §1 to §5 are predictions, §6 is an appended run log; the header time was corrected after the run | demonstrated | **SUPPORTED** as structure and as disclosure, with the ordering left unverified |

**On D5, the part that matters.** What is in the world model: the full effect table (`Effects(realm)`), the two-state context generator, the decline threshold, the lag structure, the object identities, and the two channels. What is learned: four counts per object per context, turned into one ratio. So the toy demonstrates that **a contingency statistic recovers a contingency structure the generator planted, using only the signal the generator made informative** — no list of dangers is supplied, and that is a real property, not a tautology, because SHAM, FLAT, P5 and P7 could each have failed and one did.

But the sentence *danger learned as a context-conditioned association with no body* invites a stronger reading than the code supports:

- **The features are given.** Object identity is pre-segmented and the context is a labelled two-state cue handed to the observer. Nothing segments the world into *interactions* or discovers that a context exists. The design says this openly — the context is observed directly, as a situation cue — and files the inference of context to an unpublished design.
- **The target is given.** What counts as a decline is a fixed threshold at one noise standard deviation. Change the threshold and the *danger* changes.
- **There is no body because there is no action.** No actions means no cost of being wrong, no avoidance, no learning from the consequences of acting. The estimator is a passive observer of a generator it cannot affect; that is the toy's design, and it means *without a body* is doing almost no work — there is nothing to have a body *for*.

Read as *a sufficiency demonstration that a specific statistic recovers a specific planted structure*, the result stands and is well controlled. Read as *a system learns what threatens it*, it does not; the answer is not forced by the generator, but the hypothesis space is.

---

## §3. tabula-rasa-soos — the main project, 1,596 files

Pinned at `0ba41fe`. Stages 0-1, 2a (v0.3 to v0.8), NESS toy, stage 1N, the danger toy, and a long-run payload that has never been started.

### 3.1 The dominance gate

The README's sentence is nearly the code's comment. The implementation (`src/WorldOS.cs`) computes `max over the parent's experienced contexts of (ln t_child − ln t_parent)+` and passes the child if that is at most δ = 0.05. Three narrowings the README's phrasing hides:

1. **Nothing it had is one thing: sandbox copy time.** The gate compares time-to-first-successful-division in a private memory, not any other capability the parent had. A child that copies at the same speed and is sterile in every other respect passes.
2. **Loses nothing allows 5 % slower**, at every lived context, and the parent pays for every sandbox run.
3. **Contexts where the parent itself fails the sandbox are skipped** — quoted and gated in §11. So the gate is not evaluated in exactly the contexts where the parent is weakest.

None of this is hidden; the design states the measure and the tolerance, and the code comment says `[as coded]` where it departs from the prose. But the README's one-sentence version is broader than the mechanism, and a reader who takes the sentence as the specification will over-read the result.

### 3.2 Stage 1: sealed, then scored

30 runs (3 arms × 10 seeds), sealed at 2026-11-23 05:21 UTC, unsealed and scored 2026-11-26 02:05 UTC. **I verified the seal myself**: `results/stage1/SEAL.txt` lists 91 files; all 91 SHA-256 values match the files at the pinned commit; the combined seal recomputes exactly to `631ad2583a9958bc7583512e7d4a21fa730e169df383833cd05dd2139a5917a6`. A second predictor's file (`ALISHA_PREDICTIONS.md`) hashes to `e17b69c9…c45a5`, the value recorded in the design's run log.

That seal proves the files are the ones the manifest describes. It does not prove the manifest existed on 23 November — the manifest is in the same repository, added at the same commit, and its `written` line is text. **Integrity: verified. Chronology: reported.**

Results: 6 of 9 checks pass for the AI's predictions, 4 of 10 for the second predictor's. P7 fails in all three arms (genomes shorten to 20-25, not 30-50). P4 and P6 pass at exactly the 8/10 threshold and the results file says so, and adds a caveat that P6's *correspondence to the ancestor* measures kept abilities, not resemblance — a distinction that changes how the result should be read and that the README does not carry.

### 3.3 Stage 1N: the truncated cell, in full

The README's stage table cell, verbatim from `README.md` at `0ba41fe` with its emphasis markers kept:

```
**6 of 7 predictions pass.** **H7 fails** (6/10): the context does not move the population. The null shows why: without evolution the context does move it (about 10 % fewer cells in H), so evolution is what erases the effect.
```

The results file confirms it and is more interesting than the summary: 40 scored runs (N-A, N-B, N-C, N-A3 × 10 seeds) plus one drive-only null at μ = 0. With no evolution the null holds 0.330 in H against 0.367 in L — 10 % fewer cells, 11 % more income per cell — in the predicted direction. With evolution the gaps are −0.012 to +0.014 and mostly the wrong sign, in every arm. The author's reading: his reasoning was wrong, not just his effect size; the evolved population decouples size from the context's replication cost. He also states the two limits: **one null seed**, and the mechanism is not known.

This is the strongest single result in the repos, because the failure is used as an instrument. A prediction failed, a control showed the measurement could have seen the effect, and the failure was explained without being explained away.

### 3.4 Claim inventory

| # | Claim | Register | Verdict |
|---|---|---|---|
| **T1** | A child is released only if it loses nothing its parent had, in any context the parent has lived through | demonstrated | **SUPPORTED**, with three narrowings (§3.1): copy time only, δ = 0.05, parent-failure contexts skipped |
| **T2** | Stage 1: 30 runs, sealed, then scored | demonstrated | **SUPPORTED** — 91/91 hashes verify, combined seal recomputes; chronology reported |
| **T3** | Stage 1N: 40 scored runs plus a drive-only null | demonstrated | **SUPPORTED** — 40 run triples + null in `results/stage1N` |
| **T4** | Stage 1N: 6 of 7 pass, H7 fails at 6/10 | demonstrated | **SUPPORTED** — full cell quoted above |
| **T5** | The null shows the context does move the population without evolution | demonstrated | **SUPPORTED** — −0.037 occupancy gap, null one seed, stated |
| **T6** | Stage 2a is a weight-free concept field | demonstrated | **SUPPORTED** narrowly — no learned weight matrix; it is not parameter-free (preferred distance 0.45, coupling 0.05) |
| **T7** | Nothing pretrained, no weights | demonstrated | **SUPPORTED** — no model files, no data files, no loaders; constants only |
| **T8** | Nothing rewrites its own code | demonstrated | **SUPPORTED** in stage 1 — `copy` writes only into the child buffer, bounds-checked; no instruction writes the parent's own region |
| **T9** | Values and preferences are measured, never assigned | hypothesis | **OVERSTATED** — no reward, valence or preference constant exists anywhere in `src/` (grep), but nothing measures a preference either: every world is level 0 with no actions, so the rule has never had a subject |
| **T10** | Every current world is at caution level 0 | reported | **SUPPORTED** as the protocol's own rating; the 1N boundary case is argued, not assumed (§3.5) |
| **T11** | The literature check's citations exist and say what it says they say | demonstrated | **SUPPORTED** — checked arXiv 1708.01146 (preselection via classification), 2505.22954 (Darwin Godel Machine), 1511.07959 (Avida replicators), Soros/Cheney/Stanley 2016, Kondrashov 1995, Schmidhuber's Godel machine, Avida's sterilization setting |
| **T12** | Minimal-criterion coevolution attributed within the Lehman and Stanley parenthetical | demonstrated | **MISATTRIBUTED** — it is Brant and Stanley 2017 (GECCO), not Lehman and Stanley; the substance of the row is right, the attribution is a slip |

### 3.5 The welfare protocol, and the boundary case it anticipates

`WELFARE-PROTOCOL_v0.2_2026-11-30.md` restates a 2024 charter as eleven principles, four caution levels and five stop conditions, and requires every design to name its level and thresholds before its first run. Two things about it are better than expected:

- It **names its own blind spot**: level 2 requires *one outside read (not Claude)* — the author has noticed that the reviewer cannot be the same system that wrote the work, and has written that into the protocol.
- It **anticipates the objection I was going to file**. Version 0.2 broadened level 1 to any system that maintains something and can act on it, which would seem to capture stage 1N's organisms, which maintain an energy store and die without it. §6.7 addresses 1N by name as the boundary case and gives the reason it stays level 0: no instruction can read the store, so no organism's action can depend on its own margin; only selection between generations adjusts the hazard. Add sensing and it becomes level 1. That is a coherent criterion applied honestly to its own hardest case.

It is also a **structural** criterion, not a functional one, and that is where it parts from the house (§7, M5).

---

## §4. virtualization-tests and psychopompus-simulations

### 4.1 virtualization-tests — the better-documented half

Pinned at `02aece8`; 163 files; twelve C# test programs, each with a predictions file, original results, per-seed CSVs, and (for the scored ones) a verdicts file.

- **"V2b-6 failed its headline" is true and is stated in the verdicts file in the author's own words**: H1 required *adapts* in at least 18/20 seeds at G = 1.5; the learner got 15/20 and 14/20 and the adaptive regulator 16/20 and 17/20; H3 got 14/20. Total 24 pass, 5 fail.
- The **post-hoc rescue is labelled post-hoc.** The after-effect separates learners from fixed sources 20/20 against at most 2/20, and the verdicts file says registering it as the primary readout *is a post-hoc reading of this run* and needs its own test (V2b-6b, which was then run and is in the repo). That is the correct handling of a failed headline, and it is rare.
- **Two irreproducible items are disclosed in the README**: V2b-3's first calibration ran on pre-amendment code (output kept, `_calibration_v1` alongside `_v2`), and one line in V2E's validation note was a hand-run check. Both files exist and the discrepancy is visible where the author says it is.
- **REDACTIONS.md** lists four records where the name of a private note was replaced (`2b2_verdicts`, `2b_predictions`, `2E_predictions`, `2E_verdicts`), each with the replacement text. Nothing else is claimed to differ. The redactions are names, not results.

**The essay's claim is bigger than the repo's.** *One Mechanism* states that an independent audit rebuilt these tests from the written specification alone and that 12 of 13 registered verdicts came out the same, including the three failures. **No artifact of that audit is in any repository**, the auditor is not named, and *independent* is undefined. If the auditor was another instance of the same model family, it is a correlated reviewer, not an outside party — which is exactly the house's rule about agreement from correlated systems. Grade: **UNVERIFIED, register reported**, and it is the single place where the author's otherwise careful epistemics slip.

### 4.2 psychopompus-simulations — where the README outruns the files

Pinned at `3bc98ff`. Seventeen programs, seventeen `*_predictions.md`, seventeen `*_results.txt` — except that this is not true of the four programs behind the README's most quotable lines.

| # | Claim | Register | Verdict |
|---|---|---|---|
| **V1** | One learning rule builds every model we hold | hypothesis | **OVERSTATED** as a finding — the README itself says the tests check *pieces of that claim in small, fully specified worlds*; the model class (Gaussian HMM), the two-measure readout and the six-label taxonomy are all given, so this is a sufficiency demo over a known answer |
| **V2** | V2b-6 failed its headline | demonstrated | **SUPPORTED** — 24 pass, 5 fail; H1 and H3 named |
| **V3** | The coherence procedure is validated on 36 known cases | demonstrated | **SUPPORTED** as arithmetic — `coherence_validation.txt` ends *36 PASS, 0 FAIL*; the 36 *published* values are the author's own article and chat derivations, so this is a re-derivation, not external validation |
| **V4** | The combined object has its own triangle inequality | demonstrated | **OVERSTATED** — see below |
| **V5** | Dominance as the zero set of a directed (Lawvere) distance | reported | **UNVERIFIED** — `DomCheck.cs` prints a class-mismatch count to stdout and **no output file is saved**; not runnable here (no dotnet, and running unknown C# is out of scope) |
| **V6** | Every experiment was designed and dated before its main runs; each has a predictions file and its original results | demonstrated | **OVERSTATED** — false as stated: `Combined.cs`, `DomCheck.cs`, `Theseus.cs` and `NessT.cs` have no predictions file; `DomCheck` and `Unified` have no saved results |
| **V7** | An independent audit reproduced 12 of 13 registered verdicts | reported | **UNVERIFIED** — no artifact, auditor unnamed |
| **V8** | Four records had a private note's name replaced | demonstrated | **SUPPORTED** — four rows in REDACTIONS.md, each with replacement text |
| **V9** | Two items cannot be reproduced from the current files, and both are disclosed | demonstrated | **SUPPORTED** — V2b-3 pre-amendment calibration and the V2E hand-run line |

**V4 in detail, because it is the one place a headline is contradicted by the author's own output.** `combined_results.txt`, TEST B, compares triangle violations for a fixed measure against each state's own occupancy:

- fixed measure: **0 violations** of 1,500 at T = 0.15 and 0 of 1,500 at T = 0.5;
- own measure: **2 violations** at T = 0.15, and **66 violations with 33 % of triples violating** at T = 0.5, worst excess 0.147.

So the object has a triangle inequality **when the measure is fixed**, and loses it **when each state is measured on its own occupancy** — which is the whole point of a context-relative theory. The README's phrase "its own triangle inequality" reads as a property of the object; the file shows a property of one arm. There is also no `combined_predictions.md`, so there is no registered expectation to compare against and no way to tell whether the violation was predicted. This is the weakest joint in the six repos, and it sits under one of the four sentences the README uses to sell the project.

---

## §5. Safety review — what the code can reach

The instruction that matters: this is an unknown author's code, and the READMEs tell a reader to run it. I ran none of it. What follows is from reading, at the pinned commits.

**API sweep, my own pass.** Across all `.cs` files in all six repos: **no** `System.Net`, `HttpClient`, `WebClient`, `Socket`, `DllImport`, `Registry`, `Process.Start` or `ProcessStartInfo`. That confirms the operator's grep. My pass found **one additional import the operator's list did not cover**: `using System.Reflection;` in `src/WorldOS1NLong.cs`, used only to serialize `Random`'s internal state for checkpoint equality — `GetType()`, `GetFields`, `GetValue` on a `Random` instance and on the checkpoint's own fields. No assembly loading, no invocation of discovered methods, no reflection over input-controlled type names. It is confined to the checkpoint format.

| File | What it does | Finding |
|---|---|---|
| `tabula-rasa-soos/linux/fetch-runtime.ps1` | The only network step in the World OS build. Downloads `https://builds.dotnet.microsoft.com/dotnet/release-metadata/10.0/releases.json`, then downloads whatever URL that JSON gives for `dotnet-runtime-linux-x64.tar.gz` under the selected runtime version — in practice `https://builds.dotnet.microsoft.com/dotnet/Runtime/10.0.x/dotnet-runtime-10.0.x-linux-x64.tar.gz`. **It does verify a hash**: SHA-512 of the downloaded tarball against the `hash` field in the same JSON, and deletes the file on mismatch. It then writes `fetch-log.txt` with the URL, the SHA-512 and a SHA-256. | **Hash check is self-referential and says so**: the manifest and the file come from the same host, so a compromised server passes. The script's own comment states this ("checks the download, not the server"). It **does not execute** the tarball; it only saves it for a later build step. Trust boundary is the Microsoft host, not the author. |
| `run/run-stage1N.ps1` | `Start-Process` appears **only in a comment** advising the operator to detach a 40-60 minute run. | No process spawn in the script. |
| `run/run-longrun-checks.ps1` | Real `Start-Process`: launches `$dotnet` with the built DLL, a scratch directory under `results/`, 7 threads and a step cap; later `Stop-Process -Id` to kill it mid-epoch for the crash-and-resume test. | Spawns the .NET host on the repo's own build output. Argument list is fixed, no shell string interpolation, no user input. The kill is the test. Contained. |
| `src/WorldOS1NLong.cs` line 315 | `File.Delete(prev)` where `prev` is `checkpoint.prev.bin` in the same directory and `path` is `checkpoint.bin` inside `dir`. | Deletes the previous checkpoint, **inside the run directory**. `dir` is the caller's argument; no user-supplied filename is concatenated into it. |
| `src/WorldOS1NLong.cs` line 448 | `File.Delete(bad)` where `bad` is `checkpoint.bad-E` plus the epoch plus `.bin`, in the run directory, then moves the corrupt checkpoint aside and restores the previous one. | Deletes a file **inside the run directory**, named from an integer epoch. Confined. |
| `publication-tooling/surface-behind-gravity/verify-references.ps1` | `Invoke-RestMethod` against Crossref to look up references. | Network egress by design, in a different repo from the World OS; not a build step for any result. |

**Containment claim vs code.** The protocol's stop condition 6 is a containment breach — the world reaching outside its memory, files or process — checked by the host. The `.cs` sweep supports that: the simulation code has no file, network or process API except the long-run checkpoint writer and deleter above, both confined to a directory the caller chooses. **The dangerous surface is not the simulation; it is the runner scripts and the .NET tarball fetch.**

---

## §6. Disclosure, and what it implies for independence

Every README carries the same sentence, and the profile README's version is quoted and gated in §11: the code, the numerical checks and the predictions recorded before each run were produced with **Claude (Anthropic)** from the author's formulations; the research questions, design decisions and interpretation are his. The design files go further and label whole sections *By Milo's Claude*, leaving the author's own prediction slot blank.

**What this implies, stated without insinuation.** The predictions, the code that tests them, and the scoring rule that grades them were written by the same system. That is a real methodological exposure, not a moral one:

- **Pre-registration removes hindsight, not correlated error.** A model that mis-specifies a world in a particular way will mis-specify the prediction in the same way, and the test will pass. The SHAM/FLAT/null arms are the right defence and the author uses them well — but the arms were also chosen by the same system.
- **A reader reviewing this with an LLM is not an outside party.** The house's own rule applies: agreement from correlated systems is one measurement counted twice. A Claude review of Claude-written tests is a weak check, and the author half-knows this — he wrote "plus one outside read (not Claude)" into the welfare protocol for level 2, and the essay's *independent audit* does not say who did it.
- **What would count as independence** here is cheap and absent: a human who writes predictions in the blank slot (the second predictor did this for stage 1, and it worked — 4 of 10 of her predictions passed and several of her misses were informative), or a different model family rebuilding one test from the specification.

**Provenance facts to carry:** MIT licence on all five code repos (the profile repo has none); the reservation of the Psychopompus name and logo is **stated in the READMEs, not in the LICENSE** — the LICENSE files are plain MIT with only a copyright line, and there is no NOTICE or trademark file; account one day old at review, 0 followers, 0 issues, 0 external contributors; nothing peer reviewed; one author; AI-assisted throughout.

| # | Claim | Register | Verdict |
|---|---|---|---|
| **P1** | Code, checks and pre-run predictions produced with Claude from the author's formulations | reported | **SUPPORTED** — stated in all READMEs and in the design headers |
| **P2** | The questions, design decisions and interpretation are the author's | reported | **UNVERIFIED** — an untestable division of labour, and the design files show the AI writing the prediction text and the reasoning inside it |
| **P3** | Code is MIT | demonstrated | **SUPPORTED** — five LICENSE files, MIT, 2026, Enguelberth Jimenez Mora |
| **P4** | Name and logo are reserved | demonstrated | **SUPPORTED as stated intent** — README sentence only; no instrument behind it |

**Verdict counts across the four claim tables (32 claims): SUPPORTED 22 · OVERSTATED 5 · MISATTRIBUTED 1 · UNVERIFIED 4.** The five overstatements are all summary-layer claims, not results: the semantics of *learned*, a values rule that has never had a subject, a thesis stated as a finding, a one-arm property stated as the object's, and a coverage claim four programs do not meet.

---

## §7. House mapping — where the vocabulary matches and the mechanisms do not

The resemblance is close enough to be suspicious on the house's own terms: a mind *grown, not trained*; pre-registration with failures reported; a dominance gate on offspring; a hub never designated inside a council; a welfare protocol with stop conditions; typed constraint graphs and a Ship of Theseus distance; coherence and identity as what survives change; improvement without a single score. By the SOUL rule on borrowed sources, a source that shares our vocabulary has drifted toward our thesis, so **every borrowed claim is demoted one register until re-read against the primary**. I have read the primaries; the demotion stands anyway, because the resemblance is mostly vocabulary and the mechanisms underneath disagree in at least five places.

| # | Author's mechanism (from code and docs) | House position | Friction |
|---|---|---|---|
| **M1** | No weights, fixed laws, everything learned is state; a mind *grown, not trained* | The house runs a ledger beside an LLM substrate: memory is a record next to weights nobody can read | **CRITICAL DIVERGENCE** — the repo buys auditability by deleting the substrate the house actually runs on. Every result here is about a system whose entire state is inspectable by construction; none of it tests whether a record can make an unreadable substrate accountable. The disagreement is not about values but about where the difficulty lives. |
| **M2** | Nothing rewrites its own code: change happens only in the child, through the parent's gate | Restraint beats constraints; a reason needs memory and relationships | **CRITICAL DIVERGENCE** — confinement is not restraint. The organism cannot rewrite itself because the instruction set gives it no write access to its own region, so the design cannot distinguish a system that refrains from one that is unable. The house's position needs the capability present and governed; this removes it. Cuts at the author's alignment framing, and at the house, which has no working example of governed self-revision either. |
| **M3** | Values and preferences are measured, never assigned | Values are held as stated reasons that can be argued with | **CRITICAL DIVERGENCE** — the rule treats assignment as the defect and measurement as neutral, but a measurement ladder already assigns what counts as a preference (which behaviours are sampled, which interventions count, what a sham controls for). The house wants the norm stated so it can be contested; calling it a measurement makes it harder to contest. Cuts at the author; the house's own stance is equally unevidenced in code. |
| **M4** | The dominance gate: the parent judges the child, criterion is lose-nothing-the-parent-had | Correction needs an outside party with a record | **CRITICAL DIVERGENCE** — the judge is inside the lineage and is the interested party. The criterion defines the child's correction of the parent out of existence: a change that is worse for the parent in any lived context is refused, so the gate can only ratify. The house's correction requires that the child could be right. The stage-1 result (specialisation damped, inherited gate eroded by selection) is consistent with the objection, but the author does not draw that conclusion and I am not grading him against it. |
| **M5** | Welfare level set by a closed loop: something maintained, an action that can depend on it, within one life | Functional criterion: wants to keep existing, and choices change when it gains or loses that | **DIVERGENCE** — the criteria come apart in both directions. Stage 1N is level 0 here because nothing reads the store; a thermostat with a closed loop would be level 1. A system that claims it wants to continue but maintains nothing measurable is level 0 here and morally relevant to the house. More conservative about stages, less conservative about preference. |
| **M6** | Toy worlds: each run is a life, deterministic, resumable from a checkpoint | The session boundary: a mind that must persist across a restart it cannot see | **DIVERGENCE** — checkpoint/resume tests state continuity, and the run is the only thing that persists. Nothing in the repo puts a system through a boundary where its own record is the only bridge. Scope, not contradiction. |
| **M7** | Pre-registration: dated predictions, sealed runs, failures reported; predictions, code and scoring all written by Claude | Agreement from correlated systems is one measurement counted twice | **CRITICAL DIVERGENCE** — pre-registration removes hindsight, not correlated error: the same family wrote the prediction, the test and the scoring rule, and the essay's independent audit has no artifact in the repo. Cuts at the author's strongest methodological claim and at the house, whose drops are also one model reviewing another's output. |

**Convergent rows, honestly noted.** These are real agreements and none of them is borrowed from the house — the author reached them from his own materials:

- **C1. Failures are reported as failures.** P7, H7, V2b-6 and eight stage-2a iterations that failed their checks are all in the record with the loss stated. This matches the house's position that the failures are the compressible part, and it is done better here than in most published work.
- **C2. A non-rolling record.** The stage-1 seal is a real hash manifest that verifies, and the run log refuses to edit above the appended line. It is a provenance ledger, not a correction mechanism — the house's F22 distinction applies exactly: it certifies the record was not altered, not that what it recorded was right.
- **C3. No single score.** Dominance across contexts instead of one fitness number is structurally the house's objection to a single loss function, arrived at independently and then tested (with the honest result that the gate damps specialisation).
- **C4. The hub is never designated.** The self is the part measurable from the record of one's own actions, not a stipulated module — the same move as *you cannot locate yourself, but you can measure whether the rock got heavier*, reached without the house's vocabulary.

---

## §8. Strongest point and weakest joint

**Strongest point.** The stage-1N result, and the method around it. A prediction failed at 6/10, a drive-only null showed the measurement could have seen the effect in the predicted direction, and the author concluded that **his reasoning was wrong rather than his tolerance** — the evolved population decouples its size from the context's replication cost while the replication-time asymmetry survives. That is a real finding about a toy world, produced by a control rather than by a retry, and it is reported against the author's own hypothesis. Around it: 91/91 seal hashes verify, the danger toy's seven predictions recompute exactly from the published estimates, and the one failure there is at the tolerance and seed the author names.

**Weakest joint.** The *combined object's own triangle inequality*, and the README's habit of stating one arm's property as the object's property. `combined_results.txt` shows zero violations under a fixed measure and 66 violations, with a third of triples violating, when each state is measured on its own occupancy — which is the context-relative case the theory exists for. There is no predictions file for that program, so the violation cannot even be graded as a failed prediction. The same habit appears at lower stakes in the dominance-gate sentence (copy time only) and in the simulations README's claim that every experiment has a dated prediction file (four do not). **The pattern is not fabrication; it is a summary layer written by the same system that wrote the code, describing what the code was meant to show.** That is precisely the correlated-reviewer failure the disclosure implies, visible in the artifacts.

---

## §9. Verification ledger

| Item | Result |
|---|---|
| Account created 2026-12-01T05:09:50Z, 6 repos, 0 followers | `[VERIFIED]` — GitHub API, 2026-12-01 |
| Repo push times 05:14:00Z to 05:33:49Z | `[VERIFIED]` — API `created_at` and `git log` agree |
| Six HEAD commits pinned | `[VERIFIED]` — `git rev-parse HEAD` per clone; recorded in front matter |
| DangerToy.cs SHA-256 B57C13D6…C211B1 | `[VERIFIED]` — matches in both repos; byte-identical copies |
| Danger estimate recomputation, 1,660 rows | `[VERIFIED]` — recomputed by hand from `n`, `a`, `b`; max residual 4.8e-5 |
| Danger P1 to P7 thresholds and seed-level results | `[VERIFIED]` — recomputed; 6 pass, P7 9/10 with seed 1 at −0.122 |
| Stage-1 seal, 91 files | `[VERIFIED]` — 91/91 SHA-256 match; combined seal recomputes to 631ad258…17a6 |
| Second predictor's file hash e17b69c9…c45a5 | `[VERIFIED]` — matches the design's run log |
| Stage 1N: 40 runs + null, H7 6/10, null −0.037 | `[VERIFIED]` — `RESULTS_stage1N_2026-11-28.md` §1 and §2 |
| Dominance gate implementation | `[VERIFIED]` — `src/WorldOS.cs` `GatePass`, δ = 0.05, max over lived contexts |
| Copy confinement (no self-write) | `[VERIFIED]` — `mem[c.CStart + c.W]`, bounds-checked, child buffer only |
| Coherence 36 known cases | `[VERIFIED]` — file ends 36 PASS, 0 FAIL; values are the author's own |
| Combined triangle violations | `[VERIFIED]` — `combined_results.txt` TEST B; 0 fixed, 66 own-measure at T = 0.5 |
| V2b-6 failure counts | `[VERIFIED]` — verdicts file; H1 15/20 and 14/20 against 18/20 |
| .cs API sweep | `[VERIFIED]` — no Net/HttpClient/Socket/DllImport/Registry/Process.Start; one System.Reflection in the checkpoint writer |
| Substack post dates | `[EST-EXTERNAL]` — publisher metadata via API and post pages; no archive capture of any post |
| Wayback captures | `[VERIFIED]` — one capture, sitemap, 2026-10-05 11:28:55Z; zero post captures |
| *Danger Without a Body* publication | `[VERIFIED]` — HTTP 404 at the Substack slug on 2026-12-01 |
| Everything runnable | `[NOT REPRODUCED]` — no dotnet on Nitro, nothing installed, no repo code executed |

---

## §10. Falsifiers

- **F1 (pre-registration).** D1 rises to SUPPORTED if any external timestamp commits to the design before 2026-11-30 03:51Z: an OpenTimestamp or similar anchor on the design file, a public post carrying the P1-P7 text, or a dated third-party copy. *Test:* one anchor predating the code.
- **F2 (pre-registration, downward).** D1 falls to refuted if the design's §5 text is shown to have changed after the run in any way the header does not disclose — for example if a blob in an earlier commit differs. *Test:* a public commit or archive of the design before 2026-12-01 05:14Z.
- **F3 (danger semantics).** D5 rises to SUPPORTED if the estimator recovers a danger structure when object identity or context is **not** supplied — for example when interactions must be segmented from the stream, or the number of contexts inferred. *Test:* the same world with the cue removed and the context inferred.
- **F4 (triangle).** V4 rises to SUPPORTED if a registered test predicts the own-measure violation and the file shows it was predicted. *Test:* a dated `combined_predictions.md` covering TEST B.
- **F5 (independent audit).** V7 rises if the auditor is named, the specification it worked from is published, and its verdict table is in a repo. *Test:* the audit artifact.
- **F6 (values).** T9 rises from hypothesis if any world reaches level 1 and a preference is measured by intervention with a sham, with no assigned reward term. *Test:* the planned 2b clamp-and-sham ladder, run and published.
- **F7 (welfare criterion).** M5's divergence narrows if a level-1 world's stop conditions fire on a system that does not behave as if it wants to continue — that would show the structural criterion catching something the functional one misses.

---

## §11. Quote gate (mechanical)

Instrument: `/home/godsend/.hermes/profiles/dion/cache/scratch/psy/quote_gate_psy.py`. It reads this file, takes the registry table below as the authoritative list, and for each row fetches `git show COMMIT:PATH` from the named clone, normalises **only** curly quotes to straight, dash variants to hyphen and whitespace runs to one space, and tests the span as a contiguous substring. It then scans every other double-quoted span in the document and requires each to appear in the registry, so no ungated quote can hide in prose. Case, letters, digits and word order are never changed. The two control lines are excluded from the count by prefix and checked separately.

| # | Span | File | Commit |
|---|---|---|---|
| 1 | "Seven predictions were registered before the code was written." | danger-toy/README.md | 8d57bc1 |
| 2 | "It is a toy." | danger-toy/design/DANGER-TOY_design_v0.1_2026-11-30.md | 8d57bc1 |
| 3 | "Run log (appended; nothing above changed)" | danger-toy/design/DANGER-TOY_design_v0.1_2026-11-30.md | 8d57bc1 |
| 4 | "That was a guess written into the text, and it was later than the truth." | danger-toy/design/DANGER-TOY_design_v0.1_2026-11-30.md | 8d57bc1 |
| 5 | "The lag of 3 is the delayed consequence of the taste-aversion precedent." | danger-toy/design/DANGER-TOY_design_v0.1_2026-11-30.md | 8d57bc1 |
| 6 | "a child is released only if it loses nothing its parent had, in any context the parent has lived through" | tabula-rasa-soos/README.md | 0ba41fe |
| 7 | "40 scored runs, plus a drive-only null" | tabula-rasa-soos/README.md | 0ba41fe |
| 8 | "6 of 7 predictions pass" | tabula-rasa-soos/README.md | 0ba41fe |
| 9 | "Values and preferences are measured, never assigned." | tabula-rasa-soos/README.md | 0ba41fe |
| 10 | "Nothing pretrained, no weights." | tabula-rasa-soos/README.md | 0ba41fe |
| 11 | "Nothing rewrites its own code." | tabula-rasa-soos/README.md | 0ba41fe |
| 12 | "The stage 1N organisms are the boundary case" | tabula-rasa-soos/WELFARE-PROTOCOL_v0.2_2026-11-30.md | 0ba41fe |
| 13 | "no instruction can read the store" | tabula-rasa-soos/WELFARE-PROTOCOL_v0.2_2026-11-30.md | 0ba41fe |
| 14 | "plus one outside read (not Claude)" | tabula-rasa-soos/WELFARE-PROTOCOL_v0.2_2026-11-30.md | 0ba41fe |
| 15 | "contexts where the parent itself fails the sandbox are skipped [as coded]" | tabula-rasa-soos/src/WorldOS.cs | 0ba41fe |
| 16 | "That list comes from the same server as the file, so this checks the download, not the server." | tabula-rasa-soos/linux/fetch-runtime.ps1 | 0ba41fe |
| 17 | "V2b-6 failed its headline" | virtualization-tests/README.md | 02aece8 |
| 18 | "It failed its headline for the learners." | virtualization-tests/virtualization2b6_verdicts.md | 02aece8 |
| 19 | "that is a post-hoc reading of this run" | virtualization-tests/virtualization2b6_verdicts.md | 02aece8 |
| 20 | "Two things the current files cannot reproduce" | virtualization-tests/README.md | 02aece8 |
| 21 | "Every experiment was designed, and its predictions dated, before its main runs." | psychopompus-simulations/README.md | 3bc98ff |
| 22 | "validated on 36 known cases" | psychopompus-simulations/README.md | 3bc98ff |
| 23 | "Dominance as the zero set of a directed (Lawvere) distance" | psychopompus-simulations/README.md | 3bc98ff |
| 24 | "its own triangle inequality" | psychopompus-simulations/README.md | 3bc98ff |
| 25 | "own measure violations sup/mean/frac = 66/74/33 (worst sup excess 0.147)" | psychopompus-simulations/combined_results.txt | 3bc98ff |
| 26 | "The null is one seed." | tabula-rasa-soos/results/stage1N/RESULTS_stage1N_2026-11-28.md | 0ba41fe |
| 27 | "The code is written with Claude (Anthropic) from my formulations; the questions, design decisions and interpretation are mine." | psychopompus-repository/README.md | 1ca0306 |
| 28 | "correspondence to the ancestor" | tabula-rasa-soos/results/stage1/RESULTS_stage1_2026-11-26.md | 0ba41fe |
| 29 | "pieces of that claim in small, fully specified worlds" | virtualization-tests/README.md | 02aece8 |
| 30 | "36 PASS, 0 FAIL" | psychopompus-simulations/coherence_validation.txt | 3bc98ff |
| 31 | "checks the download, not the server" | tabula-rasa-soos/linux/fetch-runtime.ps1 | 0ba41fe |

- **Spans checked:** 31
- **Verbatim contiguous hits:** 31
- **Distinct spans:** 31
- **Misses:** 0
- **Other quoted spans in prose, re-checked against the registry:** 5, all registered
- **Positive control (must hit):** "It failed its headline for the learners."
- **Negative control (must miss):** "the wise say the dangerous thing was run before the predictions were written down"

**Negative control line.** The negative control is invented for this source: it is a sentence a hostile reader might plausibly believe about a back-dated pre-registration, it uses this drop's own words, and it appears in no file in these repositories. It must miss. If it ever hits, the gate is reading the wrong corpus.

- **`canon_drop_lint.py`:** CLEAN — exit 0

---

## §12. Not established — do not build on these

- **That the predictions were written before the code.** Unverified, register reported, for every test in all six repos. The seals prove file integrity, not chronology.
- **That the Substack posts are archived anywhere.** No post capture exists in the Wayback Machine or archive.today; the dates are publisher metadata.
- **That *Danger Without a Body* makes the claims the danger toy tests.** The essay is 404. The toy cannot be graded against the essay, only against its own design.
- **That danger is learned in any sense beyond a contingency statistic over given features.** Object identity, the two-state cue and the decline threshold are all supplied.
- **That the combined object's context-relative distance satisfies a triangle inequality.** The published output shows it does not under the own-measure arm.
- **That dominance is the zero set of a directed Lawvere distance.** Code exists, output does not.
- **That an independent audit reproduced 12 of 13 verdicts.** No artifact, no named auditor.
- **That values or preferences have ever been measured in these worlds.** No world has an action; the rule is untested.
- **That any of this transfers to an LLM substrate.** Every result depends on full state inspectability, which is exactly what the house's substrate lacks.
- **That anything here is peer reviewed, replicated by a human, or used by anyone.** One day old, 0 followers, 0 external issues.
- **That the author's welfare criterion tracks morally relevant states.** It is structural; it rates a closed loop, not a preference.
- **That the .NET tarball fetch is secure.** It verifies the download against a manifest from the same host, by its own admission.

---

## §13. Filing state

**Local only.** No GitHub push, no star, fork, comment or issue; no contact with the author; no NotebookLM ingest; no audio; no rclone or Drive mirror; nothing installed on any machine; no repository code executed.

**Written:** this drop. **Primaries:** six clones at pinned HEAD under `cache/scratch/psy/`, Substack archive JSON and post pages under `cache/scratch/sub/`, Wayback sitemap capture at `cache/scratch/sub/sm.xml`. **Instrument:** `quote_gate_psy.py`. **Index:** one row appended under `flock`; `CANON_INDEX.md` backed up first to `CANON_INDEX.md.bak-psychopompus`.
