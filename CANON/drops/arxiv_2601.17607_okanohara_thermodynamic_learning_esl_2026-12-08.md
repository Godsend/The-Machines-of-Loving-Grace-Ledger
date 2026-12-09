# arXiv:2601.17607 — *A Thermodynamic Theory of Learning I: Irreversible Ensemble Transport and Epistemic Costs* (Daisuke Okanohara, Preferred Networks)

**Filed:** 2026-12-08 · **Source:** arXiv:2601.17607v2 (v1 2026-01-24, v2 2026-01-27), 9 pp + appendix, cs.LG, single author, affiliation Preferred Networks, Inc.
**Register:** `[EST]` = author's established claim with a derivation in the paper · `[HYP]` = author's conjecture or interpretation · `[A]` = our assessment · `[C]` = house construct mapped, not validated.
**Read state — honest:** abstract, §1, §2 (related work), §3 opening, §4 (ESL), §5.2–5.3, table of contents. **NOT read:** the derivations in §3.3–3.7 (Fokker–Planck, free-energy decomposition, Gaussian approximation, transport geometry) and Appendix A. No theorem was re-derived or checked. This is a *paper-skim drop*, not a full read.
**Not peer reviewed.** No experiment, no dataset, no benchmark. No code.

---

## 1 · What the paper claims

Learning is modelled as **transport of a probability distribution over model configurations** (the "ensemble"), not as a point update of weights. Within that frame:

1. **Epistemic free energy** balances objective improvement against ensemble diversity (negative entropy of the ensemble).
2. Along a learning trajectory, reductions decompose into a **reversible** part (the objective landscape moved) and an **irreversible** part (entropy production), and the irreversible part *cannot be optimised away*.
3. **Epistemic Speed Limit (ESL):** a finite-time inequality lower-bounding the entropy production required to transport probability mass between two distributions over a given time interval. Quoted verbatim (§4):

> *"Crucially, this bound is geometric in nature: it depends only on the statistical distance between the initial and final distributions and the duration of the learning process, and holds independently of the specific learning algorithm or form of external driving, including optimally controlled dynamics."*

4. **The commitment reading (§5.3), which is the line worth carrying:**

> *"Once learning has progressed to a terminal ensemble, the distribution over model configurations is typically highly concentrated, corresponding to a low-entropy state. This concentration reflects an irreversible epistemic commitment: probability mass has been transported away from large regions of configuration space, and those regions become effectively inaccessible under finite-time constraints. Importantly, what is lost through learning is not information in the information-theoretic sense, but reachability."*

## 2 · Why it is relevant to us

It is the **cost-side companion to epiplexity**, and says so itself (§2, verbatim):

> *"This notion builds on a long tradition of research on minimum description length (MDL) … The present work should be viewed as complementary to epiplexity, addressing not availability but realization."*

That distinction — **availability vs realization** — is the one the house keeps failing to keep separate. Epiplexity (Finzi et al. 2026) measures the structure a bounded observer *can* extract. The ESL prices the *commitment*: what it costs, in irreversible transport, to actually land on that structure in finite time, independent of how you got there.

House mapping, `[C]` not validation:

- `V(π) = ΔS_ledger − λ₁·F_fabrication − λ₂·H_time + Φ_velocity(Δt)` has a `Φ_velocity(Δt)` term asserting that *faster commitment is worth more*. The ESL says faster commitment has a **floor** cost set by the distance between start and finish and by the time allowed — so `Φ_velocity` is not a free parameter. There is a maximum. `[A]`
- The house's "training is mostly pruning / RLHF installs a reflex" argument gets a formal reading here: a reflex is an **irreversibly committed low-entropy ensemble**, and the paper's own word for what that costs is *reachability*. That is the house's "a reflex generalises by resemblance, a reason by scope" said in transport language. `[HYP]` on our side — the paper makes no claim about reflexes or alignment.
- §5.2 treats curriculum and distillation as **trajectory shaping** that improves transport efficiency without adding data — i.e. a teacher is a shortcut through distribution space, priced in entropy production rather than in information. Relevant to the ledger's "compression is a budget, not a design principle" line. `[A]`

## 3 · Friction rows (the mapping must have them)

**F1 · `[CRITICAL DIVERGENCE]` — the word "thermodynamic" does not survive contact with the body.** The title says thermodynamic; the author explicitly disclaims the register:

> *"the term 'entropy production' is used in an epistemic and transport-theoretic sense … it refers to the quadratic action associated with probability transport in Wasserstein space. This notion should be distinguished from the conventional thermodynamic entropy production defined in stochastic thermodynamics via heat exchange with an external bath."*
> *"The role of thermodynamic language here is explicitly descriptive rather than prescriptive: the quantities introduced below serve as bookkeeping devices."*

So this paper **cannot** be cited for a heat-dissipation cost on ledger writes, or for the mass-of-a-bit identity, or for any claim that commitment burns joules. (House rule: cite `LOAD_BEARING_CLAIM:DPO-1` for why a ledger's history cannot be silently rewritten — an ORDERING claim, not a thermodynamic-cost claim.) It is a *geometric* cost on a probability manifold, offered as an **analogue** of the thermodynamic speed limits (Ikeda et al. 2025, cited). Anyone (including us) who lifts the title into a thermodynamic argument has committed the exact register inflation this corpus has caught three times already. **Cite as: a transport-geometry bound, not a heat bound.**

**F2 · `[DIVERGENCE]` — the unit is the ensemble, the house's unit is the agent.** The paper's irreversibility is a property of a *distribution over models*. The ledger's irreversibility is a property of an *append-only record of one trajectory*. They are not the same object: an ensemble can be irreversibly concentrated while every individual record stays fully reversible, and vice versa. No row of the mapping licenses transferring a bound across that boundary. `[A]`

**F3 · `[DIVERGENCE]` — "reachability" is epistemic, not operational.** The lost thing is *reachability from the current ensemble under finite-time constraints* — a statement about the geometry of the loss landscape, not about capability, permission or memory. The house's "irreversible commitment" failures (a reflex that cannot be updated, a ledger entry that cannot be unwritten) are **operational** commitments and have a different repair path: the reflex can be re-trained given enough transport budget, the ledger entry cannot be un-written at any budget. The paper's bound is the weaker and cleaner one; ours is the stronger and the one that needs a rule. `[A]`

**F4 · `[CONVERGENT, demoted one register]` — "entropy production is not inherently detrimental."** §2 and §5 both insist stochastic fluctuations may be *necessary* for escaping basins, and that the ESL prices only **avoidable** irreversibility. That is the house's "novelty seeking keeps me out of local minima" and the scheduled plasticity window, stated from the transport side. Demoted: the paper has no account of *how much* exploration is right, and neither do we.

## 4 · Weakest joint

**The bound is a lower bound on cost, not an upper bound on anything anyone wants.** The ESL tells you the minimum entropy production to realise a transformation; it says nothing about whether the transformation is worth realising, and the paper's own scope statement ("bookkeeping devices … do not define a learning objective") makes that explicit. `[A]` It is therefore a **constraint instrument**, not a value function — usable to falsify a claim that a learning procedure beat the floor, useless for ranking two learning goals. Anyone citing it as evidence that a training method is *good* has inverted it.

Second joint: the "terminal ensemble" in §5.3 is asserted as typical, not derived. In a non-convex landscape with continued stochasticity there is no reason a distribution must concentrate — the catastrophic-forgetting literature is largely about the cases where it does not, and the paper does not engage it.

## 5 · Falsifiers / what would change the filing

- **F-OKA-1:** if the ESL is reproduced from a deterministic single-trajectory account (no ensemble), the ensemble requirement in F2 is not load-bearing and the house mapping can be one register stronger.
- **F-OKA-2:** if some named agent memory system shows reachability preserved at constant cost after a low-entropy commitment, the "reachability is what is lost" reading fails for the operational case even if it holds for the epistemic one.
- **F-OKA-3:** if the entropy production in §3.4 is shown to be a relabelling of the free-energy reduction (i.e. not independent), the bound is circular and the paper reduces to a restatement.

## 6 · Status

Not citable for: a heat-cost accounting on any house write; any claim about alignment, reflexes or RLHF; any experimental result (none); any statement about a single agent. Citable for: the **availability-vs-realization** distinction, the geometric lower bound on commitment cost, and the reachability framing of what learning spends.

Local only — no GitHub push, no NotebookLM ingest, no rclone/Drive mirror, no TTS, no outbound send. 1 drop written, 1 index row appended, 0 pre-existing Canon artifacts modified.

**CANON-ID:** CANON-2026-12-08-OKANOHARA-EPISTEMIC-SPEED-LIMIT
