---
title: "Canon Drop — I Tried Ketamine: a physician's null result as a bound on the plasticity-window claim"
date: 2026-12-19
filed_by: Dion (subagent, serving model deepseek-v4.1-flash-1017)
source_type: first-person testimony + popular-science explainer
source_id: 7ZBe8wfQKXY
channel: This Is Not Covered - Dr. Ashley Froese
channel_id: UCsrUfLbd61Tjo3_Te1Gzuvg
uploaded: 2026-11-25
duration_s: 781
epistemic-registers: "EST=established/reported HYP=hypothesis A=analogy C=conjecture POETIC=myth/poetic RIFF=riff. Row classes: CRITICAL DIVERGENCE / DIVERGENCE / CONVERGENT"
rule: no tag = treat as MYTH
rail: rung 1 youtube-transcript-api, auto-generated English, 347 cues
transcript: YT_TRANSCRIPTS/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_everything_2026-12-19_timestamped.txt
canon_id: CANON-2026-12-19-7ZBe8wfQKXY-KETAMINE-NULL-RESULT
---

# Canon Drop — *I Tried Ketamine - Here's Everything You Need to Know*

**Date:** 2026-12-19 · **Filed by:** Dion (subagent)
**Source (VERIFIED via `yt-dlp --skip-download --print`):** `I Tried Ketamine - Here's Everything You Need to Know` · channel **This Is Not Covered - Dr. Ashley Froese** (`UCsrUfLbd61Tjo3_Te1Gzuvg`) · 13:01 (781 s) · uploaded 2026-11-25 · 458,185 views at pull 2026-12-19 · https://www.youtube.com/watch?v=7ZBe8wfQKXY
**Transcript:** `/data/SecondBrain/Canon/YT_TRANSCRIPTS/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_everything_2026-12-19_timestamped.txt` (2,337 words flat; 347 cues; 12,878 cue chars; 0.2 s → 782.5 s of 781 s declared = 100.2 %, last cue overshoots the rounded duration by 1.5 s)
**Class of artifact:** single-speaker to-camera explainer with a first-person n=1 self-experiment embedded. No speaker labels needed (one voice). Autocaption, no manual/publisher track exists.

---

## §0 — Dedupe receipt (literal, not asserted)

Run pre-pull, again pre-write, again post-write. Command and literal output:

```
$ cd /data/SecondBrain/Canon
$ printf '%s\n' drops/*.md drops/.superseded/*.md YT_TRANSCRIPTS/* | grep -i "7ZBe8wfQKXY"
(no lines)          exit=1
$ grep -c -i "7ZBe8wfQKXY" CANON_INDEX.md
0
$ grep -rl "7ZBe8wfQKXY" drops/
(no lines)
```

Channel-level sweep (the check that a video-level id grep cannot make):

```
$ grep -ric "This Is Not Covered" drops/*.md CANON_INDEX.md | grep -v ':0'
(no lines)
$ grep -ric "Ashley Froese" drops/*.md CANON_INDEX.md | grep -v ':0'
(no lines)
$ grep -ric "froese" drops/*.md CANON_INDEX.md | grep -v ':0'
(no lines)
$ ls YT_TRANSCRIPTS/ | grep -i ketamine
(no lines)
```

**VERDICT: NEW source, NEW channel.** The channel is absent from Canon at 0 files. Topic is *not* new: eight prior drops carry the word `ketamine` (highest counts: `MACHINES_OF_LOVING_GRACE_MAGNUM_OPUS_MASTER_SYNTHESIS_2026-10-08.md` 15, `LINEAGE_EILT_origin_altered_state_argument_2026-10-15.md` 12, `tms_ketamine_consensus_vs_veto_society_of_wills_2026-10-03.md` 8, `wetware_polycomputing_waves_software_dream_rewiring_ketamine_coupling_2026-10-01.md` 6, `wetware_annealing_ketamine_readjustment_utilization_meter_2026-10-01.md` 4). This drop is filed against those, not in ignorance of them (§9 says what it adds).

---

## §1 — Rail receipt

| rung | attempt | result |
|---|---|---|
| 0 (published transcript) | description checked for an official written transcript | **absent** — description is link-and-credit only |
| 1 `youtube-transcript-api` | `api.list()` then `fetch(languages=["en","en-US","en-CA","en-GB"])` | **WON, first call.** 21 tracks, all `is_generated=True`; **`en` is auto-generated, there is no manual/publisher track.** 347 cues, 12,878 chars, 0.2 → 782.5 s. **0 gaps > 60 s.** Not a phantom track (contrast `C4vfiHGT9wY`, where the name-resolved track returned `ParseError`). |
| 2 yt-dlp `--write-auto-sub` | not needed | — |
| 3 CDP `:9333` panel | not needed | — |
| 4 faster-whisper ASR | not needed | — |

