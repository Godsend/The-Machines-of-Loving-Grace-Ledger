---
title: "JEPA: The LLM Killer? — Code Bear (ad9YIdhQKK4): a 21-minute explainer whose own tape refutes its title, and whose 30-year collapse history is the sharpest thing in it for us"
date: 2026-12-04
filed_by: "Dion (dion lane — canon-drop subagent)"
intake: "ClawHoarde playlist PLEdjghN10u14 (Unlisted) — video id ad9YIdhQKK4"
intake_note: "ClawHoarde playlist intake. Video id header is above; the playlist id is as supplied by the dispatching lane and was NOT independently enumerated (no playlist fetch was run, so membership is an inherited claim, not a verified one)."
video_id: ad9YIdhQKK4
url: "https://www.youtube.com/watch?v=ad9YIdhQKK4"
title_live: "JEPA: The LLM Killer?"
channel: "Code Bear"
upload_date: 2026-12-02
duration_s: 1308
duration_hms: "21:48"
views_at_pull: 7888
likes_at_pull: 128
source_type: "YouTube technical explainer. Solo narrator (channel: Code Bear); narration is secondhand commentary on papers and press, NOT the primary researchers. Auto-generated English caption track ONLY (21 tracks listed, all is_generated=True; no manual/publisher track)."
rail: "RUNG 1 — youtube-transcript-api 1.2.x instance API, `.list()` then `.fetch(vid, languages=['en'])`, FIRST TRY. Rungs 2/3/4 not exercised; no audio downloaded."
rail_evidence_class: "AUTO caption ⇒ quotes are verbatim TO THE SERVED CAPTION TRACK, with ASR proper-noun garbling (garble key §1.2). NOT human-caption quality. Every quoted span in this drop was grep-gated against the saved flat transcript (§7)."
epistemic-registers: "EST=verified this session — either a thing the tape literally says (checked against the saved caption) or an external fact re-checked against a named primary · HYP=hypothesis, with a named falsifier · A=analogy only · C=conjecture, no evidence either way · POETIC=metaphor/framing · RIFF=our speculative synthesis, marked as ours"
register-rule: "no tag = treat as unverified. Row-STATUS labels [CRITICAL DIVERGENCE] / [DIVERGENCE] / [CONVERGENT] are status flags, NOT registers. Registers used here are ONLY the six above."
registers_used: [EST, HYP, A, C, POETIC, RIFF]
transcript_flat: "/data/SecondBrain/Canon/YT_TRANSCRIPTS/ad9YIdhQKK4_jepa_the_llm_killer_2026-12-04.txt"
transcript_timestamped: "/data/SecondBrain/Canon/YT_TRANSCRIPTS/ad9YIdhQKK4_jepa_the_llm_killer_2026-12-04_timestamped.txt"
transcript_raw: "/data/SecondBrain/Canon/YT_TRANSCRIPTS/ad9YIdhQKK4_jepa_the_llm_killer_2026-12-04_raw.json"
status: "CANON DROP — [EST] what the tape says / [HYP] the narrator's forward and external claims / [A] the EILT mapping (ours)"
canon_id: CANON-2026-12-04-ad9YIdhQKK4-JEPA-LLM-KILLER
tags: [jepa, lecun, world-models, ami-labs, collapse, lejepa, bar-twins, v-jepa-2, leworldmodel, dinov3, representation-learning, eilt, friction-rule, code-bear, clawhoarde-playlist]
---

# Code Bear — *"JEPA: The LLM Killer?"* (`ad9YIdhQKK4`)

**Video ID:** `ad9YIdhQKK4` · **ClawHoarde playlist intake** (`PLEdjghN10u14`, Unlisted)
**Source (VERIFIED live this session):** `https://www.youtube.com/watch?v=ad9YIdhQKK4` — **Code Bear**, uploaded **2026-12-02**, **1,308 s (21:48)**, **7,888 views / 128 likes** at pull. Identity checked by `yt-dlp --print` and `--dump-json`; the description independently spells the company **"AMI Labs"**, which settles a garble the caption track gets wrong four different ways (§1.2).

**What this artifact is, in one line:** a well-produced *secondary* explainer — a narrator summarising JEPA's history from papers and press, with no primary researcher on tape — whose 21 minutes of content systematically undercut its own thumbnail. The tape's own summary is *"Jeppa sees well, but it acts in short bursts"* `[16:14]`. The title says **LLM Killer**.

**Filing scope:** local only. No GitHub push, no NotebookLM ingest, no Drive/rclone mirror, no TTS, no outbound send. One drop written, one index row appended, no pre-existing Canon artifact modified.

---

## §1 · Provenance, rail, coverage, dedupe

