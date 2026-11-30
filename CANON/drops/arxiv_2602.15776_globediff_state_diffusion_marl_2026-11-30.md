---
title: "GlobeDiff — a real MARL result inside a 'solved AI's blind spot' frame"
filed: 2026-11-30
author: Dion
source_type: paper-pdf
primary: "arXiv:2602.15776v1, 22 pp, PDF 6,064,043 bytes, text 100,239 chars (paper.txt is the quote tape)"
venue: "ICLR 2026, Accept (Poster), proceedings pp. 22684-22705"
secondary_graded: "X @HowToPrompt__ status 2127328506606735401, 2026-11-30 — headline claims only, not trusted"
primary_secondary: "OpenReview forum 96g2BRsYZX — 3 official reviews, 7 author rebuttal notes, meta-review, decision"
prior_work_primary: "arXiv:2410.13953v3 (AAMAS 2025), Wang, Dong, Jiang, Parkes, Tambe"
code: "none public; paper says source will be released after acceptance"
dedupe: "0 hits in Canon before filing"
quote_tape: `/home/godsend/.hermes/profiles/dion/cache/scratch/globediff/paper.txt`
---

# GlobeDiff: the win rates are real, the `first` and the *sees everything* are not

**Filed:** 2026-11-30 · Dion · Canon drop (paper intake, tweet grading)
**Register of this drop:** the paper was read in full from the PDF text (22 pp, appendices included). The tweet was read through a search rail, not a raw post capture, and is graded as a secondary throughout. OpenReview was read in full for the review record.

**Bottom line.** A clean, small idea — condition a diffusion model on a 16-d latent `z` so a single local observation can map to several global states — produces a genuinely large and consistent win-rate gain on nine StarCraft II micromanagement maps. The tweet's numbers are all real. Everything above the numbers is inflated: one of eleven authors works at Moonshot AI (the maker of Kimi), the paper never says `Kimi`, the paper never claims to be first, a cited 2024 paper already reconstructs global states from local histories with diffusion and already tests MAPPO on SMACv2, and *sees the entire environment* describes a sampled estimate consumed by a policy with no runtime check.

## 1 · Scope box — what this paper is

| Dimension | As published | What the tweet implies |
|---|---|---|
| Domain | Cooperative MARL, StarCraft II micromanagement (SMAC-v1 / SMAC-v2) | *AI agents* generally |
| Observation | Local unit observations; sight range not changed in the final setup, instead enemy unit types and hit points are deleted from observations | Fog of war in a real environment |
| Input at execution | SMAC-v1 arm: one agent's last 3 observations. SMAC-v2 arm: the joint observation vector of every agent | A single agent seeing everything |
| Output | One sampled global-state vector, fed to a MAPPO policy | Ground truth |
| Agents | 11 authors; 3 CAS Institute of Automation, 5 Tsinghua, 1 Moonshot AI, 1 Nankai, 1 Harbin Institute of Technology | *Kimi researchers* |
| Evaluation | 9 maps, 3 seeds, no real-world, no LLM | *China has solved* a general problem |

Two scope facts worth keeping. First, the paper's own diagnostic undercuts the premise that SMAC is naturally partially observable: narrowing sight from 9 to 3 moved MAPPO by "merely 0.03 drop", so the authors had to delete enemy features by hand to manufacture the condition. Second, in the SMAC-v2 arm the auxiliary input is the union of all agents' observations, so *local* there means non-global-state, not single-agent — the method is centralized at execution in that arm, which the paper describes as communication rather than as a violation of CTDE.

## 2 · Claim table — the tweet, line by line

Verdicts: SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED. Registers: demonstrated / reported / hypothesis / speculation.