Interpreter resolved at run time (not hardcoded): `~/.hermes/installs/78a1d139eb1c29b6/environments/24bfb982a81a405492821b419866bd04/venv/bin/python3` — the only sibling environment of six where `import youtube_transcript_api` succeeds.

**Read coverage: 100 %.** All 347 cues read in one pass (13 minutes; not a windowed read). External primaries opened: StatPearls `NBK470357`, BJPsych Open (Walsh et al., 8(1), online 23 Dec 2021), Borgogna et al. 2024 *Eur J Psychotraumatol* 15(1):2299124, Britannica ketamine entry, Drugs.com Spravato approval history, PMC9476224 (ketamine cystitis). Encyclopedic/aggregator sources are used only for the 1962 attribution and the Spravato dates; the mechanism, elimination and evidence-quality claims rest on the review primaries.

**Garble key (auto-caption).** The tape's sign-off reads `I'm Dr. Ashley Frasier`; the channel metadata reads **Froese** — the drop uses the channel form and the quote is filed as garbled. Other garbles: `roughly three 14 days` (a number the ASR mangled; not quotable — see C13), `sense of and joy and relief` (a word dropped by the ASR), `the National Institute of Health` (the speaker names NIMH imprecisely — the institute is the National Institute of *Mental* Health; **not** an ASR artifact, since the caption text matches the wording pattern elsewhere). `Frasier` = Froese is the only proper noun the drop corrects, and it is flagged at the quote.

---

## §2 — What the tape actually is

Thirteen minutes in five movements: (1) a patient's recommendation, her decision to try ketamine without depression or anxiety, and a **negative** result; (2) a 1962→1990s history; (3) the mechanism explainer — GABA/glutamate, BDNF, mTOR, default mode network; (4) her own trip phenomenology and side effects; (5) a return to a nuanced verdict plus a self-disclosure about recovered compulsive gambling.

**Commercial elements, listed because the source is a creator channel** (contract item 10):

| stamp | segment | disclosure on tape |
|---|---|---|
| [10:12]–[10:24] | promo for "an AI version of the addiction recovery coach that I used" — *"It's an amazing tool"* | none given; a link, not a sponsor read |
| [12:34]–[12:44] | referral to the Phoenix clinic she was treated at | explicit: *"They did not pay me to do so"* |

There is **no sponsored segment and no ad read**. The clinic referral is disclosed; the AI-coach link carries no disclosure and no indication of an affiliate relationship. Flagged as an **unpriced endorsement**, which is a register point, not an accusation — nothing on the tape says money changed hands.

**Speaker class.** Self-described physician: *"being a doctor"* [0:19], *"a patient of mine"* [0:00], *"I've actually helped people in my clinic"* [11:51]. Credentials are **self-reported on the tape and not independently verified by this drop.** Per the house testimony rule the default verdict applies: **credible witness to her own state; non-credible witness to its referent** (i.e. her six weeks are data about her, not about ketamine's base rate).

---

## §3 — Claim inventory (23 rows, verdicts assigned)

Verdict vocabulary is `SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED / GAP`. Registers are the declared six. Every quote in this section is gated in §5.

| # | claim (tape) | stamp | register | verdict |
|---|---|---|---|---|
| C1 | Ketamine *"Originally designed in 1962 for anesthesia as an alternative to the drug PCP"* | [1:06] | `[EST]` | **SUPPORTED.** Parke-Davis, Calvin Stevens, 1962, derived from PCP seeking a safer anesthetic (Britannica; PMC10620013). US approval 1970, which the tape does not give — harmlessly omitted. |
| C2 | PCP *"can cause psychosis and delirium, like for days"* | [1:22] | `[HYP]` | **UNVERIFIED here.** Standard clinical claim, not checked against a primary in this pass. Do not cite on this drop's authority. |
| C3 | Ketamine emergence *"like 40 minutes"* versus PCP's days | [1:30] | `[HYP]` | **UNVERIFIED here.** Direction is right (ketamine's dissociation is short); the 40-minute figure is not sourced on tape and not checked. |
| C4 | Glutamate surge → *"brain-derived neurotrophic factor, the brain's growth signal"* → *"It flips an internal construction switch called mTOR"* | [3:31]–[3:48] | `[EST]` | **SUPPORTED.** StatPearls: ketamine *"can elevate the levels of glutamate in the brain, stimulating synaptogenesis and elevated levels of brain-derived neurotrophic factor (BDNF)"*. mTOR is the standard downstream node; not separately checked. |
| C5 | *"it goes after the main brake pedal in your brain, an inhibitory neurotransmitter called GABA"* | [2:58] | `[EST]` | **OVERSTATED, and the drop's load-bearing defect.** StatPearls: ketamine is *"a noncompetitive N-methyl-D-aspartate (NMDA) and glutamate receptor antagonist"*. The GABA change is **downstream** of NMDAR blockade on GABAergic interneurons. The tape names GABA as the target. See friction row R1. |
| C6 | *"Ketamine ignores serotonin"* | [2:56] | `[EST]` | **OVERSTATED.** True as a contrast to SSRIs' mechanism; false as a statement about ketamine's pharmacology, since monoaminergic systems modulate its effects. StatPearls: *"Cholinergic, monoaminergic, and opioid systems seem to play both a positive and negative modulatory function"*. |
| C7 | Depression/anxiety/OCD make the DMN hyperactive and stuck; ketamine *"essentially unplugs the hubs of that network"* and *"temporarily takes the harsh inner narrator offline"` | [4:39], [5:10], [5:15] | `[EST]` | **SUPPORTED at the connectivity level, OVERSTATED at the word "unplugs".** Ketamine reduces DMN connectivity; "unplugs the hubs" is a mechanism claim the imaging literature does not carry that far. |
| C8 | *"research from Yale and the National Institute of Health were independently able to show about a 70% improvement in treatment-resistant depression"* | [2:23] | `[EST]` | **MISATTRIBUTED, in two ways.** The ~70 % figure is **Zarate et al. 2006 (NIMH)**: 71 % met response criteria at 24 h. **Berman et al. 2000 (Yale)** was 7 subjects with improvement within 72 h and no 70 % figure. And "improvement" is the wrong noun: 71 % is a **response rate**, not a 70 % symptom reduction. |
| C9 | *"as soon as within 4 hours of administration"* | [2:20] | `[EST]` | **UNVERIFIED.** Berman reports 72 h; Zarate measured at 110 min and 24 h. A "4 hours" onset figure is not located in either primary and reads as press compression. |
| C10 | *"the FDA has officially approved a nasal spray version of ketamine called Spravato"* | [5:38] | `[EST]` | **OVERSTATED, precision defect.** Spravato is **esketamine**, the S-enantiomer, and is approved *"as augmentation therapy for treatment-resistant depression"* (BJPsych) — i.e. alongside an oral antidepressant. StatPearls: ketamine itself *"is also used successfully for treatment-resistant depression and suicidal ideation, although it is not yet FDA-approved"*. So "a nasal spray version of ketamine" collapses a molecule distinction and an off-label/on-label distinction at once. `esketamine` = **0 occurrences on tape**; `off-label` = **0**. |
| C11 | *"They've also approved it for major depression with acute suicidal ideation"* | [5:48] | `[EST]` | **SUPPORTED.** Label expansion, August 2020. |
| C12 | *"the drug clears from the body within minutes to just a couple hours"* | [5:55] | `[EST]` | **OVERSTATED.** StatPearls: *"Its elimination half-life is typically 2 to 4 hours"*, with **91 % of administered radioactivity appearing over 5 days**. The **anesthetic effect** clears in minutes; the **drug** does not. The tape's sentence is right about the first and wrong about the second, and it is the second it says. |
| C13 | the relief window *"stays for roughly three 14 days"* | [6:03] | `[HYP]` | **GARBLED, not quotable as a number.** The ASR renders a range as "three 14 days". Literature: antidepressant effect lasts one to two weeks, with symptom recurrence common. **Do not quote the numerals.** Direction SUPPORTED; figure unresolved. |
| C14 | *"getting sustained effects usually requires a series of sessions"* | [6:10] | `[EST]` | **SUPPORTED.** Consistent with BJPsych (repeated dosing increases duration). |
| C15 | sessions + psychotherapy → *"the success rates are quite high"* | [6:16] | `[HYP]` | **OVERSTATED / unsourced.** No figure given. BJPsych notes the FDA-approved esketamine model *"does not explicitly demand therapist engagement"*, and adjunct CBT *"was found to prolong the therapeutic effects"* — prolongation, not a stated success rate. |
| C16 | six weeks of treatment, *"I didn't really feel like myself for the whole 6 weeks"*, normal *"6 days after my last ketamine treatment"*, *"I've talked to all of two other people"*, *"I actually don't think it's very common"* | [10:43]–[11:06] | `[EST]` | **SUPPORTED as testimony to her own state.** She supplies her own base-rate caution, which is the honest form. Not generalisable, and she does not generalise it. |
| C17 | *"there's really overwhelming evidence"* for depression, anxiety, rumination, PTSD | [11:26] | `[EST]` | **OVERSTATED for three of four named indications.** BJPsych: *"Systematic reviews and meta-analyses provide support for robust, rapid and transient antidepressant and anti-suicidal effects of ketamine. Evidence for other indications is less robust"*, and separately *"A small number of trials provide some evidence to support the beneficial effects of ketamine for post-traumatic stress disorder"*. The PTSD meta-analysis (Borgogna 2024) is harsher still — see §4. |
| C18 | *"for some, it can break chronic pain loops"* | [11:33] | `[EST]` | **SUPPORTED at the mechanism level.** StatPearls: ketamine *"works by decreasing central sensitization, wind-up phenomenon … and pain memory"*. Evidence quality for chronic pain is not assessed here. |
| C19 | risks: nausea, fatigue, *"really irritable for several days"*, *"blood pressure spikes and heart rate spikes and agitation"* | [8:15]–[8:42] | `[EST]` | **SUPPORTED.** Standard and correctly stated, including nausea as the commonest. |
| C20 | *"Anything worse than that is very rare"* | [8:42] | `[EST]` | **GAP — true for supervised single-dose use, and load-bearing by omission.** The tape never mentions **ketamine-induced cystitis/uropathy** (`cystitis` and `bladder` = **0 occurrences**; regular use raises cystitis risk 3–4×, PMC9476224), never mentions **dependence or abuse potential for ketamine itself** (`addict*` occurs 4×, all about her gambling; `dependence` = **0**), and never mentions that the approved product is **CIII with a REMS** (`REMS` = 0). Under the title's promise these are the expensive omissions. |
| C21 | *"GABA is the brake, and glutamate is the gas"* | [3:07] | `[A]` | **Analogy, and a good one pedagogically — but it is the analogy that breaks at the receptor.** It requires no NMDA receptor to work, which is why the mechanism section can be fluent and still be missing its own premise (see R1). Tagged `[A]` and not promoted: an analogy that omits the binding site cannot carry a mechanism claim. |
| C22 | *"a magical school bus"*, *"the rides in the clouds"*, *"pure truth serum"*, *"my inner world vomit"*, *"dark, sticky places"* | [6:35]–[7:05] | `[POETIC]` | **Phenomenological register.** Vivid, self-deprecating, and — importantly — **not** the bliss-attractor language the genre usually supplies: she reports *"dark, sticky places"* in **every** session, with the dysphoric content recurring rather than a single bad trip. Filed as `[POETIC]`: it is testimony about experience, not data about the drug. |
| C23 | *"I've tricked my brain into changing its pathways before, and I came out a much better person"* | [9:05] | `[RIFF]` | **Riff, and the only one on the tape.** A self-experiment with n=1, no washout, no control and a retrospective outcome rating — offered as the *prior* that justified the ketamine trial, and then not reproduced by it. Worth keeping as a specimen of the failure mode the whole video is about: a change attributed to method that could equally be attributed to time, motivation, or the gambling cessation she also underwent. |

