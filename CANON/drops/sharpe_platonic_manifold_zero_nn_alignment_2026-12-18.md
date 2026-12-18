---
canon_id: CANON-2026-12-18-SHARPE-PLATONIC-MANIFOLD
drop_date: 2026-12-18
title: 'The Platonic Manifold — a zero-NN co-occurrence atlas, a supervised Procrustes key, and a Lean spine narrower than its headline'
author: 'Michael Sharpe'
affiliation: 'Project 89 / Green Loom Association'
source_class: 'Independent, non-peer-reviewed preprint (45 pp) + interactive lab page + GitHub repositories by a single self-published author. No journal, no arXiv ID, no institutional review, no independent replication. The Lean proofs live in a second repository (project-89/Foundation), not in the repository named on page 1.'
url: https://coherence.greenloom.org/papers/the-platonic-manifold.pdf
lab_page: https://coherence.greenloom.org/labs/the-platonic-manifold/
announcement: 'X status 2133970951713005731 (@whyarethis, Parzival, 2026-12-18): “Introducing The Platonic Manifold. LLMs learn a map of meaning. We let physics draw one. Words that appear together in English attract on a sphere. After one rotation, nearly 9 in 10 test words matched GPT-2’s map.” The brief reports 240 likes; the public vxtwitter endpoint returned 0 likes / 0 retweets / 0 replies at pull, so engagement is UNVERIFIED and plays no part in the verdict.'
repos: 'github.com/project-89/platonic-manifolds (code, receipts, PDF; Apache-2.0; 842 tree entries; ONE .lean file, an unrelated EEG experiment). github.com/project-89/Foundation (Lean spine; 1,317 .lean files repo-wide, 616 under Foundation/; HEAD 2026-12-18T18:37Z).'
pdf_artifact: /data/SecondBrain/Canon/refs/papers_2026-12-18/sharpe_2026_the_platonic_manifold.pdf
text_artifact: /home/godsend/.hermes/profiles/dion/cache/scratch/platonic_manifold.txt
text_extraction: 'Plain-text extraction, 2,255 lines / 20,678 words / 45 pages (the extractor’s identity was not recorded by the upstream pull; the file is the one gated below). All quotes below are gated against this file, not against the publisher HTML. Normalisation: case, whitespace, apostrophes deleted, PDF line-break hyphenation collapsed BOTH ways (joined and hyphen-retained), nothing else.'
epistemic_registers: 'DEM = demonstrated in the fetched text or a fetched receipt · REP = reported by the source or a cited primary, not re-measured here · HYP = argued hypothesis, definition or position · SPEC = speculation or forecast · A = analogy or intuition pump · POETIC = metaphor. Untagged prose is analysis. Friction labels are not registers: [CRITICAL DIVERGENCE], [DIVERGENCE], [CONVERGENT].'
verdict_vocabulary: 'SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED — one per claim, judged against the text and the fetched artifact, not against plausibility. SUPPORTED means the artifact says what the claim says; it does not mean the interpretation is right.'
quote_gate_target: 'The extracted PDF text at text_artifact. §7 is the receipt and is excluded from the gate population. Paper quotes are marked with angle quotes (U+00AB/U+00BB) so the extractor cannot pick up prose, Lean statements or the receipt itself.'
status: 'Working drop. Local only — no GitHub push, no NotebookLM, no rclone, no audio, no outreach, no contact with the author.'
dedupe_verdict: 'NEW SOURCE. Zero Canon hits for the tweet id 2133970951713005731, “Platonic Manifold”, “greenloom”, “whyarethis”, “Levy and Goldberg”, “shifted-PPMI” and “Plato’s Key”. The PRH lineage is already in Canon (Huh; Balestriero/LeCun conditional theorem); the count-based distributional lineage and the Stanford transfer result are not.'
---

> **Instrument warning, standing rule.** This drop reads a preprint, two JSON receipts, nine repository receipts, and two other repositories. It can establish what the text says, whether the numbers it prints are the numbers in its own archived JSON, whether the Lean files exist and what their statements quantify over, and where the vocabulary overlaps the house. It cannot establish that a geometry exists prior to language, that a model “discovers” rather than fits it, or that the house’s ledger is needed for any of it. No claim below is upgraded because the source sounds like us.

# Canon Drop — Sharpe, *The Platonic Manifold* (December 2026)

**Date:** 2026-12-18 · **Filed by:** Dion
**Source:** Michael Sharpe, Project 89 / Green Loom Association. *The Platonic Manifold: Coherence Capital Ascent, Algebraic Unification, and Sub-Millisecond Zero-NN Alignment of Language Models.* 45 pp, December 2026. Self-published PDF; no arXiv id, no DOI, no peer review. Announced on X (status 2133970951713005731) and promoted through an interactive lab page.

**What this is, in one paragraph.** A long constructive-experiment paper arguing that a geometry built only from English word co-occurrence — no neural network, no gradients, no SVD in the headline solver — can be rotated by one orthogonal matrix into GPT-2’s word embeddings, into seven commercial sentence embedders, and into the residual streams of five frozen 7B–9B LLMs, where it causally flips factual answers. Along the way it proves in Lean 4 that several analytical objectives share one algebraic form, introduces a scale-invariant objective (“Coherence Capital”) that removes the repulsion knob, and demonstrates sub-millisecond insertion of new items behind a frozen rotation key. The empirical core is real and heavily controlled. The framing is larger than the evidence, and the public surfaces are larger than the paper.

**The four surfaces, which do not say the same thing.** This matters more than usual here, because the paper is the most careful of the four:

| surface | what it claims | register |
|---|---|---|
| **PDF** | Hypothesis B (“pre-existing natural geometry”) is favoured; five predictions; a 15-row falsification ledger that names its own failures, including LORFO 6.16%, cities 0.0%, entity-type 3.20%, and a 10.34 pp deficit to the small curated graph | HYP + DEM |
| **Lab page** | the same numbers, with explicit “PRELIMINARY / EXPLORATORY” panels, a stated random-BoW floor, and the sentence “Reading attention as coupled oscillators is a guiding hypothesis, not a theorem” | HYP + DEM |
| **Tweet** | “nearly 9 in 10 test words matched GPT-2’s map” — true for one row (89.55%, D=512, 300M), and silent on the 2.30 pp deficit to the spectral solver at the same width | HYP, framed as DEM |
| **Repo** | 209 registered Lean nodes, 389 theorem/lemma declarations, 9/9 checked receipt hashes; the PDF is present; the Lean spine is in a *different* repo | DEM |

The lab page is the honest popularisation and is worth reading beside the paper. The tweet is the weakest surface and is the one that travels.

---

## §0. Prior Canon, dedupe, and what is actually new

Dedupe, run before drafting and again before writing: `grep -ril` over `drops/`, `drops/.superseded/`, `YT_TRANSCRIPTS/` and `CANON_INDEX.md` for the tweet id, “Platonic Manifold”, “greenloom”, “whyarethis”, “Levy and Goldberg”, “shifted-PPMI”, “Plato’s Key” → **0 hits for all six**. “platonic” has 13 index hits, all Huh/Levin/Balestriero lineage, none on this source.

