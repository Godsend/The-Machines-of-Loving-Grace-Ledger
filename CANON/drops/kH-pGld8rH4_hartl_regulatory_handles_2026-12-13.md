---
source-id: kH-pGld8rH4
url: https://www.youtube.com/watch?v=kH-pGld8rH4
title: "On Growth, Form, & Function: Reusable Regulatory Handles Control Phenotypic Variation"
speaker: Benedikt ("Ben") Hartl (Allen Discovery Center at Tufts)
channel: Michael Levin's Academic Content
channel-class: first-party lab channel (Levin group symposium, talk #8 of Winter 2026 JTF-grant progress series)
upload-date: 2026-12-13
duration: 2006 s (33:26)
primary: arXiv:2609.29755 [cs.NE] v1, submitted 2026-09-24 (Hartl, Montero, Barylli, Risi, Levin)
class: recorded conference talk + Q&A over a preprint (primary read, not commentary)
registers: [EST] [HYP] [A] [C] [CRITICAL DIVERGENCE] [DIVERGENCE] [CONVERGENT]
rail: rung 1 — youtube_transcript_api caption API, 889 cues / 31,185 chars
coverage: 100 % of tape read (all 889 cues, 3 passes) + full arXiv v1 HTML + abstract page
transcript: YT_TRANSCRIPTS/kH-pGld8rH4_hartl_regulatory_handles.md
status: CANONICAL (dedupe clean)
---

# `kH-pGld8rH4` — Hartl, "Reusable Regulatory Handles Control Phenotypic Variation"

**Source class: FIRST-PARTY PRIMARY.** This is not commentary on a paper — it is the first
author presenting his own preprint on his PI's own channel, followed by live Q&A with the lab.
Every empirical claim therefore has a primary behind it, and I read the primary (arXiv v1)
for every number in this drop. Where the tape and the paper disagree the paper wins and the
disagreement is recorded, not smoothed.

**Register legend.** `[EST]` established in the source and located on the tape or in the paper ·
`[HYP]` inference of mine · `[A]` analogy · `[C]` citation / provenance fact · `[CRITICAL DIVERGENCE]`
house disagrees · `[DIVERGENCE]` register or scope mismatch, no direct contradiction ·
`[CONVERGENT]` independent arrival at a house position.

---

## §0 Provenance and rail receipt

| item | value |
|---|---|
| video id | `kH-pGld8rH4` |
| upload | 2026-12-13, 40 views at pull |
| delivery date | same week as upload (Winter 2026 symposium); no on-screen date available from the caption track |
| **claim date** | **2026-09-24** — the preprint is ~3 months older than the talk, and it is the date these claims should carry (Rule 5c-bis) |
| rail won | **rung 1**, `youtube_transcript_api` with `languages=['en','en-US','en-GB']` — succeeded on the first call |
| rail not needed | yt-dlp download, CDP transcript panel, local ASR — none invoked; no `IpBlocked`, no 429 |
| track class | **automatic captions** (disfluencies, false starts, `>>` turn markers, **no speaker labels**) |
| coverage | 889 cues, 0.0 → 2003.7 s of 2006 s; no gap > 60 s |
| primary | arXiv:2609.29755 v1 full HTML read (176,341 chars), plus abs page for the abstract |
| dedupe | `printf '%s\n' drops/*.md drops/.superseded/*.md YT_TRANSCRIPTS/* \| grep -i "kH-pGld8rH4"` → **0 hits, exit 1**; `grep -ic kH-pGld8rH4 CANON_INDEX.md` → **0**; topic sweep for `reusable regulatory`, `hartl`, `neural cellular automat`, `morphospace`, `anatomical compiler` → no prior drop on this source or this paper |

**Speaker attribution is inferred throughout** — auto-captions carry no diarisation. Three
voices are distinguishable by content and are labelled `[BEN]`, `[LEVIN]`, `[Q]` (questioner).
The `[Q]` voice is addressed once as "Al" on tape; a second questioner is addressed as "David".
Neither surname is spoken — **do not cite either as a full name from this tape.**

**ASR garble key** (tape → correct form):

| tape | correct |
|---|---|
| `Howard Paty` | **Howard Pattee** (paper cites Pattee 1973) |
| `Darcy Thompson` / `D'Arcy Thompson` | **D'Arcy Thompson**, *On Growth and Form*, 1917 |
| `multicellular automaton` `neural cell automata` `cell automaton` | **neural cellular automaton (NCA)** |
| `lucid NCA` | unresolved on tape — probably a stylised emoji NCA; **do not cite** |
| `generative genetic model` | likely **generative model**; tape wording kept as spoken |
| `catastrophic`/`semantic` etc. | no further unresolved tokens above threshold |

**A note on one tape slip.** At `[0:21:56]` Ben says the interpolation runs "to the right is
100% starfish, to the left is 100% porcupine fish", having said **sunfish** for the same panel
minutes earlier at `[0:18:43]`. The paper's exemplar is **porcupinefish → sunfish** (Fig. 1A,
reproduced from Thompson 1917). I read this as a spoken slip or an ASR substitution on a word
the tape renders only once; **the drop uses the paper's pair, not the tape's.**