**Counts (recounted against the table, not against this sentence):** 23 rows — **SUPPORTED 7** (C1, C4, C11, C14, C16, C18, C19) · **SUPPORTED-qualified 1** (C7, right at connectivity level, wrong at the word "unplugs") · **OVERSTATED 6** (C5, C6, C10, C12, C15, C17) · **MISATTRIBUTED 1** (C8) · **UNVERIFIED 3** (C2, C3, C9) · **GAP 1** (C20) · **GARBLED 1** (C13) · **ANALOGY 1** (C21) · **POETIC 1** (C22) · **RIFF 1** (C23). Sum = 23. Register spread across the whole drop: `[EST]` 16 · `[HYP]` 4 · `[A]` 1 · `[POETIC]` 1 · `[RIFF]` 1 · row classes 2 `[CRITICAL DIVERGENCE]` / 2 `[DIVERGENCE]` / 2 `[CONVERGENT]`. No tag outside the six declared registers and the three declared row classes appears anywhere in this file — checked by extracting every bracketed uppercase token and diffing against the declared set.

---

## §4 — External verification of the numbers

| figure on tape | primary | verdict |
|---|---|---|
| 1962, alt to PCP | Britannica: *"synthesized in 1962 by American scientist Calvin Stevens at Parke Davis Laboratories"*; PMC10620013: ketamine derived from PCP seeking *"an alternative to PCP that retained the anesthetic result without serious…"* | **holds** |
| ~70 % in TRD | Zarate 2006 (NIMH): 71 % response at 24 h. Berman 2000 (Yale): 7 subjects, improvement within 72 h | **figure holds for NIMH only; the Yale half of the sentence is unsupported** |
| within 4 hours | not located in either primary | **not verified** |
| Spravato, TRD | Drugs.com history: first approved **5 March 2019**, esketamine, nasal spray | **holds; molecule misnamed** |
| Spravato, acute suicidal ideation | label expansion, **August 2020** | **holds** |
| the drug clears in minutes to hours | StatPearls: elimination half-life *"typically 2 to 4 hours"*; 91 % over 5 days | **fails as stated** |
| "overwhelming evidence" incl. PTSD | Borgogna 2024: 52 effect sizes / 6 studies / n=221 → *"a small advantage for ketamine over control conditions"* `g = 0.27` (95 % CI 0.03–0.51); bias-corrected `adjusted g = 0.20` (CI −0.08–0.48, **crosses zero**); at 24 h significantly better than **passive** controls (`g = 0.44`) but **not active** controls (`g = 0.24`, CI −0.30–0.78); authors conclude *"placebo is the likely mechanism behind reported therapeutic effects"* | **fails for PTSD, decisively** |

