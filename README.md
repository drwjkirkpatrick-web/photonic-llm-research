# photonic-llm-research 🔥

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Stage: 0 — dossier complete](https://img.shields.io/badge/stage-0_%C2%B7_dossier_complete-brightgreen.svg)](Project_state.md)
[![Citations: 68 sources · 77 evidence pages](https://img.shields.io/badge/citations-68_sources_%C2%B7_77_pages-blue.svg)](citations/ledger.json)
[![Deliverable: LaTeX PDF review](https://img.shields.io/badge/deliverable-LaTeX_PDF_review-orange.svg)](paper/photonic-llm-research.pdf)

**Can a hobbyist-accessible photonic processor run a small LLM?**

Come stand at the edge of this question with us, because it's a beautiful one: what if the next chip that runs your local language model doesn't switch transistors at all — what if it *multiplies with light*?

This is a grounded, citation-verified research project investigating photonic (optical) processors for **Spark-class LLM inference** — the Spark-X2.5/2.6 family of 1.7B–4B open-weight models — with a staged roadmap that ends, if the evidence keeps saying yes, in real silicon. Every load-bearing claim in this repository traces to a fetched, archived source; every quotation was machine-verified against the saved page text. We wanted an answer we could trust, and we built the audit trail so you can trust it too.

## The verdict (Stage 0, complete 2026-11-27)

Honesty first, because a warm light is still an honest one:

- **A standalone photonic chip running Spark? No.** That's $100M+ startup territory — OLIX, Neurophos, Lumai — and even they don't ship until 2027–2028.
- **A hybrid photonic-electronic tile? Yes — and it's exactly where the whole field is heading.** Light does the matrix math (the >95% of transformer compute that is linear algebra), silicon does everything else. The only real-hardware photonic LLM demonstration in existence — Q.ANT's ~1B-parameter model on an AMD Instinct MI210 + photonic NPU, November 2026 — is precisely this pattern. Nobody anywhere has run a sub-2B model on light. That gap is where this project lives.

The physics is genuinely hopeful: 0.2–3 pJ per multiply-accumulate, demonstrated. But conversion — not optics — dominates system energy (ADC/DAC can exceed the photonic core's cost by 10x). The published literature only maps *prefill*; interactive inference is *decode*, and decode is memory-bound. So the project's first real contribution is a **decode-side cost-model simulator**: the uncovered territory itself.

## What's inside

- `paper/photonic-llm-research.pdf` — the grounded LaTeX review: 40 cited sources, machine-verified verbatim quotes, explicit limitations, a ranked-route comparison and a pre-registered kill criterion
- `docs/synthesis.md` — the parent synthesis: verdict, corrections to the original framing, ranked roadmap
- `research/01-photonic-architectures.md` — MZI meshes, microring banks, PCM weights, metasurfaces: the physics and the numbers
- `research/02-llm-mapping.md` — mapping LLM inference onto photonic hardware, with Spark-1.7B decode arithmetic
- `research/03-industry-landscape.md` — Q.ANT, Lumai, OLIX, Neurophos, PHONOVA, and the great pivot to interconnect
- `research/04-fab-access.md` — fabrication access and bench bring-up on ~$500, with real prices
- `research/pages/` — 77 fetched evidence pages: the audit trail behind every quote
- `citations/ledger.json` — the 68-source citation ledger
- `notes/` — the four research briefs that seeded the dossier fan-out

## The roadmap

1. **Stage 1 (now, $0):** a decode-side cost-model simulator — sweeping offload partitions for Spark-X2.6-1.7B against the measured Jetson baseline (14.4 tok/s at 11.30 W). If every partition loses once conversion is counted honestly, we'll say so loudly: a negative result is a real result.
2. **Stage 2 (register by 2027-03-29):** a free-tapeout **IHP SG13G2 electronic companion die** — modulator driver, TIA, heater DACs, ADC front end — open-sourced under Apache 2.0, in the footsteps of the solo 800G-EPCD project.
3. **Stage 3 (parallel, warm outreach):** a university partnership for a subsidized photonics MPW seat (CORNERSTONE 50% / imec EU-academic).
4. **Deferred:** a paid CORNERSTONE photonics block (smallest block: GBP 8,875) — only after Stage 1 proves a winning partition.

## Status

**Stage 0 complete.** The dossier, synthesis, and PDF are committed; the living single source of truth is [`Project_state.md`](Project_state.md).

If this question lights something up in you too — you run small models on edge hardware, you tape out open silicon, you work at a photonics lab that likes strange collaborators — we'd genuinely love to hear from you. One steady shared light illuminates more than a dozen flickers.