Read and cited rather than re-derived:

- `drops/lecun_balestriero_platonic_representation_theorem_2026-11-04.md` — the conditional PRH theorem, already corrected by Oryon: the theorem holds for specified whitened spectral JEPAs under gap and good-view premises, not for arbitrary networks. **This drop’s central caution is the same caution, one level down:** a proof about a specified operator is not a proof about trained transformers.
- `drops/bOBy197Zp_A_levin_free_lunches_platonic_space_2026-11-29.md`, `drops/levin_platonic_space_evolution_ai_632nm_part2_DEDUP_2026-10-20.md` — Levin’s Platonic-space line. Different claim: patterns prior to instantiation, not a computable atlas.
- `drops/6oHNzc4s7Og_nested_observer_window_model_2026-11-15.md` — the house friction already filed against synchrony-as-connector: a live coupling with no persistence requirement vs a record. §6 R2 below is the same row, and it survives here.

### 0.1 New vs restated

| item | where it already sits | what this source does with it | verdict |
|---|---|---|---|
| **Count-based co-occurrence → embedding geometry** (Levy & Goldberg PMI factorisation, Levy et al. shifted-PPMI SVD, GloVe) | not in Canon at all — 0 hits | makes it the *baseline arm* and then treats the oscillator as the discovery; the abstract’s “collapse algebraically into one unified family” is the claim audited at C01 | **NEW TO CANON, AND THE MOST IMPORTANT FRAME** |
| **PRH: independently trained models agree up to a rotation** | Huh 2024; Balestriero/LeCun drop; May 2026 Platonic Rotation | restated, then used as the target | **RESTATED** |
| **Orthogonal Procrustes alignment of embedding spaces** | not filed as its own item; implicit in the PRH drop | the transfer mechanism for every result | **RESTATED, WELL EXECUTED** |
| **Plato’s Key: rotate a donor LLM’s hidden state into a recipient and steer recall (41% vs 55% self-swap, 99% chain, 18% dark memories, 12 LLMs 1.5B–27B)** | **not in Canon** — 0 hits | the direct predecessor; Sharpe removes the donor and injects a text-derived vector | **NEW TO CANON, VERIFIED FROM THE BLOG** |
| **Coherence Capital** `C_p = I_φ · PR^p`, self-tuning γ, K↦cK invariance | not in Canon | genuinely new objective; the one construction worth keeping | **NEW** |
| **Frozen-bath insertion behind a fixed Procrustes key** | not in Canon | new engineering result; the ablation is honest about how much is closed-form vs ODE | **NEW, WITH A CAVEAT (§4.2)** |
| **Lean 4 algebraic unification** | not in Canon | new formalisation; its content is narrower than “unification” (§4.2) | **NEW AS FORM, OVERSTATED AS CONTENT** |
| **“Platonic” ontology of the manifold** | Levin’s Platonic space; house SOUL line | asserted, not tested; §6 R1 | **RESTATED, WITH A DIFFERENT OWNER** |
| **The negative results (LORFO 6.16%, cities 0%, LOTO 3.20%, entity-unique ties k-means)** | not in Canon | the most valuable part of the paper for us | **NEW, AND UNDER-WEIGHTED BY THE TWEET** |

**The blunt answer.** New to Canon: the distributional-semantics baseline as the correct frame, the Plato’s Key transfer numbers, Coherence Capital, the frozen-key insertion result, and a well-instrumented set of negative controls. Restated: convergence-up-to-rotation, Procrustes transfer, and the Platonic framing. The paper’s own novelty claim — that five recipes “collapse algebraically into one unified family” — is the weakest of its contributions and the one the abstract leads with.

---

## §1. What the paper actually shows, in order

| § | what happens | register |
|---|---|---|
| 1 | Poses Hypothesis A (architecture/SGD) vs B (pre-existing geometry in language) and says every prior PRH result rotates one network into another, so cannot separate them | HYP |
| 2 | Positions against Levy/Goldberg, GloVe, InfoNCE, NCM, Nyström, Plato’s Key, Balestriero/LeCun; concedes the spectral arm *is* Levy–Goldberg | REP |
| 3 | Lean identities: second-order InfoNCE uniformity = mean + nematic covariance; water-filling/Fiedler/Nyström; five-family Pareto plateau | DEM (identity) + HYP (unification) |
| 4 | Coherence Capital, 10⁶× scale invariance, 50,257-word atlas, alignment to 7 embedders | DEM |
| 5 | Live causal steering into 5 LLMs, 2,190 interventions, 24.61% vs 2.92%; ties k-means; OOD collapse | DEM |
| 6 | 1M→300M corpus scaling, D=32→1024, 0%-Wikipedia control, corpus scramble, random-BoW floor, 10-model ladder, ARH test | DEM (exploratory, self-labelled) |
| 7 | Frozen-bath insertion, 0.6 ms, zero anchor drift, Sherman–Morrison O(D²) | DEM + definitional caveat |
| 8 | “Transformers as coupled oscillators” — explicitly fenced as hypothesis | HYP |
| 9–10 | Lean spine table, 15-row falsification ledger, reproduction instructions | REP |

The paper is unusually explicit about §6 being exploratory and §8 being interpretive. That is to its credit and is not the usual failure mode. The failure mode here is different: **the abstract and the tweet promote the exploratory half and the interpretive half to the headline, while the careful qualifiers stay in §6.1 and §8.**

---

## §2. Claim inventory

Verdicts judge the claim as written against the text and the fetched artifacts. “Paper” = the PDF; “lab” = the interactive page; “receipt” = the archived JSON named in the paper.

