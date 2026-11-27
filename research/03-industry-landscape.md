# Dossier 03 — Photonic AI compute industry landscape (2024–2026)

*Research dossier for photonic-llm-research. All sources accessed 2026-11-27; fetched page texts saved under research/pages/03-*.txt. Every company performance figure below is a CLAIM unless marked demonstrated; quotes are verbatim from the fetched sources.*

## 1. Topic overview

2024–2026 turned photonic AI compute from academic curiosity into a heavily funded category. Rounds in this window: Black Semiconductor €254.4M (Jun 2024)[^bs-dcd]; Lightmatter $400M at a $4.4B valuation (Oct 2024)[^lm-bw]; Celestial AI $250M (Mar 2025)[^cel-bw]; Neurophos $110M (Jan 2026)[^neuro-tc]; OLIX $220M at $1B (Feb 2026) then $312M at $3.3B (Aug 2026)[^olix-dcd][^olix-metirai]; Salience Labs $125M (Oct 2026)[^sal-bw]. A census of 74 non-von-Neumann compute companies reports their disclosed funding jumping from under half a billion dollars a year through 2023 to $3.7B in 2026, with photonic the largest category at $2.6B raised[^knowm]. Two camps have crystallized: photonic COMPUTE players building optical matrix-math engines for inference (Q.ANT, Lumai, OLIX, Neurophos, PHONOVA), and photonic INTERCONNECT players moving data as light between conventional chips (Lightmatter, Celestial AI, Salience Labs, Black Semiconductor). Tellingly, two of the interconnect camp's best-funded names began as compute companies and pivoted[^neuro-tc][^sal-dcd].

## 2. The players

**Q.ANT (Stuttgart), TRUMPF-backed[^qant-home],** computes Fourier transforms with light. At SC26 in mid-November 2026 it unveiled the NPU Gen 2+ — third generation, 16 optical cores, computing size-16 DFTs "in a single pass of interfering light" — available as a proof-of-concept Native Processing Server[^qant-wp][^qant-home]. This is the field's only demonstrated LLM workload on real photonic hardware: a whitepaper prepared with AMD documents token generation by a 1B-parameter, 36-layer model, about 58,000 optical DFTs per generated token[^qant-wp].

> A 1B-parameter, 36-layer model runs on an AMD Instinct™ MI210, while the DFTs of the Fourier attention layer run in optics[^qant-wp]

Q.ANT "plans commercial systems combining the two processors in the second half of 2027"; there is currently no public purchase or hosted access to the Gen 2+ demonstration setup, and no GPU-only comparison has been published[^qant-root].

**Lumai (Oxford spin-out[^lumai-optics])** does free-space 3D optical matrix-vector multiplication[^lumai-aiwiki] and had raised more than $10M by April 2025[^lumai-optics]. Its Iris Nova server (Apr 2026) is claimed as the first optical computing system for real-time billion-parameter LLM inference[^lumai-pr]:

> Iris Nova runs real-time inference on Llama 8B and 70B using a hybrid processor.[^lumai-pr]

The energy headline is a company estimate:

> According to the company’s estimates, Lumai servers deliver the same performance as conventional systems while consuming up to 90 percent less power.[^lumai-ie]

The Register, which reviewed the launch, calls the architecture "still in its infancy" and notes the chips have been opened to neocloud and hyperscaler evaluation[^lumai-reg]. Claimed roadmap: an early PCIe card at ~8,000 INT8 TOPS drawing ~500 W (EE Times, via secondary[^lumai-aiwiki]), and Iris Tetra at one exaOPS within a 10 kW power budget by 2029[^lumai-reg]. Every figure is a company projection.

**OLIX (London),** founded 2024 as Flux Computing, rebranded January 2026, founder James Dacombe[^olix-metirai][^olix-dcd], raised $220M at a $1B valuation in February 2026[^olix-dcd], then a $312M Series B at $3.3B in August 2026 — described as Europe's largest-ever semiconductor round — with backers including Arm, Reed Hastings and the UK government's Sovereign AI Fund[^olix-readsignal][^olix-metirai]. Its first chip, DX-1, targets the decode stage of 100B+ models, claims throughput above 10,000 tokens/s/user, and pairs dense on-chip SRAM with photonic compute instead of HBM[^olix-metirai]; stage-specific accelerators are linked by what the company calls a "slow and wide" photonic interconnect[^olix-metirai]; first customer deliveries are slated for H2 2027[^olix-metirai]. No silicon exists yet:

> That is a striking amount of capital for a company that has not shipped a chip.[^olix-metirai]

**Neurophos (Austin),** spun out of Duke University and Metacept[^neuro-tc], uses metasurface modulators as optical tensor cores[^neuro-tc] and raised a $110M Series A in January 2026 led by Gates Frontier with Microsoft's M12, Aramco Ventures and Bosch Ventures participating[^neuro-tc]. Its claimed Tulkas T100 pairs 470 petaOPS of FP4 with 768 GB of HBM at 1–2 kW[^neuro-reg]; The Register's framing is the right one:

> As impressive as all this sounds, it's important to remember that these figures are more like goal posts at this point.[^neuro-reg]

Production is not expected before mid-2028, initially at small volume, with the first chip used primarily as a prefill processor[^neuro-reg]:

> We're talking thousands of chips. Not tens of thousands of chips.[^neuro-reg]

**PHONOVA (Shanghai, founded 2026)** pitches a reconfigurable all-optical architecture combining interference and diffraction computing[^phonova-aimw]. Planned products: the Zhulong OPU-08 PCIe inference accelerator (claimed 256×256 core, 150 TOPS) and the Xuanjian TOCU-07 edge chip (claimed 128×128 core, 100 TOPS)[^phonova-aimw]:

> Initial chips have been sent for fabrication, stated performance awaits testing.[^phonova-aimw]

All PHONOVA facts here trace to a single aggregator site citing RFID World[^phonova-news]; nothing is independently verified.

**Adjacent and older generation.** Lightmatter, after an earlier optical-accelerator program, pivoted to photonic interconnect[^neuro-tc] and closed the field's biggest round:

> Lightmatter Raises $400M Series D; Quadruples Valuation to $4.4B as Photonics Leader for Next-Gen AI Data Centers[^lm-bw]

with the financing aimed at mass deployment of its Passage interconnect[^lm-bw]. Salience Labs (Oxford, founded 2021) started on photonic AI chips:

> Salience Labs Raises $11.5 Million Seed to Develop Ultra High-speed Chips Using Photonics for AI Applications[^sal-2022]

but is now an optical circuit switching company — an all-optical 32-port switch in March 2026, a 64-port version in September — and raised $125M in October 2026 with Intel Capital and AMD Ventures participating[^sal-dcd][^sal-bw]. Celestial AI builds the Photonic Fabric optical interconnect platform and raised a $250M Series C1 led by Fidelity in March 2025, taking total funding past $515M[^cel-bw]. Black Semiconductor (Aachen) uses graphene to build photonic chip-to-chip interconnects and secured €254.4M in June 2024 — one of the largest European chip raises — of which €25M was equity led by Porsche Ventures and Project A Ventures[^bs-dcd]. Luminous Computing, which tried to build a photonic AI supercomputer, is the cautionary tale:

> It folded in 2023 after raising $123 million.[^knowm]

Its IP later reached AMD through a spinout[^knowm]. LightOn, the historical OPU maker, launched its photonic co-processor in 2018 and saw it integrated into the Jean Zay supercomputer in 2021[^lighton-wiki], then left hardware behind:

> After starting as a hardware research project, the company pivoted to a SaaS platform.[^lighton-ftj]

It listed on Euronext Growth Paris in November 2024[^lighton-wiki].

## 3. Signal read

Four patterns hold across the field. First, hybrid photonic-electronic architecture is universal: Q.ANT's optics sit beside an AMD GPU[^qant-wp], Lumai pairs an optical tensor engine with digital control[^lumai-pr], OLIX pairs photonic compute with dense on-chip SRAM[^olix-metirai]; nobody ships a pure-photonics LLM machine. Second, stage specialization: OLIX attacks decode, Neurophos prefill, and Lumai targets compute-bound inference with prefill as a stated longer-term plan[^lumai-reg] — each player picks one bottleneck. Third, the camps disagree about memory: OLIX abandons HBM for SRAM[^olix-metirai] while Neurophos pairs its optics with 768 GB of HBM[^neuro-reg]. Fourth, the revenue is in interconnect: the census's best-funded company, Lightmatter, now sells photonic interconnects, and Salience Labs moved from photonic computing to optical switching[^knowm].