**The PTSD figure is the one that costs the tape most**, because it is the only indication she names where a current meta-analysis concludes the effect is probably placebo. She is not lying — she is repeating a claim at the register of "overwhelming" that the literature has already downgraded. This is the ordinary failure mode of a genre, not a defect of character, and the drop grades the claim, not the speaker.

---

## §5 — Quote gate (mechanical receipt)

**Rail quoted:** the saved canonical flat file `YT_TRANSCRIPTS/7ZBe8wfQKXY_..._2026-12-19.txt` (auto-caption, the only English track), **not** a fresh re-pull.
**Normaliser:** strip `[bracketed corrections]` on both sides, collapse whitespace, delete apostrophes, casefold, tokenise on `[a-z0-9]+`. Spans are split at ellipses and em-dashes and each fragment tested separately; a span whose fragments all hit but are non-adjacent is reported **SPLICED**, not PRESENT.
**Target population:** all `*"…"*` spans in the body **below the H1 and before this section**, plus the §4 table cells that quote a primary — the receipt section itself is excluded, because it quotes its own controls and would otherwise measure its own output.

**Result (final run, after the last body edit):** **96 distinct spans / 107 occurrences → 62 PRESENT contiguous on tape · 0 SPLICED · 0 tape defects.** The remaining **34** are non-tape by construction and are classified rather than counted against the tape:

| bucket | n | what they are |
|---|---|---|
| `[primary-text]` — StatPearls, BJPsych Open, Borgogna 2024, Britannica, Cureus PMC10620013 | **15** | each fetched and gate-tested against its own page text; **15/15 PRESENT** |
| `[house-file]` — `tms_ketamine…`, `wetware_polycomputing…`, `CANON_INDEX.md` §22/§23 | **6** | each gate-tested against the house file it names; **6/6 PRESENT** |
| metadata | **8** | video id, channel name ×2, channel-name grep token, three `en-*` language codes, and the video title `Here's Everything You Need to Know` |
| house-quote ellipsis fragments and the author's own label | **4** | `Forces … to regain`, `forces … to regain`, `the goal moved`, `self-model offline` — fragments of quotes already counted above, plus one scare-quote label of mine |

**Combined primary/house gate: 21/21 present, 0 missing** (`gate_primary.py`, run against the saved page files, not search snippets — the Britannica, Drugs.com and Cureus pages were fetched for this pass specifically because their earlier wording came from search results). House-file quotes are matched under the same normaliser with markdown emphasis and nesting quotes stripped; the two `—`-joined house lines are compared that way, so their dashes and inner quotation marks differ from the source files by normalisation, not by paraphrase.

**Quote defects caught and fixed before filing: 3.** (1) A `wetmane_polycomputing` typo in a control line. (2) A house quote dragged a `**bold**` and a parenthetical `("fast mode")` inside the quotation marks — shortened to the exact literal prefix. (3) A §4 cell and one falsifier quoted *my own* compression of C12 as if it were the tape, and both were rewritten as paraphrase.