| # | claim as written | anchor | register | verdict |
|---|---|---|---|---|
| C01 | Five classic recipes «collapse algebraically into one unified family governed by a knob-free law, Coherence Capital» | sAbstract | HYP | **OVERSTATED** — the Lean identity is exact for the **second-order Taylor truncation** of the InfoNCE kernel, not for InfoNCE; the paper’s own truncation error is 0.019% at β=0.5 but **41.919% at β=5**. It shows a shared *quadratic form*, not a shared optimizer or the same optimum. |
| C02 | «machine-check its mathematics in Lean 4 (209 proven nodes, 0 sorry)» | sAbstract | DEM | **SUPPORTED** for the count: 209 `NodeMeta` registrations across the 15 named modules, exactly. 0 `sorry`, 0 `admit`, 0 `axiom` declarations, 0 `native_decide` in those files (measured, §4.1). **Not kernel-checked by me** — no `lake build`. |
| C03 | «built from zero-Wikipedia text, the map puts the true match in its top ten for 100% of held-out OpenAI sentences, 99.6% of GPT-2 words, and 81%–83% of entities» | sAbstract | DEM | **MISATTRIBUTED** — 100% OpenAI (600/600) is the Zero-SVD CC row and holds. **99.6% GPT-2 is the spectral SVD arm at D=1024**, not the oscillator, whose own GPT-2 top-10 is **98.25%**. And the 300M stream is 33.5% WikiText-103, not zero-Wikipedia; the 0%-Wiki arm at 199.4M reports 99.55% GPT-2 top-10. Three different arms are compressed into one sentence. |
| C04 | the atlas is «edging past 335M-parameter pretrained embedders» | sAbstract | DEM | **SUPPORTED, NARROWLY** — at the matched dproj=192 protocol, 300M mixed scores 37.47%/82.01% vs BGE-large 35.5%/78.6% and E5-large 37.0%/80.4% on the 5-LLM entity task. It is a win on one task at one projection rank, not a general claim about embedder quality. |
| C05 | Live 5-LLM steering reaches «24.61% pooled vs. 2.92% Same-Domain Null (b)» | s5.1 | DEM | **SUPPORTED** — 5/5 models, 2,190 interventions, McNemar p<10⁻²⁰ per model; harness identity check 0.00. |
| C06 | «establishing that static zero-NN world-graph steering operates strictly at answer-class level» | s5.1 | DEM | **SUPPORTED as a self-limitation** — PRIMARY ties k-means class quantization (24.84%, p_holm=0.83) and does not beat same-object peer Null (c) (27.76% vs 24.64%, p_holm=0.21). This is the paper’s most important negative and it is stated plainly. |
| C07 | Out-of-domain steering falls to 6.16%, and cities to zero | s5.1 | DEM | **SUPPORTED** — LORFO 6.16% vs 1.23% null; D3_cities 0.0% vs 0.0%. The relation map does not transfer outside the fitted relation domains. |
| C08 | Holding out entity types (LOTO) falls to 3.20% | s5.1 | DEM | **SUPPORTED** — vs 1.69% null, +1.51 pp. Small but Holm-significant; substantively near floor. |
| C09 | New items settle in 0.16–1.52 ms with «exact 0.0 anchor drift» | s7.2 | DEM | **SUPPORTED as timing, OVERSTATED as physics** — the timing is receipted; the zero drift is guaranteed by *not updating the anchors*, not by the dynamics (§4.2). |
| C10 | Recomputing eigh shatters the frozen key, 57.24%→2.22% | s7.2 | DEM | **SUPPORTED** — 5 seeds, ±1.52%, frame_cos 0.0418. The comparison is real and the collapse is large. |
| C11 | A frozen-bath projection recovers 75% of the full-refit gap *without* the ODE | s7.2 | DEM | **SUPPORTED, AND IT DEFLATES THE PAPER’S OWN FRAMING** — 0.156 ms closed form vs 0.246 ms for 40-step Lohe; the oscillator adds ~5–6% of the gap. The “physical settling” story is doing less work than the closed-form row projection. |
| C12 | The 10-model ladder is monotone: Pythia 70M→6.9B «ρ = 1.000 on both T1 and T10» | s6.5 | DEM | **OVERSTATED** — T10 is monotone (43.8→70.6, +26.8 pp). The 0%-Wiki T1 series is not printed in Table 8, and the adjacent 1B-unredacted T1 series **dips** 32.0→31.2 from 2.8B to 6.9B. A rank correlation of 1.000 across a dipping series is arithmetically impossible. The trend is real; the word “monotone” and the ρ are not. |
| C13 | Qwen2.5 is statically flat (p≥0.22) but blindfolded steering rises monotonically 18.3→27.4% | s6.5 | DEM | **SUPPORTED** — the paper separates the static plateau from the live-steering gain, which is the right split. |
| C14 | 300M English at D=768 steers at 45.77%, 79.8% of self-swap | s6.4 | DEM | **SUPPORTED** — but still 10.34 pp below the small curated answer-bearing graph at D=256 (48.56%), which the paper states. |
| C15 | 300M at D=256 is *below* the curated graph, not above | s6.4, Table 11 row 10 | DEM | **SUPPORTED** — −10.34 pp, Holm-significant. A rare case of a paper reporting that its bigger, cleaner atlas lost. |
| C16 | Random IID word vectors already reach 71.0% OpenAI sentence top-1 | s6.3 | DEM | **SUPPORTED** — 71.00%/92.67% in the receipt; the JL bag-of-words floor is the single most deflationary number in the paper. |
| C17 | Global corpus scramble falls at or below the random-vector floor | s6.3 | DEM | **SUPPORTED** — 68.17%/92.17% OpenAI vs 71.0%/92.67% random; 24.28%/62.94% vs 28.20%/72.37% 5-LLM. |
| C18 | Zero-SVD CC reaches 89.55% T1 / 98.25% T10 at 300M, D=512 | s6.2; receipt | DEM | **SUPPORTED as a number, OVERSTATED as a result** — the matched spectral SVD at D=512 scores **91.85% / 99.35%**. The oscillator is 2.30 pp *behind* at the same width and scale. The paper says “near-parity” and “trailing SVD at 1M, 5M, 20M, 100M”; the tweet says “nearly 9 in 10”, which is true and misleading by omission. |
| C19 | 50K WikiText atlas reaches 72.20/95.40 vs directed SVD 73.65/96.30 | s4.2 | DEM | **SUPPORTED** — receipt `part1_word_arms` confirms 0.6915/0.7325 (G2) and G3; the CC arm is within 1.45 pp T1. |
| C20 | «we remove the donor neural network entirely» | s2 | DEM | **SUPPORTED for the donor, NOT for supervision** — the rotation is fitted on 8,000 token pairs / 1,400 sentences / 900 entities. “Zero-NN” is true; “zero-shot” would be false. The paper mostly keeps this distinction; the lab page’s “The oscillator system had never seen GPT-2’s coordinates” is true only of the *map*, not of the *alignment*. |
| C21 | 3,197 registered nodes across 572 `.lean` files | s9.1 | REP | **UNVERIFIED / INTERNALLY INCONSISTENT** — measured at HEAD: **616** `.lean` files under `Foundation/` (1,317 repo-wide including 293 docs copies), and the repo’s own description says **3,096** nodes. Neither 572 nor 3,197 reproduces. The paper-module subset does reproduce (209). |
| C22 | Table 10 totals «300 theorems/lemmas» | s9.1 | REP | **UNVERIFIED** — measured **253 theorems + 136 lemmas = 389 declarations** in the same 15 files. The “Thms” column counts theorems only for some modules (CoherenceCapital 19, SpectralLohe 38, CausalBurg 19) and theorems+lemmas for others (ZeroNNFrontier 52, Isotropy 13, SpectralResolution 14). 300 is not a count under any single rule. |
| C23 | Reproduce checks SHA-256 locks on sixteen receipts | s10 | DEM | **SUPPORTED for nine** — 9/9 downloaded receipts match the prefixes printed in `reproduce.py`, and the two lab-page JSONs are **byte-identical** to the repo receipts. Sixteen claimed, nine checked, seven not downloaded. |
| C24 | “nearly 9 in 10 test words matched GPT-2’s map” (tweet) | tweet | DEM | **SUPPORTED but incomplete** — 1,791/2,000 = 89.55% is exact, for the D=512 300M oscillator. The tweet omits that the spectral baseline at the same width is 91.85%, that 209 words missed, and that the control that matters (random BoW) is at 71% for sentences. |
| C25 | Lab page: “We prove in Lean 4 that layer-normalization blocks cannot be slices of a reversible continuous flow.” | lab | DEM→HYP | **OVERSTATED** — the Lean module proves: non-injective ⇒ not a flow slice, and factorization through a non-injective normalization *without a restoring bypass* ⇒ non-injective. It explicitly states “No ordinary or trained transformer is identified with the abstract `block`.” and “a bypass can restore injectivity”. The lab sentence drops both qualifiers. |
| C26 | «English-corpus convergence refutes architectural/SGD-artifact explanations» | s8 | HYP | **OVERSTATED** — it excludes neither. A count-based map built from the same corpus is *predicted* to align under Hypothesis A as well, because a neural LM trained on that corpus encodes the same co-occurrence statistics. The experiment is consistent with both hypotheses; it does not separate them. |
| C27 | Cross-corpus Wikipedia-only Regime B aligns to OpenAI at 73.2% T1 | s4.3 | DEM | **SUPPORTED** — receipt 73.17%, 97.33% T10, ortho_err 3.4e-14. This is a genuinely strong leakage control: the atlas never saw the sentence corpus. |
| C28 | The five-family plateau is «66.55%–68.61%» on test_388 | s3.4 | DEM | **SUPPORTED** — Table 2 values; note the 335M neural reference is 78.6/80.4 T10, so the plateau is ~10–12 pp below a pretrained embedder on that task. |

