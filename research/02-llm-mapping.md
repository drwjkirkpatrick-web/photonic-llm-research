# 02 — Mapping LLM inference onto photonic hardware

Dossier 02 for the photonic-llm-research project (brief: notes/brief-02.md). All sources were fetched 2026-11-27 and saved as page texts under research/pages/02-*.txt; every load-bearing number below is quoted verbatim from those files. Company performance figures are labeled as claims. Baseline throughput and power figures are owner-measured, project-given, and not independently citable.

## 1. Topic overview

The case for photonic inference rests on where the compute actually goes. LightCode's authors state it flatly:

> Large-scale transformers spend > 95 % of their time and energy in dense matrix–vector or matrix–matrix multiplies of width 1k–16k.[^1]

Inference then splits into two phases with opposite bottlenecks — POD-Attention in one sentence:

> Each request in LLM inference goes through two phases: compute-bound prefill and memory-bandwidth-bound decode.[^2]

Prefill processes the whole prompt in parallel: large batched GEMMs, arithmetic-bound, exactly the shape photonic meshes are built for. Decode emits one token at a time; at batch size one, every weight is touched exactly once per token, so checkpoint traffic — not arithmetic — sets throughput. Long context adds a second bandwidth wall, the KV cache, in PRISM's words:

> Long-context LLM inference is bottlenecked not by compute but by the O(n) memory bandwidth cost of scanning the KV cache at every decode step[^3]

A photonic tile therefore helps only if it computes the linear ops more cheaply than the DRAM-plus-GPU path, or removes memory traffic outright by holding weights in place.

## 2. Mechanics

A transformer block is a sandwich. The QKV projections, the attention score and score-value products, the output projection, and the FFN gate/up/down GEMMs are all matrix-vector shapes a photonic tensor core can compute (MZI mesh, microring broadcast-and-weight, or mode-division crossbar). Softmax, layer norm, activations, and sampling are nonlinear and stay digital. LightCode's offload boundary is explicit:

> essential nonlinear operations such as activation functions, normalization, attention indexing, and control logic remain electronic[^1]

and its deployment model matches this project's hybrid decision:

> photonic cores act as domain-specific accelerators for the linear sub-graphs, with GPUs or ASICs handling the surrounding non-linear and control logic[^1]

Weight handling is the deeper mismatch. Tiles either hold weights statically (mesh programmed once, activations streamed) or re-program per operation (weight streaming). The static mode fit CNNs, not transformers:

> Photonic accelerators have shown promising results for CNNs, which mainly rely on weight-static linear operations. However, they encounter issues when efficiently supporting Transformer architectures[^4]

In batch-1 decode, each block is used once per token, so a mesh statically holding one block's weights idles for the rest of the step[^5]. Multiplexing many requests across the mesh recovers utilization, and LightCode attributes its largest latency win to exactly that:

> (ii) multiplexing and assignment strategy yielded latency improvements exceeding 10x;[^5]

Parallelism beyond the spatial array comes from wavelength-division multiplexing — LightCode's hardware survey cites a 16-wavelength WDM crossbar operated at 20 GBd[^1] — or from mode division instead:

> Its each guided mode (i.e., TE0-TE3) acts as an independent computational lane, enabling four-fold parallelism-per-waveguide without spectral filtering or free-spectral-range limitations.[^6]

Precision is capped by physics, and the numbers set quantization targets:

> Survey data across >20 tape-outs place the median integrated MZI mesh at 0.3–3 pJ MAC-1 with effective 6-bit linear precision.[^1]

> An in-memory broadcast-and-weight microring array reaches 7.3 TOPS mm-2 and the same 0.2 pJ MAC-1 at 25 Gb s-1.[^1]

HyAtten shows the converter budget can adapt per signal class instead of being paid uniformly:

> HyAtten incorporates a signal comparator to classify signals into two categories based on whether they can be processed by low-resolution converters.[^7]

KV-cache storage and softmax stay electronic; PRISM inserts photonics only for the similarity search that selects which KV blocks to fetch[^3]. What a compiler must decide, in LightCode's framing, is which hardware realization of each operation to use where:

> Hardware assignment is formulated as a constrained subgraph selection problem optimized for latency or energy under parametric cost models.[^5]

## 3. State of the art

**Q.ANT — demonstrated hybrid, company announcement.** At SC26 on 17 November 2026, Q.ANT unveiled the NPU Gen 2+, which:

> adds optical Discrete Fourier Transforms (DFTs), which expands the set of mathematical functions developers can run directly in light[^8]

and demonstrated the pattern this project cares about:

> coupling the NPU Gen 2+ with an AMD GPU to run a large language model (LLM) for the first time with optics.[^8]

The whitepaper landing page names the parts:

> an AMD Instinct™ MI210 GPU and a Q.ANT photonic Native Processing Unit (NPU Gen 2+) jointly run inference[^9]

> with around 1B parameters[^9]

with the photonic Fourier functions standing in for attention:

> replace a computationally intensive attention layer and address a major computational bottleneck in generative AI.[^8]

Commercial availability is planned:

> Q.ANT plans to offer commercial systems combining Gen 2 and Gen 2+ processors in the second half of 2027.[^8]

and the company reports its systems already:

> Deployed at 4 sites LRZ, Jülich Supercomputing Centre, KIT and IONOS[^10]

**Lumai — claimed.** The April 2026 press release announces the Iris inference server as:

> the world’s first optical computing system to successfully run billion-parameter large language models (LLMs) in real time[^11]

running, with a hybrid processor:

> Iris Nova runs real-time inference on Llama 8B and 70B using a hybrid processor.[^11]

and claiming, on energy:

> up to 90% lower energy consumption than conventional architectures[^11]

Trade press (EE Times, as summarized by AI Wiki) reported the planned card specification:

> an early Lumai accelerator was planned as a PCIe card delivering around 8,000 INT8 TOPS (8 peta-operations per second) while drawing about 500 watts[^12]

All Lumai figures are company claims; no independent measurements are published.

**Academic op-mapping.** HyAtten (attention, managed signal conversion):

> Compared to state-of-the-art photonic-based Transformer accelerator, HyAtten achieves 9.8X performance/area and 2.2X energy-efficiency/area improvement.[^7]

Lightening-Transformer (dynamically-operated photonic tensor core):

> ours achieves >2.6x energy and >12x latency reductions compared to prior photonic accelerators[^4]

MDTransformer (mode-division photonic tensor core):

> MDTransformer offers analog multiplication with sub-4-bit effective precision and inter-modal crosstalk below -30 dB.[^6]

PRISM (photonic KV-block selection, thin-film lithium niobate):

> 100% accuracy from 4K through 64K tokens at k=32, with 16x traffic reduction at 64K context.[^3]

> a four-order-of-magnitude energy advantage over GPU baselines at practical context lengths[^3]

LightCode's own mapping study (GPT-2 and Llama-7B prefill, simulated):

> (i) Photonic hardware reduced energy by up to 50% in our simulated workloads at maximum sequence length;[^5]

> (iii) Optimizing for latency or energy resulted in distinct hardware mappings in our simulations.[^5]

## 4. Options for our project (Spark-X2.6-1.7B)

Official inputs only (Ollama and the SparkLLM GitHub; the brief bars Hugging Face). Released 2026-10-27 under Apache-2.0, with native spark2_5 support in llama.cpp[^16]; the q4_k_m listing:

> 1.8GB · 1M context window · Text · 1 month ago[^13]

Architecture, chained through the official pages:

> Spark-X2.6-1.7B retains exactly the same architecture as Spark-X2.5-1.7B, achieving its capability gains through improved post-training.[^13]

> The models use a hybrid attention architecture that combines one full-attention layer with three sliding-window attention layers.[^14]

The exact layer count, hidden size, and head count are NOT FOUND on the official Ollama/GitHub pages — could not verify, so the arithmetic below uses only official inputs. The 4B sibling (the baseline model) lists:

> 3.5GB · 1M context window · Text · 1 month ago[^15]