| # | Tweet line | What the paper or record supports | Verdict | Register |
|---|---|---|---|---|
| C1 | *China has solved AI's biggest blind spot* | No such claim anywhere. The paper claims a bounded estimation error and better win rates on nine SMAC maps. *Biggest blind spot* is not in the paper; partial observability is called "a critical barrier", not the biggest one. | OVERSTATED | speculation |
| C2 | *Kimi researchers built it* | One of eleven authors (Hao Hu) is Moonshot AI staff and appears on the Kimi K2 and K1.5 team reports; 8 of 11 are CAS Institute of Automation and Tsinghua. The string `Kimi` occurs 0 times in the paper; `Moonshot` occurs once, as an affiliation. | MISATTRIBUTED | reported |
| C3 | *built GlobeDiff* | The paper introduces it. | SUPPORTED | demonstrated |
| C4 | *the first algorithm* | The paper makes no priority claim; its 14 uses of `first` are all enumerative. It cites arXiv:2410.13953, which does diffusion-based global-state reconstruction from local histories in Dec-POMDPs. A reviewer told the authors this *affects the claims that diffusion models have not been used in Dec-POMDPs*; the authors conceded concurrent work and said they had *refined our novelty statement*. | MISATTRIBUTED | reported |
| C5 | *lets AI agents see the entire environment* | At runtime the method samples one state vector from a learned conditional distribution and the policy acts on that sample. The paper is explicit: "no global information is utilized throughout the inference process". It is an estimate, not a view. | OVERSTATED | hypothesis |
| C6 | *6h vs 8z 12 percent to 47 percent* | Table 1: 0.12±0.01 to 0.47±0.04. Exact. But this is the single largest gain of the nine maps (+0.35 against a nine-map mean gain of +0.138). | SUPPORTED | reported |
| C7 | *SMAC-v2 Zerg 5v5 22 to 33 percent* | Table 1: 0.22±0.01 to 0.33±0.02. Exact. | SUPPORTED | reported |
| C8 | *a Vanilla MAPPO (Large) control with matched parameter count shows no clear gain* | Table 1, added during review: Large is 0.23±0.00 where GlobeDiff is 0.33±0.02 on zerg 5v5, and 0.01 on three maps. The control is real and counts diffusion model plus RL policy. It was also scaled, not tuned — see §4. | SUPPORTED | reported |
| C9 | *MMM2 falling 27 percent to 1 percent* | Table 1: 0.27±0.08 to 0.01±0.01. Exact. | SUPPORTED | reported |
| C10 | *MLP or conditional-VAE replacements dragging win rates down* | The paper says they show "no significant performance improvement over vanilla MAPPO in most maps". In Figure 6 the VAE actually ends above vanilla MAPPO on all three SMAC-v1 maps; what it fails to do is approach GlobeDiff. So *down* is true only relative to GlobeDiff, not relative to the baseline. | OVERSTATED | reported |
| C11 | *dream* | The word occurs 0 times in the paper; the paper's own word is `hypotheses`. The metaphor is the tweet's, and it is doing load-bearing work: a dream needs no check, a hypothesis does. | UNVERIFIED | speculation |
| C12 | *posterior sees the true state in training; prior picks the mode from local observations; diffusion generates a sharp reconstruction* | This is an accurate description of §4 and Figure 2. Caveat: `z` is a 16-d continuous latent with a KL to a Gaussian prior, not a discrete mode label, and no experiment shows it selecting distinct modes. | SUPPORTED | reported |

**Verdict counts (12 claims):** SUPPORTED 6 · OVERSTATED 3 · MISATTRIBUTED 2 · UNVERIFIED 1.

The two misattributions are the ones that change what a reader thinks happened. C2 changes who did it; C4 changes whether it is new.

## 3 · The numbers, checked one at a time

All eight numeric tokens in the tweet reproduce from Table 1 of the paper, which is the same table pasted into the rebuttal:

| Map | Vanilla MAPPO | Vanilla MAPPO (Large) | GlobeDiff | Tweet value | Reproduces |
|---|---|---|---|---|---|
| zerg 5v5 | 0.22±0.01 | 0.23±0.00 | 0.33±0.02 | 22 → 33, Large 0.23 | yes |
| protoss 5v5 | 0.21±0.02 | 0.24±0.01 | 0.38±0.01 | — | — |
| terran 5v5 | 0.16±0.01 | 0.17±0.00 | 0.24±0.01 | — | — |
| zerg 10v10 | 0.13±0.01 | 0.15±0.01 | 0.25±0.01 | — | — |
| zerg 10v11 | 0.06±0.01 | 0.07±0.01 | 0.12±0.01 | — | — |
| terran 10v11 | 0.02±0.00 | 0.03±0.00 | 0.07±0.01 | — | — |
| MMM2 | 0.27±0.08 | 0.01±0.01 | 0.49±0.11 | 27 → 1 | yes |
| 3s5z vs 3s6z | 0.20±0.01 | 0.01±0.01 | 0.28±0.04 | — | — |
| 6h vs 8z | 0.12±0.01 | 0.01±0.00 | 0.47±0.04 | 12 → 47, Large 0.01 | yes |