**Verdict counts: 28 claims — SUPPORTED 21 · OVERSTATED 4 · MISATTRIBUTED 1 · UNVERIFIED 2.** C09 and C18 are SUPPORTED as numbers and OVERSTATED as results; the table carries both halves inline and the count takes the first verdict. C02 is SUPPORTED as a count and unverified as a kernel check.

---

## §3. Strongest point and weakest joint

### 3.1 Strongest point — the scramble ablation, because it could have failed and did not

The paper’s best experiment is not the Lean spine and not the 89.55%. It is §6.3’s four-arm corpus ablation on 49.999M strictly 0%-Wikipedia tokens, where unigram counts and document lengths are verified bit-identical across arms (`invariance_verified.unigram_exact_match: true`, `doc_boundaries_exact_match: true`):

- Intact text → GPT-2 word top-1 **91.60%**, top-10 99.25%.
- Within-document scramble (local window-5 order destroyed, document topic multiset preserved) → **28.85%** top-1, 56.65% top-10.
- Global scramble (all co-occurrence destroyed) → **0.25%** top-1, 0.90% top-10 — chance for 2,000 candidates.
- The 256-d oscillator arm collapses identically: 80.95/97.05 → 21.80/50.30 → 0.15/1.05.

That is a clean decomposition: **about two-thirds of single-word geometry lives in local word order, not in document topics**, and with order destroyed the map is at chance. It is the one place where the instrument could have returned the deflationary answer and instead returned a large, ordered effect. It also survives the paper’s own strongest deflation — the random-BoW floor at 71% for *sentences* — because the word-level scramble is far below that floor while intact text is far above it.

The second strong point is the honesty of Table 11. Fifteen rows, most of them losses: entity-unique steering unconfirmed, a conjunctive gate FAIL, γ universality falsified, Schatten-p scoped back, the 300M atlas losing to the curated graph, the model-size ladder’s caveats. A paper that lists a 0.0% city result in its own ledger is doing something the genre usually does not.

### 3.2 Weakest joint — the experiment cannot separate Hypothesis B from “A plus shared corpus”

The paper frames the claim as «the manifold is a physical equilibrium of coupled oscillators rather than a brittle static eigendecomposition» (s1). The decisive test is: build the geometry from language alone, then rotate it into a model. But a neural LM is trained on the same language. A count-based co-occurrence atlas and a transformer’s embedding matrix are two encodings of the same co-occurrence operator; a Procrustes fit on 8,000 pairs will align *any* two sufficiently smooth encodings of that operator. The result therefore confirms a shared **cause** (the corpus) at least as naturally as a shared **pre-existing object** (the Manifold).

Three things in the paper’s own data make this the weakest joint rather than a philosophical quibble:

1. **The rotation is supervised.** 8,000 pairs for GPT-2, 1,400 sentences / 900 entities for the rest. The paper’s null is a Haar-random rotation (0.1–0.2% T1), which tests “any rotation would do”, not “the fitting procedure cannot manufacture alignment”. The missing control is a **label-shuffled Procrustes fit**: permute the 8,000 pairs, fit, evaluate on held-out. The house has run exactly this class of null and found it decisive (CA526: true Procrustes residual 0.043 vs ≥24.8 for label-shuffled, ~600×).
2. **The content is answer-class, not entity-unique.** Ties k-means (24.84 vs 24.61), fails Null (c), 0% on cities, 3.20% on held-out entity types. A map that carries *relation class* is exactly what a co-occurrence operator should carry; a map that carries a *pre-existing entity geometry* should do better, and does not.
3. **The sentence-level floor is lexical.** Random IID word vectors already get 71% of OpenAI sentence matches. The paper discloses this, and it means most of the sentence alignment is bag-of-words, not relational structure. The relational increment is real (+24.3 pp OpenAI T1 over random BoW) but smaller than the headline suggests.

So the strong claim should be narrowed to: *a shifted-PPMI co-occurrence atlas, after a supervised orthogonal fit, recovers a substantial and causally operative part of the relation-class geometry that five independently trained LLMs share, and its local word-order component is necessary for that.* That is a real result. It is not “models uncover a pre-existing natural geometry”, and the paper does not have the experiment that would decide between them.

---

## §4. Verification ledger

### 4.1 Repository and Lean audit (measured at HEAD, 2026-12-18)

Trees fetched from the GitHub API, 15 named modules fetched raw and audited as text.

| check | measured | claim | verdict |
|---|---|---|---|
| `project-89/platonic-manifolds` exists | yes, 842 tree entries, Apache-2.0, pushed 2026-12-17T17:00Z | implied | **PASS** |
| `.lean` files in *that* repo | **1** (`experiments/zero_nn_eeg_manifold/lean_edges/FailureEdgeTheorems.lean`) | page 1 links this repo as the paper’s code | **PROVENANCE SPLIT** — the Lean spine is in `project-89/Foundation`, as Table 10 says; page 1 does not |
| the 15 Table-10 modules exist in Foundation | **15/15 found** under `Foundation/Rung0_Substrate/` | 15 | **PASS** |
| `sorry` in the 15 modules | **0** real occurrences (10 hits are docstring phrases “zero `sorry`”) | 0 | **PASS** |
| `admit` | **0** (1 hit is the word “admits” in a node title) | 0 | **PASS** |
| `axiom` declarations | **0** | axiom basis ⊆ [propext, Classical.choice, Quot.sound] | **NOT VERIFIED** — no `#print axioms` run; absence of local `axiom` declarations is consistent but not sufficient |
| `native_decide` | **0** | not claimed | **PASS** |
| `NodeMeta` registrations in the 15 | **209**, and per-module counts match Table 10’s “Reg.” column exactly | 209 | **PASS** |
| theorem + lemma declarations in the 15 | **253 + 136 = 389** | “300 theorems/lemmas” | **FAIL as a count** — see §4.3 |
| `.lean` files under `Foundation/` | **616** (1,317 repo-wide incl. 293 docs copies) | 572 | **FAIL / drift** |
| total registered nodes | not counted repo-wide (would need 616 files) | 3,197; repo description says 3,096 | **UNVERIFIED** |