Demonstrated versus claimed is stark. Exactly one player — Q.ANT — shows real hardware running a real LLM workload, and only as a GPU-attached coprocessor at about 1B parameters[^qant-wp]. Lumai's 8B/70B real-time claim is a company launch announcement, with The Register still calling the architecture "still in its infancy"[^lumai-reg]. OLIX has shipped nothing[^olix-metirai]; Neurophos's numbers are self-described goal posts[^neuro-reg]; PHONOVA awaits first silicon[^phonova-aimw]. For small-model inference, the 2026 demos establish less than they appear to: Q.ANT's ~1B demo needed a datacenter GPU as host, and no player anywhere demonstrates sub-2B or edge-scale photonic LLM inference.

## 4. Implications for our project

The industry pattern independently validates the parent's hybrid verdict: the most advanced public demonstration in existence is a photonic tile doing one fixed transform beside a digital host doing everything else[^qant-wp]. Nobody targets the hobbyist or small-model segment; the only edge-positioned product, PHONOVA's TOCU-07, is untested and thinly sourced[^phonova-aimw]. Gaps a small project can genuinely explore: (a) small-model (1.7B) photonic MVM for decode-stage math has no commercial champion; (b) the industry publishes performance claims but no bring-up recipes, so documented low-cost photonic-electronic interfacing is open territory; (c) PHONOVA's claimed core sizes (128×128, 256×256) are themselves hobby-adjacent scales, so simulating what such a core contributes to a Jetson-class host is directly relevant[^phonova-aimw]. The economics also bound us: first silicon in this field costs $100M+ and lands in 2027–2028 (Q.ANT H2 2027[^qant-root]; OLIX H2 2027[^olix-metirai]; Neurophos mid-2028[^neuro-reg]), so a ~$500 project must stay simulation-first plus free electronic shuttles, treating every company number as roadmap context, not reference.

## 5. Recommendation

Define the photonic-llm-research target as a hybrid photonic-electronic tile assisting Spark-X2.6-1.7B inference math on a Jetson-class digital host, mirroring the Q.ANT pattern[^qant-wp]. Stage it simulator-first (Stage 1), then a free IHP OpenMPW electronic companion die for drivers, TIAs and DACs (Stage 2); no photonic MPW spend inside the $500 envelope. Treat Q.ANT's SC26 whitepaper as the existence proof for hybrid small-model photonic inference[^qant-wp], Lumai's Iris as evidence that claims run years ahead of verifiable silicon[^lumai-reg], and all TOPS/petaOPS figures as company projections. Re-assess once Q.ANT or OLIX actually ships, expected H2 2027[^qant-root][^olix-metirai].

## 6. Key sources

1. https://qant.com/wp-content/uploads/2026/11/20261116_Whitepaper-Computing-Attention-with-Light.pdf
2. https://qant.com/
3. https://rootaccessguy.com/2026/11/qant-photonic-coprocessor-ai-inference.html
4. https://www.globenewswire.com/news-release/2026/04/28/3282858/0/en/lumai-launches-the-world-s-first-optical-computing-system-for-real-time-billion-parameter-llm-inference.html
5. https://interestingengineering.com/innovation/worlds-first-optical-computing-system-ai
6. https://aiwiki.ai/wiki/lumai
7. https://optics.org/news/photonic-computing-startup-lumai-lands-10m
8. https://www.theregister.com/software/2026/05/03/inference-is-giving-ai-chip-startups-a-2nd-chance-to-shine/5229422
9. https://www.datacenterdynamics.com/en/news/uk-chip-startup-olix-raises-220m-for-development-of-photonic-ai-chips-that-forgo-the-need-for-hbm-report/
10. https://www.metirai.com/blog/olix-312-million-photonic-ai-inference-chips-2026
11. https://www.readsignal.io/article/olix-photonic-otpu-hbm-inference-economics-2026
12. https://techcrunch.com/2026/01/22/from-invisibility-cloaks-to-ai-chips-neurophos-raises-110m-to-build-tiny-optical-processors-for-inferencing/
13. https://www.theregister.com/on-prem/2026/01/24/neurophos-bets-on-optical-transistors-to-bend-moores-law/4236639
14. https://www.ai-market-watch.com/company/phonova
15. https://www.ai-market-watch.com/news/phonova-sends-server-and-edge-optical-computing-chips-for-fabrication-3dwvjz
16. https://www.businesswire.com/news/home/20261014617850/en/Salience-Labs-Secures-$125-Million-in-Series-B-Funding-to-Scale-Photonic-Networking-Chips-for-AI-Datacenter-Infrastructure
17. https://www.datacenterdynamics.com/en/news/optical-switching-startup-salience-labs-raises-125m-with-amd-and-intel-participating-in-round/
18. https://www.businesswire.com/news/home/20220512005064/en/Salience-Labs-Raises-$11.5-Million-Seed-to-Develop-Ultra-High-speed-Chips-Using-Photonics-for-AI-Applications
19. https://www.businesswire.com/news/home/20241016498931/en/Lightmatter-Raises-$400M-Series-D-Quadruples-Valuation-to-$4.4B-as-Photonics-Leader-for-Next-Gen-AI-Data-Centers
20. https://www.businesswire.com/news/home/20250310333743/en/Celestial-AI-Secures-$250-Million-Funding-to-Revolutionize-AI-Infrastructure-with-Its-Photonic-Fabric
21. https://www.datacenterdynamics.com/en/news/black-semiconductor-raises-2746m-for-graphene-chips/
22. https://knowm.ai/blog/chip-companies-von-neumann-bottleneck/
23. https://en.wikipedia.org/wiki/LightOn
24. https://www.frenchtechjournal.com/lighton-ipo-tear-down-europe-genai/

