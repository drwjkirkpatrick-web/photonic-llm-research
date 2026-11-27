# Project State: photonic-llm-research

> **Last updated:** 2026-11-27 (Stage 0 complete)
> **Current phase:** Stage 0 complete — Stage 1 (simulator) next
> **Overall health:** green

---

## 1. Goal (1–2 sentences)
Determine whether a hobbyist-accessible photonic processor can run or accelerate Spark-class (1.7–4B) LLM inference, and deliver a grounded citation-verified dossier (LaTeX PDF) with a staged roadmap toward real silicon — free IHP OpenMPW electronic companion die within a ~$500 bring-up envelope.

## 2. Current Status
### Done
- [x] Stage 0 COMPLETE (2026-11-27): 4 research dossiers (01 architectures, 02 LLM mapping, 03 industry, 04 fab access) — 77 evidence pages saved, every quote machine-verified as a substring of saved page text
- [x] docs/synthesis.md — parent synthesis: verdict, corrections to original framing, ranked roadmap, kill criteria
- [x] paper/photonic-llm-research.pdf — grounded LaTeX review, 40 cited sources from the 68-source ledger, 19 verbatim quotes attached, 0 overfull boxes, 20/20 key-fact needles verified in rendered PDF
- [x] Citation ledger: 68 sources (23 pre-registered seeds + 45 from dossier sweep), quotes attached mechanically
- [x] Verdict: standalone photonic Spark chip REJECTED; hybrid photonic-electronic tile (light = linear algebra, Jetson = everything else) is the target; decode-side cost model is the uncovered-territory contribution
- [x] Git repo initialized, committed on branch main (user pushes to GitHub)

### In Progress
- [ ] (nothing — Stage 0 closed)

### Not Started
- [ ] Stage 1: decode-side cost-model simulator (LightCode-style; Q.ANT SDK CPU simulation environment)
- [ ] Stage 2: IHP SG13G2 companion die design + registration (deadline 2027-03-29)
- [ ] Stage 3: university outreach for a subsidized photonics MPW seat

## 3. Architecture & Key Decisions
| Decision | Rationale | Date |
|---|---|---|
| Hybrid, not standalone: photonic tile does MVMs, digital host (Jetson) does the rest | Matches the only real-hardware demonstration (Q.ANT ~1B on MI210, SC26); standalone 4B photonic SoC is $100M+ territory, first silicon 2027–2028 | 2026-11-27 |
| Dossier first, then simulator (user decisions via clarify) | Research before silicon; $500 bring-up envelope; free shuttles only | 2026-11-27 |
| Photonic target model: Spark-X2.6-1.7B (1.8 GB q4_k_m, 1:3 full:sliding-window attention) | Smallest current Spark; decode arithmetic intensity ~1.9 FLOP/byte → memory-bound, where a photonic weight-holding tile can matter | 2026-11-27 |
| Stage 1 = decode-side cost model (prefill-only literature is the gap) | Published photonic mapping evidence is prefill-only (LightCode: batch 1, empty KV cache); decode is our workload | 2026-11-27 |
| Fan-out discipline: one subagent per dossier file; parent owns synthesis, ledger, shared files | User's standing subagent rule | 2026-11-27 |
| Repo public on GitHub (drwjkirkpatrick-web/photonic-llm-research, main); user pushes | User's research-repo pattern | 2026-11-27 |

## 4. Blockers & Risks
- **Risk:** IHP free-tier continuation beyond the 2024–2025 funded runs is explicitly unresolved ("a continuation for the provision of free area ... is to be worked out") → **Mitigation:** budget the EUR 2,800/mm² fallback (2 mm² = EUR 5,600); watch IHP announcements before the 2027-03-29 registration.
- **Risk:** Every partition could lose in the Stage 1 cost model (conversion dominance) → **Mitigation:** kill criterion pre-registered in the synthesis: pivot to the PRISM-style KV-selection angle or to documentation; a negative result is a real finding.
- **Risk:** Photonics MPW (≥ GBP 8,875; EUR 9,000/mm² IHP EPIC; USD 28,600 AIM) far exceeds the envelope → **Mitigation:** university-partner route (CORNERSTONE 50% → GBP 4,437.50; imec EUR 10,500 EU-academic); photonics purchase only via explicit budget decision.
- **Risk:** Industry claims (Lumai, OLIX, PHONOVA) run ahead of silicon → **Mitigation:** all TOPS/energy figures labeled company claims in the paper; re-assess at Q.ANT/OLIX H2 2027 ship dates.
- **Blocker:** none.

## 5. Next Step (only ONE)
Build the Stage 1 decode-side cost-model simulator: per-op model of Spark-X2.6-1.7B decode sweeping partitions (none / FFN-of-k-layers / FFN+QKV) against the measured Jetson baseline (14.4 tok/s, 11.30 W) and a hypothetical tile (0.2–3 pJ/MAC, 25–80 fJ/sample converters, ~6 ENOB), using the Q.ANT SDK's CPU simulation environment.

## 6. Environment & Tooling Notes
- Runtime: Jetson (Linux tegra); project at ~/projects/photonic-llm-research
- Citation ledger: citations/ledger.json (+ citations/id_map.json); sources.py at ~/.hermes/skills/research/grounded-citations/scripts/sources.py (--ledger is a GLOBAL option)
- Paper build: cd paper && pdflatex photonic-llm-research.tex (twice); sources_block.tex is GENERATED from the ledger — regenerate after any id change
- Skills used: research-toolkit (fan-out + grounded LaTeX + latex tooling), citation-verified-dossier-research, project-state-management
- Baseline data (user-measured, given not citable): Spark-X2.5-4B Q4_K_M 14.4 tok/s on Jetson 8GB; 11.30 W net (solar rig) ≈ 0.79 J/token
- Deployment: GitHub drwjkirkpatrick-web/photonic-llm-research, branch main; user pushes after commits

## 7. Recent Session Log
- 2026-11-27: Feasibility scan + user decisions (dossier first, $500 envelope, name); scaffold + 23-source ledger seed; 4 dossier subagents dispatched.
- 2026-11-27: Dossiers landed and disk-verified; synthesis written; 68-source ledger aggregated; LaTeX review compiled and machine-verified (0 overfull, 20/20 needles, quotes verified against saved pages); committed on main. Stage 0 closed.

## 8. References
- Plan: `.hermes/plans/2026-11-27-dossier-fanout.md`
- Dossiers: `research/01-photonic-architectures.md`, `research/02-llm-mapping.md`, `research/03-industry-landscape.md`, `research/04-fab-access.md`
- Synthesis: `docs/synthesis.md` · Paper: `paper/photonic-llm-research.{tex,pdf}` · Parent sweep: `research/batch0.json`