**Controls, run on the same normaliser.**
- POSITIVE (must hit): `a reset button that can magically pull you out of a deep funk` → **HIT at [0:29]**.
- NEGATIVE, source-specific (must miss): `ketamine blocks NMDA receptors on GABAergic interneurons` → **MISS**. This is the house's own formulation from `wetware_polycomputing` lineage and it is *exactly* what a confirmation-seeking reading would import; it is not on the tape.
- NEGATIVE, source-specific (must miss): `ketamine-induced cystitis` → **MISS**.

**Repeats on the tape (the rule asks):** exactly one gated phrase occurs more than once — `I'm not going to lie` (×2, at [6:56] and [7:17]). Every other gated phrase occurs once. There is no cold-open montage on this video, so the duplicate-stamp trap does not apply.

---

## §6 — EILT mapping, with friction

EILT = **Emergent Informational Ledger Theory** (house coinage; the v10 synthesis is `drops/eilt_master_synthesis_v10_2026-09-16.md`). The mapping below is made only where a specific correspondence exists. It is not a cosmology map — this tape has no cosmology — and I have not hung one on it.

| # | class | the tape says | EILT / house says | where the analogy breaks |
|---|---|---|---|---|
| **R1** | **`[CRITICAL DIVERGENCE]`** | *"it goes after the main brake pedal in your brain, an inhibitory neurotransmitter called GABA"* [2:58]; *"Ketamine can ease GABA's brake on neurons"* [3:25] | House ketamine canon: *"Ketamine selectively blocks NMDA receptors on GABAergic inhibitory interneurons"* (`tms_ketamine_consensus_vs_veto…2026-10-03.md` §4); *"Ketamine blocks NMDA receptors on cortical interneurons, severing the top-down precision weighting on bodily sensory signals"* (`wetware_polycomputing…2026-10-01.md` §C). StatPearls: *"a noncompetitive N-methyl-D-aspartate (NMDA) and glutamate receptor antagonist"*. | **They disagree about the target.** The tape puts the drug's action **on GABA**; the house and the pharmacology put it **on the NMDA receptor**, with the GABA change downstream. The downstream chain both narrate (glutamate surge → BDNF → mTOR → synaptogenesis) is identical, so **the agreement is downstream and the divergence is at the receptor** — precisely the place a resonance read would not look. `NMDA` appears **0 times** on this tape. **Therefore: this video is not corroboration of the house's NMDAR leg, and must not be cited as such.** It is a demonstration of how cleanly the house's own conclusion can be reached without its premise. |
| **R2** | **`[CRITICAL DIVERGENCE]`** | the same intervention, in a system that was *"actually doing really well in life"* [8:52], produced *"less capable and deeply insecure about my work"* [0:40] for six weeks, and *"the goal was never really met"* [10:46] | House annealing model: the plasticity window is *"an accelerated state transition — a biological 'hard reset' that forces an ungrounded, rigid system to regain plastic, adaptive self-organization"* (`wetware_polycomputing…2026-10-01.md` §C); the flattening of the landscape is stated as restorative. | **The house model has a sign; the source has none.** "Forces … to regain" presumes the system was stuck and the window corrects it. The tape's case had no stuck system to correct, and the window made it worse. The claim that must be narrowed: the window is a **capacity with no intrinsic valence**, and its sign is set by the initial state — which is a real disagreement, not a refinement, because it removes the word "forces". |
| R3 | `[DIVERGENCE]` (source stronger) | *"there was one very specific unhealthy thought pattern that I had before I went into ketamine treatments. And I'm just now realizing that that is completely gone."* [11:12]–[11:19] | §23: *"THE LEDGER RECORDS WHETHER THE GOAL MOVED"* — the one thing a local observer cannot determine about itself. | **This change had no goal written down.** She did not target that pattern, did not measure it, and only noticed its absence months later. The ledger can book "the goal moved"; it can hold **no record of a goal that was never filed**. So the strongest result of her self-experiment is the one the formalism cannot represent — a deletion with no commit. |
| R4 | `[DIVERGENCE]` | *"those gambling pathways literally just atrophied from disuse"* [10:08] | The house value function prices a pathway by **attested commit** (`informational ledger — "Physical events are write-operations"`); nothing decays. Canon §24 (following F35) requires the ledger to record **failures and abandoned attempts**. | **Atrophy is not an abandoned attempt — it is an absence of writes.** A pathway that was never used and a pathway that never existed are the same record. The source names a mechanism (use-it-or-lose-it decay) that the ledger model structurally cannot express, which bounds the ledger's claim to be a complete account of what a substrate knows. |
| R5 | `[CONVERGENT]` | *"So it opens a transient window of brain malleability. What you do within that window and whether your brain actually needs structural disruption and regrowth can dictate the outcome."* [12:03]–[12:13] | F30 (§22): *"servos restore too — distinction is whether the restoration point was CHOSEN (externally fixed setpoint) or FOUND (emerges from coupling, robust across initial conditions)"*. | Converges **operationally and only operationally**: the drug supplies capacity, the setpoint comes from clinic + psychotherapy + her own intent. She offers no setpoint theory and would not recognise the vocabulary. **Non-independent in the sense that matters** — both are popularised predictive-processing — so this row is recorded as *agreement about the division of labour*, not as evidence for the house. |
| R6 | `[CONVERGENT]`, demoted | the DMN *"unplugs"* and the *"harsh inner narrator"* goes offline [5:10]–[5:15] | house "self-model offline" / Markov-blanket decoupling | Demoted to **not evidence**: both sides are repeating the same textbook popularisation. Convergence here is a shared ancestor, not a shared measurement. |