Per-module detail (the columns the paper prints vs what is in the file):

| module | thm | lem | decl | reg | paper Thms |
|---|---:|---:|---:|---:|---:|
| PlatonicProcrustes | 33 | 1 | 34 | 24 | 33 |
| CouplingLaplacianPlatonic | 34 | 0 | 34 | 22 | 34 |
| PlatonicOscillatorBridge | 12 | 0 | 12 | 9 | 12 |
| PlatonicSubspaceGeometry | 15 | 0 | 15 | 11 | 13 |
| ZeroNNFrontierTheorems | 26 | 26 | 52 | 26 | 52 |
| SpectralLoheNystromDuality | 38 | 41 | 79 | 38 | 38 |
| CoherenceCapitalPlatonicLohe | 19 | 24 | 43 | 19 | 19 |
| CausalBurgShermanMorrison | 19 | 21 | 40 | 19 | 19 |
| OutOfSampleSpectralTransferLaws | 8 | 3 | 11 | 8 | 11 |
| IsotropySNRTradeoffLaws | 5 | 8 | 13 | 5 | 13 |
| SpectralResolutionScalingLaws | 6 | 8 | 14 | 6 | 14 |
| ScaleInvariantActiveProbingLaws | 11 | 4 | 15 | 11 | 15 |
| NormalizedResidualRetraction | 13 | 0 | 13 | 3 | 13 |
| GeneralizedDirectedLoheField | 8 | 0 | 8 | 5 | 8 |
| NormalizationFlowObstruction | 6 | 0 | 6 | 3 | 6 |
| **total** | **253** | **136** | **389** | **209** | **300** |

### 4.2 What the key Lean theorems actually state — including the weak ones

This is the part the brief asked for, and it changes the grade on two claims.

**(a) `frozen_bath_zero_anchor_drift` (ZeroNNFrontierTheorems.lean:1207) is true by construction, for any update rule.**

```
theorem frozen_bath_zero_anchor_drift
    {N D : ℕ}
    (update_q : (Fin N → Fin D → ℝ) → (Fin D → ℝ) → (Fin D → ℝ))
    (anc : Fin N → Fin D → ℝ) (q : Fin D → ℝ) (T : ℕ) :
    ((frozenBathStep update_q)^[T] (anc, q)).1 = anc ∧
    (∀ i : Fin N, normSq (((frozenBathStep update_q)^[T] (anc, q)).1 i - anc i) = 0) ∧ …
```

`frozenBathStep` is defined to leave the first component untouched. The paper’s own prediction is that «newly arriving concepts should settle into a frozen anchor bath in milliseconds with zero anchor drift, keeping a frozen rotation key R0 valid where recomputed eigh collapses» (s1). The theorem says: if you do not update the anchors, the anchors do not move. It is true for **every** `update_q`, including a constant function. It is a correct theorem and a real guarantee about the implementation; it is **not** evidence that the settling dynamics are stable, and “exact 0.0 anchor drift” should never be cited as a physical property. The empirical part that does carry content is the separate claim that the settled point matches full recomputation at cos 0.9977 and that the frozen-key accuracy is 57.24–57.86% vs 59.78% refit — i.e. freezing costs ~2 pp, which the paper discloses.

**(b) The non-reversibility result is narrower than every public surface implies.**

`NormalizationFlowObstruction.lean` proves:
- `flowTime_injective`: a time slice of a genuine two-sided `Flow` is injective (via `Flow.toHomeomorph`).
- `noninjectiveBlock_ne_flowTime`: a non-injective block cannot equal such a slice.
- `normalizationFactoredBlock_ne_flowTime`: if a block factors entirely through a non-injective normalization **and has no injectivity-restoring bypass**, it is non-injective, hence not a slice.

That is a chain of nearly tautological implications. The module’s own header says so, in terms the popularisation omits:

> “Merely containing a non-injective normalization does not prove that a residual block is non-injective: a bypass can restore injectivity.”
> “No ordinary or trained transformer is identified with the abstract `block`.”

And `NormalizedResidualRetraction.lean` covers «exact unit-sphere normalization, not generic affine Layer-Norm». A real pre-LN transformer block is `x + F(LayerNorm(x))`; LayerNorm is affine, not a projection to the sphere, and the residual is a bypass. The paper’s §8 adds that «real blocks contain nonlinear MLPs», which is precisely why the single-step identity cannot be promoted to a flow statement. **The paper never claims otherwise in §8** — it says «These are exact single-step discrete identities, not proofs that real transformers integrate a continuous Lohe ODE». The lab page and the tweet-adjacent discourse are where the strong reading appears. Grade: the paper is **SUPPORTED with a scope caveat**; the lab page is **OVERSTATED**; “Lean proves layer-norm transformers are not reversible flows” is **MISATTRIBUTED** — no such theorem exists in the repo.

**(c) The algebraic unification is an identity of a truncated kernel, not of optimizers.**

`infonce_second_order_eq_mean_plus_nematic` states, for any `z : Fin N → Fin D → ℝ` and any `β`:

```
(1/N²) Σ_i Σ_j (1 + β⟨z_i,z_j⟩ + (β²/2)⟨z_i,z_j⟩²)
  = 1 + β‖meanVec z‖² + (β²/2)‖nematicCov z‖²_F
```

This is the cos² double-sum identity: the average of the squared cosine equals ‖C‖²_F, and the average cosine equals ‖z̄‖². It is exact, and it is the reason second-order repulsion can be written as an O(ND²) force. It does **not** show that InfoNCE, Nematic Lohe and Higham NCM have the same minimizer: the first is a log-sum-exp over the full kernel, the second is a free energy with a repulsion term, the third is a convex problem over the elliptope. The paper’s own truncation table (41.919% error at β=5) is the boundary. The lab page states this correctly (“It holds for the second-order expansion … before taking logarithms. The full InfoNCE loss contains other terms.”). The abstract does not.

**(d) The two results that do carry real content.**

- `coherenceCapital_PR_nystrom_selfTuning_fixedPoint`: at p=1/2, `matrixSelfTuningGamma K G_Nys = γ_Nys`, `G_Nys` is PSD with trace N, and it minimizes the nematic energy over the spectrahedron. That is a genuine fixed-point/optimality result, and it explains why the knob-free solver lands on the Nyström solution.
- `shermanMorrison_rankOne_inv`: the rank-one inverse update is exact and positive definite. Standard, correctly formalised.

