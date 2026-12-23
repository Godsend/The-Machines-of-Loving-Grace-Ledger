---
canon_id: CANON-2026-12-22-REIMANN-CLIQUES-CAVITIES
drop_date: 2026-12-22
title: 'Cliques of Neurons Bound into Cavities — a peer-reviewed structure/function bridge whose homology is real, whose headline is simulation-only, and whose instrument is the wrong one for our graph'
authors: 'Michael W. Reimann, Max Nolte, Martina Scolamiero, Katharine Turner, Rodrigo Perin, Giuseppe Chindemi, Paweł Dłotko, Ran Levi, Kathryn Hess, Henry Markram'
affiliation: 'Blue Brain Project (EPFL Geneva); Laboratory for Topology and Neuroscience (EPFL Lausanne); Laboratory of Neural Microcircuitry (EPFL Lausanne); DataShape INRIA Saclay; Institute of Mathematics, University of Aberdeen'
source_class: 'Peer-reviewed original research article. Frontiers in Computational Neuroscience 11:48, received 2017-03-11, accepted 2017-05-18, published 2017-06-12. Two named reviewers (Cees van Leeuwen, KU Leuven; Andreas Knoblauch, Hochschule Albstadt-Sigmaringen). 441 citations at pull. Open access CC-BY. This is the primary source, not a summary of it.'
doi: 10.3389/fncom.2017.00048
url: https://doi.org/10.3389/fncom.2017.00048
pdf_artifact: /data/SecondBrain/Canon/refs/papers_2026-12-23/reimann_2017_cliques_cavities_fncom.2017.00048.pdf
text_artifact: /home/godsend/.hermes/profiles/dion/cache/scratch/papers_20261223/reimann_2017_cliques_cavities_fncom.2017.00048.txt
clean_copy: /data/SecondBrain/Canon/refs/papers_2026-12-23/reimann_2017_cliques_cavities_fncom.2017.00048.md
text_extraction: '1,107 lines / 12,279 words (clean converted markdown). The extracted PDF text (12,359 words) is column-interleaved in places — e.g. “ingly, we found that the reconstructions consistently graphs (ER) of equal size” — so every quote below is gated against the clean .md, which preserves reading order. Where the two differ in wording I checked the .md against the PDF page images by eye for the four load-bearing spans (§8). Normalisation: case-fold, whitespace collapse, markdown emphasis markers removed, nothing else.'
epistemic_registers: 'DEM = demonstrated in the text (a number or definition printed in the artifact) · REP = reported by the authors from data not contained in the artifact · HYP = argued hypothesis or position · SPEC = speculation or forecast · A = analogy · POETIC = metaphor. Untagged prose is analysis. Friction labels are not registers: [CRITICAL DIVERGENCE], [DIVERGENCE], [CONVERGENT].'
verdict_vocabulary: 'SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED — judged against the text as written, not against plausibility. SUPPORTED means the artifact says what the claim says; it says nothing about whether the interpretation is right.'
quote_gate_target: 'The clean .md at clean_copy. §8 is the receipt and is excluded from the gate population. Paper quotes in the body use angle quotes (U+00AB/U+00BB) so the gate cannot pick up my own prose.'
status: 'Working drop. Local only — no GitHub push, no NotebookLM, no rclone, no audio, no outreach, no contact with any author. CANON_INDEX.md NOT edited by this lane: the parent appends the ready-made row in §10 atomically with two sibling rows.'
dedupe_verdict: 'NEW SOURCE, and a new instrument class in Canon. 0 hits in drops/, drops/.superseded/, YT_TRANSCRIPTS/ and CANON_INDEX.md for “Reimann”, “Blue Brain”, “Markram”, “fncom.2017.00048”, “flag complex”, “directed clique”, “cliques of neurons”. “Betti” returns 13 drop hits and 2 index hits — 12 of the 13 are the substring inside “betting”; the one real mention is a critique of the house manuscript for assuming Betti-number fluency, which also proposes the Option-B filtration this drop evaluates below (§5.1). “simplicial” = 1 drop, same file.'
---

> **Instrument warning, standing rule.** This drop reads one peer-reviewed paper, one clean text rendering, and a graph I built myself from the Canon drop directory. It can establish what the paper says, which of its claims rest on the Blue Brain reconstruction alone and which have a biological control, what its mathematics actually defines, and what a directed flag complex returns when you run it on our own citation graph. It cannot establish that the paper's structure→function thesis holds outside that one model, that our graph is a citation graph rather than a name-mention graph, or that a Betti number on our data would mean anything. No claim below is upgraded because the source shares our vocabulary — and here the vocabulary overlap is severe: "pieces and holes", "topological shapes", "structure and function" are all house words.

# Canon Drop — Reimann et al., *Cliques of Neurons Bound into Cavities* (2017)

**Date:** 2026-12-22 · **Filed by:** Dion
**Source:** Reimann, Nolte, Scolamiero, Turner, Perin, Chindemi, Dłotko, Levi, Hess, Markram. *Cliques of Neurons Bound into Cavities Provide a Missing Link between Structure and Function.* Front. Comput. Neurosci. 11:48. doi:10.3389/fncom.2017.00048. Received 2017-03-11, published 2017-06-12.

**What this is, in one paragraph.** A peer-reviewed methods-and-results paper that takes the Blue Brain Project's digital reconstruction of a rat somatosensory cortical microcircuit — 31,146 neurons and ~8 million directed synapses — treats it as a directed graph, and applies mod-2 algebraic topology to it. Directed cliques (all-to-all tournaments with one source and one sink) are counted in every dimension; the directed flag complex is built from them; Betti numbers and the Euler characteristic are computed. The reconstruction has far more high-dimensional cliques and cavities than three null models that remove biological constraints one at a time, and a 55-experiment multi-neuron patch-clamp series in real tissue found the same kind of structure at lower counts — which the authors read as the model being a conservative estimate. Simulating the circuit under nine thalamic stimulus patterns, they then build time-binned "transmission-response" sub-graphs of co-active synapses, and report that functional cavities assemble in a fixed order (β1 first, then β3) and disintegrate. The structural half is checked against tissue. The functional half is not: every trajectory in the paper comes out of the simulation.

**What it is not.** It is not an 11-dimensional anything. The string "11-dimensional" does not occur in the paper; "eleven" does not occur; the maximum structural dimension reported is 6 or 7, i.e. a directed simplex on 7 or 8 neurons, and the maximum consistently reported functional cavity is β3.

---

## §0. Prior Canon, dedupe, and what is actually new

Dedupe run before drafting and again before writing, by `grep -ril` over `drops/`, `drops/.superseded/`, `YT_TRANSCRIPTS/` and `grep -ic` over `CANON_INDEX.md`:

| string | drops | index | superseded | transcripts |
|---|---:|---:|---:|---:|
| `Reimann` | 0 | 0 | 0 | 0 |
| `Blue Brain` | 0 | 0 | 0 | 0 |
| `Markram` | 0 | 0 | 0 | 0 |
| `fncom.2017.00048` | 0 | 0 | 0 | 0 |
| `flag complex` | 0 | 0 | 0 | 0 |
| `directed clique` | 0 | 0 | 0 | 0 |
| `cliques of neurons` | 0 | 0 | 0 | 0 |
| `Betti` | 13 | 2 | 0 | 0 |

