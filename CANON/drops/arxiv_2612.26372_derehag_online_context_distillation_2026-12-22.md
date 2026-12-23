---
canon_id: CANON-2026-12-22-DEREHAG-ONLINE-CONTEXT-DISTILLATION
drop_date: 2026-12-22
title: 'Online Context Distillation — a real masked-attention ridge trick, an abstract that sells a kernel the repo does not contain, and no path from here to a SOUL.md adapter'
author: 'Jesper Derehag'
affiliation: 'MidBrain AI'
source_class: 'Independent single-author arXiv preprint (cs.LG, arXiv:2612.26372v1, submitted 16 Dec 2026, 22 pp, 5 figures, 12 tables), NOT peer reviewed, plus a public MIT-licensed code/results repository. No institutional review, no independent replication, no venue. The paper is CC BY 4.0 per the arXiv abs page; the repository MIT covers code only and explicitly excludes the manuscript, figures, datasets and recorded results.'
url: https://arxiv.org/abs/2612.26372
repo: 'github.com/MidbrainAI/online-context-distillation — created 2026-12-16T10:14Z, last push 2026-12-17T14:40Z, 3 commits, 0 tags, 0 releases, 3 stars, 0 forks, 163 blobs, 5,146 KB. Contains experiments, data fixtures, recorded results and paper source. Contains NO CUDA, Triton or PTX source of any kind.'
pdf_artifact: /data/SecondBrain/Canon/refs/papers_2026-12-23/derehag_2026_online_context_distillation_2612.26372.pdf
text_artifact: /home/godsend/.hermes/profiles/dion/cache/scratch/papers_20261223/derehag_2026_online_context_distillation_2612.26372.txt
text_extraction: 'Plain-text extraction, 1,442 lines / 14,406 words / 22 pages, sha256 prefix d84c322a37c7. The extraction interleaves the two printed columns on each physical line, so a naive substring test fails on most multi-line body spans. All quotes below are gated against this file under a declared de-interleaving normalisation (see §7), not against the arXiv HTML. Normalisation: case-fold; whitespace collapse; apostrophes deleted; hyphens, en dashes and em dashes deleted; column cells reassembled per §7. Nothing else.'
epistemic_registers: 'DEM = read in the fetched paper text or fetched repository artifact · REP = reported by the source or a cited primary, not re-measured here · HYP = argued hypothesis, definition or design position · SPEC = forecast or projection · A = analogy. Untagged prose is analysis. Friction labels are not registers: [CRITICAL DIVERGENCE], [DIVERGENCE], [CONVERGENT].'
verdict_vocabulary: 'SUPPORTED / OVERSTATED / MISATTRIBUTED / UNVERIFIED — one per claim, judged against the text and the fetched artifacts, not against plausibility. SUPPORTED means the artifact says what the claim says and, where checkable, the number re-derives; it does not mean the interpretation is right.'
quote_gate_target: 'The extracted PDF text at text_artifact. §7 is the receipt and is excluded from the gate population. Paper quotes are marked with angle quotes (U+00AB/U+00BB) so the gate can pick them out of prose.'
gate_script: /home/godsend/.hermes/profiles/dion/cache/scratch/papers_20261223/quote_gate_derehag.py
status: 'Working drop. Local only — no GitHub push, no NotebookLM, no rclone, no audio, no outreach, no contact with the author. CANON_INDEX.md deliberately NOT edited; the ready-to-append row is returned to the parent for an atomic three-way append.'
dedupe_verdict: 'NEW SOURCE. 0 Canon files match “online context distillation”, “derehag”, “2612.26372”, “Doc-to-LoRA” or “doc2lora” (grep -ril over drops/ + CANON_INDEX.md). The adjacent idea — context compressed into adapter weights — is present in Canon only as Gene’s own USER.md note about LoRA post-training “to reduce mind-brain friction”; this is its first external engineering treatment.'
setup_verdict: 'NO-GO for the stated goal (distil SOUL.md + MEMORY.md into a LoRA on the Colab T4). PILOT-ON-COLAB is defensible only as a narrow mechanism probe at 4B/≤2K with the direct-update path, and it cannot answer the persona question because the paper’s own factual-document arm is a 0.252-vs-0.652 failure. Hosted frontier lanes: NO-GO by construction.'
---

> **Instrument warning, standing rule.** This drop reads one preprint, one arXiv abs page, one repository tree (163 blobs), five source files from that repository, one recorded-results JSONL, the three model configs used for the memory arithmetic, and one upstream library README. It can establish what the text says, whether the repository contains the thing the abstract names, whether the headline number re-derives from the archived JSON, and whether the memory figures are arithmetically coherent. It cannot establish that the method works on any workload outside the four single-turn task families tested, that it survives a document change, or that it is a route to a persona adapter. No claim below is upgraded because the source sounds like us — it mostly does not.

# Canon Drop — Derehag, *Online Context Distillation* (December 2026)

**Date:** 2026-12-22 · **Filed by:** Dion
**Source:** Jesper Derehag (MidBrain AI). *Online Context Distillation: Learning from a Single Forward Pass.* arXiv:2612.26372v1 [cs.LG], 16 Dec 2026, 22 pp. Preprint, not peer reviewed. Code and recorded results at `github.com/MidbrainAI/online-context-distillation` (MIT, code only).

**What this is, in one paragraph.** A serving-systems paper with one genuinely good idea and one bad sentence. The idea: when a document sits in the prompt across many requests, the attention pass you are already running contains the information needed to fit a small correction that reproduces the document's effect — mask the document keys, renormalise, take the block-wise residual as a ridge target, and learn an attention-output adapter with no backprop, no replay buffer and no second training pipeline. On three Mistral classification tasks this recovers 81.6% against 81.9% in-context, and I re-derived both numbers from the repository's own JSON. The bad sentence is in the abstract: it attributes the result to «a fused kernel», and the paper's own Future Work says fusing into FlashAttention is not done yet, the repository contains no kernel source at all, and the implementation makes two or three extra calls to stock `flash_attn_varlen_func` per layer. Everything downstream of that sentence — the ~4% overhead, the break-even at 3 requests, the 80 MiB adapter — is real arithmetic about a *recording* path, not about a fused update path.