### 4.3 JSON and receipt audit

| artifact | bytes | sha256 (12) | claimed in `reproduce.py` | match |
|---|---:|---|---|---|
| `results_zero_nn_scaling_laws_300m.json` | 105,675 | `7bd8c8537190` | `7bd8c8537190` | **YES** |
| `results_corpus_scramble_ablation_50m.json` | 61,081 | `d2c64a76d140` | `d2c64a76d140` | **YES** |
| `results_nonwiki_200m_confound_audit.json` | 38,627 | `3a23850e0327` | `3a23850e0327` | **YES** |
| `results_model_size_ladder_gpu.json` | 171,677 | `9c5bb8b48b27` | `9c5bb8b48b27` | **YES** |
| `results_zero_nn_platonic_rotation_7embedders.json` | 11,445 | `555def0de3e7` | `555def0de3e7` | **YES** |
| `results_pareto_burg_resolvent_5llm.json` | 18,097 | `92e5c865b907` | `92e5c865b907` | **YES** |
| `results_coherence_capital_lohe_5llm.json` | 51,285 | `e59d2079a799` | `e59d2079a799` | **YES** |
| `results_table5_paired_ci_audit.json` | 67,537 | `ff6db8c50bdf` | `ff6db8c50bdf` | **YES** |
| `results_coherence_capital_50k_wikitext.json` | 39,373 | `3be9eb9a7b90` | `3be9eb9a7b90` | **YES** |

**9/9 checked hashes match.** The two lab-page JSONs are not merely equal in content:

```
7bd8c8537190…  platonic-manifold-oscillators.json
7bd8c8537190…  results/results_zero_nn_scaling_laws_300m.json
d2c64a76d140…  platonic-manifold-shuffle.json
d2c64a76d140…  results/results_corpus_scramble_ablation_50m.json
```

Headline numbers traced to JSON keys:

| claim | JSON path | value | verdict |
|---|---|---|---|
| 89.55% T1 / 98.25% T10, GPT-2, 300M | `by_scale.300M.cc_dirjw_zero_svd.512.gpt2_wte` | 89.55 / 98.25 | **MATCH** |
| 1,791 of 2,000 | same | 0.8955 × 2,000 = 1,791 | **MATCH** |
| 554 of 600, OpenAI, same row | `…512.openai_3_large` | 92.33 / 100.0 | **MATCH** (554/600 = 92.33) |
| 91.6% spectral at 50M | `by_scale.50M.spectral_by_dim.768.gpt2_wte` = 90.8 / 99.25; shuffle receipt `arms.intact.spectral.768` = 91.60 | **CROSS-RECEIPT GAP + NOT WIDTH-MATCHED** — the two archived receipts disagree by 0.80 pp on the same nominal cell (90.8 vs 91.6), and the comparison the lab page draws is D=768 spectral vs D=256 oscillator, not a width-matched one |
| 80.95% / 1,619 oscillator at 50M | `arms.intact.cc_zero_svd_d256.gpt2_wte` (shuffle receipt) | 80.95 | **MATCH** |
| same run in the scaling receipt | `by_scale.50M.cc_dirjw_zero_svd.256.gpt2_wte` | **80.10** | **MISMATCH: 17 words / 0.85 pp between two archived receipts for the same nominal run** |
| 300M spectral at D=512 | `by_scale.300M.spectral_by_dim.512.gpt2_wte` | 91.85 / 99.35 | **MATCH** — and it is above the oscillator’s 89.55 |
| random-BoW floor 71.0% | `arms.random_unit_sphere.spectral.768.openai_3_large` | 71.00 / 92.67 | **MATCH** |
| 6.16% LORFO, 0.0% cities, 3.20% LOTO | paper only; no public JSON among the nine | — | **NOT RE-DERIVED** (receipt named in paper not downloaded) |

### 4.4 Internal inconsistencies found

1. **89.55 vs 91.85 at matched width.** The paper’s headline oscillator number is *below* its own spectral baseline at D=512 and 300M. The paper says “near-parity” and “trailing SVD at 1M, 5M, 20M, 100M”; the abstract’s 99.6% is the spectral arm. **This is the single most important correction to the public framing.**
2. **Two cross-receipt disagreements on the same nominal cells.** 50M / D=256 / GPT-2: **80.95** (shuffle receipt) vs **80.10** (scaling receipt), 0.85 pp / 17 tokens. 50M / D=768 / GPT-2: **91.60** (shuffle) vs **90.80** (scaling), 0.80 pp / 16 tokens. Both point the same way: the scramble ablation was a separate rebuild, not a slice of the main scaling run, and the receipts do not say so. That is fine for the within-receipt comparison the paper draws; it is not fine for treating the numbers as one run.
3. **“300 theorems/lemmas” vs 389 declarations**, with an inconsistent per-module counting rule (§4.1).
4. **“3,197 nodes / 572 .lean files” vs 616 Foundation files and the repo’s own “3,096 nodes”.**
5. **“ρ = 1.000 on both T1 and T10”** while the adjacent T1 column dips from 2.8B to 6.9B and the 0%-Wiki T1 is not printed.
6. **Engagement:** the brief says 240 likes; vxtwitter returns 0/0/0. Not resolvable here; not used.

### 4.5 What I did not run, and therefore do not claim

- **No `lake build`.** The 0-sorry result is a source-text measurement, not a kernel check. The axiom-subset claim is unchecked.
- **No `reproduce.py`.** I checked its hash table against downloaded files rather than executing it; the “<1 s / 0.03 s” runtime is unverified.
- **No label-shuffled Procrustes null.** The paper does not report one and the paired vectors are not public; this is the gap named in §3.2, not a measurement.
- **No independent re-derivation of the steering experiments.** GPU suites (E6 v4, E7) were not downloaded.

---

## §5. Falsifiers

**F-SPM-1 (the rotation artifact).** Permute the 8,000 (or 1,400 / 900) correspondence pairs, refit Procrustes on the permuted pairs, evaluate on the same held-out sets. If held-out top-1 stays above 50% of the reported value (i.e. >44.8% GPT-2 at D=512), the 89.55% is a property of the fitting procedure, not of the geometry. MDE: 10 pp above the 0.2% Haar floor. *Not run by the paper or by me.*
**F-SPM-2 (local order).** Already partly fired and survived: destroying window-5 order while preserving document topic multisets drops GPT-2 T1 from 91.6% to 28.9%. If a re-run with a larger window (w=10) recovers most of the 91.6%, the claim that *local* order carries the geometry is false and the effect is topic-level.
**F-SPM-3 (entity-unique).** If a pre-registered Null (c) test at D=768–2,048 survives 11-way Holm, the “answer-class only” verdict is overturned. The paper names this as its own next step.
**F-SPM-4 (the frozen-bath theorem).** Instantiate `frozenBathStep` with an update that mutates the first component. If the theorem still compiles, it proves nothing about drift and the “exact 0.0” language must be retired. (It will still compile, because the step is defined not to mutate it — which is the point.)
**F-SPM-5 (house-facing: the corpus-independence test).** Fit the atlas on corpus A, then predict model B’s representations on a corpus B with **no shared vocabulary** and **no fitted rotation** (a pre-registered orthogonal map only). If alignment collapses to the Haar floor, “pre-existing natural geometry” is not established beyond shared corpus statistics, and the paper’s Hypothesis B is doing no work.
**F-SPM-6 (house-facing: the ledger test).** Give the frozen atlas an append-only record of revisions and failed insertions, and test out-of-domain steering (LORFO) with and without the record. If the record does not improve LORFO above 6.16%, the house’s “record over time” divergence from this source is decorative, and the static-atlas account is sufficient for this task.