Eleven of the 13 prior `Betti` hits are false positives on the substring in "betting". Two are real. `drops/relational_ontology_hole_without_doughnut_2026-10-19.md` line 42 states "Topologically the hole is the **first Betti number** — the rank of a homology group", and line 117 flags the remark as "standard mathematics … **not verified against a text in this pass**" — this drop is that text, and it corrects the formulation in §6 R3. The second is `drops/manuscript_critique_open_joints_and_fixes_2026-11-21.md`, which (a) complains that the house manuscript simultaneously defines "the definition of a Betti number as the dimension of a homology group" and assumes fluency in Čech homology, and (b) proposes, as "Option B", a "dynamic chain complex" in which "a falsification act[s] as a boundary operator that severs a connection and deforms the barcode structure", testable by building "the filtration over real correction records" (lines 33–35, 41). **That is the same construct this drop evaluates, and it has never been run.** This paper is the closest thing Canon has to a method reference for Option B, which is why §5 is the load-bearing section rather than the summary.

### 0.1 New vs restated

| item | status |
|---|---|
| Directed flag complex / directed simplex as an instrument for a directed network | **NEW TO CANON.** No prior drop uses the construction. |
| The Blue Brain reconstruction as a data object (~31k neurons, ~8M synapses, 42 instantiations) | **NEW TO CANON.** |
| "Structure determines function" as a *measured* claim rather than a slogan | **NEW, AND THE MOST DANGEROUS FRAME.** The paper does not mean "the record causes the inference"; it means the wiring is a generative constraint on which activity patterns can exist. §6 R1. |
| Holes/cavities as a description of a graph | **RESTATED.** House "pieces and holes" language, Levin drops, the cosmology synthesis. The mathematical object is different and much narrower (§6 R3). |
| A ledger that records what happened | **ABSENT.** The paper's structure is fixed at reconstruction time and explicitly excludes plasticity. §6 R5. |

**The blunt answer.** New: the instrument, the dataset, and a clean worked example of what a structural null model can and cannot buy you. Restated in house vocabulary, not in house mathematics: holes, shapes, structure/function. Absent: anything about records, time, revision, or price.

---

## §1. What the paper actually does, in order

| § | what happens | register |
|---|---|---|
| 1 | Poses the problem: graph theory describes local or global properties but not both, and prior topological work on brains used undirected graphs with unknown wiring. Introduces the directed graph, the directed simplex, the cavity. | HYP |
| 2.1 | Defines directed simplices: cliques with a single source and a single sink, i.e. acyclic tournaments. A directed clique of *n* neurons is a simplex of dimension *n*−1. | DEM (definition) |
| 2.2.1 | Counts them in 42 reconstruction variants (six sets of seven). Finds dimensions up to 6 or 7 and as many as 80 million directed 3-simplices. | REP |
| 2.2.2 | Three null models: Erdős–Rényi with matched size and density; Peters' rule (morphology-only appositions); a shuffled graph preserving distance dependence and cell-type submatrices (552 of them, 75 μm bins). All sit far below, with the gap growing by dimension. | REP |
| 2.2.3 | **Biological control.** 55 multi-neuron patch-clamp experiments, 6–12 cells at a time, layer-5 thick-tufted pyramidal cells, 14–16-day-old rat S1. Finds simplices to dimension 3 and one 4-dimensional simplex. Mimics the protocol in silico; the simulation produces the same shape at *lower* frequency. | DEM + REP |
| 2.2.4 | **Second biological control.** *C. elegans* connectome (6,393 directed chemical synapses): again more high-dimensional simplices than a random circuit of the same size. | REP (figure in supplement, not in this artifact) |
| 2.2.5 | Splits by transmitter type and layer. Excitatory-only barely changes counts; inhibitory-only is orders of magnitude smaller; layers 5 and 6 dominate. | REP |
| 2.3 | Simulates activity under nine thalamic input patterns. Spike correlation of a connected pair rises with the number and dimension of maximal simplices the edge belongs to. Pairs adjacent to the sink correlate more than source–sink pairs → shared input dominates over indirect paths (*p* < 8·10⁻⁶). | DEM (within simulation) |
| 2.4 | Builds the directed flag complex, computes χ and Betti numbers. β5 ≠ 0 in all seven instances of all five biological reconstructions; ER/PR have no cavity above dimension 3, the shuffled GB model none above 4. Only β0 and β5 were computable at this scale. | REP |
| 2.5 | Time-binned transmission-response graphs (Δt₁ = 5 ms, Δt₂ = 10 ms). TR graphs contain more simplices than expected from edge count alone. β1 rises ~50 ms after onset, peaks, β3 rises while β1 falls, then everything disintegrates. Same sequence across nine stimuli and five biological variants; amplitudes and β1-centres differ. | DEM |
| 3 | Discussion: parameter-free framework, general across nervous systems, conservative estimate, caveats about plasticity and missing intracortical connections. Ends with a conjecture about features and associations. | HYP |

---

## §2. Claim inventory

Verdicts judge the claim as written against the text. "Paper" = this artifact. Where a number comes from data not shipped with the paper (the connectome matrices, the patch-clamp tables, the supplementary figures), the register is REP and the verdict is about whether the text says it, not about whether I re-measured it.