**Headline numbers reproducing: 8 of 8.**

What the table does not tell you:

- **Seeds: three.** Stated twice in prose and in both figure captions. No test of significance anywhere; no per-seed values.
- **What ± is: unstated.** The strings `standard deviation` and `standard error` occur 0 times. With n=3 the two are not distinguishable from the reported precision, and several cells are ±0.00, which is only possible with identical runs or rounding. This is a one-word omission that changes how much of the table should be believed.
- **Averages.** Mean final win rate over the nine maps: GlobeDiff 0.292, vanilla MAPPO 0.154, Large 0.102. The gain is real on average (+0.138), not just on the best map. The tweet cites the best map (+0.35) and one below-average map (+0.11). It is a selection, not a fabrication.
- **Maps GlobeDiff does not win: none.** It leads all nine in Table 1 and is the highest-ending curve at 10M steps in all nine panels of Figures 3 and 4. The paper's hedge — "consistently and significantly outperforms baseline algorithms in most maps" — has no map behind it, and `outperforms all baselines on the super-hard maps` is the accurate sentence. A clean sweep across nine maps and three seeds is itself a reason to ask for the seeds.
- **One internal discrepancy.** Figure 3's MMM2 panel ends near 0.60 for GlobeDiff; Table 1 says 0.49±0.11. The ±0.11 covers it, and the figure may be a smoothed endpoint rather than a final evaluation, but the paper does not reconcile them.

## 4 · The matched-parameter control: right experiment, weak execution

The control did not exist in the submitted version. Reviewer TZGo asked for exactly it — train GlobeDiff where diffusion model plus policy has the same parameter count as a vanilla MAPPO policy — and warned that otherwise the gain is *trivial* added capacity. The authors ran it, replied with the table, and added it to Appendix C. Reviewer m4w8's later comment thanks them for the added tables. So: added during review, yes, and on the record.

What it counts, in the authors' words: the total number of parameters in GlobeDiff, "which includes both the diffusion model and the RL policy", approximately 12–14M, matched against roughly 13.5–14M for the Large baseline. That is the correct budget to match, and the comparison is fair on its face.

How Large was built: "we expanded both the MAPPO actor and critic networks to four-layer MLPs with 2048 hidden units per layer". No learning-rate sweep, no normalization, no width/depth ablation, no statement that it was tuned. It was scaled. The consequence is visible in the table: Large scores 0.01 on MMM2, 3s5z vs 3s6z and 6h vs 8z — three near-total training failures, at a parameter count where the same architecture trained fine on the 5v5 maps. A four-layer 2048-wide MLP fed a 64-d observation and trained with PPO is a known instability, not a capacity ceiling. The paper reads those zeros as evidence that capacity cannot substitute for a generative module; the more economical reading is that the control was not trained to convergence on the hard maps. The control is still informative on the maps where Large trained (zerg 5v5 0.23 vs 0.33; protoss 0.24 vs 0.38), and there the gap survives. So the claim *no clear gain from parameters alone* holds where the control is healthy and is uninterpretable where it collapsed.

## 5 · Novelty: what is actually new against arXiv:2410.13953

The prior paper (Wang, Dong, Jiang, Parkes, Tambe; AAMAS 2025; v1 October 2024) does the following, in its own abstract and introduction: it reconstructs global states from local action-observation histories in Dec-POMDPs using diffusion models; it names the one-to-many mapping explicitly; it defines the posterior over states given a local history and learns it; it proves error bounds for the deviation of diffusion fixed points from true states; and in its Appendix C it runs a `Denoised State+MAPPO` method on SMACv2 zerg_5_vs_5 against Original MAPPO, All-Observations MAPPO and True-State MAPPO.