---

## §0. Dedupe and what is actually new

Dedupe run before drafting: `grep -ril` over `drops/` and `CANON_INDEX.md` for “online context distillation”, “derehag”, “2612.26372”, “Doc-to-LoRA”, “doc2lora” → **0 hits for all five**. First filing.

Read and cited rather than re-derived:

- `drops/training_not_encoding_irreducibility_framework_2026-10-05.md` — the reducible/irreducible split and the corrected claim (“Irreducible things must be GROWN. Reducible things must be ENCODED.”). This paper is a live test of where a *static invariant* (a document) gets assigned.
- `drops/glanzman_intracellular_memory_storage_tzF9C2o1N8c_2026-11-11.md` — R1 already puts pressure on “the weights are the ledger”. This paper makes the weights get written *during the turn*, which is one step further.
- `USER.md` line 499 (Gene, 2026-11-23): open to post-training a local model “to reduce ‘mind-brain friction’ between base weights and the ledger”. That is the actual request this paper is being evaluated against, and it is a request about a *ledger*, not about a document.

### 0.1 New vs restated

| item | where it already sits | what this source does with it | verdict |
|---|---|---|---|
| **Learn an adapter from the serving pass, targets from masked attention** | not in Canon | the load-bearing new mechanism; ridge on the block-wise residual, no backprop | **NEW** |
| **Per-document adapter as a KV-cache substitute** | not in Canon | the engineering frame: 80 MiB of weights instead of ~1 GiB of prefix | **NEW** |
| **Online ridge / Gram-matrix accumulation (RanPAC lineage)** | not in Canon | restated and correctly credited to McDonnell et al. | **RESTATED** |
| **Attention-Patching (Woo et al. 2026) as the offline parent** | not in Canon | the paper’s own closest baseline and its honest comparator | **NEW TO CANON, EXTERNAL** |
| **Context distillation (Askell, Snell)** | not in Canon | the lineage it is trying to delete the training pipeline from | **RESTATED** |
| **“Compile context into weights” as the house’s friction-reduction plan** | `USER.md:499` | first external evidence about whether that plan works on a *factual* document | **NEW, AND IT POINTS THE WRONG WAY** |

**The blunt answer.** New: the masked-attention ridge target, and the per-document adapter-as-cache economics. Restated: online ridge, context distillation, Attention-Patching. The paper’s novelty claim is narrow and real; the abstract’s novelty claim is wider than the artifact.

---

## §1. What the paper actually shows, in order

| § | what happens | register |
|---|---|---|
| 1 | Poses three RQs: can it learn from serving passes, is it cheaper, how much VRAM. Names the document as a fixed prefix reused across requests | HYP |
| 2 | Related work: prefix caching, context distillation, Attention-Patching, Linear Task Vector, RanPAC, test-time training | REP |
| 3.1 | Derives the target: mask document keys, renormalise remaining attention, residual = what the document contributed. Two accumulation rules (ridge vs direct low-rank update) | DEM (derivation) |
| 3.1.3 | One-way switch to adapter serving when token agreement averages ≥0.9 over five checks | DEM |
| 3.2 | 3 instruction-tuned models, 12 classification tasks, GSM8K, CommonGen, 6 Super-NaturalInstructions tasks, SQuAD; 58 run directories | DEM |
| 4.1 | 81.6% vs 81.9% on three Mistral classification tasks; rank 256 within 1% of dense; SQuAD 0.252 vs 0.652; GSM8K direct updates 26–38% vs 42% | DEM |
| 4.2 | 19.2% / 25.3% GPU-time saving over 250 requests; break-even 10 and 15 requests for ridge, 3 for the 20-layer direct update; 4.00 GiB ridge state vs 128–160 MiB direct | DEM |
| 4.3 | vLLM under load: −3.6% at 4K/concurrency 1, +26.6% at 64; 488 MiB and 1,019 MiB KV per document vs ~80 MiB adapter | DEM |
| 5.1–5.3 | Pay-off conditions, threats to validity, and future work — including the admission that the fused kernel is future work | HYP + DEM |
| A | Draws, regularization, rank/layer sweeps, SQuAD variants, timing protocol, cost projection | DEM |

The paper is honest in §5.2 and §5.3 to a degree that makes the abstract's framing harder to excuse, not easier: every qualifier that defeats the headline is printed in the paper, several pages after the headline.

---

## §2. Claim inventory

Verdicts judge the claim as written against the text and the fetched artifacts. “Paper” = the PDF text; “repo” = the fetched GitHub tree and files; “JSON” = a recorded-results file in the repo.