| # | claim as written | anchor | register | verdict |
|---|---|---|---|---|
| C01 | The microcircuit is «formed by ~8 million connections (edges) between ~31,000 neurons (vertices)» | s1, L79 | DEM | **SUPPORTED** — Figure 1B legend gives the exact count as 31,146. |
| C02 | «42 variants of the reconstructed microconnectome, grouped into six sets, each comprised of seven statistically varying instantiations» | s2.2.1, L111 | DEM | **SUPPORTED** — 6 × 7 = 42, and §4.3 confirms 35 + 7. |
| C03 | Reconstructions «contained directed simplices of dimensions up to 6 or 7, with as many as 80 million directed 3-simplices» | s2.2.1, L111 | REP | **SUPPORTED as text.** Note the arithmetic: dimension 7 is 8 neurons, and a 3-simplex is 4 neurons. Not re-measured — the connectome is not in the artifact. |
| C04 | In the nulls, «the number of directed simplices of dimensions larger than 1 was far smaller than in the Bio-M circuit», and the gap grows with dimension | s2.2.2, L115 | REP | **SUPPORTED as text.** The strong part is the monotone gap, not any single number; it is what a morphology-driven generative process should produce and a random one should not. |
| C05 | «a substantial number of directed simplices up to dimension 3, and even one 4-dimensional simplex, in just 55 multi-neuron recording experiments» | s2.2.3, L119 | DEM | **SUPPORTED** — this is a real biological measurement by the authors, not a citation. It is the paper's only tissue check on cliques. |
| C06 | The in-silico patch-clamp mimicry produced the same distribution shape «though in lower frequencies than in the actual tissue» | s2.2.3, L119 | REP | **SUPPORTED**, and it is the paper's most creditable sentence: the model under-produces structure, so the reconstruction is a floor. |
| C07 | *C. elegans* shows «many more high-dimensional simplices than expected from a random circuit with the same number of neurons» | s2.2.4, L123 | REP | **SUPPORTED as text, WEAK as evidence.** The control is a random circuit only, the figure is supplementary and absent from this artifact, and a worm connectome clustered by functional class will beat Erdős–Rényi for the same homophily reason our citation graph does. |
| C08 | «there are cavities of dimension 5 (cavities completely enclosed by 5-simplices/6-neuron directed cliques) in all seven instances of each of the reconstructions»; «the ER- and PR-control models have no cavities of dimension higher than 3, and the GB-model has no cavities of dimension higher than 4» | s2.4, L169 | REP | **SUPPORTED as text.** This is the paper's strongest structural discriminator, because GB is the near-miss null: it keeps cell types, distances and densities and still tops out one dimension lower. |
| C09 | «it was not possible to compute more than the zeroth and top nonzero Betti numbers, as lower dimensions were computationally too expensive» | s2.4, L167 | DEM | **SUPPORTED.** β0 and β5 only. Nobody has measured β1–β4 of the *structural* graph, in this paper or (as far as the text says) anywhere. |
| C10 | χ equals the alternating sum of simplex counts and of Betti numbers | s4.1.5.2, L310–318 | DEM | **SUPPORTED** — standard theorem, correctly stated, and the paper uses the simplex-count form because the Betti form was out of reach. |
| C11 | Spike correlation increases with the number and dimension of the maximal simplices a connection belongs to | s2.3, L151 | DEM | **SUPPORTED within the simulation.** This is a correlation between a structural property and a simulated activity statistic, not an experimental measurement. |
| C12 | Correlations are higher for the last two neurons of a simplex than for source–sink, so shared input dominates | s2.3, L155 | DEM | **SUPPORTED** — *p* < 8·10⁻⁶, all dimensions except 1D, and the authors use source–second as the low-shared-input control. This is the cleanest inference in the paper. |
| C13 | TR graphs contain significantly more simplices than expected from active-edge count alone | s2.5, L173 | DEM | **SUPPORTED** — with the correct null (random edge subsets of the same size), not merely ER. |
| C14 | The β1/β3 trajectory is stereotyped: 1-cavities first, 3-cavities at peak as 1-cavities subside, then rapid disintegration | s2.5, L175–183 | DEM | **SUPPORTED.** «The trajectories all followed a similar progression of cavity formation toward a peak level of functional organization followed by relatively rapid disintegration.» |
| C15 | The same evolution holds across stimuli **and** individuals | s2.5, L187 | DEM | **OVERSTATED.** Shape is preserved; magnitude and location are not — «we observed markedly different amplitudes» and different β1-centres across Bio1–5. "Stereotypical" is doing work the data does not: nine stimuli, six circuits, one model class. |
| C16 | Activity zones at the β1 peak and the β3 peak are complementary | s2.5, L185 | REP | **SUPPORTED as reported for one stimulus.** No statistic is given for the complementarity; it is read off Figure 6C. |
| C17 | «The brain processes stimuli by forming increasingly complex functional cliques and cavities» (abstract) | sAbstract, L67 | HYP | **OVERSTATED as an abstract claim.** The Discussion's own form is «We conjecture that a stimulus may be processed by binding neurons into cliques of increasingly higher dimension». A conjecture about one simulated cortical column becomes a statement about brains in the abstract. |
| C18 | The framework is «parameter-free, and unambiguous» | s3, L191 | HYP | **OVERSTATED.** Δt₁ = 5 ms and Δt₂ = 10 ms were chosen by optimising against spontaneous-activity data; PSTH bins are 25 ms with five alternative widths checked; the analysis is restricted to maximal simplices; homology is mod 2. Every one of those is a defensible choice, and every one is a parameter. "Parameter-free" here means "no fitted metric", not "no choices". |
| C19 | Structural cliques «guide the emergence of correlated activity» (causal) | sAbstract, L67 | HYP | **OVERSTATED.** The null models are analysed *structurally only* — §4.7 lists simulations on Bio-M and Bio1–5 central microcircuits and no simulation of ER/PR/GB. Without a structure-ablated dynamical control, "guide" is inferred from within-model correlation. |
| C20 | «the first indication of the existence of such a vast number of high-dimensional directed simplices in neocortical microcircuitry, or in any neural network» | s2.2.1, L111 | HYP | **UNVERIFIED.** A 2017 priority claim I cannot check against the prior literature from this artifact. Giusti et al. 2015 (cited) had already done clique topology on activity, undirected. |
| C21 | «The directed flag complex is a complete representation of the graph, including in particular the cycles neglected when examining directed simplices in isolation.» | s2.4, L159 | DEM | **SUPPORTED**, and it is the sentence that matters most for us: completeness is bought by admitting cycles as *unfilled* structure, which is exactly where a feedback loop goes. §6 R2. |
| C22 | A neuron belongs on average to thousands of simplices | s2.2.5, L135 | REP | **SUPPORTED as text** (Figure 3B, long-tailed). |
| C23 | The number of simplices a neuron belongs to «depends fundamentally on its number of incoming and outgoing connections (its *degree*)» | s2.2.5, L135 | DEM | **SUPPORTED**, and it is the paper's own admission of the confound that §5 finds dominating our graph. Figure 3E plots exactly this correlation. |
| C24 | Topological complexity «was found to depend on the morphological detail of neurons» | s3, L199 | REP | **SUPPORTED** — the GB ablation is the evidence: release pairwise arbor overlap and the high cavities vanish. |
| C25 | "The brain is 11-dimensional" (public reading of this paper) | — | — | **MISATTRIBUTED.** Zero occurrences of "11-dimensional" or "eleven" in the text. Maximum structural dimension 6 or 7 (8 neurons); maximum functional cavity β3; the one 4-simplex in tissue is 5 neurons. |
| C26 | Rewiring «leads to a higher degree of organization» and would increase clique counts | s3, L199 | HYP | **UNVERIFIED.** Stated as likely with two citations; no test, and the reconstruction explicitly excludes it. |
| C27 | The framework supplies the missing general link between structure and function | title, s3 | HYP | **OVERSTATED.** It supplies a link *for this model class at this age in this region*. One cortical column, one developmental stage, no plasticity, no intracortical neighbours beyond the block. |

**Verdict counts: 27 claims — SUPPORTED 19 · OVERSTATED 5 (C15, C17, C18, C19, C27) · MISATTRIBUTED 1 (C25) · UNVERIFIED 2 (C20, C26).**

---

## §3. Strongest point and weakest joint

### 3.1 Strongest point — the patch-clamp cross-check, because the model came out *below* the tissue

The paper's best move is not the 80 million 3-simplices and not β5. It is §2.2.3: 55 multi-neuron patch-clamp experiments in real rat S1 slices, done by the same group, found directed simplices up to dimension 3 and one 4-dimensional simplex; then the same protocol was mimicked in silico and produced «a similar shape of the distribution of 4-, 3-, and 2-simplices, though in lower frequencies than in the actual tissue».

