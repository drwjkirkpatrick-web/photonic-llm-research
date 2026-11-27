# Dossier 01 — Photonic matrix-vector-multiplication (MVM) architectures

> Project: photonic-llm-research · Stage 0 grounded dossier · Compiled 2026-11-27.
> Scope: the photonic MVM compute core of a hybrid photonic-electronic accelerator for Spark-class LLM inference. Every fetched page is saved under `research/pages/01-*.txt` (first line = source URL). Verbatim quotes preserve the saved page text exactly, including arXiv-HTML rendering artifacts.

## 1. Topic overview

A photonic multiply-accumulate (MAC) is an analog physical process. The input vector is encoded onto light — as coherent field amplitudes on waveguide ports, or as intensities on separate wavelength carriers — and each weight lives in a programmable optical property: an interferometer's phase difference, a microring's transmission at one wavelength, or a phase-change cell's absorption[^review]. The multiply is the light-matter interaction itself; the accumulate is photocurrent combining on a detector or wire, so an entire dot-product can emerge from a single analog read-out through a transimpedance amplifier and one ADC. That is the pitch for LLM inference: the linear layers that dominate transformer compute execute in parallel, at pJ-class energies and TOPS-class throughput. The honest caveats are conversion, precision, and tuning: system energy is dominated by conversion and memory traffic rather than the photonic core[^lightcode][^review]; practical precision sits near six effective bits[^lightcode]; every analog weight needs calibration against fabrication variation and thermal drift[^tait]; and transformers' dynamic, full-range tensor workloads are a known weak spot for photonic accelerators[^lightning].

## 2. Architectures and device physics

**MZI meshes.** A mesh of Mach-Zehnder interferometers implements an arbitrary N×N linear transformation. Reck et al. proved constructively that any unitary matrix factors into two-port devices:

> Our recursive algorithm factorizes any _N_ × _N_ unitary matrix into a sequence of two-dimensional beam splitter transformations.[^reck]

Clements et al. rearranged Reck's triangular mesh into a rectangular lattice:

> Our design occupies half the physical footprint of the Reck design and is significantly more robust to optical losses.[^clements]

Inputs are coherent amplitudes on the input ports; each 2×2 MZI unit applies a programmable rotation whose angle — set by a thermal phase shifter — carries the weight; outputs are interference results read on photodetectors and digitized[^review][^tait]. Because

> any N-dimensional unitary matrix can be decomposed into a sequence of 2D unitary operations[^review]

"MZI arrays can implement programmable unitary transformations analogous to weight matrices in neural networks"[^review]. The area cost is notable: for interferometric synapses "there is still a quadratic area scaling relationship", limited by thermal phase shifter dimensions[^tait].

**Microring resonator banks — broadcast-and-weight.** Each neuron's output is assigned a unique WDM wavelength and broadcast on a shared bus; a tunable microring filter attenuates its wavelength to set the weight; weighted channels are summed and read out as a photocurrent. Tait et al.:

> Incoming WDM signals are weighted by reconfigurable, continuous-valued filters called photonic weight banks and then summed by total power detection.[^tait]

The multiply is wavelength-selective attenuation in the ring; the read-out is total power detection. Rings drift with temperature and thermally cross-talk, so banks require per-channel calibration and control loops[^tait].

**Phase-change-material (PCM) in-memory weights.** PCM cells on waveguides act as non-volatile, electrically programmable attenuators — programming is decoupled from optical compute:

> demonstrating an in-memory photonic–electronic dot-product engine, one that decouples electronic programming of phase-change materials (PCMs) and photonic computation[^zhou]

In Feldmann et al.'s tensor core, convolution kernels are stored in PCM memory arrays while inputs stream in on microcomb wavelengths; "It achieves parallelized photonic in-memory computing using phase-change-material memory arrays"[^feldmann]. Outputs are converted back to the electrical domain through optoelectronic means[^review].

**Free-space / 3D optical MVM.** In a 4f Fourier processor a lens transforms the input, programmable optics in the Fourier plane apply weights, and a second lens transforms to the output plane:

> At the Fourier plane behind the lens, modulation devices (such as phase masks, spatial light modulators SLMs) perform spectral filtering or weight adjustment.[^review]

Diffractive deep neural networks (D2NNs) generalize this into stacked layers of sub-wavelength scatterers whose collective transmission forms the "matrix"; read-out is a detector array[^review].

**Metasurface modulators.** Neurophos proposes sub-wavelength metasurface modulators as photonic tensor-core weight elements (company claims; no public verified silicon). The startup posits its metasurface is

> it is about “10,000 times” smaller than traditional optical transistors[^techcrunch]

— which the startup claims lets thousands of MVM units fit on one chip[^techcrunch].

## 3. State of the art, with numbers

**Throughput.** The headline demonstration is the microcomb-driven convolver of Xu et al. (Nature 2021) — the seeded "11 TOPS" claim, verified in the paper's abstract:

> Here we demonstrate a universal optical vector convolutional accelerator operating at more than ten TOPS[^xu]

generating convolutions of 250,000-pixel images, with a ten-neuron CNN reaching 88 per cent digit accuracy[^xu]. Feldmann et al.'s PCM tensor core is "capable of operating at speeds of trillions of multiply-accumulate operations per second"[^feldmann].

**Density and energy per MAC.** The best verified compute-density figure in a primary source is the in-memory PCM weight-bank dot-product engine of Zhou et al. (Nat. Commun. 2023), a 16-channel WDM device:

> compute density of 7.3 TOPS/mm2 (Tera-operations per second per mm2 chip area), a compute efficiency of 10.0 TOPS/W[^zhou]

> energy consumption per MAC operation of 0.2 pJ/MAC at a data rate of 25 Gb/s and 16 WDM channels[^zhou]

LightCode carries the same result as its broadcast-and-weight data point[^lightcode]:

> An in-memory broadcast-and-weight microring array reaches 7.3 TOPS mm-2 and the same 0.2 pJ MAC-1 at 25 Gb s-1.[^lightcode]

and adds two further photonic-linear-layer results:

> A time/space-multiplexed 2×22\\times 2 coherent X-bar operated at 20 GBd and 16-λ\\lambda WDM demonstrates 0.2 pJ MAC-1 (0.8 TOPS on 0.04 mm2)[^lightcode]

> execute those linear layers at <1 pJ per MAC and > 10 TOPS mm-2.[^lightcode]

**MZI meshes in aggregate.** The survey LightCode attributes to Totović et al.'s femtojoule-per-MAC neuromorphic-photonics roadmap:

> Survey data across >20 tape-outs place the median integrated MZI mesh at 0.3–3 pJ MAC-1 with effective 6-bit linear precision.[^lightcode]

**Precision.** Microring weight banks: "the dynamic weight accuracy was demonstrated to be 4.1 + 1(sign) bits"[^tait]. PCM weights:

> non-volatile electronically reprogrammable PCM memory cells with a record-high 4-bit weight encoding[^zhou]

Overall analog ceiling:

> fabrication variability and shot-noise limit the practical dynamic range to approximately 6 ENOB[^lightcode]

**What dominates system energy.** Not the photonic core:

> a single 6 GS s−1s^{-1} 8-bit ADC/DAC pair dissipates 25–80 fJ per sample[^lightcode]

> cross-domain conversion and DRAM traffic often dominate the energy budget—exceeding photonic compute energy by 10×10\\times.[^lightcode]