**Friction summary: 6 rows — 2 `[CRITICAL DIVERGENCE]` (R1, R2), 2 `[DIVERGENCE]` (R3, R4), 2 `[CONVERGENT]` (R5, R6, the latter explicitly demoted).** `grep -c CRITICAL` on this file returns **6 lines**, only two of which are divergence rows (R1, R2 at lines 177–178); the other four are the frontmatter legend, the §3 count line, this summary line and the §10 tag gate. **The count of true divergence rows is 2**, and both are named.

---

## §7 — Verdict

**Strongest point — the tape's own null result, and it is worth more than the explainer around it.** A physician with no depression, no anxiety and a documented history of deliberately rewiring her own behaviour took the drug expecting to become more capable and creative, and reported the opposite for six weeks, with a defined endpoint (*"I remember the moment I felt normal 6 days after my last ketamine treatment"* [10:52]) and an honest base-rate caveat of her own (*"I actually don't think it's very common"* [11:06]). Canon has no other first-person account of a **non-indicated** subject, so this is the first datum in the corpus that constrains what the plasticity window does when there is nothing wrong with the system it opens in. That is a genuine contribution and it is why the video is worth filing at all.

**Weakest joint — the mechanism section has no receptor in it.** The single fact that both the pharmacology literature and the house's own ketamine canon rest on — non-competitive NMDA antagonism — is absent from a video titled "Here's Everything You Need to Know", from a speaker who says *"I like to know how things work"* [12:32] and *"being a doctor, I know how it helps people"* [0:19]. She reaches the correct downstream story (glutamate → BDNF → mTOR → synaptogenesis) by a route that misnames the target as GABA. The explainer is fluent, confident, and **structurally incomplete at exactly the joint its title promises**, which makes it a more useful specimen than a wrong one: it shows that a correct conclusion can survive the loss of its premise, and that no listener without the receptor already in hand could tell.

**Secondary finding, and the one with the highest stakes:** *"overwhelming evidence"* is true for depression and false for PTSD, where the current meta-analysis reports a small effect that vanishes under bias correction and concludes placebo is the likely mechanism. A physician repeating "overwhelming" about PTSD is doing what the genre does; the drop records it because a patient reading this video would reasonably come away believing the PTSD evidence is as strong as the depression evidence.

---

## §8 — Falsifiers