| # | claim as written | anchor | register | verdict |
|---|---|---|---|---|
| C01 | «reaches 81.6% accuracy with 10% document-free passes, compared with 81.9% with the document in-context» | p1, Abstract | DEM | **SUPPORTED** — re-derived from `cd-prox4-mistral-20261207-032544/online.s0.jsonl`: final TREC 0.760, CommonsenseQA 0.720, SST-2 0.968 → mean 0.8160; in-context 0.766 / 0.738 / 0.954 → 0.8193. At 50 requests 0.752 / 0.714 / 0.960 → 0.8087, matching the paper's 80.9%. |
| C02 | «we learn the adapter using predominantly a single forward pass» | p1, Abstract | DEM | **SUPPORTED, QUALIFIED** — true for the masking-only path; the 81.6% headline used a 10% document-free pass rate plus teacher-forced replay for the generation curves: «For the generation-transfer curves, we replayed the query and its generated answer in a separate forward pass using teacher forcing.» The paper says so in §5.2. |
| C03 | «without labeled answers or a separate training pipeline» | p1, §1 | DEM | **SUPPORTED** — targets are the attention residual; the in-context model's own answer stands in for the label. |
| C04 | «By using a fused kernel we are able to simultaneously perform inference with the document in-context but doing direct adapter updates» | p1, Abstract | DEM | **MISATTRIBUTED** — there is no fused kernel. §5.3: «Our implementation reuses vLLM's existing FlashAttention kernel [Dao, 2024] to compute the masked attention output. This requires additional kernel calls during recording.» The repo has 0 `.cu` / `.cuh` / `.ptx` / Triton files in 163 blobs; `vllm_fork/ocd.py` imports and calls `flash_attn_varlen_func` two or three times per layer. |
| C05 | «our fused kernel cost ≈ 4% more compute than the pure inference pass on vLLM» | p1, Abstract | DEM | **SUPPORTED AS A NUMBER, MISATTRIBUTED AS A CAUSE** — measured 285.7 vs 296.5 tok/s at concurrency 16, a 3.6% throughput reduction (3.8% more GPU time per token), and the paper models 7% overhead through the document lifetime. The measurement: «vLLM generated 285.7 tokens/s while fitting the adapter on 70 requests, compared with 296.5 tokens/s». That is the cost of *recording*, not of a fused update. |
| C06 | «26.6%-46.9% cheaper than a statically KV-cached document» | p1, Abstract | DEM | **OVERSTATED BY OMISSION** — both figures are concurrency 64 only, and the paper says so: «At 64 concurrent requests the adapter saves 26.6% of GPU time per request at 4K and 46.9% at 8K.» At concurrency 1 the same table reads −3.6% at 4K (the adapter is *slower*) and +2.8% at 8K. §4.3 says it plainly: «When serving one request at a time, Mistral consumes nearly the same GPU time with either the cached document or the adapter». |
| C07 | «75.5%-90% cheaper under more realistic production cache-hit scenarios» | p1, Abstract | SPEC | **SUPPORTED AS A PROJECTION** — arithmetic on assumed full-prefix hit shares of 62% and 54% taken from Wang et al. 2025, plus a modelled 7% recording overhead. Not a measurement; the paper labels it a projection in Table 4 and §5.1. |
| C08 | «the training is breaking even already at 3 requests after the switch» | p1, Abstract | DEM | **OVERSTATED** — 3 is the best cell in Table 3: rank-256 direct update, first 20 layers, GSM8K. Accumulated ridge needed 10 (Mistral) and 15 (Qwen). Table 10's recording-only estimate needs 81–364 further requests when the prefix stays cached. One configuration's floor is presented as the method's. |
| C09 | «our LoRA adapter uses about 80 MiB VRAM, as compared to about 1 GiB KV-cache for a 8K token document» | p1, Abstract | DEM | **SUPPORTED** — and arithmetically exact. 2 factors × 4096 × 256 × 2 bytes × 20 layers = **80.0 MiB**. KV measured at 488 MiB (4K) and 1,019 MiB (8K). Note the 80 MiB is the 20-layer figure; the same adapter over all 32 layers is 128.0 MiB by the same arithmetic. |
| C10 | «At rank 256, the absolute difference in mean classification accuracy from the dense fit is at most 1% on all 3 models» | p9, §4.1 | DEM | **SUPPORTED** — Table 8: 76.8 / 76.2 / 75.7 at rank 256 vs 77.7 / 76.0 / 75.7 dense. |
| C11 | rank-256 direct fitting on GSM8K reaches «gave 26–38% accuracy across 3 update settings» against 42% for truncating a dense fit | p10, §4.1 | DEM | **SUPPORTED, AND IT IS A NEGATIVE** — the paper reports it. This is the clearest evidence that the direct-update path degrades on free-form multi-step generation while it holds on classification. |
| C12 | On SQuAD, «Fitting an adapter with masking alone improves this to 0.252, well below the 0.652 achieved with the article in context» | p9, §4.1 | DEM | **SUPPORTED** — the single most important number in the paper for us, and the abstract does not mention it. Factual-document QA recovers roughly 7% of the no-document→in-context gap (0.220 → 0.252 of 0.220 → 0.652). |
| C13 | «We fit a single adapter for each document using one of two update rules» | p4, §3.1.2 | DEM | **SUPPORTED** — one adapter per document, selected by adapter identifier in the engine. |
| C14 | Documents can be added or removed without refitting the others | p13, §5.3 | HYP | **UNVERIFIED** — stated as future work, not implemented: «the service could add or remove individual documents without refitting the other adapters». No experiment, no code path. `rollback` and `revert` appear 0 times in the paper. |
| C15 | Forgetting under continued learning | p13, §5.3 | HYP | **UNVERIFIED** — the paper names it as an open question it did not measure: «continued learning on one task may cause the adapter to forget what it learned on the others». |
| C16 | The method applies to agent reasoning / multi-turn dialogue | — | — | **UNVERIFIED, AND THE PAPER DOES NOT CLAIM IT** — “multi-turn”, “dialogue”, “conversation” and “agent” each appear **0 times** in 14,406 words. Every task is single-turn with a fixed prefix and a short output (label token, 48–256 generated tokens, or a span). |
| C17 | Token agreement is a sufficient switch criterion | p6, §3.1.3 | DEM | **OVERSTATED BY THE PAPER'S OWN DATA** — the switch fires at ≥0.9 agreement over five checks, yet «Agreement on individual tokens does not guarantee that the generated answers will be equally accurate.» Qwen agreed and still fell 95.1% → 87.5%. |
| C18 | Accumulated ridge needs 4.00 GiB; direct updates need 128–160 MiB | p11, §4.2 | DEM | **SUPPORTED** — 4.00 GiB re-derived exactly as 2 × 4096² × 4 bytes × 32 layers = 4.00 GiB for Mistral. 128–160 MiB matches the 32-layer rank-256 factor size (128.0 MiB) plus intercept/workspace. |
| C19 | All serving measurements on 1 NVIDIA L40S | p6, §3.2 | REP | **UNVERIFIED** — reported by the source; no L40S access here and not re-measured. The repo README says 48 GB L40S and that “the original GPU environment was not fully pinned”. |
| C20 | Code, data and reproduction instructions are available and the results match the paper | p1 fn1; repo | DEM | **SUPPORTED** — 58 run directories counted in the tree (README claims 58, 51 contributing); the §4.1 headline re-derived from JSON; MIT licence present; data fixtures present; model weights and adapter binaries deliberately excluded. |
| C21 | The paper is open-licensed and citable | arXiv abs | DEM | **SUPPORTED** — arXiv abs page shows CC BY 4.0 for the paper; the repository's MIT covers code only and excludes the manuscript, figures, datasets and recorded results (README, final paragraph). Two different licences for two different objects; do not merge them. |