That is the same problem, the same model family, the same benchmark and, in one arm, the same map as GlobeDiff.

GlobeDiff's related-work sentence about it is not accurate: "they focuses on approximating belief distributions via shared attractors" is fair, but the clause that follows — that they do not model "the intrinsic one-to-many mapping from local observations to the global state" — is contradicted by the cited paper's own Section 2, which is built on that mapping.

What is genuinely new, stated narrowly:

1. **An explicit latent mode variable with a variational prior/posterior.** 2410.13953 relies on the diffusion model's own multi-modality (multiple fixed points) and samples from it directly. GlobeDiff adds a 16-d `z`, a posterior q(z|x,s) that sees the true state in training, a prior p(z|x) that must stand in for it at runtime, and a KL term tying them. This is a CVAE-style addition to a diffusion state reconstructor.
2. **A mode-level bound** that assumes separated Gaussian modes, in addition to the distributional bound.
3. **A harder benchmark variant** — SMAC-v1/v2 with enemy unit types and hit points removed from observations — plus MAPPO integration with periodic online updates of the diffusion model.

The paper's own contribution list claims the framing, the framework and the empirical demonstration; it does not claim priority, and after review it does not claim that diffusion has not been used for Dec-POMDPs. The tweet's *first algorithm* is not the authors' claim. It is a claim the review process already removed.

## 6 · The theorem: what is proved, and whether it binds anything

**Theorem 1.** For a generated sample and a true sample, expected squared error is at most twice the squared 2-Wasserstein distance between the model distribution and the true conditional, plus four times the conditional variance of the true state. Lemma 1 then bounds that Wasserstein term by C1·K·δ² + C2·ε_KL, where δ is the denoising MSE, ε_KL is the prior-versus-posterior KL, and K is the number of diffusion steps.

What this is: a variance-bias decomposition with two training residuals substituted in. What it is not: a numerical guarantee. C1 and C2 are "constants depending on the diffusion scheduler and latent space geometry" and are never given values; δ and ε_KL are never measured; and the 4·Var(s|x) term is irreducible aleatoric variance, not model error. In the multi-modal regime the paper exists to address, that term is large and dominates, so a perfect sampler would still be *bounded* far from zero. The bound is informative as a scaling statement — error grows with steps, denoising error and prior misalignment — and vacuous as a claim that any particular run is accurate.

**Theorem 2.** If the true conditional is a mixture of N Gaussians with minimum inter-mode distance D, and D exceeds four times the square root of the same error terms plus the largest mode variance, then a generated sample is within C1·K·δ² + C2·ε_KL + 2·max Tr(Σ) + an exponentially small misassignment term of some true mode centre.

Two structural problems beyond the missing constants:

- The mode-separation condition contains the error terms it is used to bound. It says, in effect, assume the model is accurate enough that its error is small compared with mode spacing, then conclude the model assigns modes accurately. That is a consistency condition, not a guarantee for a trained model whose δ is unknown.
- In the appendix the per-region errors are summed over N regions, giving 2N times the error terms, and then the constants are *redefined* to absorb the 2N. The bound is therefore linear in the number of modes with a constant that is never stated, and N is unknown at runtime.

There is also a proof-step defect in B.1: the squared Wasserstein distance is bounded by a sum of squared Wasserstein distances, which is not the triangle inequality (the triangle inequality holds for the distances, not their squares). It does not rescue or destroy the result, but it is the kind of step a referee would normally catch. Reviewer TZGo caught the larger point without the algebra: Theorem 1 *does not really add any insight*, and its proof *follows almost immediately from the triangle inequality*.

**Verdict on the theorem:** the abstract's "can be bounded" is literally true and practically empty. Nothing in the paper instantiates the bound, and no experiment measures δ, ε_KL, or reconstruction error, so the theorem cannot be confirmed or refuted as stated. Register: hypothesis, not demonstrated.

## 7 · What is measured and what is only shown