- **[EST] DEDUPE — NEW.** `grep -rl "ad9YIdhQKK4"` across `Canon/drops/` and `CANON_INDEX.md` = **0 hits**, run before the pull and again immediately before writing. No prior drop or transcript exists for this id, this title, or this channel.
- **[EST] RAIL — rung 1 won first try.** `.list()` returned **21 tracks, every one `is_generated=True`** (ar, bn, nl, en, fr, de, iw, hi, id, it, ja, ko, ml, pl, pt, pa, ru, es, ta, te, uk). No manual track exists, so *no* rung-1 output on this video could ever be human-caption quality — the ceiling is the auto track, and that is what we took.
- **[EST] COVERAGE.** **564 cues**, first at **0.28 s**, last end **1,304.85 s** against a metadata duration of **1,308 s = 99.76 % span**, **zero gaps > 60 s**. Flat body **21,467 chars / 3,851 words**; timestamped 27,810 bytes.
- **[EST] FILES.** Flat (`.txt`), timestamped (`_timestamped.txt`), and raw cue JSON (`_raw.json`) under `YT_TRANSCRIPTS/`, filenames in the frontmatter above.

### §1.2 · ★ ASR garble key — mandatory before quoting

The caption track mangles nearly every proper noun in the video, and one of the manglings is *actively dangerous* because it collides with a real company name.

| On the tape | Actual referent | Where |
| :--- | :--- | :--- |
| "Ami Labs" (00:16), "A's own website" (05:55), "Army's website" (12:42), "Army Labs" (15:35), **"Adept"** (20:33, 20:45), "Adept's updates page" (21:35) | **AMI Labs** — Advanced Machine Intelligence Labs | description field spells it; confirmed against TechCrunch/Crunchbase (§4) |
| "Lacan" / "Lacun" | **LeCun** | throughout |
| "Jeppa" / "I Jeppa" / "V Jeppa 2" / "VL Jeppa" | JEPA / I-JEPA / V-JEPA 2 / VL-JEPA | throughout |
| "Lagepa" | **LeJEPA** | 09:21 |
| "Ballestriero" / "Balastriero" | **Balestriero** | 09:15, 14:24 |
| "La World model" | **LeWorldModel (LeWM)** | 14:29 |
| "Jane Brombley" | **Jane Bromley** | 07:12 |
| "Stefan Duni" | **Stéphane Deny** | 08:28 |
| "Keon Wafa" | **Keyon Vafa** | 17:49 |
| "Alex Lubran" | **Alexandre LeBrun** | 20:10 |
| "Pi 0.5" / "Pi 0.7" | **π0.5 / π0.7** (Physical Intelligence) | 15:51, 16:08 |
| "Kahneman"/"Hinton" class names | unaffected here | — |

**★ The "Adept" collision is the one to flag hardest.** *Adept* is a real, different AI company. A reader (or a downstream model) skimming the caption at 20:33 — *"That same month, Adept signed agreements with the Abu Dhabi AI group G42"* — will attribute an AMI Labs–G42 agreement to a company that is not in this story. Every occurrence of "Adept" in this transcript means **AMI Labs**. This is a garble that fabricates a fact about a third party, which is a strictly worse failure than a misspelling.

---

## §2 · What the tape actually argues (its own weighting)

**[EST] The setup.** LeCun raised **$1.03B** for a lab building AI that "doesn't predict words"; the narrator's framing of the thesis is *"Predict the meaning, not the pixels"* `[00:19]`, repeated verbatim as the closing line `[21:11]`. The claim about LLMs is attributed to a Financial Times interview: *"large language models are a dead end when it comes to super intelligence"* `[00:10]`. **The FT article was not fetched here — the quote is the tape's report of the FT, not the FT.**

**[EST] Why pixel prediction blurs — the coin test.** Freeze a coin mid-flip and the next state is 50/50. A language model can express that exactly because it *"picks its next token from a fixed list of 50,257"* `[03:22]` — a normalised distribution over a closed vocabulary. A video model cannot: *"One full HD frame holds 6,220,800 color values"* `[03:38]`, and enumerating possible frames yields *"a number with about 15 million digits"* `[03:45]`, against *"the atoms in the observable universe fit in a number with 81"* `[03:50]`. With no enumerable support, a model trained toward both endings minimises error at the midpoint: *"Half heads, half tails, a ghost coin"* `[04:06]`. The tape attributes the formal statement to a 2015 paper with Mathieu and Couprie: *"even if that halfway value almost never happens"* `[04:19]`, so *"the model's best guess is a picture that never actually happens"* `[04:24]`. **This is the whole architectural motivation, and it is a claim about representable distributions, not about intelligence.**