**Counts: 21 rows — SUPPORTED 13 (C01, C02, C03, C05, C07, C09, C10, C11, C12, C13, C18, C20, C21) · OVERSTATED 3 (C06, C08, C17) · MISATTRIBUTED 1 (C04) · UNVERIFIED 4 (C14, C15, C16, C19).** C05 is counted once, as SUPPORTED-for-the-number, and its causal attribution is carried by C04 rather than double-counted here.

---

## §3. Verification ledger

### 3.1 Paper numbers I re-derived (not taken on trust)

| claim | how | result |
|---|---|---|
| 81.6% vs 81.9% | parsed `cd-prox4-mistral-20261207-032544/online.s0.jsonl`, averaged `buckets.in_context.acc` at the final checkpoint per task under `prox/last+q256+own10` and `in-context` | **81.60% vs 81.93%** — exact |
| 80.9% at 50 requests | same file, `requests_seen=50` | 0.752 / 0.714 / 0.960 → **80.87%** — exact |
| 4.00 GiB ridge state — «On Mistral, accumulated ridge requires 4.00 GiB to store the regression statistics across all 32 layers.» | 2 × d² × 4 bytes × L with Mistral d=4096, L=32 (config.json fetched from HF) | **4.00 GiB** — exact |
| 128–160 MiB direct learning state — «Direct updates reduce the learning state to 128–160 MiB.» | 2 × 4096 × 256 × 2 bytes × 32 layers, plus intercept | **128.0 MiB** — inside the stated range |
| 80 MiB adapter | 2 × 4096 × 256 × 2 bytes × 20 layers | **80.0 MiB** — exact |
| 58 run directories | counted `tree` entries at depth 2 under `experiments/results/` | **58** — exact |
| 12 tables, 5 figures | arXiv abs page comment field | **12 tables, 5 figures, 22 pages** — exact |
| 0 kernel files | filtered 163 blobs for `.cu`/`.cuh`/`.ptx`/`.triton`/“kernel” | **0** — exact |

### 3.2 Repository check (read-only; no code executed)

| check | finding |
|---|---|
| Licence | MIT (`LICENSE`, “Copyright (c) 2026 Online Context Distillation contributors”), **code only**; README excludes manuscript, figures, datasets, recorded results. Paper itself CC BY 4.0. |
| Actual files | 163 blobs: `experiments/` (16 scripts, 10 data fixtures, 58 result dirs), `paper/` (tex, pdf, bbl, bib, 5 figure PDFs), `experiments/vllm_fork/` (6 Python files), `pyproject.toml`, `uv.lock`, `CITATION.cff`. |
| Does the fused kernel exist? | **No.** No CUDA/Triton/PTX source. `vllm_fork/ocd.py` docstring: “the backend calls `record` right after its kernel call. For every query row it gets the attention output without the context keys from two more calls to the same kernel”. It imports `from vllm.vllm_flash_attn import flash_attn_varlen_func`. `apply.py` patches vLLM **by exact source-string replacement** in `v1/attention/backends/flash_attn.py` and `v1/worker/gpu/model_runner.py`. |
| GPU / stack required | README: “We used NVIDIA L40S GPUs (48 GB each). Some configurations use two GPUs, either for parallel shards or to keep the statistics on `cuda:1`.” `pyproject.toml`: Python `>=3.11,<3.12`, `torch==2.6.0`, `transformers==4.53.3`, engine group `vllm==0.34.0`; the engine and experiment groups are declared **mutually conflicting** by design. README: “the original GPU environment was not fully pinned”. |
| Do scripts match the tables? | The paper-to-run index maps every table to named run directories, and the one cell I checked re-derives exactly. Timing tables (3, 4, 10, 12) are aggregates whose raw logs the README says survive only as aggregates for the engine-fitting runs. I did not re-derive any timing number. |
| Reproducibility shape | The vLLM path is a **source-patch fork against one exact vLLM version**, not a plugin. It will break on any other version, and it is the only path that produces the serving numbers. The PyTorch path (`run_online_cd.py`) is the one that produces the accuracy tables and does not need the patch. |

**Upstream constraint that decides the T4 question.** The implementation's recording path is FlashAttention-based. The FlashAttention README states the supported hardware: “Ampere, Ada, or Hopper GPUs (e.g., A100, RTX 3090, RTX 4090, H100). For Turing GPUs (T4, RTX 2080), see the separate flash-attention-turing repo, which supports a core subset of FlashAttention features on Turing”, and “bf16 requires Ampere, Ada, or Hopper GPUs”. The T4 is Turing (sm_75). This is a *reported* constraint from the upstream project, not something I measured on a T4.

### 3.3 What I did not run