---

## §1 What the source actually claims

| # | claim | where | register | checked against primary |
|---|---|---|---|---|
| 1 | Thompson (1917) showed morphologies of related species are related by simple coordinate transformations of a Cartesian grid | `[0:00:38]`–`[0:01:41]` | `[EST]` | **confirmed**; paper §1 gives the 4-step procedure verbatim |
| 2 | Development has a problem-solving layer between genome and phenotype; cells are agents | `[0:05:49]`–`[0:06:23]` | `[EST]` | **confirmed**; paper: "biology is a multiscale competency architecture, implemented by an agential cellular substrate" |
| 3 | The genome is not a blueprint but a compressed generative model decoded by development | `[0:07:10]`–`[0:10:00]` | `[EST]` | **confirmed**; paper states it in exactly these terms (P1 below) |
| 4 | The autoencoder analogy breaks down because biology is recurrent, not feed-forward | `[0:10:47]`–`[0:11:12]` | `[EST]` | **not in the paper at all** — see §1a |
| 5 | NCAs = grid cells whose shared update rule is an ANN, standing in for a GRN | `[0:11:29]`–`[0:12:55]` | `[EST]` | **confirmed**; §2.1, 67×67 grid, C=32 channels, one hidden layer H=96 |
| 6 | rank-1 LoRA on a pretrained NCA implements x- and y-scaling | `[0:13:47]`–`[0:15:46]` | `[EST]` | **confirmed**; §3.2, 25 scaling combinations `s ∈ {25,31,37,43,49}` |
| 7 | this realises Pattee's (1973) control-by-selective-loss-of-detail | `[0:15:46]` | `[C]` | **confirmed**; paper cites Pattee [68] and makes the same claim |
| 8 | the handle is ~2 % of parameters | `[0:16:04]`, `[0:16:09]` | `[EST-as-stated]` | **paper says 2.6 %** — 320 params of 12,416 (§3.1, §4). The spoken "2 %" is a downward rounding |
| 9 | the handle transfers **zero-shot** to phenotypes grown from the same scaffold | `[0:16:32]`–`[0:16:56]` | `[EST]` | **confirmed**; Fig. 4 — fish, second fish with different colours, green lizard, red fire extinguisher |
| 10 | autoencoder latent interpolation fails between phenotypes; decoder "learned it by heart" | `[0:18:23]`–`[0:19:53]` | `[EST-as-shown]` | **not in the paper** — see §1a |
| 11 | interpolating *weight* modulations instead produces smooth, feature-preserving intermediates | `[0:20:01]`–`[0:21:17]` | `[EST]` | **confirmed in substance**; but the paper adds that the intermediates are "look healthy" only in the speaker's judgement — LPIPS is the actual metric, 16 rollouts/condition |
| 12 | ~20,000 emoji adapters trained; PCA/UMAP show semantic structure (style, scale, fission directions) | `[0:22:48]`–`[0:23:46]` | `[EST-as-stated]` | **paper says ≈25,000** rank-16 adapters. Spoken figure is **~20 % low** |
| 13 | the whole thing is *in silico*; real GRNs are future work | `[0:25:20]` | `[EST]` | **confirmed and emphasised** in the paper's limitations |
| 14 | the goal is an inverse-design "anatomical compiler" | `[0:25:33]`–`[0:26:03]` | `[EST]` | confirmed; paper: "Future work will thus be dedicated to implementing such an anatomical compiler" |

