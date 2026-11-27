# photonic-llm-research

**Can a hobbyist-accessible photonic processor run a small LLM?**

A grounded, citation-verified research project investigating photonic (optical)
processors for Spark-class LLM inference (Spark-X2.5/2.6, 1.7B–4B open-weight
models) — ending, if the evidence supports it, in real silicon.

## The verdict (Stage 0, 2026-11-27)

**No** to a standalone photonic chip running Spark — that is $100M+ startup
territory (OLIX, Neurophos, Lumai) whose first commercial silicon lands in
2027–2028. **Yes** to the hybrid the industry itself is converging on: a photonic
tile doing the matrix math in light while a digital host does everything else —
the exact pattern of the only real-hardware photonic LLM demonstration in
existence (Q.ANT's ~1B-parameter model on an AMD Instinct MI210 + photonic NPU,
SC26, November 2026).

The physics is favorable at the core (0.2–3 pJ/MAC demonstrated) but
conversion, not optics, dominates system energy — so the project's first
contribution is a **decode-side cost-model simulator** (the published mapping
literature only evaluates prefill), then a **free-tapeout electronic companion
die** (IHP OpenMPW, registration deadline 2027-03-29).

## Stage 0 deliverables

- `paper/photonic-llm-research.pdf` — the grounded LaTeX review
  (40 cited sources, machine-verified verbatim quotes, explicit limitations)
- `docs/synthesis.md` — the parent synthesis: verdict, corrections, ranked roadmap
- `research/01-photonic-architectures.md` — MZI meshes, microring banks, PCM, metasurfaces
- `research/02-llm-mapping.md` — mapping LLM inference onto photonic hardware; Spark-1.7B decode arithmetic
- `research/03-industry-landscape.md` — Q.ANT, Lumai, OLIX, Neurophos, PHONOVA + the interconnect camp
- `research/04-fab-access.md` — fabrication access and bring-up on ~$500
- `research/pages/` — 77 fetched evidence pages (the audit trail for every quote)
- `citations/ledger.json` — the 68-source citation ledger
- `notes/` — the four subagent research briefs (project artifacts)

## Roadmap

1. **Stage 1 (now, $0):** decode-side cost-model simulator — sweep offload
   partitions for Spark-X2.6-1.7B against the measured Jetson baseline
   (14.4 tok/s, 11.30 W). Kill criterion pre-registered.
2. **Stage 2 (register by 2027-03-29):** free IHP SG13G2 electronic companion
   die — modulator driver, TIA, heater DACs, ADC front end.
3. **Stage 3 (parallel outreach):** university partnership for a subsidized
   photonics MPW seat (CORNERSTONE 50% / imec EU-academic).
4. **Deferred:** paid photonics block (CORNERSTONE smallest block: GBP 8,875).

## Status

Stage 0 complete — see `Project_state.md` (live single source of truth).