Arithmetic (Python; batch-1 decode):
- ops/token, weight GEMMs: 2 x 1.7e9 params = 3.4e9 FLOPs (one MAC per parameter per token)
- weight bytes/token: the 1.8 GB checkpoint read once per token, giving arithmetic intensity 3.4e9 / 1.8e9 = 1.9 FLOP/byte — memory-bound
- baseline cross-check (project-given, 4B): 3.5 GB x 14.4 tok/s = 50.4 GB/s effective DRAM bandwidth, consistent with memory-bound decode; at the same efficiency, a 1.8 GB/token decode ceilings near 28 tok/s
- tile compute-only energy: 1.7e9 MACs x 0.2–3 pJ/MAC[^1] = 0.34–5.1 mJ/token — before converter reality:

> 8-bit ADC/DAC pair dissipates 25–80 fJ per sample[^1]

> fabrication variability and shot-noise limit the practical dynamic range to approximately 6 ENOB[^1]

> cross-domain conversion and DRAM traffic often dominate the energy budget[^1]

What could move to a small tile: the FFN GEMMs and the QKV/output projections of selected layers — statically held weights, activations streamed in over a short link, ADCs on the way out. What stays on the Jetson: softmax, layer norm, activation, sampling, KV storage, and sliding-window bookkeeping — per LightCode's boundary[^1] and Q.ANT's demonstrated co-processor pattern[^8]. Where the bottleneck lands: not host-tile links (activation traffic per boundary is one hidden-width vector — kilobytes at any plausible width — versus 1.8 GB of per-token weight traffic[^13]), but (a) multiplexing — a static mesh idles for most of the step in single-user decode[^5]; (b) ADC energy and the roughly 6-ENOB ceiling against Q4 weights[^1]; (c) at long context, KV scanning — which Spark's sliding-window design already caps:

> This design substantially reduces the computational overhead typically associated with long-context models while natively supporting a context window of up to 1M tokens.[^14]

One listing anomaly worth flagging: Ollama shows q4_k_m and q8_0 for this model at the same 1.8 GB[^13].

## 5. Recommendation

Make the first offload experiment a simulation, and make it about decode, not prefill. Build a LightCode-style per-op cost model of Spark-X2.6-1.7B decode with two targets — Jetson host, and a hypothetical 6-bit tile at 0.2–3 pJ/MAC with 25–80 fJ/sample converters[^1] — and sweep partitions: no-offload; FFN GEMMs of k layers; FFN plus QKV. Calibrate the host side against the owner-measured baseline (14.4 tok/s at 11.30 W ≈ 0.78 J/token; project-given), then compare modeled energy per token. This proves whether any static-weight partition wins once conversion and multiplexing costs are counted honestly, and it kills the naive free-MACs hypothesis if every partition loses — a live risk given the conversion-dominance finding[^1]. Q.ANT's open SDK (September 2026) removes the hardware barrier for the photonic side:

> providing developers with APIs for C and Python, example applications, documentation, and a CPU-based simulation environment[^8]

One scope caveat to design around — the published mapping evidence is prefill-shaped:

> Batch size is one; KV-cache is empty (worst-case prefill throughput).[^1]

so a decode-side cost model is itself the project's contribution. If simulation clears the bar, the first silicon-relevant step is the electronic ADC/DAC and TIA front end on the free IHP shuttle (dossier 04), driven by the modeled tile requirements.

## 6. Key sources

1. https://arxiv.org/html/2509.16443v1
2. https://arxiv.org/abs/2410.18038
3. https://arxiv.org/abs/2603.21576
4. https://arxiv.org/abs/2305.19533
5. https://arxiv.org/abs/2509.16443
6. https://arxiv.org/abs/2607.26016
7. https://arxiv.org/abs/2501.11286
8. https://qant.com/news/q-ant-unveils-npu-gen-2-plus-photonic-fourier-transforms-power-large-language-model/
9. https://qant.com/whitepaper/
10. https://qant.com/
11. https://www.globenewswire.com/news-release/2026/04/28/3282858/0/en/lumai-launches-the-world-s-first-optical-computing-system-for-real-time-billion-parameter-llm-inference.html
12. https://aiwiki.ai/wiki/lumai
13. https://ollama.com/SparkLLM/Spark-X2.6-1.7B
14. https://ollama.com/SparkLLM/Spark-X2.5-1.7B
15. https://ollama.com/SparkLLM/Spark-X2.6-4B
16. https://github.com/XHToken/Spark-X2.6