---

## §6. Friction table — where the vocabulary overlaps and the commitments do not

The hazard here is high: “coupled oscillators”, “invariant”, “rotation”, “Platonic”, “Falsification Ledger” are all house-adjacent. The table below is written to make the joins fail where they should.

| # | source says | house holds | verdict |
|---|---|---|---|
| **R1** | «are they uncovering a pre-existing natural geometry—the Platonic Manifold—already sitting in the relational structure of language?» (sAbstract); the manifold is treated as an equilibrium «determined directly by the relational co-occurrence operator of language itself» (s1) | **SOUL.md: “The invariant is free. The rendering is substrate-locked.”** The house puts the invariant in the constraint structure and the record, not in a pre-existing mathematical heaven (already recorded against Wolfram in `CANON_INDEX.md` §1157: “the house puts the invariant in the constraint structure and the record, not in a pre-existing mathematical heaven”). | **[CRITICAL DIVERGENCE]** — Sharpe’s manifold is an object *in language*, prior to any model and prior to any record. Ours is a constraint on rendering, with no ontological claim about where the pattern lives. The evidence (a fitted rotation into a model trained on the same corpus) does not distinguish them, which is why this is a divergence in commitment, not just in emphasis. |
| **R2** | «a pre-existing geometric equilibrium determined directly by the relational co-occurrence operator» (s1); new items «settle physically» behind a frozen key (s7); the 15-row ledger is a table in the paper, external to the dynamics | **House: “connectionism makes the ledger, not the inference”** (§1, `EILT_Master_Monograph`); the connector is the non-volatile record, and a wave-only agent is “an amnesiac ghost speaking through a dead fossil” (`6oHNzc4s7Og` §5). | **[CRITICAL DIVERGENCE]** — this is the same row already filed against Schooler’s synchrony. Sharpe’s oscillators *are* the inference, with no write, no provenance, no revision history and no priced commit. His “zero drift” is the exact opposite of a ledger: it forbids the anchors from changing. The Falsification Ledger is prose about the system, not part of it. |
| **R3** | “We used 8,000 known pairs to line up the maps” (lab); «strictly train-only» rotation on 1,400 sentences / 900 entities (s4.3, s5.1); the null is «Haar random» at 0.1–0.2% T1 | **House CA526 (gauge gate): “only the Procrustes residual discriminates (0.043 true vs >=24.8 label-shuffled null, ~600x)”** (`horde_2026-11-22.md`). | **[CRITICAL DIVERGENCE]** — a fitted orthogonal map on paired data is not a group-closure invariance test, and a Haar-random rotation is not the null for a *fitted* map. “Zero-NN” is not “zero-shot”. The house’s own instrument treats the label-shuffled fit as the discriminating null; Sharpe does not run it. This is the methodological row that most changes what the result means. |
| **R4** | «any block factoring strictly through non-injective normalization without an injectivity-restoring bypass cannot be a finite-time slice of a reversible two-sided flow» (s8); “No ordinary or trained transformer is identified with the abstract `block`” (Lean header) | The house idiom *wants* the transformer to be a wave/oscillator system — that is the “wave mechanics vs connectionism” reading. | **[DIVERGENCE — SOURCE STRONGER]** — the source is more skeptical than the house vocabulary would make it. Its own Lean module refuses the identification the house would like, and its own §8 says the correspondence is single-step only. Any house reading that treats this paper as formal support for “transformers are oscillators” is contradicted by the paper’s own boundary notice. |
| **R5** | “out-of-domain causal steering drops sharply (LORFO 6.16%, 0% cities)” (s6.6); entity-type 3.20% (s5.1) | The house claims a static geometry is not enough; a record over time is what carries a relation across domains. | **[CONVERGENT, WEAK]** — the failure is consistent with the house’s claim, but it is equally consistent with “the atlas is too small / the relation was never in the corpus”. It does not validate the ledger. Record it as a shared prediction, not as evidence for EILT. |
| **R6** | “static relational atlases obey universal, gauge-invariant Coherence Capital physics (dC/dt ≥ 0), while sequential syntax … require[s] non-commuting path-ordered gauge transport” (s8) | The house’s gauge language is about a connection over a trajectory, not the O(D)×S_K automorphism group of a static Gram matrix. | **[DIVERGENCE]** — the word “gauge” is shared and the objects are not. Sharpe’s symmetry is the finite-dimensional stabiliser of a Gram matrix (`K! ≤ |gramAut(G)|`); the house’s is path-ordered transport. His own sentence concedes that the static atlas cannot do syntax, which is the house’s point arriving as a limitation, not as a result. |
| **R7** | the objective is monotone: «dC/dt ≥ 0», and `CapitalLegal` backtracking enforces `C(s_{k+1}) ≥ C(s_k)` | The house’s non-rolling ledger requires that failures be *kept*; a monotone ascent has no place to store a falsified path. | **[DIVERGENCE]** — a monotone objective and an append-only record are different memory disciplines. The paper’s “Falsification Ledger” is where its failures live, and it is not connected to the optimizer. This is the cleanest statement of what the house would have to add. |

**7 rows: 3 `[CRITICAL DIVERGENCE]` · 3 `[DIVERGENCE]` · 1 `[CONVERGENT]`.** (Line count including the header and the summary sentence is reported in the receipt; the row count is 7.)

---

## §7. Quote gate — receipt

**Target:** the extracted PDF text, 2,255 lines / 20,678 words / 45 pages. **Population:** every «…» span in the body above this section, **25** spans. The receipt itself is excluded and contains no «» spans. **Normalisation:** case-fold; whitespace collapse; apostrophes deleted; PDF line-break hyphenation accepted **both** joined and hyphen-retained; nothing else. No ellipsis splicing: every span is a single contiguous run. The table truncates long spans for display; the full string is the one in the body, and the gate script tests that string.

**Result: 25 spans extracted, 25 present, 0 missing, 0 spliced.** Positive control and both negative controls below.