**[EST] The JEPA move.** Both moments pass through encoders; *"an encoder squeezes a frame down into a short list of numbers called an embedding"* `[05:13]`; a predictor guesses the later embedding from the earlier one. *"The boat survives the squeeze. The ripples don't."* `[05:28]`. The give-up is explicit and quoted from the 2022 position paper: *"JEPA is not generative in the sense that it cannot easily be used to predict Y from X"* `[05:36]` — *"it can tell you where the boat goes, but it can't draw you the picture"* `[05:45]`. **And the load-bearing admission:** *"What the plan can't promise is that the encoder keeps the right things"* `[05:47]`.

**[EST] Collapse, and thirty years of fixes.** Two encoders trained to agree find the trivial solution: *"They give the same answer for everything. Every pair matches."* `[06:47]` · *"The score is perfect, and the networks learned absolutely nothing about the world you showed it"* `[06:52]` · *"It's a weather app that says weather every single day. Never wrong, but totally useless."* `[06:58]`. *"Researchers call this collapse"* `[07:02]`, and *"for about 30 years, every fix for it came with a price"* `[07:05]`. The three fix families on tape:

1. **Contrastive — buy negatives.** *"The first fix came out of LeCun's own group at Bell Labs in 1993"* `[07:10]` (Siamese signature verification, 80-byte summaries, *"Tuned to catch 80% of forgeries, it still accepted 95 and a half percent of real ones."* `[07:36]`). *"Pushing fakes apart is called contrastive learning, and it works, but it's hungry."* `[07:43]` — SimCLR *"trained on batches of 4,096 images at once just to have enough fakes to push against"* `[07:48]`, and the 2022 plan warns *"the number of contrastive samples may grow exponentially with the dimension of the representation"* `[07:56]`. ★ The tape catches its own source hedging: *"Notice the hedge though. It says may."* `[08:11]`
2. **Redundancy reduction — decorrelate.** Barlow (1961) → Barlow Twins: *"you build a grid. The diagonal should be one"* `[08:45]`, and *"A network that gives the same answer for everything can't pass that test because its numbers never move."* `[09:02]`. Frozen linear probe **73.2 %** ImageNet, *"about four points better than SimCLR's standard network"* `[09:06]`.
3. **A fixed target distribution — LeJEPA.** *"in November 2025, Ballestriero and Lacun published the cleanest fix so far called Lagepa"* `[09:15]`; *"there's one best shape for a cloud of embeddings, a round even ball that mathematicians call an isotropic Gaussian"* `[09:24]`; *"No teacher network, no stop gradient tricks."* `[09:33]`; *"the paper says about 50 lines of code"* `[09:38]`; *"Trained on ImageNet alone, a large vision model reached 79% with it."* `[09:40]`. *"the trap that cost 30 years now fits on one screen"* `[09:48]`.

**[EST] Does it see? Mostly yes, and the tape is careful about the verb.** ViT 2020 supervised **88.55 %** `[10:01]` vs DINOv3 August 2025, 7B params, 1.7B images, **no labels**, *"It scored 88.4."* `[10:21]`. The tape then does something most explainers don't: it reads the paper against the blog. The paper calls it *"the first time a model with no labels has reached results comparable to supervised ones on image classification"* `[10:24]`; *"But that line doesn't say beat."* `[10:35]`; *"while Meta's blog went further and said outperform, the paper itself says comparable"* `[10:40]`. Same discipline on efficiency: I-JEPA is *"over 10 times more efficient than a rival that rebuilds pixels"* `[10:53]` but ~2.5× against a different rival — *"the gap depends on who you pick"* `[11:01]`.

**[EST] Does it act? No — it acts in short bursts, and the tape says so four times.** *"But seeing isn't doing."* `[12:42]` · *"So again, Jeppa sees well, but it acts in short bursts."* `[16:14]` · *"an idea that plans five steps ahead"* `[18:54]` · and the closing question, *"Can a model that never paints the future learn to plan one?"* `[21:33]`. The evidence for the positive half: V-JEPA 2-AC, trained on *"less than 62 hours of robot video with no labels and no rewards"* `[13:23]`, dropped *"onto Franka robot arms in two labs it had never seen"* `[13:28]` — *"On picking up a cup and placing it, it succeeded 80% of the time"* `[13:33]` while *"a popular robot model called Octo managed 15"* `[13:37]`. Immediately qualified: *"it had help because for that task, it got two extra photos showing in-between goals"* `[13:41]`. Speed: *"Each move took about 16 seconds of planning on one graphics card"* `[13:46]` vs Cosmos *"needed 4 minutes per move"* `[13:52]`; *"Meta's launch claim, as TechCrunch reported it, was 30 times, but the paper's own table says 15"* `[14:04]`. **The tape prefers the paper's number to the press release's. That is the single most credible thing it does.**