### §1a — Two talk-only items the preprint does not contain

This is a provenance correction, not an accusation. A 33-minute talk compresses and may show
material from a different stage of the project.

1. **The autoencoder basin experiment (`[0:18:23]`–`[0:19:53`) has no counterpart in arXiv v1.**
   The string `autoencoder` occurs **0 times** in the full 176 k-char paper. The talk's argument
   — that a 2-D latent autoencoder overfits, that interpolated points fall in basins and the
   decoder "fails completely" at transition points — is therefore a **slide-only** claim with no
   primary in this preprint. `[EST]` that the claim was made; `[HYP]` as to whether any dataset
   behind it exists. **Do not cite the autoencoder comparison as a published result.**
2. **The regeneration failure is in the paper and absent from the talk.** §3.3 and §A.5 report
   that converting non-regenerative NCAs into regenerative ones did **not** yield a generalisable
   hyper-direction, and that the naive translation vector "turned out largely dysfunctional".
   The talk never mentions this. See §2 R3 — it is the single most load-bearing omission for the
   house, because regeneration is the biologically interesting case.

---

## §2 Mapping to EILT

EILT = Wolfram computational substrate ⊗ Levin basal agency ⊗ Friston FEP ⊕ Constructor-Theory
negative constraints ⊕ game theory / ledger. Rows are graded strictly: a leg that the source
merely *touches* is not a leg the source *secures*.