- **No model, no GPU, no vLLM.** No accuracy or throughput number in this drop is mine except the re-derivation from archived JSON and the memory arithmetic.
- **No `rerun.py`.** I did not download weights; the repo excludes them and the L40S is not on this host.
- **No patch applied to any vLLM install.** `apply.py` was read, not executed.
- **No independent check of the 62% / 54% cache-hit rates** beyond noting they are cited to Wang et al. 2025.

---

## §4. APPLIED SETUP EVALUATION — can we use this?

Gene's question, restated exactly: can this improve our setup — Nitro (GTX 1050 4 GB), Dell Latitude 7455 (Snapdragon X Elite, 31 GB, no CUDA), Colab Pro+ T4 (12.67 GiB, the active post-training lane), Razr/Fold running Qwen3.5-9B GGUF, and interactive chat on hosted frontier APIs we do not control?

### 4.1 (a) Colab T4 → SOUL.md + MEMORY.md into a LoRA on a 4B–7B model

Four hard blockers, in order of decisiveness.

**1. The paper's own factual-document result is the one that governs our document.** The 81.6% lives on TREC / CommonsenseQA / SST-2 — label-token scoring over a document of demonstrations, where the same task recurs and the candidate set is 2–6 tokens. SOUL.md + MEMORY.md is not that. It is the SQuAD/instruction regime: a factual/definitional passage, heterogeneous queries, different facts wanted each time. There the paper measures **0.252 vs 0.652** token F1, i.e. the adapter recovers about 7% of the gap between no document and in-context. The paper's own diagnosis is the right one: successive questions «may concern entirely different facts», and only 26.9% of held-out questions shared a normalised answer with a fitting question. A persona/memory document is a *coverage* problem, and this method is a *procedure* learner.

**2. 7B cannot fit; 4B only on the direct-update path.** Measured arithmetic (HF configs fetched: Mistral-7B d=4096/L=32, Qwen3-4B d=2560/L=36):

| | fp16 weights | ridge statistics | KV @2K | verdict on T4 (12.67 GiB) |
|---|---|---|---|---|
| Mistral-7B | 13.49 GiB | 4.00 GiB | 0.25 GiB | **impossible** — weights alone exceed the card |
| Qwen3-4B | 7.49 GiB | 1.76 GiB | 0.28 GiB | accumulated ridge marginal at best (9.5 GiB before activations, CUDA graphs and vLLM workspace); **direct update is the only sane path** (90 MiB of factors at rank 256 over 36 layers) |

Add the Turing constraint: no bf16, and FlashAttention-2's supported set excludes the T4. The repo's engine path — the one that produces every serving number — is written against `vllm==0.34.0` internals and `vllm.vllm_flash_attn`. On a T4 you would be running the PyTorch path (`run_online_cd.py`), which produces the accuracy tables and none of the cost tables.

**3. Sequence length and document size are on the small side of our material.** The timed streams use a prefix of «about 3,600–3,900 tokens»; the vLLM benchmarks use 2,048 / 4K / 8K. A SOUL.md + MEMORY.md push layer at 4K–8K is inside the tested range — that part is fine. What is not tested is a *growing multi-turn transcript*: every request in the paper is independent and single-turn, and 0 occurrences of “multi-turn”, “dialogue”, “conversation” or “agent” appear in the text. Our interactive lane is exactly the shape the paper never runs.

**4. Colab is the wrong lifecycle.** The method needs a stable stream of ≥70 requests against one fixed document, then a one-way merge into the weights, then continued serving. A preemptible notebook is the opposite of that. Even if it fit, the artifact you would produce is a merged checkpoint, not a reusable adapter you can attribute, diff or revoke.

### 4.2 What happens when the document changes (the question the abstract never answers)

- **One adapter per document.** «We fit a single adapter for each document» — so a *changed* document is a *different* adapter, fitted from scratch. There is no incremental update path in the code or the paper.
- **Removal is future work.** Composing adapters by summing weight updates is proposed for Doc-to-LoRA and hoped for here: «the service could add or remove individual documents without refitting the other adapters». Not implemented, not tested.
- **Forgetting is unmeasured.** The paper says continued learning on one task «may cause the adapter to forget» the others and that comparing the two fitting rules under a changing request distribution would help establish susceptibility. That is an open question, not a result.
- **The switch is one-way and heuristic.** ≥0.9 mean token agreement over five checks, then merge. Once merged, the document is gone from the prompt and the correction is in the weights. `rollback` = 0 occurrences, `revert` = 0 occurrences. There is no path back except discarding the checkpoint.
- **And the heuristic does not certify the thing you care about.** The paper's own counter-example: Qwen met the same agreement threshold as Mistral and lost 7.6 points instead of 1.4.

For a *ledger* document that changes when we learn something, this is the wrong data structure entirely: it converts an addressable record into an unaddressable delta, with no per-fact provenance and no revision identity.

### 4.3 (b) Hosted frontier chat lanes

**NO-GO by construction, not by measurement.** On Gemini 4 Neon, Claude Opus/Sonnet 5.6 and DeepSeek we do not get attention weights, cannot patch the serving engine, cannot install a LoRA, and cannot change the KV-cache policy. The method's entire input is the per-layer attention output inside the server. There is no API surface for it. The one transferable idea — "the pass you already ran carries supervision" — is a *provider-side* cost optimisation that would show up as a price change, not as something we can run. Nothing here improves a hosted lane.

### 4.4 (c) Verdict

**NO-GO for the stated goal.** Do not spend Colab units trying to distil SOUL.md + MEMORY.md into a 4B–7B adapter with this method. The blocker is not the GPU, it is C12: the paper's factual-document arm says the adapter recovers ~7% of the gap, and our document is the factual-document case. A T4 port would cost days and would answer a question the paper has already answered negatively.

**PILOT-ON-COLAB is defensible for a different question** — "does the masked-attention ridge target work at all on a 4B model at 2K, in our hands, in one sitting?" — under five preconditions:

1. **Qwen3-4B (d=2560, 36 layers) at fp16, batch 1, ≤2K prefix.** Not Mistral-7B; it does not fit.
2. **Direct-update path only.** Accumulated ridge at 4B is 1.76 GiB of statistics on top of 7.49 GiB of weights; the direct path is 90 MiB of factors.
3. **PyTorch path (`run_online_cd.py`), not the vLLM fork.** The fork is a string-patch against `vllm==0.34.0` internals and will not survive a Colab install; the accuracy tables come from the PyTorch path anyway.
4. **Pick a task where the paper is weak, not where it is strong.** Use the SQuAD-style factual document, not a classification task. If the probe reproduces ~0.25 vs ~0.65, the pilot has done its job by killing the persona idea cheaply.
5. **Pre-register the negative.** The expected result is "works on procedure, fails on coverage". If the pilot instead shows high persona fidelity at 4B/2K, that contradicts the paper's own SQuAD arm and needs a control (shuffled document, no-document baseline) before anyone believes it.

**Not a precondition but a warning:** the pilot's numbers will not transfer to the vLLM cost claims. Those need L40S-class hardware and the exact engine patch.

---

## §5. House mapping and friction

Where the vocabulary overlaps and the commitments do not. The overlap is real but narrow: this paper is a *compression* paper, and the house has a compression thesis, so the temptation to bank it is high.

| # | source says | house holds | verdict |
|---|---|---|---|
| **R1** | The adapter *is* the document's effect: «we can no longer recompute the ridge solution over earlier requests without retaining the accumulated matrix sums» (p5); after merge, only a 128–160 MiB factor pair remains | **Non-rolling ledger**: the record must stay addressable, with provenance, after the turn. `USER.md:499` wants LoRA “to reduce mind-brain friction *between base weights and the ledger*” — the ledger survives the compression | **[CRITICAL DIVERGENCE]** — this method's design goal is to *delete* the record and keep only its behavioural shadow. The one thing it explicitly throws away is the ability to recompute from earlier requests. That is the ledger. A persona adapter built this way cannot answer "which line of MEMORY.md produced this answer", which is the only question the house's ledger exists to answer. |
| **R2** | 81.6% on three classification tasks with a fixed label set; all four task families single-turn and short-output; 0 occurrences of multi-turn / dialogue / conversation / agent | Our use is interactive reasoning over a persona + memory document: heterogeneous queries, long outputs, tool calls, multi-turn state | **[CRITICAL DIVERGENCE]** — the headline is measured on the one regime where the method is strongest (2–6 candidate label tokens, same task recurring) and our regime is the one where the paper's own number collapses to 0.252 vs 0.652. Quoting 81.6% at a house reader is a category error, not an exaggeration. |
| **R3** | The switch is automatic: «service switches when this fraction averages at least 0.9 over the last 5 checks with a fitted adapter» (p6), one-way, no rollback, no attribution, no per-document removal | The house's **commit gate**: a priced, gated, attributable write that can be refused or superseded; `F22` already established that the ledger certifies origin, not validity | **[CRITICAL DIVERGENCE]** — this is an unsupervised weight commit triggered by a token-agreement heuristic that the paper itself shows is not sufficient (Qwen 95.1% → 87.5% at the same threshold). There is no gate, no price, no author, and no way to ask what changed. The Glanzman row said "the weights are the ledger" was under pressure; here the weights become an *unlogged* ledger written by the live turn. |
| **R4** | «We evaluate three types of documents: worked examples, written instructions and factual passages.» (p6); the method grows a fixed document into weights | **Training Not Encoding**: “Irreducible things must be GROWN. Reducible things must be ENCODED.” A document is the *encodable* side — it is already a compact written invariant | **[DIVERGENCE]** — the house's own framework predicts this shape of result: growing a static invariant into weights pays training cost for something that was writable, and the failure mode is “a fluent counterfeit of the thing”. The paper's SQuAD arm is that counterfeit, measured. The method is correctly placed only where the document describes a *procedure* the model must execute (demonstrations, instruction following), which is the irreducible side. |
| **R5** | Targets come from the pass already being run: attention residual, no backprop, no replay buffer, no separate trainer | **"The ledger is the record that computation happened"**; the house's free-lunch line — using a basin is free, explaining it costs full price | **[CONVERGENT, WEAK]** — a genuine independent confirmation that the serving pass carries enough signal to fit from, which is a real cost result (24.4% GPU-time saving on the direct path). It converges on *where the supervision is*, not on *what to keep*. Do not bank it as support for the ledger: the method discards the computation it just used. |
| **R6** | Compression happens *late* — after 70 requests, at the end of the document's useful life, into a rank-256 factor pair | The house's compression instinct (epiplexity, constraint over application) | **[A]** — as plain English this is late compression, and it is the one place the source is house-shaped. I could not find “late compression” as a house term in Canon (0 hits), so this row is an analogy and carries no evidentiary weight. The disanalogy: the house compresses *constraints* (what is forbidden, which transfers); this compresses *a document's effect on one query distribution*, which does not transfer — the paper's own §5.2 says the adapter learns the procedure, not the facts. |
| **R7** | One adapter per document, selected by identifier, merged in place; adapters for different documents are independent | House wants a *record of which document is in force*, with a revision identity | **[DIVERGENCE]** — the engine's adapter identifier is an operational handle, not a provenance record. Two adapters fitted from two revisions of the same MEMORY.md are indistinguishable after merge unless a human kept the mapping outside the system. The house would have to supply that mapping itself, at which point the weights are a cache and the ledger is still doing the work. |