That is a control that could have failed in the embarrassing direction and did not. Had the reconstruction over-produced cliques relative to tissue, the whole structural result would have been a model artifact. Instead the model is a floor. It is also the only place in the paper where a number is checked against something that is not the model.

The second strong point is the GB null. Erdős–Rényi is a straw man for any biological network; the interesting null is the one that keeps cell types, soma distances, densities and the 552 type-pair submatrices and randomises only *which* specific neuron connects to which within a distance bin. That null still tops out at β4 against the reconstruction's β5. This is the right shape of ablation — remove one constraint, keep the rest — and it is why C08 is the claim I would defend.

### 3.2 Weakest joint — "guide" is never tested dynamically, and degree is never matched

Two horns, same joint.

**(a) No structure-ablated simulation.** The paper's causal claim is that structure «guide the emergence of correlated activity». The structural nulls are never simulated. Every trajectory in §2.3–2.5 comes from one reconstruction family. So the comparison is: a graph with high-dimensional cliques produces correlated activity organised along those cliques. The missing arm is: the *same* simulation on the shuffled GB graph, or on ER with matched density, and show the β1→β3 trajectory disappears. Without it, the paper shows that a structured graph has structured activity — which is close to a tautology for a network whose every synapse is a parameter.

**(b) Degree is the confound and is not controlled.** Figure 3E reports that simplex membership tracks degree. Figure 4D then reports that correlation rises with the number of maximal simplices an edge belongs to. The obvious alternative explanation — high-degree neurons are hubs, hubs correlate with everything, and hub edges sit in many simplices — is not tested with a degree-matched pair control. The within-simplex positional analysis (C12) is a partial answer and a good one, but it does not rescue the between-edge result.

Both horns matter for us, because §5 finds exactly the same collapse on our own graph: topological centrality there is 96.4% rank-identical to degree.

---

## §4. Verification ledger

### 4.1 What is measured, what is reported, what I could not check

| check | result | how |
|---|---|---|
| Paper is the primary source, peer reviewed, with named reviewers | **YES** — received 2017-03-11, accepted 2017-05-18, published 2017-06-12; reviewers van Leeuwen and Knoblauch named on the article | .md L1064–1086 |
| Neuron and synapse counts | **31,146 / ~8M** | .md L79, L85 (Fig 1B legend), L336 (§4.3) — three independent places agree |
| Reconstruction variants | **42** = six sets × seven; 35 Bio1–5 + 7 Bio-M | L111, L336 |
| Maximum structural simplex dimension | **6 or 7** ("up to 6 or 7"); 80M 3-simplices | L111 |
| Maximum functional cavity dimension | **β3** consistently; β1 and β3 plotted | L175, L181 |
| Structural cavities | **β5 ≠ 0** in all seven instances of Bio1–5 | L169 |
| Betti numbers actually computed | **β0 and β5 only**; "above 0 or below 5 was computationally not viable"; β5 via the 5-coskeleton | L167, L332 |
| Null models | **3**: ER (matched n, m), Peters' rule (apposition-only), GB (552 type-pair submatrices, 75 μm distance bins, KL-tested *p* > 0.05) | L340–352 |
| Biological control on **structure** | **YES** — 55 in vitro multi-neuron patch-clamp experiments, 6–12 cells, layer-5 thick-tufted pyramidal, 14–16 d rat S1 | L119, L358 |
| Biological control on **function** (the β1→β3 trajectory) | **NO.** The trajectory is simulation output. The paper's only external check is consistency with literature timing: «consistent with experimentally recorded in vivo responses to sensory stimuli in terms of onset delay, response duration, and the presence of distinct phases» (L183) — a consistency argument against Luczak et al., not a measurement. | measured absence across §2.3–2.5 and §4.7 |
| Simulation of the null models | **NOT DESCRIBED.** §4.7 lists Bio-M and Bio1–5 central microcircuits only. | L370 |
| Code availability | `neurotop.gforge.inria.fr`, C++ Hasse-diagram generator; PHAT for boundary reduction | L326, L330 |
| Data availability | BBP microcircuit portal (`bbp.epfl.ch/nmc-portal`), connection matrices | L336 |
| Numbers I re-measured | **none** — the connectome, the patch-clamp tables and Figures S3/S8 are not in this artifact | — |

### 4.2 The one number that is quietly load-bearing

The paper's headline discriminator is β5. But the Betti computation was only possible at the top and bottom: «the calculation of Betti numbers above 0 or below 5 was computationally not viable» (L332), and «our Euler characteristic computations imply that at least one of β2 or β4 must be nonzero» (L332). So β5 ≠ 0 is measured; β1–β4 are *inferred from χ*, not computed. Any downstream citation of this paper for "cavities in every dimension" is citing an inference. I record this because it is the kind of detail a summary drops and a successor then builds on.

### 4.3 What I did not run

- No recomputation of simplex counts from the connectome. The matrices are on an external portal and I did not fetch them. C03, C04, C07, C08, C22 are therefore REP.
- No reading of the Supplementary Methods or Figures S1–S8. Several method details (the Δt optimisation, the Hasse algorithm, the *C. elegans* counts) live there and are taken on the main text's word.
- No PDF page-image verification of every span — four load-bearing spans were eyeballed against the rendered text, the rest are gated mechanically against the .md.

---

## §5. APPLIED SETUP EVALUATION — can any of this improve our stack?

**Verdict up front: REFERENCE-ONLY.** Keep the paper as the method reference and vocabulary primer it is; do not build a flag-complex pipeline on the SecondBrain or Canon graph. The one transferable idea is not topological and costs about a day.

### 5.1 What I measured, and with what

I built the directed graph the question is actually about — Canon drops citing each other — and ran the paper's construction on it. Edges are "file stem of drop B appears anywhere in the body of drop A", direction citer→cited, stems ≥ 10 characters to avoid noise. This is a **name-mention graph, not a curated citation edge set**: it catches prose mentions, index-like digests and roundup files. That weakness is itself part of the finding.

```
drops/*.md                     847 files
edges (A mentions B's stem)  1,404
nodes touched                  598   (249 drops, 29.4%, have no edge either way)
density                    0.00393   mean out-degree 2.35
SCCs with >1 node               14   largest 35 nodes
directed simplices   dim0 598 · dim1 1,404 · dim2 582 · dim3 155 · dim4 35 · dim5 4
boundary ranks          0 · 587 · 446 · 124 · 31 · 4
Betti (mod 2)          β0 11 · β1 371 · β2 12 · β3 0 · β4 0 · β5 0
Euler characteristic        −348
maximal undirected cliques ≥4   63   of which 31 contain a DIGEST/roundup/news aggregator
edges originating at aggregators 174 of 1,404
Spearman ρ(degree, maximal-simplex membership) = 0.964   (n = 598)
```

Run in-process on 2026-12-22 with a ~60-line Python enumerator (Bron–Kerbosch on the undirected shadow, all acyclic orderings per clique, dense GF(2) bitmask elimination for boundary ranks). 6.5 s wall. No `flagser`, `dsflag`, `gudhi`, `networkx`, `igraph` or `scipy` is installed on this host — checked, all six absent — so any production version means installing a C++ binary or maintaining the enumerator.