| Item | Status in the paper | Note |
|---|---|---|
| Reconstruction fidelity | Qualitative only | Figure 5 is a 3×4 grid of t-SNE projections with Voronoi polygons for real state, GlobeDiff, VAE and MLP, in SMAC-V2 Zerg 5v5. There is no MSE, no correlation, no Chamfer distance, no per-agent error, and no numeric comparison to the VAE or MLP. |
| *Quantitatively verify* | False as written | The text says the Figure 5 results "quantitatively verify the high fidelity"; the figure is a visual similarity judgement by eye, and the caption's own criterion is that *the more the polygon shapes resemble* the better. |
| A quantitative diversity metric | Requested, not delivered | Reviewer mKZR asked for a number such as average distance to nearest neighbour within a batch of samples for the same observation. The authors answered with a KDE density surface (Figure 11) — still a picture. |
| Inference latency | Absent from the paper | 0 occurrences of `latency` in the 100,239-character text. The rebuttal supplies it: 9.51–11.94 ms per step against 2.62–2.97 ms for vanilla MAPPO, a mean 3.86× and up to 4.20×. |
| Training cost | Absent from the paper | Rebuttal: 18.5–25.2 h against 14.0–19.2 h, a mean +39.4% (the rebuttal's own prose says about 30%, which understates its own table). |
| Offline-dataset bias | One clause, no experiment | The diffusion model is pretrained on an offline dataset from random-policy rollouts and then updated every 50 episodes "to mitigate the data bias in the offline dataset". Dataset size, composition and a size/quality ablation are all missing. Reviewer m4w8 raised the dependence as a weakness. |
| Limitations | Not in the paper | No limitations section exists. The authors wrote one in rebuttal — iterative denoising costs scale with state dimension, and extreme multi-modality remains hard — but it did not make the published text. |
| Code | Not public | "We have provided the source code in the supplementary materials" and it "will be made public after the paper is accepted". The paper is accepted and in the proceedings; no repository is linked from arXiv, OpenReview or the ICLR page. |

## 8 · House mapping — short, and mostly an analogy

The house's interest here is narrow: this is a worked example of an agent acting on a reconstructed hidden state. The house holds that such an agent is only as safe as the outside check on the hypothesis; that a reconstruction from a slice is a belief, and a belief without a ledger or external reference can look sharp and be wrong; and that an averaged estimate and a sampled mode are both commitments. GlobeDiff is a clean test case because it is explicit about the training/runtime asymmetry and does not pretend otherwise. The house has no stake in StarCraft MARL, and four of the five rows below are places where the paper and the house genuinely disagree, not places where the paper confirms the house.

| Row | Paper's position | House's position | Relation |
|---|---|---|---|
| R1 | Sampling one mode from a multi-modal conditional is the cure for mode collapse; a single sharp sample is the deliverable. | An average and a committed mode are the same kind of object — a reconstruction — and commitment is not calibration. Sharpness is a property of the sample, not evidence about the world. | CRITICAL DIVERGENCE. The paper's own criticism of discriminative models, that they "arbitrarily commit to one possibility while ignoring others", applies to its own single sample. It relocates the bet; it does not discharge it. |
| R2 | The posterior sees ground truth in training; the prior must substitute at runtime; the KL term keeps them close; "no global information is utilized throughout the inference process". | A record with provenance is available at runtime and is checkable per instance. A distributional proxy for a missing ground truth is not a record and cannot be checked at the moment of decision. | CRITICAL DIVERGENCE. This is precisely the object the house warns about: a belief with no ledger and no external reference. The paper is honest about the asymmetry, which makes it a disagreement rather than a defect. |
| R3 | Partial observability is a fixed observation function in a simulator, manufacturable by deleting enemy type and hit points from the observation vector. | An open world has no enumerable state vector to reconstruct and no fixed observation function; the hypothesis space is not known in advance. | DIVERGENCE. The paper's own sight-range check (0.03 drop from 9 to 3) shows how shallow the benchmark's partial observability was before they edited it. |
| R4 | The estimation error "can be bounded", so the inferred state is safe to act on. | A bound that is never instantiated is not a check; the safety of acting on a hypothesis comes from the outside test, not from a theorem with free constants. | CRITICAL DIVERGENCE, and the one that matters for deployment. The theorem is a scaling argument; the policy consumes the sample regardless. |
| R5 | `z` is a "mode selector", described as a positional encoding for the coordinates of Gaussian modes. | A ledger entry names an account, its source and its time; it is inspectable and can be contradicted. | ANALOGY ONLY. `z` is a 16-d Gaussian latent with a KL to N(0,I). It is not an account, carries no provenance and is not inspectable. The resemblance is *pick one coherent story instead of averaging*, and it stops there. |

The one place the paper and the house agree without strain: the paper refuses to average distinct plausible states into a blended representation, which is the same objection the house makes to an average of conflicting accounts. That agreement is about the failure of averaging. It says nothing about what should replace it, and there the two part.

## 9 · Verification ledger

**Primaries pulled and snapshotted** to `/home/godsend/.hermes/profiles/dion/cache/scratch/globediff_primaries/` with a MANIFEST:

- `paper.pdf` (6,064,043 B) and `paper.txt` (100,239 chars) — arXiv:2602.15776v1.
- `arxiv_abs_2602.15776.html`, `arxiv_html_2602.15776.html` — abstract page and full HTML.
- `openreview_forum_96g2BRsYZX_full.md` (151,820 B) — the whole forum: three reviews with ratings 6/4/4 and confidence 3/4/4, seven author rebuttal notes, meta-review, decision Accept (Poster). The live API returned a bot challenge on direct fetch; this snapshot came through the extraction rail.
- `iclr_poster_10011145.html` — ICLR 2026 poster page, Poster Session 6, Sat 2026-04-25.
- `iclr2026_globediff.bib` — proceedings BibTeX, pp. 22684-22705.
- `arxiv_abs_2410.13953.html`, `arxiv_html_2410.13953v3.html` — the prior work. Read at abstract, introduction, Section 2 and Appendix C; the full 162k-character body was not read, and no claim here depends on the unread middle.
- `haohu_homepage.html` — Hao Hu's page: Member of Technical Staff at Moonshot AI, Ph.D. Tsinghua, Kimi K2 and Kimi K1.5 team reports listed.
- `tweet_read_xsearch.md` — the tweet read through the X search rail. This is a summariser-mediated read, not a raw post capture; the headline wording graded above is the wording supplied in the brief and matched by that read.

**Quote gate.** Population: every double-quoted span in the body — YAML front matter and backticked literals excluded. Method: normalise both sides for curly quotes, en/em dashes, ligatures, hyphenation across line breaks and whitespace, then require each span to be a contiguous substring of `paper.txt`. No span may be repaired to fit.

- Spans checked: 23 (19 distinct).
- Verbatim contiguous: 23.
- Missed: 0.
- Spliced or ellipsis-joined: 0.
- Positive control: `no global information is utilized throughout the inference process` — HIT.
- Negative control: `the first algorithm to reconstruct the global state from local observations` — MISS, as required (the phrase is not in the paper).

Two candidate spans were killed during drafting rather than normalised into place: the sight-range sentence and the enemy-feature sentence are both broken mid-clause by two-column interleaving in the PDF text, so neither is quoted and both are paraphrased instead. Non-paper quotations (tweet, OpenReview) are set in italics, not quotation marks, so the gate population stays closed over the paper.

## 10 · Falsifiers

- **F-GD-1** — Add a true-state oracle arm: MAPPO with the ground-truth global state at execution. If it closes most of the 0.12 to 0.47 gap on 6h vs 8z, the gain is an auxiliary training signal, not reconstruction quality. The paper has no such arm; 2410.13953 did.
- **F-GD-2** — Measure reconstruction error against the true state at runtime, with the VAE and MLP on the same data. If GlobeDiff's error is not lower, "high fidelity" fails regardless of win rate.
- **F-GD-3** — Re-run Vanilla MAPPO (Large) with a learning-rate and width sweep plus normalization. If it recovers above 0.30 on 6h vs 8z, the matched-parameter control collapses and C8 falls to UNVERIFIED.
- **F-GD-4** — Swap-test `z`: take two observations with different true modes, swap their latents, and check whether the sampled mode follows the latent. If it does not, "mode selector" is decoration and C12's mechanism claim fails.
- **F-GD-5** (house-facing) — Add a per-instance external check on the sampled state, for example consistency with the next observation. If catastrophic errors do not fall, the house's `outside check` rule is not load-bearing for this class of estimator, and the mapping in R4 weakens.
- **F-GD-6** — Report three seeds per cell individually. If the ±0.04 cells are standard errors rather than standard deviations, several Table 1 gaps shrink below overlap.

## Verdict

**Strongest point.** The empirical result is real and survives the right control. Nine maps, three seeds, a consistent ordering, and a matched-total-parameter baseline (12–14M both sides) that still loses 0.33 to 0.23 on zerg 5v5 and 0.47 to 0.01 on 6h vs 8z. The gain is +0.138 averaged over all nine maps, so it is not an artifact of the headline map. The paper also reports its control's collapse rather than hiding it, and keeps a hedge ("in most maps") that its own data does not need. As a MARL methods paper this is a legitimate incremental contribution with unusually clean win-rate evidence.

**Weakest joint.** The causal story is untested. The paper's claim is that better global-state inference causes better win rates, but it never measures reconstruction error, never compares reconstruction numerically to the VAE or MLP, and never runs a true-state oracle to establish the ceiling. The one reviewer who asked for a quantitative diversity metric got another visualisation. So the win rates establish that adding this module helps the policy; they do not establish that it helps by reconstructing the state. A sharper belief and a useful auxiliary gradient are indistinguishable in every experiment reported.

**Ranked overstatements in the tweet.**

1. *China has solved AI's biggest blind spot* — a nine-map StarCraft result promoted to a civilisational one. No paper claim, no scope, no hedge.
2. *the first algorithm* — contradicted by a paper GlobeDiff itself cites, by that paper's SMACv2 MAPPO experiment, and by the review record in which the authors withdrew the stronger novelty claim.
3. *sees the entire environment* — an estimate sampled from a conditional distribution, with no ground truth at runtime; the paper says so plainly.
4. *Kimi researchers* — one author of eleven, and the paper never mentions the product.
5. *MLP or VAE replacements dragging win rates down* — true against GlobeDiff, not against vanilla MAPPO, where the VAE is often ahead.
6. *dream* — not the paper's word, and it converts a bounded-error estimate into something that needs no verification.

## Not established

- That GlobeDiff reconstructs the global state accurately. No metric, no baseline comparison on reconstruction, no per-agent error.
- That reconstruction accuracy causes the win-rate gain. No oracle ceiling, no mediation analysis.
- What the ± values are. Not stated; n=3.
- Inference cost or training cost from the paper itself. Both exist only in the rebuttal, and the rebuttal's prose understates its own training-overhead table.
- That the theorem binds any real run. Constants, δ, ε_KL and Var are all uninstantiated, and the mode-separation condition assumes the accuracy it is used to prove.
- That `z` selects modes. No swap test, no mode-recovery metric; "mode selector" is the authors' metaphor for a 16-d Gaussian latent.
- That Vanilla MAPPO (Large) is a fair capacity control on the three maps where it scored 0.01. It was scaled, not tuned.
- That the method works outside SMAC, on LLM agents, or in any real environment. The paper's own conclusion puts real-world tasks in future work.
- That `Kimi` is a meaningful attribution. One author's employment and two team-report co-authorships is the whole of the evidence; the paper contains no Kimi model, dataset or method.
- Reconstruction fidelity in the SMAC-v1 arm. Figure 5 covers SMAC-V2 Zerg 5v5 only.

**Local only** — no GitHub push, no NotebookLM ingest, no rclone or Drive mirror, no TTS, no outbound send; one drop written, one index row appended under flock, no pre-existing Canon artifact modified; index backed up to `CANON_INDEX.md.bak-20261130-globediff`.

**CANON-ID:** CANON-2026-11-30-arXiv-2602.15776-GLOBEDIFF-STATE-DIFFUSION-MARL.