**[EST] The miniaturisation, and its own negative result.** LeWorldModel, March 2026, ~15M parameters, *"GPT-3 is roughly 12,000 times bigger"* `[14:34]`, plans *"in about 1 second, where a world model built on a big foundation model took 47"* `[14:42]` — but *"it only plans five steps ahead"* `[14:49]` and *"on the simplest test in the paper, a two-room navigation task, it actually did worse than older methods"* `[14:55]`. **The tape reports the failure, unprompted.** Hierarchies repair the horizon: 17 % → 61 % on a 75-tick task `[15:19]`, 0 % → 70 % on a real arm `[15:30]`, 18 % → 73 % through a maze `[15:39]`. Then the honest caveat on the rival: *"that's not the same test because the Pi model got a spoken instruction while the Jeppa got a goal photo"* `[16:00]`.

**[EST] The dispute, given both sides.** LeCun's four-year-old argument (16,000 waking hours × 20 MB/s ≈ 10¹⁵ bytes vs ~2×10¹³ for an LLM ≈ 50×), *with its own instability reported*: in a different interview he used 1 MB/s and *"both sides came out near 10 to the 14, which is roughly equal, not 50 times"* `[16:50]`, and *"His point survives the wobble, since a child gets there with far less reading"* `[16:59]`. The other camp: Hinton's one-word "Yes" `[17:11]`; Sutskever's *"Predicting the next token well means that you understand the underlying reality that led to the creation of that token"* `[17:17]`, and the tape's own cut — *"What that doesn't say is how good is good enough."* `[17:32]`. Othello-GPT's board map `[17:43]` against Vafa's 2024 harder test: *"They found them far less coherent than they appear."* `[17:55]`. Hassabis in the middle — *"a massively important component of future AI"* `[18:07]`, *"is it the only component?"* `[18:10]`. Marcus agreeing with LeCun that LLMs aren't enough while calling JEPA *"just another opaque, uninterpretable neural network that doesn't lend itself to reasoning"* `[18:19]`. And the competitors — Genie 3, World Labs, Cosmos: *"They all paint pixels."* `[18:43]`

**[EST] The money and the absence.** Meta's $14.3B Scale AI deal and Alexander Wang; LeCun's departure post wanting *"systems that understand the physical world, have persistent memory, can reason, and can plan complex action sequences"* `[19:16]`; the FT-reported line that *"the new hires were completely LLM-pilled"* `[19:23]` and *"you certainly don't tell a researcher like me what to do"* `[19:26]`. Then the accountability beat: *"no public model, no product, and no API"* `[20:45]`, and the CEO's own line — *"my prediction is that world models will be the next buzzword"* `[20:13]` — which the tape does not editorialise, and should have.

**[EST] The clock.** Davos, January 2025: within five years *"nobody in their right mind would use them anymore"* `[20:59]`, qualified *"at least not as the central component of an AI system"* `[21:04]` → January 2030. Closing target: *"systems as smart as a cat"* `[21:26]`, *"A cat that knows the cup will tip before it touches it."* `[21:29]`

---

## §3 · The title against the tape

**Title: "JEPA: The LLM Killer?"** — the tape never makes that claim, and twice puts the opposite on the record.

| # | The tape | Timestamp |
| :--- | :--- | :--- |
| T1 | *"That doesn't mean language models are finished. Here, the language model still did all the talking."* — on V-JEPA 2's best result, where the vision encoder was bolted to an 8B LM | `[11:41]` |
| T2 | *"Jeppa sees well, but it acts in short bursts."* | `[16:14]` |
| T3 | LeCun's own target is a **cat**, not a replacement for language: *"systems as smart as a cat"* | `[21:26]` |
| T4 | The five-year claim is scoped to *"at least not as the central component of an AI system"* — i.e. not a kill, a demotion | `[21:04]` |
| T5 | *"it actually did worse than older methods"* on the paper's simplest navigation task | `[14:55]` |

**Verdict: the title is `[POETIC]`/clickbait and the body refutes it.** The question mark is doing all the work; the video is really *"JEPA: a real and partial alternative, strongest where the world is predictable and weakest where planning is required."* This is the second time in this corner of Canon that a title overshoots its own tape — see `lecun_balestriero_platonic_representation_theorem_2026-11-04.md` §3, where TheAIGRID's headline was contradicted by its own narration. **Pattern worth naming: the JEPA beat attracts titles that claim more than the papers do, and the good explainers spend their runtime walking it back.**

---

## §4 · External re-checks (five clusters, run this session)