**7 rows: 3 `[CRITICAL DIVERGENCE]` (R1, R2, R3) · 3 `[DIVERGENCE]` (R4, R7, plus R6's disanalogy) · 1 `[CONVERGENT, WEAK]` (R5) · 1 `[A]` (R6).** All three CRITICAL rows cut at the source, not at the house; none of them is softened by the paper's honesty, because the paper agrees with them.

---

## §6. Falsifiers

**F-OCD-1 (the coverage falsifier, house-facing).** Fit a rank-256 adapter on a genuine persona+memory document (SOUL.md + a MEMORY.md snapshot), then evaluate on 100 held-out questions that require facts stated at different points in the document. If token F1 clears 60% of the in-context score, C12's SQuAD result does not generalise to our document class and the NO-GO is wrong. The paper's own SQuAD arm predicts ~7%; a result above 60% would be a genuine surprise and needs a document-shuffle control before belief.

**F-OCD-2 (the fused-kernel falsifier).** Publish or point to a CUDA/Triton kernel that computes the in-context and document-free attention outputs in one pass. If such a kernel exists outside the public repo, C04 becomes a repository-completeness failure rather than an abstract overstatement. As filed: no such artifact exists in 163 blobs, and §5.3 says it does not.

**F-OCD-3 (the break-even falsifier).** Re-run the paired 250-request stream with the prefix held cached throughout and count requests to break even with recording enabled. Table 10 predicts 81–364. If it comes in under 10, C08's overstatement is mine, not the paper's.

**F-OCD-4 (the switching-gate falsifier).** Replace the 0.9 token-agreement rule with a held-out answer-accuracy check on the same streams. If the accuracy-gated switch produces the same switch point on all three models, the agreement heuristic is adequate and R3's "no gate" objection loses its empirical half (it keeps its provenance half).

**F-OCD-5 (the forgetting falsifier).** Fit on document A, then continue the stream on document B without resetting the adapter. If accuracy on A's held-out questions stays within 2 points of a fresh A-adapter, catastrophic forgetting is not a problem here and C15's UNVERIFIED can be retired in the source's favour.

---

## §7. Quote gate — receipt

**Target:** the extracted PDF text, 1,442 lines / 14,406 words / 22 pages. **Population:** every «…» span in the body above this section — **31 unique spans** (31 occurrences; none repeats). The receipt itself is excluded and contains no «» spans. **Normalisation:** case-fold; whitespace collapse; apostrophes deleted; hyphens, en dashes and em dashes deleted; the two printed columns de-interleaved from the flat text (per-line cells split on ≥2-space gutters; single cells assigned by indent; a last-cell view recovers prose pushed right by tables). No ellipsis splicing: every span is one contiguous run under that normalisation. The extracted text interleaves the two printed columns on each physical line, so a naive `in` test on the raw file fails most multi-line spans — that is a property of the extractor, not of the quotes, and it is why the de-interleaving is declared rather than hidden. Six spans (Q01, Q12, Q19, Q26, Q30, Q31) are short fragments quoted to name a specific phrase; they are marked by their length, not hidden.

**Result: 31 spans extracted from the body, 31 present in the source text, 0 missing, 0 spliced.** Positive control and both negative controls below.

| id | anchor | span (verbatim; full string tested) |
|---|---|---|
| Q01 | p1 Abstract | a fused kernel |
| Q02 | p1 Abstract | reaches 81.6% accuracy with 10% document-free passes, compared with 81.9% with the document in-context |
| Q03 | p1 Abstract | we learn the adapter using predominantly a single forward pass |
| Q04 | p1 Abstract | By using a fused kernel we are able to simultaneously perform inference with the document in-context but doing direct adapter updates |
| Q05 | p1 Abstract | our fused kernel cost ≈ 4% more compute than the pure inference pass on vLLM |
| Q06 | p1 Abstract | 26.6%-46.9% cheaper than a statically KV-cached document |
| Q07 | p1 Abstract | 75.5%-90% cheaper under more realistic production cache-hit scenarios |
| Q08 | p1 Abstract | the training is breaking even already at 3 requests after the switch |
| Q09 | p1 Abstract | our LoRA adapter uses about 80 MiB VRAM, as compared to about 1 GiB KV-cache for a 8K token document |
| Q10 | p1 §1 | without labeled answers or a separate training pipeline |
| Q11 | p4 §3.1.2 | We fit a single adapter for each document using one of two update rules |
| Q12 | p4 §3.1.2 | We fit a single adapter for each document |
| Q13 | p5 §3.1.2 | we can no longer recompute the ridge solution over earlier requests without retaining the accumulated matrix sums |
| Q14 | p6 §3.1.3 | service switches when this fraction averages at least 0.9 over the last 5 checks with a fitted adapter |
| Q15 | p6 §3.2 | We evaluate three types of documents: worked examples, written instructions and factual passages. |
| Q16 | p7 §3.2.1 | For the generation-transfer curves, we replayed the query and its generated answer in a separate forward pass using teacher forcing. |
| Q17 | p9 §4.1 | At rank 256, the absolute difference in mean classification accuracy from the dense fit is at most 1% on all 3 models |
| Q18 | p9 §4.1 | Fitting an adapter with masking alone improves this to 0.252, well below the 0.652 achieved with the article in context |
| Q19 | p10 §4.1 | gave 26–38% accuracy across 3 update settings |
| Q20 | p11 §4.2 | On Mistral, accumulated ridge requires 4.00 GiB to store the regression statistics across all 32 layers. |
| Q21 | p11 §4.2 | Direct updates reduce the learning state to 128–160 MiB. |
| Q22 | p11 §4.3 | vLLM generated 285.7 tokens/s while fitting the adapter on 70 requests, compared with 296.5 tokens/s |
| Q23 | p11 §4.3 | At 64 concurrent requests the adapter saves 26.6% of GPU time per request at 4K and 46.9% at 8K. |
| Q24 | p11 §4.3 | When serving one request at a time, Mistral consumes nearly the same GPU time with either the cached document or the adapter |
| Q25 | p12 §5.1 | Agreement on individual tokens does not guarantee that the generated answers will be equally accurate. |
| Q26 | p13 §5.2 | may concern entirely different facts |
| Q27 | p13 §5.3 | Our implementation reuses vLLM's existing FlashAttention kernel [Dao, 2024] to compute the masked attention output. This requires additional kernel calls during recording. |
| Q28 | p13 §5.3 | the service could add or remove individual documents without refitting the other adapters |
| Q29 | p13 §5.3 | continued learning on one task may cause the adapter to forget what it learned on the others |
| Q30 | p13 §5.3 | may cause the adapter to forget |
| Q31 | p20 §B.1 | about 3,600–3,900 tokens |

**Positive control (must hit):** «The document is still not free: every query token and every generated token attends to the cached prefix at every layer» — **HIT**, p1 §1. (Not in the table: it is quoted only here, so it cannot inflate the body population.)

**Negative control 1 (must miss):** «the fused Triton kernel is released in the repository and runs inside vLLM's attention backend» — **MISS**. No CUDA/Triton/PTX source exists in 163 blobs; `ocd.py` calls stock `flash_attn_varlen_func`; §5.3 calls fusing future work.

**Negative control 2 (must miss):** «after the document changes, the adapter is rolled back to the previous version» — **MISS**. `rollback` and `revert` occur 0 times in 14,406 words; removal is future work (Q28) and forgetting is unmeasured (Q29).

**Repository quotes, checked separately** (not PDF spans; each against its own fetched file):

| # | source file | quote | check |
|---|---|---|---|
| P1 | `README.md` | “We used NVIDIA L40S GPUs (48 GB each).” | **HIT** |
| P2 | `README.md` | “The MIT License (LICENSE) covers the original experiment and plotting code. It excludes the manuscript, figures, datasets, recorded results and third-party material.” | **HIT** |
| P3 | `README.md` | “the original GPU environment was not fully pinned” | **HIT** |
| P4 | `experiments/vllm_fork/ocd.py` | “For every query row it gets the attention output without the context keys from two more calls to the same kernel” | **HIT** |
| P5 | `experiments/vllm_fork/ocd.py` | `from vllm.vllm_flash_attn import flash_attn_varlen_func` | **HIT** |
| P6 | `experiments/vllm_fork/apply.py` | `"v1/attention/backends/flash_attn.py"` | **HIT** |
| P7 | `pyproject.toml` | `engine = ["vllm==0.34.0", "aiohttp"]` | **HIT** |
| P8 | flash-attention `README.md` (upstream) | “For Turing GPUs (T4, RTX 2080), see the separate flash-attention-turing repo, which supports a core subset of FlashAttention features on Turing.” | **HIT** (line 145) |

**One self-defect caught before filing.** My first pass quoted «The service switches when this fraction averages…»; the extracted line breaks after “the”, so the span was not contiguous as written. Corrected to start at “service switches” (Q14). Two further spans (Q24, Q23) resolved only once table cells were excluded from the right-column stream, which is why the gate carries a last-cell view. Fixed in the body, not annotated around.

---

## §8. What this source does not establish

- **That a fused kernel exists.** The abstract says it; the paper's §5.3 says it does not yet; the repository has no kernel source. This is the single largest gap between public framing and artifact.
- **That the method works on open-ended agent reasoning or multi-turn interaction.** Zero occurrences of “multi-turn”, “dialogue”, “conversation” or “agent”. Everything measured is single-turn, fixed-prefix, short-output.
- **That a persona or memory document can be distilled this way.** The paper's factual-passage arm is 0.252 vs 0.652. It reports the failure; it does not fix it.
- **That document updates, removal or rollback work.** All three are future work. There is no incremental update path, no adapter composition test, and no forgetting measurement.
- **That the 3-request break-even is the method's break-even.** It is one configuration's floor; ridge needs 10–15, and recording alone needs 81–364 further requests when the prefix stays cached.
- **That the 26.6–46.9% saving applies at low concurrency.** At concurrency 1 the adapter is slower at 4K.
- **That the repository reproduces the timing tables.** The accuracy headline re-derives exactly; the engine-fitting runs survive only as aggregates and were not re-derived.
- **Anything about a T4.** No Turing measurement exists in the paper, and the implementation's recording path is FlashAttention-based on hardware FlashAttention-2 does not support.

---

## §9. Filing receipt

- Drop: `/data/SecondBrain/Canon/drops/arxiv_2612.26372_derehag_online_context_distillation_2026-12-22.md`
- Text artifact: `/home/godsend/.hermes/profiles/dion/cache/scratch/papers_20261223/derehag_2026_online_context_distillation_2612.26372.txt` (1,442 lines, 14,406 words, 131,623 bytes)
- PDF: `/data/SecondBrain/Canon/refs/papers_2026-12-23/derehag_2026_online_context_distillation_2612.26372.pdf` (22 pp, 524 KB, sha256 prefix `d84c322a37c7`)
- Repository artifacts read into `/home/godsend/.hermes/profiles/dion/cache/scratch/repo_ocd/`: `tree.json` (163 blobs), `README.md`, `pyproject.toml`, `CITATION.cff`, `LICENSE`, `paper/paper.tex`, `vllm_fork/ocd.py`, `vllm_fork/apply.py`, `results/README.md`, `cd-prox4-mistral-20261207-032544/online.s0.jsonl`
- Gate script: `/home/godsend/.hermes/profiles/dion/cache/scratch/papers_20261223/quote_gate_derehag.py` → 31/31 body spans, 31 table rows, positive control HIT, both negative controls MISS, exit 0.
- `canon_drop_lint.py`: run after the final body edit; see the parent's return line for the exit code.
- Index: **not edited** — `CANON_INDEX.md` is left untouched because two sibling workers are filing in parallel; the ready-to-append row is returned in the report for a single atomic append.
- No push, no NotebookLM, no rclone, no TTS, no outbound send, no contact with the author.