(the trailing characters are the page text's own arXiv-HTML rendering artifact for 10×)

The review adds the area evidence:

> in one photonic transformer accelerator the ADC/DAC circuitry occupied over 50% of the chip and became a performance bottleneck.[^review]

**Tuning power per element:** NOT FOUND — could not verify a per-heater tuning-power figure from fetched public sources; flagged in Open questions.

## 4. Options for our chip

Decision axes for a tiny-team demonstrator tile: open-process availability, test complexity (laser count, fibers, temperature control), static tuning power, achievable precision, and area.

- **MZI mesh** — coherent single-wavelength operation means one laser, few fibers, one modulated input per vector. Heaters are a standard option in open photonics shuttles. CORNERSTONE's 220 nm SOI MPW lists passive-only, passive-with-heaters, and active variants:

> SOI passive with heaters | 14 weeks[^cornerstone]

> 5.5 mm x 4.9 mm | £34,500 | £14,700 | £8,875[^cornerstone]

IHP's monolithic photonic BiCMOS is

> A monolithic photonic BiCMOS technology combining 0.25 µm CMOS, high-performance npn HBTs (fT / fmax = >350/>500 GHz), and full photonic device set for C/O-band.[^ihp]

> SG25H7\_EPIC | € 9000[^ihp]

per mm². MZI precision is ~6 bits effective; area scales quadratically with port count; per-element calibration loops are required[^lightcode][^tait].

- **Microring broadcast-and-weight** — the demonstrated density leader (7.3 TOPS/mm², 0.2 pJ/MAC), but every input needs its own wavelength — 16 WDM channels in the Zhou engine[^zhou] — so the test setup needs a comb or laser bank, more modulators and DACs, and ring-locking loops against thermal drift[^tait].

- **PCM in-memory** — zero static tuning power and non-volatile weights (they survive power cycles), with 4-bit cells demonstrated[^zhou]; but PCM deposition is on neither open-shuttle menu we verified (CORNERSTONE SOI passive/heater/active; IHP EPIC)[^cornerstone][^ihp], and programming is nJ-per-cell scale:

> the lowest energy consumption per unit modulation depth (1.7 nJ/dB) for Erase operation[^zhou]

— suited to weights written rarely, not swapped per layer.

- **Free-space / diffractive** — SLM-based bench experiments need no tape-out at all, making them the cheapest concept demonstration, but they are not an integrated tile and their spatially-encoded I/O suits imaging workloads more than LLM vectors[^review].

- **Metasurface** — company claims only; no open PDK and no hobbyist access[^techcrunch].

## 5. Recommendation

Build the first hybrid tile as a **Clements-layout MZI mesh in a passive-with-heaters 220 nm SOI process**. Rationale: (1) single-wavelength coherent operation minimizes test complexity — for a small team the optical bench, not the mask layout, is the dominant risk; (2) heaters are available in the open photonics shuttle closest to our budget[^cornerstone]; (3) decode-time transformer compute is largely weight-static — "Photonic accelerators have shown promising results for CNNs, which mainly rely on weight-static linear operations"[^lightning] — while "The primary hurdle lies in their inefficiency in handling unique workloads in Transformers, i.e., dynamic and full-range tensor multiplication"[^lightning] stays on the digital host; (4) ~6-bit effective precision[^lightcode] is plausibly compatible with the 4-bit-quantized Spark baseline, to be confirmed by simulation before any silicon. Microring broadcast-and-weight is the scale-out path for throughput density once a first tile works[^zhou]; PCM banks become attractive later for non-volatile weight storage if a compatible process appears[^zhou]. Because the smallest photonics block costs £8,875[^cornerstone] — far beyond the ~$500 bring-up envelope — Stage 1 should validate the tile in simulation and target free electronic shuttles for the companion die (MZM drivers, TIAs, heater DACs, ADCs).

## 6. Key sources

1. LightCode: Compiling LLM Inference for Photonic-Electronic Systems — https://arxiv.org/abs/2509.16443 (full text: https://arxiv.org/html/2509.16443)
2. What Is Next for LLMs? Next-Generation AI Computing Hardware Using Photonic Computing — https://arxiv.org/abs/2505.05794
3. Lightening-Transformer: A Dynamically-operated Optically-interconnected Photonic Transformer Accelerator — https://arxiv.org/abs/2305.19533
4. Xu et al., 11 TOPS photonic convolutional accelerator for optical neural networks (Nature 2021) — https://www.nature.com/articles/s41586-020-03063-0
5. Feldmann et al., Parallel convolutional processing using an integrated photonic tensor core (Nature 2021) — https://www.nature.com/articles/s41586-020-03070-1
6. Tait et al., Neuromorphic photonic networks using silicon photonic weight banks (Sci. Rep. 2017) — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5547135/
7. Zhou et al., In-memory photonic dot-product engine with electrically programmable weight banks (Nat. Commun. 2023) — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10199927/
8. Reck et al., Experimental realization of any discrete unitary operator (Phys. Rev. Lett. 1994) — https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.73.58
9. Clements et al., An Optimal Design for Universal Multiport Interferometers (Optica 2016) — https://arxiv.org/abs/1603.08788
10. TechCrunch, From invisibility cloaks to AI chips: Neurophos raises $110M (Jan 2026) — https://techcrunch.com/2026/01/22/from-invisibility-cloaks-to-ai-chips-neurophos-raises-110m-to-build-tiny-optical-processors-for-inferencing/
11. CORNERSTONE MPW Schedule & Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/
12. IHP MPW Schedule & Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list

## 7. Open questions

- **Tuning power per heater element:** NOT FOUND — could not verify a per-element thermo-optic tuning-power number from fetched public sources; the MZI survey reports compute energy but not static heater power, and Tait et al. treat thermal effects qualitatively (cross-talk, calibration).
- **Largest demonstrated mesh/bank size for computing:** not settled — LightCode's survey counts >20 tape-outs but gives no maximum port count, and the primary demonstrations fetched here are small engines (16 WDM channels in Zhou; convolver-style engines in Xu and Feldmann rather than general M×N meshes).
- **Laser power share of system energy:** not quantified in fetched sources (converter and DRAM costs are; optical source wall-plug efficiency is not).
- Whether 4-bit-quantized LLM weights survive a ~6-ENOB analog channel end-to-end — needs Stage-1 simulation (LightCode's framework is a candidate) before silicon.
- PCM write endurance if layer weights are reprogrammed at LLM scale (one matrix per layer, swapped between layers).

## Footnotes

[^lightcode]: LightCode: Compiling LLM Inference for Photonic-Electronic Systems (Tomich et al., arXiv 2025) — https://arxiv.org/abs/2509.16443 (accessed 2026-11-27)
[^review]: What Is Next for LLMs? Next-Generation AI Computing Hardware Using Photonic Computing (arXiv 2025) — https://arxiv.org/abs/2505.05794 (accessed 2026-11-27)
[^lightning]: Lightening-Transformer (arXiv 2023) — https://arxiv.org/abs/2305.19533 (accessed 2026-11-27)
[^xu]: 11 TOPS photonic convolutional accelerator for optical neural networks (Xu et al., Nature 2021) — https://www.nature.com/articles/s41586-020-03063-0 (accessed 2026-11-27)
[^feldmann]: Parallel convolutional processing using an integrated photonic tensor core (Feldmann et al., Nature 2021) — https://www.nature.com/articles/s41586-020-03070-1 (accessed 2026-11-27)
[^tait]: Neuromorphic photonic networks using silicon photonic weight banks (Tait et al., Sci. Rep. 2017) — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5547135/ (accessed 2026-11-27)
[^zhou]: In-memory photonic dot-product engine with electrically programmable weight banks (Zhou et al., Nat. Commun. 2023) — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10199927/ (accessed 2026-11-27)
[^reck]: Experimental realization of any discrete unitary operator (Reck et al., Phys. Rev. Lett. 1994) — https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.73.58 (accessed 2026-11-27)
[^clements]: An Optimal Design for Universal Multiport Interferometers (Clements et al., Optica 2016) — https://arxiv.org/abs/1603.08788 (accessed 2026-11-27)
[^techcrunch]: From invisibility cloaks to AI chips: Neurophos raises $110M to build tiny optical processors for inferencing (TechCrunch, Jan 2026) — https://techcrunch.com/2026/01/22/from-invisibility-cloaks-to-ai-chips-neurophos-raises-110m-to-build-tiny-optical-processors-for-inferencing/ (accessed 2026-11-27)
[^cornerstone]: CORNERSTONE MPW Schedule & Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)
[^ihp]: IHP MPW Schedule & Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)