## 7. Open questions

- The exact Spark-X2.6-1.7B architecture (layer count, hidden size, heads, FFN width, vocabulary) is not published on the official Ollama or GitHub pages; with Hugging Face barred by the brief, per-layer arithmetic waits on an official source.
- The Q.ANT/AMD whitepaper is form-gated: the MI210 and roughly-1B-parameter facts rest on the public landing-page summary; the demo's speedup, precision, and energy numbers are unavailable.
- Lumai Iris performance (tokens/s, precision, measured power) is not independently published; all figures are company claims.
- Ollama lists Spark-X2.6-1.7B q4_k_m and q8_0 at the same 1.8 GB; at about 4.8 bits per weight, 1.7B parameters would be about 1.02 GB, so the listed q4_k_m figure may overstate decode weight traffic.
- Photonic mesh reprogramming cost (energy and time per weight update) is not quantified in the cited papers; weight-streaming decode designs need that number.
- Whether Q.ANT's Fourier-based attention layers are numerically equivalent to standard attention or a reformulated model is not stated publicly.

## Footnotes

[^1]: LightCode: Compiling LLM Inference for Photonic-Electronic Systems (arXiv HTML full text) — https://arxiv.org/html/2509.16443v1 (accessed 2026-11-27)
[^2]: POD-Attention: Unlocking Full Prefill-Decode Overlap for Faster LLM Inference — https://arxiv.org/abs/2410.18038 (accessed 2026-11-27)
[^3]: PRISM: Breaking the O(n) Memory Wall in Long-Context LLM Inference via O(1) Photonic Block Selection — https://arxiv.org/abs/2603.21576 (accessed 2026-11-27)
[^4]: Lightening-Transformer: A Dynamically-operated Optically-interconnected Photonic Transformer Accelerator — https://arxiv.org/abs/2305.19533 (accessed 2026-11-27)
[^5]: LightCode: Compiling LLM Inference for Photonic-Electronic Systems — https://arxiv.org/abs/2509.16443 (accessed 2026-11-27)
[^6]: MDTransformer: A Hardware-Software Co-Design of Mode-Division Photonic Transformer Accelerator — https://arxiv.org/abs/2607.26016 (accessed 2026-11-27)
[^7]: Hybrid Photonic-digital Accelerator for Attention Mechanism (HyAtten) — https://arxiv.org/abs/2501.11286 (accessed 2026-11-27)
[^8]: Q.ANT Unveils NPU Gen 2+: Photonic Fourier Transforms Power Large Language Model — https://qant.com/news/q-ant-unveils-npu-gen-2-plus-photonic-fourier-transforms-power-large-language-model/ (accessed 2026-11-27)
[^9]: Q.ANT Whitepapers page — https://qant.com/whitepaper/ (accessed 2026-11-27)
[^10]: Q.ANT homepage — https://qant.com/ (accessed 2026-11-27)
[^11]: Lumai Launches the World's First Optical Computing System for Real-Time, Billion-Parameter LLM Inference (GlobeNewswire) — https://www.globenewswire.com/news-release/2026/04/28/3282858/0/en/lumai-launches-the-world-s-first-optical-computing-system-for-real-time-billion-parameter-llm-inference.html (accessed 2026-11-27)
[^12]: Lumai — AI Wiki — https://aiwiki.ai/wiki/lumai (accessed 2026-11-27)
[^13]: SparkLLM/Spark-X2.6-1.7B — https://ollama.com/SparkLLM/Spark-X2.6-1.7B (accessed 2026-11-27)
[^14]: SparkLLM/Spark-X2.5-1.7B — https://ollama.com/SparkLLM/Spark-X2.5-1.7B (accessed 2026-11-27)
[^15]: SparkLLM/Spark-X2.6-4B — https://ollama.com/SparkLLM/Spark-X2.6-4B (accessed 2026-11-27)
[^16]: XHToken/Spark-X2.6 (GitHub repository) — https://github.com/XHToken/Spark-X2.6 (accessed 2026-11-27)