- **F-7ZB-1 (house-facing).** If the plasticity window is a capacity with no intrinsic sign, then an open-label series in **healthy** volunteers should show bidirectional change with a mean near zero and increased variance in self-rated capability. If healthy-subject cohorts instead show a **reliable** improvement, R2 is wrong and the house's "forces … to regain" framing survives. Currently n=1 in canon; this is the measurement that would settle it.
- **F-7ZB-2 (house-facing).** R4 claims atrophy-by-disuse is unrepresentable in the ledger. That is falsified if some house artifact already models decay (a weight, a half-life, a timeout). Grep of the drop tree for a decay term in the ledger's value function is the check; if one exists, R4 is a restatement and should be demoted.
- **F-7ZB-3.** The tape's mechanism is falsified as a *description of ketamine* by any primary stating the target receptor. Already fired: StatPearls. Retained because the *class* of error (downstream-convergent, upstream-divergent) is the reusable part.
- **F-7ZB-4.** "Overwhelming evidence … PTSD" is falsified by a meta-analysis reporting a bias-corrected effect whose CI crosses zero. Already fired (Borgogna 2024). Would be un-fired by an RCT showing superiority to an **active** control.
- **F-7ZB-5.** C12's claim that the drug leaves the body in a couple of hours is falsified by a measured elimination half-life exceeding it. Already fired (2–4 h; 91 % over 5 days).

---

## §9 — What this adds, and what it does not

**Adds.** (1) The corpus's first non-indicated first-person outcome, with a stated endpoint. (2) A clean specimen of **downstream convergence masking upstream divergence** — the house's own conclusion reached without the house's premise — which is the failure mode the Friction Rule exists to catch, observed in the wild. (3) An unrepresentable case for the ledger (R3: a change with no filed goal). (4) A bound on the annealing framing (R2: the window has no sign). (5) A worked example of "overwhelming evidence" being true for one indication and false for another in the same sentence.

**Does not add.** No new pharmacology, no new phenomenology of the dissociative state that canon lacks (the `wetware_annealing` and `tms_ketamine` drops already hold it at higher resolution), no cosmology, no EILT mechanism. **This is not a theory contribution; it is a constraint and a null result.** The `[RIFF]` register is declared and used exactly once, on C23, because the tape does not support more riffing than that.

**Not citable for:** that ketamine acts on GABA as its primary target; that the relief window is ~3–14 days (tape garbled); that psychotherapy raises "success rates" to a stated level; that Spravato is "ketamine"; that ketamine is FDA-approved for depression; that the evidence for PTSD is overwhelming; that her experience is typical (she says it is not); her credentials beyond self-report; any house claim about NMDAR antagonism, annealing, or the ledger.

---

## §10 — Receipt

**DEDUPE:** NEW — unanchored id sweep of `drops/`, `drops/.superseded/`, `YT_TRANSCRIPTS/` = 0 hits (exit 1) at three points: pre-pull, pre-write, post-write. `CANON_INDEX.md` `grep -c` = 0. Channel and author = 0 files. Topic-near drops listed in §0 and cross-read; this drop is scoped against them.

**FILES WRITTEN:** 3 transcript files + this drop + 1 index row.
- `YT_TRANSCRIPTS/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_everything_2026-12-19_timestamped.txt`
- `YT_TRANSCRIPTS/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_everything_2026-12-19.txt`
- `YT_TRANSCRIPTS/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_everything_2026-12-19_raw.json`
- `drops/7ZBe8wfQKXY_this_is_not_covered_froese_ketamine_2026-12-19.md`

**QUOTE GATE:** **96 distinct spans / 107 occurrences; 62 PRESENT contiguous on the saved tape, 0 SPLICED, 0 tape defects; 34 non-tape spans all classified in §5 (21 primary-and-house quotes, gate-tested separately at 21/21 present; 8 metadata; 1 title; 4 fragments and labels).** Controls: POSITIVE hit, two source-specific NEGATIVES miss, run before any count was believed.
**`canon_drop_lint.py`:** **CLEAN — 14 patterns checked, exit 0.**
**Tag gate:** 23 claim rows; registers `[EST]` 16 / `[HYP]` 4 / `[A]` 1 / `[POETIC]` 1 / `[RIFF]` 1; friction rows 2 `[CRITICAL DIVERGENCE]` / 2 `[DIVERGENCE]` / 2 `[CONVERGENT]`. No invented tag. `grep -c CRITICAL` on this file returns **6** lines (frontmatter legend, §3 counts, R1, R2, §6 summary, this line) — **the true divergence-row count is 2**, and both are named in §6. **Index backup:** `CANON_INDEX.md.bak-20261219-7ZBe8wfQKXY` (2,773,841 B, md5 `82f6a2a87a3543148a0699f0e91bdf1e`, identical to the pre-edit live file at backup time).

**Local only** — no GitHub push, no NotebookLM ingest, no rclone/Drive mirror, no TTS, no outbound send. 0 pre-existing Canon artifacts modified other than the index append.