| leg | what the source actually supplies | verdict | register |
|---|---|---|---|
| **Levin — basal agency / multiscale competency** | Cells as agents with a local policy; morphospace as their problem space; the explicit multiscale-competency framing, used as the paper's opening premise rather than argued for | **CONVERGENT, strong — and it is the source's own frame, not an import.** The house gets a *mechanistic* model of the Levin leg: a distributed local policy whose collective behaviour navigates a shape space. This is the most valuable thing in the drop | `[EST]` |
| **Levin — basal agency, but the goal** | In this system the target is the **training image**. The NCA has no setpoint it did not receive. Ablate the target and there is nothing to be goal-directed about | **`[CRITICAL DIVERGENCE]` R1** — see below | `[CRITICAL DIVERGENCE]` |
| **Wolfram — computational substrate** | A CA-like discrete lattice with local rules, cited to *A New Kind of Science* once (§2.1). Nothing about ruliad, hypergraphs, or physics being computation | **CONVERGENT but thin.** The source confirms CA-style rule systems as the right *modelling idiom* for morphogenesis; it makes no claim about physical substrate, so it cannot be used to support the Wolfram leg's ontological half | `[EST]` / `[A]` |
| **Friston — free energy / FEP** | Friston, Levin, Sengupta & Pezzulo 2015 is **cited once**, in the Discussion. The strings `free energy`, `surprise`, `active inference` occur **0 times** as machinery. The generative-model half of FEP is present; the normative half is not | **`[DIVERGENCE]` R4** — the house's FEP leg is *cited, not used*. The source cannot license any claim that cells minimise a variational bound | `[DIVERGENCE]` |
| **Constructor Theory — negative constraints** | A **positive** constructor: a compact modulation that reliably brings about a specified morphological transformation. But no impossibility question is ever asked | **`[CRITICAL DIVERGENCE]` R2** — where an impossibility *appears* (the autoencoder's inter-basin failures), the source reads it as a **sample-size artifact**, not a structural constraint. Same observation, opposite register | `[CRITICAL DIVERGENCE]` |
| **Constructor Theory — the degeneracy result** | Two directions that both control scale have **≤10 % cosine similarity**; the style-transfer direction also shifts size. Control is *degenerate*: many disjoint parameter directions implement one macroscopic function | **`[DIVERGENCE]` R3 — the source is STRONGER than the house here.** A constructor-theoretic "possible transformation" is well defined; a *canonical coordinate* for it is not. The house's ledger leg wants one entry per transformation; the source reports a family | `[DIVERGENCE — source stronger]` |
| **Game theory / ledger** | The word "agenda" appears; no payoff, no equilibrium, no accounting of who bears a cost, no record. What the source offers is a **control** account, not an **incentive** account | **`[DIVERGENCE]` R6** — the ledger leg gets no support at all. Do not read "agents with an agenda" as a game | `[DIVERGENCE]` |
| **House — polycomputing** | The paper explicitly invokes poly-computing for several orthogonal functional organisations coexisting in one substrate | **`[CONVERGENT]` R5** — and note **polycomputing is Levin's coinage**, per canon (`levin_concept_atlas_saliency_vs_fidelity_2026-11-04.md`); credit is the source's, not the house's | `[CONVERGENT]` |
| **House — anatomical compiler / inverse design** | The forward problem is solved and inverted empirically: desired form → weight modulation. Named "anatomical compiler" on tape and in the paper | **`[CONVERGENT]`** — the house's own morphospace/compiler vocabulary arriving from the lab that owns the biology. Term provenance not established in this session; **canon already uses it** (`l2nxn02A5KE`). Cite as shared lab vocabulary, claim no coinage | `[CONVERGENT]` / `[C]` |
| **House — epiplexity** | Cited in future work as a route to disentangled regulatory representations ([103], Finzi et al.) | `[C]` — a citation, not a use. **Epiplexity is Finzi et al.'s coinage**, not the house's, and the paper credits it | `[C]` |

### R1 — `[CRITICAL DIVERGENCE]` · the goal is exogenous, so this is a servo by the house's own criterion

The tape's strongest-sounding claim is the one the house is most tempted to over-read:
cells "with an agenda on their own" `[0:06:12]`, and a system that "recognize[s] … we're done
and they stop regrowing" `[0:04:02]`. But the model's stopping point is the training image. The
loss is `‖X̃^T − Y‖²` against a fixed target the experimenter chose. Nothing in the system
selects its own endpoint, prefers one morphology over another, or continues to hold a setpoint
once the loss is removed.

The house already owns the discriminator, in canon: **F30 — "servos restore too; the distinction
is whether the restoration point was CHOSEN (externally fixed setpoint) or FOUND (emerges from
coupling, robust across initial conditions)"** (`CANON_INDEX.md` §22). By F30 this system is a
**servo with a chosen setpoint.** It demonstrates excellent *regulation toward a given
morphology*, and it demonstrates *nothing* about how a setpoint is generated.

This matters because the drop is otherwise the best mechanistic support in canon for the Levin
leg, and the temptation is to carry "goal-directedness" across with it. **The house cannot.**
The paper itself keeps the distinction (its regeneration experiment, §A.5, is an attempt to buy
goal-directedness *without* a target-specific loss — and it failed).

**R1 can lose on the house's side:** if an NCA trained only on fidelity to an image nevertheless
regenerates after ablation, then a setpoint is being *found* rather than given, F30 is satisfied,
and the house's reading is too strict. The paper reports that this does **not** happen (§A.5) —
which is evidence for R1 but is also the source being honest about a negative.

### R2 — `[CRITICAL DIVERGENCE]` · the same failure is a constraint to us and a data problem to him

At `[0:19:31]`–`[0:19:51]` Ben explains the autoencoder's failure between phenotypes:
"the model completely overfitted … the decoder learned everything by by by heart", which is
"what people say in machine learning when they have too little data". The failure is thus
**contingent**: more data would fix it.

The house's Constructor-Theory leg wants the opposite reading: a *negative constraint* — a
statement about which morphological transitions are **not reachable** by continuous interpolation
in that representation. That reading is available from the same observation and is more
interesting.

**Neither reading is established by this source.** Ben asserts the data explanation without
showing a data-scaling curve; the house would assert the constraint explanation without showing
that the transition failure survives data scaling. The experiment that separates them is cheap
(train the autoencoder on 10× the species; if the transition gap persists, it is structural) and
**nobody in this session ran it.** The honest row is therefore: *the source's reading is
untested, the house's reading is untested, and the house should stop treating inter-basin failure
as evidence for constraints until the curve exists.* Note also that this whole experiment is
**talk-only** (§1a) — so there is not even a figure to re-analyse.

### R3 — `[DIVERGENCE — source stronger]` · "the handle" is a family, not a coordinate

The talk's cleanest rhetoric is the definite article: *the* handle, *the* direction, "we have
discovered … general switches or general handles" `[0:17:05]`. The paper is much more careful
and the difference is material:

- the learned scale hyper-directions and the PCA-derived scale directions are **"only weakly
  aligned in weight space"**, with **≲10 % cosine similarity**, despite both controlling the same
  macroscopic feature;
- the style-transfer direction has cosine ≈0.1 with the leading scale PCs yet **also** changes
  size;
- high-fidelity reconstruction of an individual NCA's dynamics needs **thousands** of principal
  components, so the "semantic weight space" is a coarse-feature map, not a coordinate system.

This is a **degeneracy** result and the paper says so outright ("degeneracy of morphogenetic
control: distinct directions in parameter space can modulate the same macroscopic phenotypic
feature"). For the house this cuts against the ledger leg's hope of a canonical entry per
transformation — a transformation does not have *a* handle, it has a **class** of handles with
low mutual similarity. That is a real and useful constraint, and the talk does not convey it.

### R4 — `[DIVERGENCE]` · FEP is cited, not used

`free energy`: 0 occurrences. `surprise`: 0. `active inference`: 0. One citation, in the
Discussion, to Friston/Levin/Sengupta/Pezzulo 2015. The house's FEP leg needs a normative
functional — something that says *why* this outcome rather than another is preferred, derived
rather than stipulated. This source supplies preference **only** as the training loss. It is a
generative-model account without a free-energy account, and the two are not interchangeable.

### R5 — `[CONVERGENT]` · Pattee 1973 is the house's constraint architecture, arriving early and independently

"Control hierarchies achieve effective phenotypic control through a selective loss of detail" —
Pattee, cited by both the paper and the talk. This is precisely the structure the house uses for
handles and constraints: a high-level description that is **lossy on purpose**, that acts back
on the low level without determining it. The house did not get this from Pattee and should now
say it does: this drop is the cleanest statement of the mechanism in canon, and it predates every
house formulation by five decades.

### R6 — `[DIVERGENCE]` · "agenda" is not a game

There is no payoff matrix, no equilibrium selection, no cost borne by anyone, no record. The
house's ledger leg — settlement, accounting identity, provenance of who paid — has **no
counterpart** in this source and should not be projected onto it. "Small agents with an agenda"
is a claim about *policy*, not about *preference over outcomes*.

### Two numbers where the tape and the paper disagree

| quantity | tape | paper | which to cite |
|---|---|---|---|
| adapter fraction of parameters | "roughly 2 %" `[0:16:09]` | **2.6 %** (320 of 12,416) | **2.6 %** |
| adapter dataset size | "20,000 roughly" `[0:22:48]` | **≈25,000** rank-16 | **≈25,000** |

Neither is a scandal — a speaker rounding down mid-sentence — but a future reader citing "2 %"
or "20k" from this tape would be propagating a figure the primary does not support.

---

## §3 Verified quotes

Every span below was located in the caption track by token-normalised match (filler dropped,
stutters collapsed, apostrophes deleted), and the timestamp is the cue in which the span starts.
Quotes are verbatim **including disfluencies**, because the tape is auto-captioned and cleaning
it would make the spans unverifiable.

**[BEN] — framing**

> "the components of each layer have uh problem solving capabilities for their respective scale" — [said] `[0:03:07]`

> "genes don't really encode for for phenotypic traits, but actually um they encode proteins" — [said] `[0:05:49]`

> "cells and and also other other components within an organism are actually small agents with an agenda on their own" — [said] `[0:06:12]`

> "how how does a multi-scale component architecture actually allow uh these these morphospace transformations studied by Thompson" — [said] `[0:06:55]`

> "evolution acts as the encoder" — [said] `[0:09:34]`

> "they are far better off in interpreting that genome as a kind of prompt" — [said] `[0:10:32]`

> "biology is intrinsically recurrent. It's uh always kind of uh measuring and acting on on all different scales" — [said] `[0:11:03]`

> "this is basically where I think this this strong analogy to autoencoders ends" — [said] `[0:10:47]`

**[BEN] — the result**

> "the question we're asking is whether uh these morphospace transformations can actually be understood as latent variables in a generative genetic model" — [said] `[0:13:07]`

> "this is not scaling down the target but really modulating the rules in order that the target is grown differently" — [said] `[0:15:10]`

> "this actually implements what has been proposed by by Howard Paty uh also in the in the 70s" — [said] `[0:15:46]`  *(Pattee — see garble key)*

> "these uh weight deltas only capture roughly 2% of all the parameters" — [said] `[0:16:09]`  *(paper: 2.6 %)*

> "we we think that we have discovered um something like general switches or general handles" — [said] `[0:17:05]`

**[BEN] — the autoencoder comparison (talk-only, §1a)**

> "the model completely overfitted and it give you only kind of the the decoder learned everything by by by heart" — [said] `[0:19:31]`

> "all of them formed phenotypes that are that that look healthy I would say" — [said] `[0:21:04]`

**[BEN] — the claims that close the talk**

> "Thompson's grid transformations are this this latent control handles in cellular policies of these these type of systems" — [said] `[0:22:03]`

> "we picked a bunch of um emojis, 20,000 roughly" — [said] `[0:22:48]`  *(paper: ≈25,000)*

> "all of this is um is in silico at the moment and going to to real gene regulatory or physiological networks would be would be great" — [said] `[0:25:20]`

> "it's so robust even if it has one of the messiest genomes in the animal kingdom" — [said] `[0:28:57]`  *(about planaria, in answer to a question about where agency is encoded)*

**From the primary** (arXiv:2609.29755 v1 — gated against the fetched full text, not the tape):

> "does not encode morphology as a static blueprint but instantiates a generative model of the organism, whose distributed regulatory structure is decoded through development" — [primary-text]

> "Pattee argued that control hierarchies achieve effective phenotypic control through a selective loss of detail" — [primary-text]

> "only weakly aligned in weight space" — [primary-text]  *(of learned scale directions vs PCA directions, ≲10 % cosine)*

> "the extracted directions are not fully feature-specific" — [primary-text]

> "nor can the identified hyper-directions be assigned a clear biophysical meaning" — [primary-text]

> "cannot yet be assigned directly to particular genes, morphogens, physiological signals, or developmental events" — [primary-text]

> "did not suffice to make the non-regenerative scaffold significantly more regenerative" — [primary-text]  *(§A.5)*

> "Future work will thus be dedicated to implementing such an anatomical compiler" — [primary-text]

---

## §4 Falsifiers

- **F-KHG-1 (house-facing).** If coherent, feature-preserving morphospace re-scaling in a *real*
  GRN or bioelectric network is shown to require a large fraction of regulatory parameters — i.e.
  no low-rank handle exists — the house's "morphospace has cheap control coordinates" reading
  loses its best mechanistic support. Threshold: a biological prep where a ≤5 %-equivalent
  perturbation produces transferable, proportion-preserving form change.
- **F-KHG-2 (house-facing, and already partly triggered).** If no system of this class ever
  acquires a setpoint it was not given, the house must stop citing control-handle results as
  evidence for endogenous goals (R1). Test: ablation after training without a regeneration loss.
  **The source ran it and it failed** (§A.5: LoRA "did not suffice"). This is evidence *for* R1
  and *against* the house's most convenient reading of the Levin leg.
- **F-KHG-3 (source-facing).** If zero-shot transfer is scaffold-trivial — the shared scaffold
  already spans the scale range and the adapter only renormalises output — the "universal
  hyper-direction" claim collapses. Test: measure the baseline NCA's scaling range with adapters
  ablated.
- **F-KHG-4 (source-facing, partly observed).** If many disjoint low-rank deltas with low mutual
  cosine achieve the same transformation, "the handle" is a family, not a coordinate. The paper
  already reports ≲10 % cosine between two such families — so this is a **partial trigger**, not
  a prediction.
- **F-KHG-5 (house-facing).** If a data-scaling curve shows the autoencoder's inter-basin failure
  vanishes with more species, the house's constraint reading of that failure (R2) dies and the
  source's overfitting reading wins.

---

## Quote gate — receipt (excluded from the target population)

Instrument: `canon-drop-dedupe/scripts/quote_audit.py` (rung-1 caption pulled fresh at
verification time).

| arm | span | result |
|---|---|---|
| POS control (known present) | `biology is intrinsically recurrent` | **HIT** |
| NEG control (known absent) | `the moon is made of green cheese and the fish is a bicycle` | **MISS** (as required) |
| filed tape spans | 19 | **19/19 PRESENT, 0 SPLICED, 0 MISSING** |
| primary-text spans | 8 | 8/8 literal substring **HIT** against the fetched arXiv v1 text |
| metadata | 0 | — |

`youtube_transcript_api` was re-called at verification time and returned 889 cues / 31,185 chars,
identical to the pull used for the transcript — **the tape has not moved**, so this gate is valid
against the saved artifact and needs no drift re-check.

The 8 `[primary-text]` spans are deliberately marked with a tag the tape gate does not recognise,
so they are excluded from the spoken population by construction rather than by hand. Two
candidate paper quotes were discarded before filing because they did not survive literal
substring testing on the fetched HTML (one mixed the abstract page's wording with the HTML
version's; one was broken by LaTeX subscript duplication).

---

## §6 Verdict

**Strongest point.** The zero-shot transfer: a rank-1, 320-parameter modulation learned on one
emoji rescales a green lizard and a red fire extinguisher — same direction, no retraining,
internal features preserved. That is a clean **dissociation between mechanism and morphology**
and the best extant demonstration that a global shape transform can live in a compact, reusable
modification of a purely local rule. It is the mechanism the house has been asserting at the
level of principle, and it is now a figure with 16 rollouts per condition and an LPIPS metric.

**Weakest joint.** The word "handle" equivocates. On the tape it means *the* direction that
controls scale; in the paper it means *a family* of directions that achieve the same macroscopic
effect with ≤10 % mutual cosine similarity, on an abstract 2D grid, under a loss the experimenter
supplied, in a system that **failed** the one experiment (regeneration, §A.5) that would have
shown a setpoint being *found* rather than *given*. The inference the title invites — that
biological GRNs contain such handles — is explicitly disclaimed by the authors ("cannot yet be
assigned … to particular genes, morphogens, physiological signals"), and the house must not
launder that disclaimer into support for FEP, for constraints, or for the ledger.

**One line:** *form is cheaply steerable in a distributed regulatory substrate — this drop is
strong evidence for the house's geometry of morphospace and no evidence at all that the steerer
is intrinsic.*

---

**NOT citable for:** endogenous goal-directedness (R1, and §A.5 fails the test); free-energy or
FEP machinery (0 uses); constructor-theoretic constraints (positive constructors only, R2);
canonical/unique control coordinates (degeneracy, R3); any biological claim (explicitly *in
silico*); the autoencoder comparison (talk-only, not in the preprint); the "2 %" and "20,000"
figures (paper: 2.6 %, ≈25,000).

**Local only** — no GitHub push, no NotebookLM ingest, no rclone/Drive mirror, no TTS, no outbound
send. 1 transcript + 1 drop written, 1 index row appended, 0 pre-existing canon artifacts modified.

**CANON-ID:** CANON-2026-12-13-kH-pGld8rH4-HARTL-REGULATORY-HANDLES