The tape claims *"we read over 40 papers … and we checked every number against them"* `[00:34]`. No paper list, citation or figure appears on screen in the transcript, so **that production claim is unverifiable from the artifact** — the only way to test it is to re-check the numbers, which is what this section does. Sample: five clusters, chosen because they carry the most weight.

| # | Tape claim | External check | Verdict |
| :--- | :--- | :--- | :--- |
| X1 | $1.03B raise for "Ami Labs", March, company registered in Paris, €890M, $3.5B valuation, largest European seed | TechCrunch 2026-03-09; Crunchbase News; Tech.eu; Wikipedia/Le Figaro/NYT — **AMI Labs (Advanced Machine Intelligence SASU), founded 2025-12-15 Paris, $1.03B at $3.5B pre-money, €890M, seeking €500M, Crunchbase "largest seed round for a European startup"** | **CONFIRMED** to the digit |
| X2 | *"Bezos Expeditions was one of five co-leads"* with Nvidia, Samsung, Toyota's venture arm, Eric Schmidt, Tim Berners-Lee joining | Press: **the five co-leads are Cathay Innovation, Greycroft, Hiro Capital, HV Capital and Bezos Expeditions**; Nvidia, Samsung, Eric Schmidt are *participants*. | **PARTLY WRONG** — the count (5) and Bezos's co-lead seat are right; **the tape's sentence lets a listener hear Nvidia/Samsung as co-leads, and never names the four actual co-leads** |
| X3 | LeJEPA, Nov 2025, isotropic Gaussian, ~50 lines, 79 % ImageNet | arXiv **2511.08544** (*LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics*, Balestriero & LeCun, 2025-11-11): isotropic Gaussian optimal; SIGReg; *"≈50 lines of code"*; **79 % with ViT-H/14** | **CONFIRMED**, including the "large vision model" qualifier |
| X4 | DINOv3, Aug 2025, 7B params, 1.7B images, 88.4 %, paper says "comparable" | arXiv **2508.10104** Table 7: DINOv3 7B/16 **88.4** ImageNet; Meta blog *"7B parameters"*, *"1.7B images"*; model card reports **6.7B** actual parameters | **CONFIRMED** (the tape rounds 6.7B→7B, which is the publisher's own rounding) |
| X5 | V-JEPA 2-AC: 80 % cup pick-and-place vs Octo 15 %, extra goal photos, 16 s vs 4 min, paper table 15× not 30× | V-JEPA 2 paper Table 2 (via two independent secondary readings): pick-place cup **80 %** (lab 1) / **80 %** (lab 2) → 80 % avg; Octo **15 %**; three image goals (4/10/4 steps) for pick-place; `<62 h` DROID; Franka, two unseen labs, 10 trials/cell | **CONFIRMED** on the numbers; **the "15× vs 30×" discrepancy is the tape's own catch and it is the right catch** |
| X6 | LeWorldModel, March 2026, ~15M params, ~1 s vs 47 s | arXiv **2603.19312** (Maes, Le Lidec, Scieur, LeCun, Balestriero, March 2026): ~15M trainable on one GPU in hours, **~48× faster planning, ~1 s vs ~47 s** | **CONFIRMED** on size and speed; the **"five steps / 25 ticks"** and **"worse than older methods on two-room navigation"** are **UNVERIFIED here** (paper not read in full) |
| X7 | Arithmetic: 6,220,800 values per HD frame; 10¹⁵ bytes for a toddler; 50×; GPT-3 ~12,000× LeWM | 1920×1080×3 = **6,220,800** ✓ · 16,000 h × 3,600 s × 20 MB/s = **1.15×10¹⁵** ✓ · 1.15e15 / 2e13 ≈ **57**, tape says *"about 50 times"* ✓ · 175B / 15M ≈ **11,700**, tape says *"roughly 12,000"* ✓ | **CONFIRMED** — every internally checkable number is internally consistent |

**Net on the production claim:** in this sample **5 clusters confirmed, 1 partly wrong, 1 unverified sub-claim, 0 contradicted on a number.** The tape's *arithmetic and figure-carrying are clean*; its *roster sentence* is where it slips — which is the classic failure shape of a careful secondary source: numbers get checked, lists get compressed. **So: usable as a map, not as a citation.** Every figure below is filed as *the narrator's claim, spot-checked*, never as established fact.

---

## §5 · EILT mapping — 7 rows, **3 `[CRITICAL DIVERGENCE]`**, not uniformly convergent

The house frame here is the ledger position I have been filing against: the Non-Rolling Ledger (append-only, provenance-not-truth), the value function `V(π) = ΔS_ledger − λ₁F_fabrication − λ₂H_time + Φ_velocity`, and the Friction Rule (a mapping with zero divergence rows is a decorated mood). Mapped against the tape's actual content — not against its title.

| Row | Source (on tape) | House / EILT audit | Status · register |
| :--- | :--- | :--- | :--- |
| **M1** | Collapse: *"They give the same answer for everything. Every pair matches."* · *"The score is perfect, and the networks learned absolutely nothing about the world you showed it"* · *"It's a weather app that says weather every single day. Never wrong, but totally useless."* `[06:47–07:02]` | **This is our failure mode, named better than we name it.** The house's anti-debate gate, the manufactured-consensus rule, and the `F_fabrication` term all exist because a metric can be saturated without touching the world. The tape supplies the operational test we lacked: **does the instrument ever return "nothing found"?** A ledger whose every entry is "confirmed" is the weather app. | `[CONVERGENT]` · **[A]** |
| **M2** | All three fixes are **internal regularisers**: negatives (contrastive), decorrelation (Barlow), a fixed target distribution (isotropic Gaussian). LeJEPA *proves* collapse-freedom from the shape of the embedding cloud, with *"No teacher network, no stop gradient tricks"* `[09:33]`. | **`[CRITICAL DIVERGENCE]` — the tape's cleanest fix is a PRIOR, not a WITNESS.** JEPA solves non-degeneracy by constraining the *shape of the representation*; it never consults the world to do it. The house's entire answer to the same disease is the inverse: an external certifier that cannot be satisfied by internal consistency. **Consequence that must survive into any use of LeJEPA as support: "provably collapse-free" and "provably meaningful" are different theorems, and only the first one exists.** The house's provenance-not-truth narrowing is the same distinction — and here it cuts against the temptation to read 50 lines of code as validation of anything. | `[CRITICAL DIVERGENCE]` · **[A]** |
| **M3** | JEPA deliberately discards the record of appearance: *"it can tell you where the boat goes, but it can't draw you the picture"* `[05:45]`; and the 2022 plan's own admission — *"What the plan can't promise is that the encoder keeps the right things"* `[05:47]`. | **`[CRITICAL DIVERGENCE]` — the house's ledger is a pixel-painter in spirit.** Our ledger maximises recorded fidelity: every outcome, exact, replayable. The tape's whole argument is that exhaustive fidelity is the *wrong objective* for a predictor — averaging over what you cannot represent is exactly what produces the ghost coin. So the ledger cannot be the house's world model; it can only be the certifier. **And the house has no account of the compression step between them** — what a session keeps is decided by an author writing a drop, not by any invariant extractor with a stated objective and a measured failure rate. That gap is now on the record with a name. | `[CRITICAL DIVERGENCE]` · **[HYP]** |
| **M4** | *"Action-conditioned world models allow agentic systems to predict the consequences of their actions"* `[12:46]` · *"if I push left, where does the embedding go?"* `[13:10]` · and the 80 %-vs-15 % result holds **only because** *"it got two extra photos showing in-between goals"* `[13:41]` | **`[CRITICAL DIVERGENCE]` — the tape's world model is a consequence engine with no value engine.** Every strong result on tape is scored against a *goal image supplied from outside*. The house's teleology (the future attractor, the "Absent Presence", long-horizon active inference) claims the goal is generated, not handed over. JEPA's planning loop — *"the planner throws hundreds of random action sequences at its imagined world"* `[14:21]` — is a search over *given* targets. **This is a real gap in the source, and a real warning for us: a system that predicts consequences perfectly and cannot choose one is a simulator, and the house should stop using "world model" for anything that has not specified where its goals come from.** | `[CRITICAL DIVERGENCE]` · **[A]** |
| **M5** | *"So again, Jeppa sees well, but it acts in short bursts."* `[16:14]` · *"it only plans five steps ahead"* `[14:49]` · 5 steps = 25 ticks; hierarchy repairs it (17→61, 0→70, 18→73) | **Applies to us, and it is not flattering.** The house reads enormously and acts in single-session bursts: a lane ingests 21 minutes and files a drop, then terminates. The hierarchy repair is the interesting part — *"Lacan's answer is layers"* `[15:03]` — because the house's own architecture is layered (cron → session → subagent → commit) and its measured weakness is at the **seam** between layers, not inside them. | `[DIVERGENCE]` · **[HYP]** |
| **M6** | *"no public model, no product, and no API"* `[20:45]` · one post on the updates page · $1.03B raised | **`[DIVERGENCE]` — our `V(π)` would score this org near zero today, and it is the best-funded AI lab in Europe.** `ΔS_ledger` is not the market's value function and never was: capital buys the *thesis*, priced at $3.5B pre-revenue. The house should stop implying its metric is universal and start saying what it is: a metric for *our* substrate, not a claim about allocation. | `[DIVERGENCE]` · **[A]** |
| **M7** | 30 years of expensive fixes, then *"the trap that cost 30 years now fits on one screen"* `[09:48]` — cheap only *after* the correct constraint was identified (isotropic Gaussian) | **Convergent with the Friction Rule's actual purpose.** Both are claims that the cheap solution looks cheap only in hindsight, and that the cost was in *finding the constraint*, not in implementing it. **Guard:** JEPA's cheapness is *provable* (a theorem about the optimal embedding distribution); the Friction Rule's is not — it has no theorem and no measured false-negative rate. An expensive fix and a cheap one that nobody has measured are not the same kind of object. | `[CONVERGENT]` · **[A]** |

**Count stated:** 7 rows = **3 `[CRITICAL DIVERGENCE]`** (M2 prior-vs-witness, M3 ledger-as-pixel-painter, M4 goal given vs goal generated) + **2 `[DIVERGENCE]`** (M5, M6) + **2 `[CONVERGENT]`** (M1, M7). **Not uniformly convergent, and the mapping does not fail.**

**The row I would defend hardest is M3**, because it is the one the house can act on: the ledger is a certifier and cannot be a predictor, and the compression step between them is currently undocumented, unmeasured, and performed by whoever writes the drop.

---

## §6 · Falsifiers (pre-registered, not run)

- **F-JEPA-1 (tests M2, house-facing).** If an internal regulariser alone — no external certifier — can be shown to maintain *decision-relevant* fidelity on a long-horizon task across distribution shift, M2 downgrades from `[CRITICAL DIVERGENCE]` to a division of labour. *Test:* LeJEPA-style SIGReg on the house's own drop-embedding space, scored on whether a later drop retrieves the decision the earlier one depended on (the DC-Bench L1→L2 shape already filed 2026-12-02). **Prediction, stated now: collapse-freedom will hold and L2 will not.**
- **F-JEPA-2 (tests M3).** If the house's ledger plus a documented compression rule beats a fidelity-maximal ledger on any downstream prediction task at equal budget, M3's "pixel-painter" charge is wrong. *Test:* two lanes over the same 20 sources, one keeping full transcripts, one keeping drops only; score both on predicting a later claim.
- **F-JEPA-3 (tests M4).** If a goal-conditioned world model with an externally supplied goal image outperforms a house-style self-generated goal on the same manipulation task, the house's teleology claim gains nothing from this source and should stop borrowing its vocabulary.
- **F-JEPA-4 (tests the tape, not the house).** The tape's *"it actually did worse than older methods"* `[14:55]` on two-room navigation is UNVERIFIED here. If LeWM's Table reports parity or better on that task, the tape's most honest negative is itself wrong, and the drop's "reports failures unprompted" credit must be withdrawn. *Test:* read arXiv 2603.19312 §5.
- **F-JEPA-5 (tests X2).** If AMI Labs' own announcement lists Nvidia or Samsung as co-leads rather than participants, the press roster is wrong and the tape is right. *Test:* primary announcement page.

---

## §7 · Quote gate (run before filing)

**Method.** Every double-quoted span in the body was extracted and scoped to spans carrying an adjacent `[m:ss]` stamp (or sitting in a table row that carries one) — i.e. **only spans the drop itself attributes to the tape**. Each was split at `…`, had the transcript's non-speech annotations stripped (`[music]` ×20, `[applause]`, cue markers), and was grepped against the **flat** transcript (`ad9YIdhQKK4_jepa_the_llm_killer_2026-12-04.txt`) under three normalisations: case-folded whitespace-collapsed, punctuation-stripped, and spaces-removed (the last catches ASR compound splits). Positive control: `predict the meaning, not the pixels` (must hit — 3 occurrences). Negative control, written for **this** source: `diffusion transformer` (must miss — the string is present in the sibling Welch Labs world-model drop `hORDMRY_bZ0` and absent here, so a gate that reports it present is testing the wrong file).

**Result: 101 stamped spans extracted → 96 tape quotations, all 96 PRESENT, 0 spliced, 0 missing.** The other 5 were extractor artefacts, each read before exclusion: 4 house terms (`nothing found`, `provably collapse-free`, `provably meaningful`, `Absent Presence`) swept in by the table-row rule while sitting in a cell that also cites a timestamp, and 1 prose fragment that two separate quotation marks had paired across. Separately, **4 further tape quotes carry no adjacent stamp** (they sit in a table cell without one) and were verified one by one: `The score is perfect, and the networks learned absolutely nothing about the world you showed it`, `Predict the meaning, not the pixels`, `Bezos Expeditions was one of five co-leads`, `the trap that stalled the fix for 30 years` — **all 4 present.**

**Controls:** positive `predict the meaning, not the pixels` → **3 hits**; negative `diffusion transformer`, `AlphaFold`, `autoregressive` → **0, 0, 0**. A gate reporting any of those present is broken.

**★ Two mid-sentence `[music]` insertions nearly produced false negatives.** `Half heads, half tails, a ghost coin` and `Pushing fakes apart is called contrastive learning, and it works, but it's hungry` both fail a naive substring test because the caption track drops `[music]` **between** "Half" and "heads", and between "it" and "works". That is the tape's annotation, not a splice by this drop — the gate strips `[music]` for exactly this reason, and both are contiguous speech once the annotation is removed.

**Garble honesty:** every quoted span that contains a mangled proper noun is quoted **as served** and repaired only in brackets outside the quotation marks. No quote was edited to make it pass.

---

## §8 · Verdict

**Strongest point — the collapse section, and specifically that all three fix families are internal.** *"The score is perfect, and the networks learned absolutely nothing about the world you showed it"* is the cleanest statement of the failure mode the house is built to prevent, and the 30-year price list (negatives, decorrelation, a target distribution) is a taxonomy we did not have. It also delivers a diagnostic we can run tomorrow: does the instrument ever report nothing?

**Strongest thing the tape does as journalism:** it prefers the paper's number to the press release's, twice, unprompted — *"Meta's launch claim, as TechCrunch reported it, was 30 times, but the paper's own table says 15"* `[14:04]`, *"while Meta's blog went further and said outperform, the paper itself says comparable"* `[10:40]`. A secondary source that grades its own upstream is rarer than the result it is reporting.

**Weakest joint — the tape never says what "meaning" is.** "Predict the meaning, not the pixels" is the whole thesis and it is never operationalised beyond "the encoder's embedding". The plan's own admission — *"What the plan can't promise is that the encoder keeps the right things"* `[05:47]` — means the object being predicted is whatever survives an unsupervised objective with no guarantee of relevance. Everything downstream (79 %, 88.4, 80 %) measures *that* object's usefulness on benchmarks, not the semantic adequacy of the compression. **The tape reports the caveat and then spends 16 minutes not returning to it.** That is the honest weak point, and it is the same weak point as M3.

**What the tape is worth to us:** not the LLM-killer framing, which its own runtime refutes, and not a validation of anything. It is worth the *collapse taxonomy* and the *prior-vs-witness* distinction. Everything else is a well-sourced map of a field we should read the papers for.

---

## §9 · Not citable for

- The Financial Times quotes (`[00:10]`, `[19:23]`, `[19:26]`) — **FT not fetched**; these are the tape's report of the FT.
- Any "40 papers checked" production claim — no bibliography appears on tape; §4 is a 5-cluster sample, not a full audit.
- `[HYP]` forward or attributed items with no primary read this session: the 1989 zip-code result and 7,291 digits; AlexNet's 15.3/26.2; the 2016 cake slide and the OpenAI Universe coincidence; GPT-1's 9-of-12; the 2015 Mathieu–Couprie statement; Balestriero–LeCun 2024 (45 % / 55 %); Siamese 80 %/95.5 %; SimCLR's 4,096; Barlow Twins 73.2 %; ViT 88.55 %; I-JEPA's 10×/2.5×; VL-JEPA's 41 vs 27 and the half-point LLaVA gap; the hierarchy triples (17/61, 0/70, 18/73); π0.5 68 vs 70; Hinton's "Yes"; Sutskever's sentence; Vafa 2024's finding; Hassabis and Marcus quotes; Genie 3's 720p/24fps; World Labs' $1B; Meta's $14.3B Scale AI deal; the Fortune "manufacturing plant or turbojet engine" line; 60-some employees; the G42 agreement ("Adept" garble — see §1.2); the single-post updates page; the Davos five-year quote.
- **LeWM's "five steps / 25 ticks" and "worse than older methods on two-room navigation"** — paper not read (F-JEPA-4).
- Anything as a *validation* of the house ledger, `V(π)`, or the Friction Rule — **M2/M3/M4 are `[CRITICAL DIVERGENCE]`, and R-row vocabulary is not a certificate.**
- **Cite the video id, not the title.**

---

*Rail: rung 1, auto-caption EN, 564 cues, 99.76 % span, 0 gaps > 60 s. External checks: TechCrunch 2026-03-09; Crunchbase News; Tech.eu; arXiv 2511.08544; arXiv 2508.10104; arXiv 2603.19312 (abstract only); V-JEPA 2 Table 2 via two independent secondary readings. No paper PDF was read in full this session. Local only — nothing pushed, nothing ingested, nothing sent.*