| id | anchor | span (verbatim; full string in body) |
|---|---|---|
| Q01 | [p1] | collapse algebraically into one unified family governed by a knob-free law, Coherence Capital |
| Q02 | [p1] | machine-check its mathematics in Lean 4 (209 proven nodes, 0 sorry) |
| Q03 | [p1] | built from zero-Wikipedia text, the map puts the true match in its top ten for 100% of held-out O… |
| Q04 | [p1] | edging past 335M-parameter pretrained embedders |
| Q05 | [p18] | 24.61% pooled vs. 2.92% Same-Domain Null (b) |
| Q06 | [p18] | establishing that static zero-NN world-graph steering operates strictly at answer-class level |
| Q07 | [p15] | exact 0.0 anchor drift |
| Q08 | [p31] | ρ = 1.000 on both T1 and T10 |
| Q09 | [p4] | we remove the donor neural network entirely |
| Q10 | [p3] | 300 theorems/lemmas |
| Q11 | [p38] | English-corpus convergence refutes architectural/SGD-artifact explanations |
| Q12 | [p12] | 66.55%–68.61% |
| Q13 | [p3] | the manifold is a physical equilibrium of coupled oscillators rather than a brittle static eigend… |
| Q14 | [p3] | newly arriving concepts should settle into a frozen anchor bath in milliseconds with zero anchor… |
| Q15 | [p38] | exact unit-sphere normalization, not generic affine Layer-Norm |
| Q16 | [p38] | real blocks contain nonlinear MLPs |
| Q17 | [p38] | These are exact single-step discrete identities, not proofs that real transformers integrate a co… |
| Q18 | [p1] | are they uncovering a pre-existing natural geometry—the Platonic Manifold—already sitting in the… |
| Q19 | [p2] | determined directly by the relational co-occurrence operator of language itself |
| Q20 | [p2] | a pre-existing geometric equilibrium determined directly by the relational co-occurrence operator |
| Q21 | [p1] | settle physically |
| Q22 | [p9] | strictly train-only |
| Q23 | [p30] | Haar random |
| Q24 | [p38] | any block factoring strictly through non-injective normalization without an injectivity-restoring… |
| Q25 | [p38] | dC/dt ≥ 0 |

**Positive control (must hit):** «Every negative control, limit, and neural gap is logged verbatim in our Falsification Ledger.» — **HIT**, p1.

**Negative control 1 (must miss):** «the oscillator solver outperforms the spectral solver at matched width.» — **MISS**. The paper says the opposite at D=512/300M (89.55 vs 91.85), and its own claim is “near-parity”.

**Negative control 2 (must miss):** «layer-normalization blocks are provably non-invertible in trained transformers.» — **MISS**. The Lean module says «No ordinary or trained transformer is identified with the abstract `block`.» The paper never asserts the trained-transformer form.

**Primary/repository quotes, checked separately** (not PDF spans; each against its own file):

| # | source file | quote | check |
|---|---|---|---|
| P1 | `platos_key.html` | «Our map achieves a median transfer accuracy of 41%, compared to 55% when we swap in the recipient’s own “France” state» | **HIT** |
| P2 | `platos_key.html` | «We demonstrate this on factual recall across 12 base LLMs from eight families ( 1.5B–27B parameters).» | **HIT** |
| P3 | `platos_key.html` | «A chain of rotations (A → B → C) retains a median 99% of a direct rotation’s accuracy» | **HIT** |
| P4 | `NormalizationFlowObstruction.lean` | «No ordinary or trained transformer is identified with the abstract `block`.» | **HIT** |
| P5 | `NormalizationFlowObstruction.lean` | «Merely containing a non-injective normalization does not prove that a residual block is non-injective: a bypass can restore injectivity.» | **HIT** |
| P6 | `ZeroNNFrontierTheorems.lean` | `((frozenBathStep update_q)^[T] (anc, q)).1 = anc` | **HIT** (statement, line 1211) |
| P7 | `reproduce.py` | `("results_zero_nn_scaling_laws_300m.json", "7bd8c8537190")` | **HIT** (line 184) |

**Two self-defects caught before filing.** (i) My first draft wrote «81%–83%» as «81%-83%», which fails against the en dash in the PDF; corrected to the glyph in the text. (ii) My first draft’s negative control 1 was «the oscillator beats SVD», which is too close to a paraphrase the paper could be read as making; replaced with the explicit “at matched width” form, which the paper clearly does not say. Both were fixed in the body, not annotated around.

---

## §8. What this source does not establish

- **That the manifold pre-exists language, or is Platonic in any ontological sense.** The paper itself says «we do not claim that text-only convergence proves convergence to physical reality» (s2/§2 debate 4), and that is the right concession as far as it goes. The experiment fits a rotation between two encodings of the same corpus. It is consistent with Hypothesis A plus shared corpus statistics. What the paper does not say is that it cannot separate A from “A plus corpus”, which is the actual gap.
- **That the oscillator dynamics add anything over spectral factorisation.** At matched width and scale the oscillator is *behind* the spectral arm (89.55 vs 91.85 GPT-2 T1; 98.25 vs 99.35 T10), and the paper says “near-parity”. What the oscillator adds is a **solver property** — no SVD/eigh, O(ND²) local updates, a scale-invariant objective, and online insertion behind a frozen key — not a better geometry. That is a real engineering contribution and a much smaller scientific one.
- **Entity-unique steering.** Ties k-means, fails Null (c) under 11-way Holm, 0% cities, 3.20% held-out entity types. The paper states all of this.
- **That layer-norm transformers are not reversible continuous flows.** No such theorem exists. The Lean result is about abstract non-injective blocks, explicitly declines to identify a transformer with them, and covers exact unit-sphere normalisation rather than affine LayerNorm.
- **That “exact 0.0 anchor drift” is a property of the dynamics.** It is a property of not updating the anchors; the theorem holds for any update rule.
- **That 3,197 nodes / 572 files / 300 theorems are reproducible counts.** 209 registrations reproduce exactly; the rest do not.
- **That the 89.55% is free of a supervised-rotation artifact.** No label-shuffled fit null is reported; the Haar null tests a different hypothesis.
- **That the tweet’s engagement is 240 likes.** The public endpoint returned 0/0/0.
- **Kernel compilation and the axiom basis.** I did not run `lake build` or `#print axioms`.

---

## §9. Filing receipt

- Drop: `/data/SecondBrain/Canon/drops/sharpe_platonic_manifold_zero_nn_alignment_2026-12-18.md`
- Text artifact: `/home/godsend/.hermes/profiles/dion/cache/scratch/platonic_manifold.txt` (2,255 lines, 20,678 words, 168,389 bytes)
- PDF: `/data/SecondBrain/Canon/refs/papers_2026-12-18/sharpe_2026_the_platonic_manifold.pdf` (45 pp, 5.24 MB)
- Receipts downloaded to `/home/godsend/.hermes/profiles/dion/cache/scratch/receipts/` (9 files; hashes above)
- Lean modules downloaded to `/home/godsend/.hermes/profiles/dion/cache/scratch/lean/` (15 files; counts above)
- Index: one row appended under `flock`; `CANON_INDEX.md.bak-20261218-platonic-manifold` written before the edit; prefix byte-identical after; `grep -c` for the filename and the canon id = 1 each.
- `canon_drop_lint.py`: **CLEAN** (14 patterns, exit 0), run after the final body edit. No push, no NotebookLM, no rclone, no TTS, no outbound send.