Also measured, because the brief assumes these tools cover the ground:

| assumption | measurement |
|---|---|
| "we already have `brain_dead_ends` for isolated nodes" | **No.** `mcp__o2b__brain_dead_ends` is a negative-knowledge registry (record an approach that failed and why; list it). It is not a graph-orphan finder. The 249 isolated drops above were found by degree counting, one line. |
| "o2b tools see the Canon graph" | **No.** `brain_knowledge_gaps` returns `"vault_path": "/data/Obsidian Vault"`. That tree has **1,744** `.md` files; `/data/SecondBrain` has **16,384** and holds `Canon/drops`. The o2b graph tools and the Canon graph are different graphs. |
| "the gap/cluster tools are producing signal" | **Empty.** `brain_knowledge_gaps` → `distinct_queries: 0, total_records: 0` (recall telemetry never enabled). `brain_clusters list` → `{"clusters": []}` (never run on this vault). `brain_bridges` is embedding-similarity link proposal, which answers a different question (semantic nearness), not topology. |
| "we have 10,000 markdown files" | **16,384** `.md` under `/data/SecondBrain`; **8,897** `[[wikilink]]` occurrences in the whole tree. The link graph is sparser than the file count suggests. |

### 5.2 What the numbers say

**(1) The construct collapses into degree.** ρ = 0.964 between a node's degree and how many maximal simplices it belongs to. Ranking notes by "topological centrality" and ranking them by degree give nearly the same list. This is not an accident of our data — the paper reports the same dependence (C23, Figure 3E) — which means the expensive construct is buying, on our graph, what `sort -k degree` already buys. Under constraint 8, removing the homology layer changes no decision.

**(2) The high-dimensional structure we do have is mostly an aggregator artifact.** 31 of the 63 maximal cliques of size ≥4 contain a DIGEST/roundup/news file, and 174 of 1,404 edges originate at aggregators. A roundup that mentions fifteen sources creates pairwise edges among... nothing, actually — it creates fifteen edges *out of the roundup*, and when several roundups mention the same five items, those five items look like a 5-clique. That is not "information flowing through a group of nodes with one source and one sink"; it is five files being newsworthy in the same week. The paper's cliques are anatomical. Ours are editorial.

**(3) The homology is degenerate exactly where the interesting question lives.** β3 = β4 = β5 = 0. The only non-trivial numbers are β0 = 11 (eleven disconnected components — i.e. the graph is fragmented, not holey) and β1 = 371 (cycles not filled by triangles). So a full flag-complex pipeline on Canon returns two interpretable integers, one of which counts fragmentation.

**(4) β1 is the one real signal and it is the wrong instrument for the stated job.** 371 independent 1-cycles is a genuine measurement of circular citation. But a Betti number is a *count*, not a locator: it tells you 371 loops exist somewhere in 598 nodes and names none of them. The house question — "which agent loop closed and ratcheted?" — needs the loop. SCC detection gave 14 components with their member lists in 15 lines; the largest is 35 drops. That is the same phenomenon, localized, at zero dependency cost.

**(5) The definition excludes the target.** This is the sharpest point and it is mathematical, not empirical. A directed simplex is an **acyclic** tournament — «Directed cliques are exactly the acyclic cliques» (L105). A citation cycle A→B→C→A is therefore *not* a directed simplex in any dimension; it is precisely the object the construction decomposes away: «A clique that contains cycles always decomposes into directed cliques with the same number of neurons or fewer» (L105). If the goal is "detect closed circular feedback cavities", the flag complex is the one instrument in this paper that cannot represent them as simplices. They survive only as unfilled cycles in β1 — as a number, without identity.

### 5.3 Where the transfer breaks, named

| the paper's condition | our condition | consequence |
|---|---|---|
| ~8M edges over 31k nodes, density ~0.8%, generated by morphology | 1,404 edges over 598 nodes, density 0.39%, generated by editorial attention | One order of magnitude sparser per node; cliques are accidents of shared coverage, not of arbor overlap. |
| Nulls are *ablations of the generative rule* (morphology, distance, type) | No generative rule to ablate; the only available null is "shuffle citations", which destroys topic and year together | The paper's discriminating test has no analogue here. A topic-stratified null would preserve almost everything that makes our cliques, and then the test asks a question nobody asked. |
| Activity is a physical process on fixed wiring, measured in 5 ms bins | Retrieval is an event stream with no fixed latency; "co-active" would mean "cited in the same session", bin width arbitrary | The TR-graph construction needs a Δt₁ that has no physical justification for us. Any result would be a function of a bin width we chose. |
| Structure is fixed at reconstruction; plasticity excluded | Our graph is rewritten every time a drop is filed | The paper's static/dynamic split is exactly inverted: their structure is frozen and their function moves; ours moves in both. |
| Ground truth available (patch-clamp, *C. elegans*) | No ground truth for "did this citation mean what it says" | The structural claim cannot be validated the way C05 validates it. |

### 5.4 What does transfer, and what it costs

One thing, and it is a study design rather than a theorem: **two graphs on the same node set, one structural and one functional, and the question of whether the functional one concentrates in the structural one.** For us: the structural graph is wikilinks/citations; the functional graph is *co-retrieval in a session* — which links were actually traversed together while answering one query. The measurable quantity is the co-retrieval rate of linked vs unlinked pairs, and the interesting statistic is whether linked pairs that sit inside transitive triples are used together more than linked pairs that do not.

That is one day of work if session logs exist, needs no topology library, and answers a question we currently cannot answer at all: **is the graph we built the graph we use?** It is also the honest version of the paper's Figure 4D — the finding that a connection belonging to no higher simplex has below-average correlation, which the authors read as «fragility and lack of integration» (L151). Translated: an edge nobody ever uses together is a dead edge. That is a house-relevant metric and it is a `GROUP BY`, not a chain complex.

Cost of the alternative, for the record: installing `flagser`, building a curated edge set (which we do not have — the name-mention graph is a proxy), choosing a direction convention, and computing numbers that §5.2(3) predicts will be β≥3 = 0. I would not fund it.

### 5.5 The Option-B proposal, assessed

The prior Canon critique proposed making falsification a boundary operator over a filtration of correction records. This paper is the best available reference for what that would mean mathematically, and it also shows the ceiling: the authors of the method, with a supercomputer and a purpose-built C++ Hasse generator, could compute **two** Betti numbers of a 31k-node graph. A filtration over correction records would need Betti numbers at every step of the filtration, in every dimension, on a graph roughly fifty times smaller (598 nodes against 31,146) and with a hundredfold lower mean out-degree (2.35 against ~250) — where the higher homology is empty before you start (§5.2(3)). The proposal is not wrong; it is aimed at a scale where the instrument has nothing to measure. If it is ever built, the defensible first target is β0 and β1 of a curated, hand-checked edge set, with a time-shuffled null — and that is a persistence calculation, not a flag-complex one.