## 7. Open questions

- No independent benchmark of Lumai's Iris Nova exists; the 8B/70B real-time claim rests on company PR and press repetition[^lumai-pr][^lumai-reg].
- Q.ANT's demo has no published latency or output-quality comparison against a GPU-only server[^qant-root].
- OLIX has announced no tapeout; what exists beyond the architecture pitch is unknown[^olix-metirai].
- PHONOVA: NOT FOUND in primary or established-press sources; all facts trace to one aggregator citing RFID World[^phonova-aimw][^phonova-news].
- Lightmatter's earlier compute product line (Envise) and Salience Labs' original microring-modulator design: NOT FOUND in fetched sources — the pivots are covered, the product details are not.
- Why Luminous Computing folded despite $123M raised is documented only at census level[^knowm].
- Whether Q.ANT's H2 2027 commercial systems will be generally purchasable or pilot-only remains open[^qant-root].

## Footnotes

[^qant-wp]: Computing Attention with Light: First LLM Inference with a Photonic Accelerator alongside a GPU (Q.ANT whitepaper) — https://qant.com/wp-content/uploads/2026/11/20261116_Whitepaper-Computing-Attention-with-Light.pdf (accessed 2026-11-27)
[^qant-home]: Q.ANT — Photonic computing for energy-efficient AI and HPC — https://qant.com/ (accessed 2026-11-27)
[^qant-root]: Can a chip that computes with light take some work off an AI GPU? (Root Access Guy) — https://rootaccessguy.com/2026/11/qant-photonic-coprocessor-ai-inference.html (accessed 2026-11-27)
[^lumai-pr]: Lumai Launches the World's First Optical Computing System for Real-Time, Billion-Parameter LLM Inference (GlobeNewswire) — https://www.globenewswire.com/news-release/2026/04/28/3282858/0/en/lumai-launches-the-world-s-first-optical-computing-system-for-real-time-billion-parameter-llm-inference.html (accessed 2026-11-27)
[^lumai-ie]: UK firm unveils world's first optical system for real-time LLM inference (Interesting Engineering) — https://interestingengineering.com/innovation/worlds-first-optical-computing-system-ai (accessed 2026-11-27)
[^lumai-aiwiki]: Lumai — https://aiwiki.ai/wiki/lumai (accessed 2026-11-27)
[^lumai-optics]: Photonic computing startup Lumai lands $10M (optics.org) — https://optics.org/news/photonic-computing-startup-lumai-lands-10m (accessed 2026-11-27)
[^lumai-reg]: Inference is giving AI chip startups a second chance to make their mark (The Register) — https://www.theregister.com/software/2026/05/03/inference-is-giving-ai-chip-startups-a-2nd-chance-to-shine/5229422 (accessed 2026-11-27)
[^olix-dcd]: UK chip startup Olix raises $220m for development of photonic AI chips that forgo the need for HBM – report (DCD) — https://www.datacenterdynamics.com/en/news/uk-chip-startup-olix-raises-220m-for-development-of-photonic-ai-chips-that-forgo-the-need-for-hbm-report/ (accessed 2026-11-27)
[^olix-metirai]: OLIX Raises $312M to Build AI Chips That Compute With Light (metir) — https://www.metirai.com/blog/olix-312-million-photonic-ai-inference-chips-2026 (accessed 2026-11-27)
[^olix-readsignal]: OLIX Just Raised $312M to Kill the HBM Bottleneck (Signal) — https://www.readsignal.io/article/olix-photonic-otpu-hbm-inference-economics-2026 (accessed 2026-11-27)
[^neuro-tc]: From invisibility cloaks to AI chips: Neurophos raises $110M to build tiny optical processors for inferencing (TechCrunch) — https://techcrunch.com/2026/01/22/from-invisibility-cloaks-to-ai-chips-neurophos-raises-110m-to-build-tiny-optical-processors-for-inferencing/ (accessed 2026-11-27)
[^neuro-reg]: Neurophos bets on optical transistors to bend Moore's Law (The Register) — https://www.theregister.com/on-prem/2026/01/24/neurophos-bets-on-optical-transistors-to-bend-moores-law/4236639 (accessed 2026-11-27)
[^phonova-aimw]: PHONOVA — AI Startup Profile (AI Market Watch) — https://www.ai-market-watch.com/company/phonova (accessed 2026-11-27)
[^phonova-news]: Phonova sends server and edge optical computing chips for fabrication (AI Market Watch) — https://www.ai-market-watch.com/news/phonova-sends-server-and-edge-optical-computing-chips-for-fabrication-3dwvjz (accessed 2026-11-27)
[^sal-bw]: Salience Labs Secures $125 Million in Series B Funding to Scale Photonic Networking Chips for AI Datacenter Infrastructure (Business Wire) — https://www.businesswire.com/news/home/20261014617850/en/Salience-Labs-Secures-$125-Million-in-Series-B-Funding-to-Scale-Photonic-Networking-Chips-for-AI-Datacenter-Infrastructure (accessed 2026-11-27)
[^sal-dcd]: Optical switching startup Salience Labs raises $125m with AMD and Intel participating in round (DCD) — https://www.datacenterdynamics.com/en/news/optical-switching-startup-salience-labs-raises-125m-with-amd-and-intel-participating-in-round/ (accessed 2026-11-27)
[^sal-2022]: Salience Labs Raises $11.5 Million Seed to Develop Ultra High-speed Chips Using Photonics for AI Applications (Business Wire) — https://www.businesswire.com/news/home/20220512005064/en/Salience-Labs-Raises-$11.5-Million-Seed-to-Develop-Ultra-High-speed-Chips-Using-Photonics-for-AI-Applications (accessed 2026-11-27)
[^lm-bw]: Lightmatter Raises $400M Series D; Quadruples Valuation to $4.4B as Photonics Leader for Next-Gen AI Data Centers (Business Wire) — https://www.businesswire.com/news/home/20241016498931/en/Lightmatter-Raises-$400M-Series-D-Quadruples-Valuation-to-$4.4B-as-Photonics-Leader-for-Next-Gen-AI-Data-Centers (accessed 2026-11-27)
[^cel-bw]: Celestial AI Secures $250 Million Funding to Revolutionize AI Infrastructure with Its Photonic Fabric (Business Wire) — https://www.businesswire.com/news/home/20250310333743/en/Celestial-AI-Secures-$250-Million-Funding-to-Revolutionize-AI-Infrastructure-with-Its-Photonic-Fabric (accessed 2026-11-27)
[^bs-dcd]: Black Semiconductor raises $274.6m for graphene chips (DCD) — https://www.datacenterdynamics.com/en/news/black-semiconductor-raises-2746m-for-graphene-chips/ (accessed 2026-11-27)
[^knowm]: The Chip Companies Trying to Break the von Neumann Bottleneck (Knowm) — https://knowm.ai/blog/chip-companies-von-neumann-bottleneck/ (accessed 2026-11-27)
[^lighton-wiki]: LightOn (Wikipedia) — https://en.wikipedia.org/wiki/LightOn (accessed 2026-11-27)
[^lighton-ftj]: La Machine Special Edition: LightOn IPO Tear Down (French Tech Journal) — https://www.frenchtechjournal.com/lighton-ipo-tear-down-europe-genai/ (accessed 2026-11-27)