**SETUP VERDICT: REFERENCE-ONLY.** Cite it for the definitions, for the GB-null design, and for the in-vitro-beats-in-silico result. Do not cite it as support for running topology on Canon, do not cite it for "the brain is 11-dimensional", and do not let it into the Option-B filtration without the scale check above. The pilot I would actually run is §5.4's co-retrieval measurement, and it is not this paper's mathematics.

---

## §6. Falsifiers

**F-RC-1 (the instrument's null, house-facing).** Build a topic-stratified null: shuffle citations within year-and-topic blocks, preserving each node's degree. If β2 in the null stays ≥ 6 while the observed is 12, then the 12 cavities carry information beyond homophily and my "aggregator artifact" reading is wrong; a pilot reopens. My claim predicts the null keeps most of β2.

**F-RC-2 (localization, house-facing).** Extract representative cycles for β1 and check whether any names a real agent loop that SCC detection missed. If Betti-based localization finds loops SCC does not, the "counts not locators" argument in §5.2(4) fails and the homology layer earns a place. My claim predicts SCC ⊇ homology cycles on this graph.

**F-RC-3 (does structure guide retrieval at all).** Take 200 real queries, run them against the live index and against a degree-matched randomized index (same notes, same degree sequence, edges rewired). If answer quality does not drop, then the paper's structure→function thesis has no analogue in retrieval — the wiring is not doing the work — and the whole transfer, including §5.4, is decorative.

**F-RC-4 (paper-facing, the weakest joint).** Simulate activity on the GB or ER control and recompute the β1→β3 trajectory. If the stereotyped trajectory survives in a graph with no β5 cavities, then C19's causal reading collapses and the trajectory is a property of the stimulus and the integrate-and-fire dynamics, not of the topology.

**F-RC-5 (paper-facing, the degree confound).** Degree-matched pair control: compare spike correlation for pairs inside high-dimensional simplices against pairs with matched joint degree and no simplex membership. If the gap vanishes, C11 is degree in disguise — which is what our ρ = 0.964 predicts.

---

## §7. Friction table — where the vocabulary overlaps and the commitments do not

The hazard is high. "Pieces and holes", "topological shapes", "structure and function", "connectionism" are all house words, and this paper uses the first three in a mathematical sense that is much narrower than ours.

| # | source says | house holds | verdict |
|---|---|---|---|
| **R1** | «The synaptic network contains an abundance of cliques of neurons bound into cavities that guide the emergence of correlated activity» (L67). Structure is a generative constraint: remove arbor detail and the cavities vanish (C24). | **"Connectionism makes the ledger, not the inference."** The wiring is the record of what was committed; inference is the thing that runs on top and is not the record. | **[CRITICAL DIVERGENCE]** — and it cuts at the house. Here the fixed wiring *is* the generator of the inference: the same neurons, wired differently, produce different functional cliques. But the mapping still fails, in the house's favour, at the word "ledger": this structure is not a record of past events, it is a constraint on possible ones. Nothing in it says what happened, when, or who attested it. The paper's structure is our **invariant**, not our **ledger** — and the house has been sloppy about which one "connectionism" names. If "connectionism makes the ledger" means the wiring records history, this paper is a counterexample: the wiring here records nothing, it *affords*. |
| **R2** | «Directed cliques are exactly the acyclic cliques» (L105); «A clique that contains cycles always decomposes into directed cliques with the same number of neurons or fewer» (L105); the flag complex is complete because it keeps «the cycles neglected when examining directed simplices in isolation» (L159). | The brief's target: "closed circular feedback cavities" — detect loops where A cites B cites A, or agents ratchet each other. | **[CRITICAL DIVERGENCE]** — the object is excluded by the definition. A feedback loop is not a directed simplex in any dimension; it is an oriented cycle, which the construction decomposes into acyclic pieces. Loops appear only as unfilled 1-cycles, i.e. as a contribution to β1, with no identity attached. **Using directed cliques to find circular feedback is using a filter that deletes the signal.** SCC detection is the correct instrument and we already have it in 15 lines. |
| **R3** | «A 0-simplex is realized by a single point, a 1-simplex by a line segment, a 2-simplex by a (filled in) triangle» (L246); "dimensions up to 6 or 7" (L111); "directed simplices of dimension n-1" for n neurons (L105). | House "pieces and holes / topological shapes" language; the prior drop `relational_ontology_hole_without_doughnut_2026-10-19.md` line 42 ("the hole is the **first Betti number**") and the popular "11-dimensional brain". | **[CRITICAL DIVERGENCE]** — a k-dimensional simplex is k+1 neurons in an acyclic all-to-all tournament. Dimension 7 is eight neurons. The "dimension" is combinatorial, not spatial: nothing is embedded in an 11-dimensional space, and the paper never says 11. The house should adopt the deflation explicitly, because "topological shape" in our vocabulary will otherwise import the pop reading and the credibility that comes with it. Where the analogy breaks: a hole in a graph is a *counting* fact about missing fillings, not a shape you can point at — and β1 is not "the hole", it is the *rank of H1*, i.e. the number of independent 1-cycles left unfilled by triangles. The prior drop's sentence is right in spirit and wrong as a definition: it also cannot say which hole, which is why §5.2(4) rejects β1 as a locator. |
| **R4** | «functional relationships among increasingly higher-dimensional cliques form and then disintegrate» (L89); «peak level of functional organization followed by relatively rapid disintegration» (L183). | The ledger's whole purpose is that the record survives the event: the cavity is the thing that must be written down, or the next cycle re-learns it. | **[CRITICAL DIVERGENCE]** — transience is the mechanism here. The computation *is* the assembly and collapse; nothing persists, and nothing is supposed to. The house would read the disintegration as the failure mode. In this paper it is the successful case. The two accounts are not reconcilable by adding a log to the model: a log would be a fifth thing the model does not have, and the paper is explicit that plasticity is excluded (R5). |
| **R5** | «they do not take into account rewiring driven by plasticity during development and learning» (L199); «Rewiring is readily triggered by stimuli as well as spontaneous activity (Le Be and Markram, 2006), which leads to a higher degree of organization» (L199). | The ledger is rewiring: commits change what the system can do next, and the change is the point. | **[DIVERGENCE — the source's limit is our subject]** — the paper's own stated omission is the house's central object. A reconstruction with plasticity would be a different paper and would make the static/dynamic split unstable. Worth citing precisely because the authors name the gap: the missing link they supply is between *frozen* structure and function, and our problem is between *rewritten* structure and function. |
| **R6** | The trajectory is "stereotypical" across stimuli and individuals, but «we observed markedly different amplitudes» (L187), and the β1-centres differ across Bio1–5. | House standard: a universality claim must survive the variation it admits, or be stated as a shape claim. | **[DIVERGENCE]** — "stereotypical" is true of the sequence and false of the magnitude and location. A successor citing this should say "the sequence is preserved, the amplitude is individual", which is a weaker and more interesting claim. |
| **R7** | The framework is «parameter-free, and unambiguous» (L191), with Δt₁ = 5 ms, Δt₂ = 10 ms, 25 ms PSTH bins, maximal-simplex restriction, mod-2 coefficients. | House rule: every parameter is a commitment and gets logged, because the choice is where the result comes from. | **[DIVERGENCE]** — "parameter-free" means "no fitted metric", which is a real virtue; it does not mean "no choices". The bin width is tuned on spontaneous activity and the trajectory's amplitude depends on it. For us this is the practical warning in §5.3: a TR-style construction on retrieval events would be a function of a bin width with no physical justification. |
| **R8** | The in-silico patch-clamp mimicry produced the same shape «though in lower frequencies than in the actual tissue» (L119). | House rule: a model that comes out below the measurement is a floor, and floors are usable; a model that comes out above is a suspect. | **[CONVERGENT]** — same epistemic move, independently arrived at. This is the one row where the source's practice and ours agree without translation, and it is the reason the structural half of this paper is citable. |

**8 rows: 4 `[CRITICAL DIVERGENCE]` · 3 `[DIVERGENCE]` · 1 `[CONVERGENT]`.**

---

## §8. Quote gate — receipt

**Target:** `/data/SecondBrain/Canon/refs/papers_2026-12-23/reimann_2017_cliques_cavities_fncom.2017.00048.md`, 1,107 lines / 12,279 words. **Population:** every «…» span in §0–§7 of this drop — **41 occurrences, 35 distinct**. This receipt is excluded and contains no «» spans. **Normalisation:** case-fold; whitespace collapse; markdown emphasis markers `_`/`*` removed (the .md renders them as italics, the PDF text is unmarked); nothing else. No ellipsis splicing: every span is one contiguous run, and the seven splices in my first draft were corrected in the body rather than annotated around (§8.2).

**Result: 35 distinct spans (41 occurrences), 35 present, 0 missing, 0 spliced.**

| id | anchor | span (verbatim; full string in body) |
|---|---|---|
| Q01 | L79 | formed by ~8 million connections (edges) between ~31,000 neurons (vertices) |
| Q02 | L111 | 42 variants of the reconstructed microconnectome, grouped into six sets, each comprised of seven statistically varying instantiations |
| Q03 | L111 | contained directed simplices of dimensions up to 6 or 7, with as many as 80 million directed 3-simplices |
| Q04 | L115 | the number of directed simplices of dimensions larger than 1 was far smaller than in the Bio-M circuit |
| Q05 | L119 | a substantial number of directed simplices up to dimension 3, and even one 4-dimensional simplex, in just 55 multi-neuron recording experiments |
| Q06 | L119 | though in lower frequencies than in the actual tissue |
| Q07 | L123 | many more high-dimensional simplices than expected from a random circuit with the same number of neurons |
| Q08 | L169 | there are cavities of dimension 5 (cavities completely enclosed by 5-simplices/6-neuron directed cliques) in all seven instances of each of the reconstructions |
| Q09 | L169 | the ER- and PR-control models have no cavities of dimension higher than 3, and the GB-model has no cavities of dimension higher than 4 |
| Q10 | L167 | it was not possible to compute more than the zeroth and top nonzero Betti numbers, as lower dimensions were computationally too expensive |
| Q11 | L183 | The trajectories all followed a similar progression of cavity formation toward a peak level of functional organization followed by relatively rapid disintegration. |
| Q12 | L187 | we observed markedly different amplitudes |
| Q13 | L67 | The brain processes stimuli by forming increasingly complex functional cliques and cavities |
| Q14 | L203 | We conjecture that a stimulus may be processed by binding neurons into cliques of increasingly higher dimension |
| Q15 | L191 | parameter-free, and unambiguous |
| Q16 | L67 | guide the emergence of correlated activity |
| Q17 | L111 | the first indication of the existence of such a vast number of high-dimensional directed simplices in neocortical microcircuitry, or in any neural network |
| Q18 | L159 | The directed flag complex is a complete representation of the graph, including in particular the cycles neglected when examining directed simplices in isolation. |
| Q19 | L135 | depends fundamentally on its number of incoming and outgoing connections (its *degree*) |
| Q20 | L199 | was found to depend on the morphological detail of neurons |
| Q21 | L199 | leads to a higher degree of organization |
| Q22 | L119 | a similar shape of the distribution of 4-, 3-, and 2-simplices, though in lower frequencies than in the actual tissue |
| Q23 | L183 | consistent with experimentally recorded in vivo responses to sensory stimuli in terms of onset delay, response duration, and the presence of distinct phases |
| Q24 | L332 | the calculation of Betti numbers above 0 or below 5 was computationally not viable |
| Q25 | L332 | our Euler characteristic computations imply that at least one of β2 or β4 must be nonzero |
| Q26 | L105 | Directed cliques are exactly the acyclic cliques |
| Q27 | L105 | A clique that contains cycles always decomposes into directed cliques with the same number of neurons or fewer |
| Q28 | L151 | fragility and lack of integration |
| Q29 | L67 | The synaptic network contains an abundance of cliques of neurons bound into cavities that guide the emergence of correlated activity |
| Q30 | L159 | the cycles neglected when examining directed simplices in isolation |
| Q31 | L246 | A 0-simplex is realized by a single point, a 1-simplex by a line segment, a 2-simplex by a (filled in) triangle |
| Q32 | L89 | functional relationships among increasingly higher-dimensional cliques form and then disintegrate |
| Q33 | L183 | peak level of functional organization followed by relatively rapid disintegration |
| Q34 | L199 | they do not take into account rewiring driven by plasticity during development and learning |
| Q35 | L199 | Rewiring is readily triggered by stimuli as well as spontaneous activity (Le Be and Markram, 2006), which leads to a higher degree of organization |

**Positive control (must hit):** «Experiments were carried out according to the Swiss national and institutional guidelines.» — **HIT**, L358. Deliberately not a scientific claim and absent from the body, so the control cannot be satisfied by a span the gate population already contains.

**Negative control 1 (must miss):** «the reconstruction contains directed simplices up to dimension 11» — **MISS**. The paper says 6 or 7; "11-dimensional" occurs zero times in the artifact.

**Negative control 2 (must miss):** «the C. elegans connectome contained fewer high-dimensional simplices than a random circuit of the same size» — **MISS**. The paper says the opposite (Q07).

**Negative control 3 (must miss):** «a clique that contains cycles is a directed simplex» — **MISS**. Q13/Q14 in §2.1 say the reverse, and this is the inversion that §5.2(5) and §6 R2 depend on.

**Four spans eyeballed against the rendered PDF page images as well as the .md** (the dimension limit, the acyclicity definition, the null-model ceiling, and the trajectory) because they carry the load. All four match.

### 8.1 How the gate was run

`re.findall(r"«([^»]+)»", body)` over the drop truncated at this heading; each span normalised and searched in the normalised .md; the line anchor above is the first line of the .md containing the span's opening 40 characters. A span absent from the normalised .md counts as a miss; a span present but not contiguous counts as a splice and would also miss, which is why the seven drafts that used "…" were rewritten rather than accepted.

### 8.2 Self-defects caught before filing

Seven splices in the first draft: four used "…" inside the quote (Betti-5 cavities, the in-silico shape, the in-vivo consistency sentence, the rewiring sentence), two inserted bracketed grammar («guide[s]», and a truncated "that β_k" clause), and one dropped a comma («parameter-free and unambiguous» against the text's «parameter-free, and unambiguous»). All seven were replaced with contiguous runs in the body; none was annotated around, so the body text is the evidence. The first draft's positive control was also a span already quoted in §2, which made the control circular; replaced with the ethics sentence, which is in the paper and nowhere in this drop.

### 8.3 Primary quotes checked outside the .md

None. Every quote in this drop is from the one paper. The graph numbers in §5 are not quotes: they are my own measurements, reproducible from the recipe in §5.1, and they were printed by the script that computed them rather than transcribed.

---

## §9. What this source does not establish

- **That the brain forms functional cavities, or processes stimuli by binding cliques.** Every β1→β3 trajectory in the paper is simulation output. The only external check on the functional claim is a consistency argument against Luczak et al. on onset delay and response duration. The structural claim has a tissue control; the functional claim does not.
- **That structure "guides" function in any sense that survives an ablation.** No null model is simulated. The causal language rests on within-model correlation.
- **That high-dimensional simplices organise activity independently of degree.** Degree is admitted to drive simplex membership (C23), and no degree-matched pair control is reported. Our own graph gives ρ = 0.964 between the two, which is why F-RC-5 is the falsifier I would run first.
- **That clique topology is general across nervous systems.** The *C. elegans* arm is one random-circuit control, in a supplementary figure not present in this artifact, with no topic- or class-stratified null.
- **That β1–β4 of the structural graph are known.** They were not computed; the paper infers at least one of β2/β4 is nonzero from χ.
- **That "11-dimensional" anything.** Zero occurrences; max dimension 7.
- **That this instrument is usable on our vault.** §5: β≥3 = 0, degree explains 96% of membership rank, and the one non-trivial count (β1) does not localize.
- **That the Blue Brain reconstruction is biologically correct in detail.** It is validated against a battery of anatomical and physiological data (Markram et al. 2015, not read here) and against 55 patch-clamp experiments for this specific property. That is not the same as being right.

---

## §10. Filing receipt

- Drop: `/data/SecondBrain/Canon/drops/reimann_2017_blue_brain_cliques_cavities_fncom_2026-12-22.md`
- PDF: `/data/SecondBrain/Canon/refs/papers_2026-12-23/reimann_2017_cliques_cavities_fncom.2017.00048.pdf` (16 pp, 3.6 MB, sha256 prefix `5e3bf2b9fba0`)
- Clean text: `…/reimann_2017_cliques_cavities_fncom.2017.00048.md` (1,107 lines, 12,279 words)
- Extracted PDF text: `…/papers_20261223/reimann_2017_cliques_cavities_fncom.2017.00048.txt` (12,359 words; column-interleaved, used only for cross-checks)
- Graph measurement: in-process Python, 2026-12-22, 6.5 s, over `Canon/drops/*.md` (847 files). No file written outside this drop and the scratch directory.
- `canon_drop_lint.py`: **CLEAN** (exit 0), run after the final body edit.
- `CANON_INDEX.md`: **not edited by this lane.** The parent appends the single ready-to-append row below, atomically with two sibling rows, as instructed.
- No push, no NotebookLM, no rclone, no TTS, no outbound send, no contact with any author.

**Ready-to-append index row (exactly one line, plain text — do not wrap in a code fence, it already contains backticks):**

- [2026-12-22] **[Cliques of Neurons Bound into Cavities — Reimann et al., Front. Comput. Neurosci. 11:48, peer reviewed, published 2017-06-12, 441 citations; the Blue Brain rat S1 microcircuit (31,146 neurons, ~8M directed synapses) analysed as a directed flag complex](drops/reimann_2017_blue_brain_cliques_cavities_fncom_2026-12-22.md)** — `[DEM]` `[REP]` `[HYP]` `[A]` · **27 claims: SUPPORTED 19 / OVERSTATED 5 / MISATTRIBUTED 1 / UNVERIFIED 2** · **8 friction rows: 4 `[CRITICAL DIVERGENCE]` / 3 `[DIVERGENCE]` / 1 `[CONVERGENT]`** | **THE PAPER:** directed cliques = acyclic all-to-all tournaments with one source and one sink; a clique of n neurons is a simplex of dimension n−1; the directed flag complex is built from all of them and Betti numbers count the cavities they enclose. 42 reconstruction variants; dimensions **up to 6 or 7** (8 neurons), 80M directed 3-simplices; β5 ≠ 0 in all seven instances of all five biological reconstructions, while ER/PR nulls top out at β3 and the distance-and-type-preserving shuffled null at β4. **BIOLOGICAL CONTROLS THAT EXIST: 55 multi-neuron patch-clamp experiments** (6–12 cells, layer-5 thick-tufted, 14–16 d rat S1) found simplices to dimension 3 and one 4-simplex, and the in-silico mimicry came out **lower** — the reconstruction is a floor. **BIOLOGICAL CONTROLS THAT DO NOT EXIST: any on the functional claim** — every β1→β3 trajectory is simulation output, checked only against literature timing; and no null model is ever simulated, so "structure guides function" has no ablation behind it. **★ STRONGEST:** the patch-clamp cross-check plus the GB near-miss null. **★ WEAKEST JOINT:** "guide" is untested dynamically and degree is never matched — the paper's own Fig 3E admits simplex membership tracks degree. **★ "11-DIMENSIONAL" IS NOT IN THE PAPER** (`11-dimensional` = 0 occurrences; max structural dimension 7). **★ APPLIED VERDICT — REFERENCE-ONLY:** running the exact construction on the Canon citation graph (847 drops, 1,404 name-mention edges, 598 nodes, density 0.0039) yields 582/155/35/4 simplices in dims 2–5 and **β = 11/371/12/0/0/0**, i.e. higher homology empty; **ρ(degree, simplex membership) = 0.964**; 31 of 63 cliques ≥4 contain an aggregator digest; and because **directed simplices are acyclic by definition, a citation cycle is not a simplex at all** — the instrument deletes the exact object ("closed circular feedback") it would be aimed at. SCC detection (14 components, largest 35) localizes the same phenomenon in 15 lines. o2b's graph tools point at `/data/Obsidian Vault` (1,744 .md), **not** `/data/SecondBrain` (16,384 .md), and `brain_knowledge_gaps` returns 0 records / `brain_clusters` is empty; `brain_dead_ends` is a failed-approach registry, not an orphan finder. **QUOTE GATE: 35 distinct spans (41 occurrences), 35/35 present, 0 missing, 0 spliced**, positive control HIT (L358), three source-specific negative controls MISS; four load-bearing spans also eyeballed against the PDF. `canon_drop_lint.py` **CLEAN, exit 0**. **NOT ESTABLISHED:** that brains process stimuli by binding cliques/cavities; that structure guides function absent an ablation; that topology organises activity independently of degree; generality across nervous systems; β1–β4 of the structural graph (never computed); any 11-dimensional reading; any use of this instrument on our vault. **Local only** — no push, no NotebookLM, no rclone, no TTS, no outreach. **CANON-ID:** CANON-2026-12-22-REIMANN-CLIQUES-CAVITIES
