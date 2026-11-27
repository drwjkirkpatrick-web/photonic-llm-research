# Dossier 04 — Fabrication access and bring-up on a ~$500 envelope

Project: photonic-llm-research. Date: 2026-11-27. Scope: fabrication and bring-up for a hobby-scale
photonic-electronic project with a ~$500 envelope and a free-shuttle-only policy. All prices are
in the vendor's native currency. Page texts are saved under research/pages/04-*.txt.

## 1. Topic overview

Open silicon has a genuine free tier; open photonics does not. IHP-Open-DesignLib is the central
repository for open-source IC designs and the hub of IHP's Free MPW concept, funded by the German
FMD-QNC project[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)][One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)]. The equivalent photonic foundry seat is strictly commercial: CORNERSTONE's
smallest 220 nm SOI block is £8,875, IHP's monolithic photonic BiCMOS is €9,000 per mm², and AIM
Photonics lists $28,600 for twenty 25 mm² passive chips[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)][IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)][AIM Photonics Silicon Photonics MPW Pricing — https://www.aimphotonics.com/mpw-pricing (accessed 2026-11-27)]. That is the cost cliff: the gap between $0 electronic tape-out and a five-figure photonic seat
is a wall, not a slope. The cheapest verified photonic entry anywhere is imec's €10,500 EU-academic
quarter block via Europractice[EUROPRACTICE 2026 run schedules and prices — https://europractice-ic.com/schedules-prices-2026/ (accessed 2026-11-27)]. A $500 budget therefore cannot buy photonic fabrication at
all; it can only furnish the bench around free electronic silicon, or buy optics while silicon
stays simulated. MPW economics are identical on both sides — many designs share one wafer[CORNERSTONE Multi-Project Wafer (MPW) Service — https://cornerstone.sotonfab.co.uk/mpw/how-it-works/ (accessed 2026-11-27)] — but only the electronic side has a sponsor paying for hobbyists' area.

## 2. The shuttles

**IHP OpenMPW — electronics.** IHP's open-silicon program fabricates community designs in SG13G2
(0.13 µm SiGe BiCMOS, HBTs at fT/fmax 350/450 GHz) and SG13CMOS (the same flow without HBTs)[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)][IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)].

> A 0.13 µm BiCMOS technology with much higher bipolar performance of fT/fmax = 350/450 GHz.

The free shuttles are documented: seven runs between May 2024 and September 2025, each
offering 10–220 mm² of area[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)]. Openness is the admission price — Apache 2.0 release plus
publication in IHP's GitHub repository buys the lowest-cost tier[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> Customers who choose to release their designs under the **Apache License 2.0** can benefit from our **lowest-cost MPW offering**.
>
> all submitted design data must be compatible with open-source EDA tools and published in IHP's dedicated GitHub repository.

Customers who keep their IP private pay 20% off the standard price instead[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> IHP offers participation in the same open-silicon MPW program at **20% off the standard MPW price**.

IHP plans two OpenMPW runs per year[One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)]; the published MPW schedule marks open-source tape-ins on
2026-11-16, 2027-03-14, 2027-04-18, 2027-11-14 and into 2028[IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)].

> Nov 16, 26 **OS**

Turnaround is roughly 6–8 months from tape-in to samples[One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)][IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> The turn around processing time is approx. 6 months for CMOS - 8 months for BiCMOS
>
> **SG13G2:** Approximately **6 months** processing time

A run only starts once total booked area clears a minimum (90 mm² for the CMOS5L education
technology)[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> The MPW run will only start once the total area requested by all customers exceeds the minimum required area.

Each submission returns 40 bare-die samples[IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)][IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)]; free-run samples are stored at IHP, and
anyone — not just the designer — can rent them for evaluation[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)][One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)].

> The samples/wafers from free OpenMPW will be stored at IHP
>
> the designer or literally anyone can rent the sample for joint evaluation for a limited amount of time

When a run is not free, the open-source price is 2,800 €/mm² for SG13G2 and 1,500 €/mm² for
SG13CMOS5L (the November 2026 CMOS5L run was listed at 1,209 €/mm²)[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)][One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)]. The next listed
SG13G2 open-source run has a registration deadline of 2027-03-29[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> - SG13G2 - 2800€ per ㎟

**IHP paid photonics — SG25H7_EPIC.** IHP's monolithic route puts electronics and photonics on
one die: 0.25 µm CMOS, npn HBTs, Ge photodiodes and a full C/O-band photonic device set[IHP MPW and Prototyping Service — https://www.ihp-microelectronics.com/services/research-services/mpw-prototyping-service (accessed 2026-11-27)].

> monolithic photonic BiCMOS technology comprising npn HBTs with fT / fmax = >350/>500 GHz, Ge-fin photodiodes with f3dB >110 GHz, and full photonic device set for C/O-band

The 2026 non-commercial price is €9,000 per mm²[IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)]; at the 2 mm² preferred maximum for open
designs[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)] that is about €18,000 per project — and EPIC also appears in Europractice's 2026
IHP schedule with a November tape-in[EUROPRACTICE 2026 run schedules and prices — https://europractice-ic.com/schedules-prices-2026/ (accessed 2026-11-27)].

> | SG25H7\_EPIC | € 9000 |
>
> SG25H7\_EPIC A photonic BiCMOS technology

**CORNERSTONE — Southampton.** CORNERSTONE runs an open-access 220 nm SOI silicon-photonics MPW
service[CORNERSTONE Multi-Project Wafer (MPW) Service — https://cornerstone.sotonfab.co.uk/mpw/how-it-works/ (accessed 2026-11-27)].

> MPW runs allow multiple designs from different users to be fabricated on a shared wafer, significantly reducing the costs and risks of photonic chip development.

A 5.5 × 4.9 mm block costs £8,875 passive, £14,700 with heaters, £34,500 active[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)].

> | 5.5 mm x 4.9 mm | £34,500 | £14,700 | £8,875 |

UK universities and first-time UK SMEs get 50% off all runs until May 2029[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)].

> | UK University | **50% off** |
>
> | UK SME 1st time users | **50% off** |
>
> access to all MPW runs until May 2029 will be 50% subsidised by the CORNERSTONE Photonics Innovation Centre.

MPW #50 closed on 11 November 2026; MPW #51 launches March 2027[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)].

> | MPW #50 – 220 nm SOI | September 2026 | 14/10/2026 | 11/11/2026 |
>
> | MPW #51 – 220 nm SOI | March 2027 | 21/04/2027 | 19/05/2027 |

Delivery is 14 weeks for passive or heater blocks, 36 weeks for active[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)]. The published
schedule implies four calls launching in 2026 and eight in 2027 across the SOI, SiN, Ge-on-Si and
student lines; the "up to 6 calls per year" figure could not be found as a stated claim — NOT
FOUND — could not verify[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)].

> | SOI passive only | 14 weeks |
>
> | SOI active | 36 weeks |

**Tiny Tapeout / ChipFoundry — electronics only.** Tiny Tapeout's open shuttles are SKY26d,
SKY26e and GF26c, with Wokwi and HDL submission templates for the SkyWater, GF and IHP shuttles
plus a SKY analog template[Tiny Tapeout — https://tinytapeout.com/ (accessed 2026-11-27)]. Pricing is calculator-only — no static public price exists —
NOT FOUND — could not verify[Tiny Tapeout FAQ — https://tinytapeout.com/faq/ (accessed 2026-11-27)].

> IHP Wokwi submission template
>
> SKY Analog submission template
>
> You can use our handy [calculator](https://app.tinytapeout.com/calculator?tiles=1&pcbs=1) to check pricing.

Buyers get one chip per order, on SkyWater 130 nm, with up to a year from order to delivery[Tiny Tapeout FAQ — https://tinytapeout.com/faq/ (accessed 2026-11-27)].

> We are using the open source Skywater 130nm
>
> You only get 1 chip. If you want more chips you have to order more of the devkit PCBs
>
> The chips are taking between 6 and 9 months to manufacture.

ChipFoundry, Tiny Tapeout's production arm, sells chipIgnite at $14,950 per tape-out: a pre-built
RISC-V SoC, up to 15 mm², a choice of 100 QFN-packaged parts or bare die, and an evaluation
board[ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)].

> **$14,950**per tapeout
>
> Option of 100 QFN-packaged parts or Bare Die

The CI2612 shuttle commits 4 November 2026, tapes out 7 December 2026 and delivers 25 May
2027[ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)].

> | Commitment Date | November 4, 2026 | March 20, 2027 | July 24, 2027 |
>
> | Tapeout Date | December 7, 2026 | May 19, 2027 | September 22, 2027 |

chipDiscover is a lower-cost FPGA-based kit that funnels into Tiny Tapeout[ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)]. Crucially, none of
these platforms offers integrated photonics: every listed technology — SkyWater 130 nm, GF, IHP
SG13 — is purely electronic[ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)][ChipFoundry IP Catalog — https://chipfoundry.io/ip-catalog (accessed 2026-11-27)][Tiny Tapeout — https://tinytapeout.com/ (accessed 2026-11-27)][Tiny Tapeout FAQ — https://tinytapeout.com/faq/ (accessed 2026-11-27)].

> 130nmSkyWater process node

**Paid alternates — indicative.** AIM Photonics publishes list prices: passive PICs $28,600
member / $34,320 non-member per twenty 25 mm² chips; active PICs from $35,750 / $42,900 per
twenty 8 mm² chips[AIM Photonics Silicon Photonics MPW Pricing — https://www.aimphotonics.com/mpw-pricing (accessed 2026-11-27)].

> | 25 mm2 | $28,600 | $34,320 |
>
> | 8 mm2 | $35,750 | $42,900 |

Through Europractice (discounted tier for EU academic institutions), imec's iSiPP50G silicon
photonics costs €11,000 standard / €10,500 discounted for a 2.5 × 2.5 mm quarter block, and
GlobalFoundries' 45SPCLO silicon photonics is €242,000 per 5 × 5 mm block[EUROPRACTICE 2026 run schedules and prices — https://europractice-ic.com/schedules-prices-2026/ (accessed 2026-11-27)].

> There are two prices in the Europractice lists: Discounted and Standard.
>
> Quarter block (2.5mm x 2.5mm) | 11,000 | 10,500 |
>
> 45nm SPCLO -Silicon Photonics (price per fixed block 5mm x 5mm) | 242,000 | 220,000 |

VTT's 3 µm SOI photonics MPW could not be priced from public sources — its offering PDFs
(2020–2022) now return 404 — NOT FOUND — could not verify.

## 3. The solo-silicon proof point

800G-EPCD is the existence proof that one individual can carry photonic-adjacent silicon through a
free shuttle[800G-EPCD: 400G/800G PAM4 Optical Transceiver Analog Front-End (GitHub, v-er) — https://github.com/v-er/800G-EPCD (accessed 2026-11-27)]. This independent, open-source project architects, lays out and fabricates a
standalone SiGe BiCMOS analog front end — a 40 Gbps transimpedance amplifier and a 30 GHz
Mach-Zehnder modulator driver — on the IHP SG13G2 OpenMPW shuttle, targeting October 2026
tape-out[800G-EPCD: 400G/800G PAM4 Optical Transceiver Analog Front-End (GitHub, v-er) — https://github.com/v-er/800G-EPCD (accessed 2026-11-27)].

> **Target Tapeout:** OpenMPW Shuttle (October 2026)
>
> the standalone SiGe BiCMOS Analog Front End (TIA and Cascode Driver) via the IHP SG13G2 OpenMPW shuttle
>
> a complete Analog Front-End (AFE) comprising a 40 Gbps Transimpedance Amplifier (TIA) and a 30 GHz Mach-Zehnder Modulator (MZM) Driver

Those are precisely the blocks an electronic companion die for a photonic tile needs: modulator
drivers, TIAs, and by extension heater DACs, ADC front-ends and digital control. The project's own
framing — validated silicon as reusable IP for a future monolithic photonic process — is the
electronic-first, photonics-later sequencing this project should copy[800G-EPCD: 400G/800G PAM4 Optical Transceiver Analog Front-End (GitHub, v-er) — https://github.com/v-er/800G-EPCD (accessed 2026-11-27)].

> establishing a fully proven, physical IP foundation ready for future monolithic SG25H5EPIC scaling

## 4. Bring-up on ~$500

Real prices found this sweep, native currency: a 1550 nm DFB laser module with 4 mW fiber output
is $59[BeamQ 1550nm DFB laser category — https://beamq.com/1550nm-dfb-laser-c-259_263.html (accessed 2026-11-27)]; a benchtop C-band tunable laser (Thorlabs TLX1) is $11,402.40[Thorlabs TLX1 Benchtop Tunable Laser Source, C-Band — https://www.thorlabs.com/item/tlx1 (accessed 2026-11-27)]; a manual fiber
polarization controller (Thorlabs FPC562) is $372.42[Thorlabs FPC562 Fiber Polarization Controller — https://www.thorlabs.com/item/FPC562 (accessed 2026-11-27)]; programmable TEC controllers for
temperature stabilization run $134.10–$242.10[Opt Lasers TEC Controllers for Laser Diodes — https://optlasers.com/tec-controllers/ (accessed 2026-11-27)]; the ADALM2000 USB ADC/DAC active-learning
module is €244.06 ex-VAT at DigiKey[DigiKey: Analog Devices ADALM2000 — https://www.digikey.ie/en/products/detail/analog-devices-inc/ADALM2000/7019661 (accessed 2026-11-27)].

> [1550nm 1551nm DFB laser diode fiber output power 4mW](https://beamq.com/1550nm-1551nm-dfb-laser-diode-fiber-output-power-4mw-p-1921.html) $59.00
>
> TLX1Benchtop Tunable Laser Source, C-Band $11,402.40
>
> FPC562Fiber Polarization Controller, 3 Ø56 mm Paddles, SMF-28e+, FC/APC Connectors $372.42
>
> This version can COOL only. $134.10 $149.00
>
> With versatile inputs and outputs, it offers precise temperature control. $242.10 $269.00
>
> | 1 | €244.06000 | €244.06 |

Edge-coupling fiber array units — the part that actually connects fiber to a photonic chip — are
quote-only, with no public price: NOT FOUND — could not verify[Advanced Fiber Resources: Detachable Collimator Array (FAU edge coupling) — https://www.fiber-resources.com/FiberArray/457.html (accessed 2026-11-27)].

> The Edge-Coupling Fiber Array Unit is designed for High-Precision optical coupling between fiber arrays and photonic integrated circuits, including silicon photonics

Probe access is the other open item: Ossila markets explicitly low-cost probe stations, but no
price is exposed on the fetched collection page — NOT FOUND — could not verify[Ossila Probe Stations — https://www.ossila.com/collections/probe-station (accessed 2026-11-27)]. Packaging is
the workaround: IHP QFN-packages open-source dies for 320 € bonding setup plus 690 € per ten
QFN-24 parts (€1,010 for ten packaged chips), which removes most probing needs[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)];
chipIgnite ships 100 QFN parts and an evaluation board in its $14,950 price[ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)].

> A setup fee of 320 € per bonding diagram will be charged.
>
> | 10 pieces | 690,00 € | 700,00 € | 710,00 € | 750,00 € | 790,00 € |

The bench arithmetic is unforgiving: laser + polarization controller + TEC controller alone
total $565.52 — over the envelope before any converter, coupler or packaging. $500 buys either the optical front end or the instrumentation, not both. What makes free
silicon viable anyway: IHP stores OpenMPW samples and rents them to anyone[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)][IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)].

> Option to **rent a wafer** for measurement and evaluation
>
> **40 bare die samples**
>
> As default 40 diced samples will be delivered.

A first electro-optic smoke test therefore needs only a $59 module, a sub-$250 TEC loop and a
~€244 ADALM2000 — with the die itself rented or QFN-mounted rather than owned.

## 5. Recommendation

Ranked for this project:

- **(a) Pure simulation — $0, now.** Proves the architecture and produces companion-die
  schematics; retires no fabrication or bring-up risk. Always first.
- **(b) IHP SG13G2 companion die via OpenMPW — free if funded, else 2,800 €/mm².** A 2 mm² die
  is €5,600 at worst; free under the funded program[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)][Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)]. Next SG13G2 open-source
  registration is 2027-03-29, silicon roughly 6–8 months later[IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)][One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)]. Proves the MZM-driver,
  TIA, heater-DAC and ADC blocks as measured silicon, in exactly the 800G-EPCD pattern[800G-EPCD: 400G/800G PAM4 Optical Transceiver Analog Front-End (GitHub, v-er) — https://github.com/v-er/800G-EPCD (accessed 2026-11-27)];
  photonics stays external.
- **(c) University partnership for a photonics MPW slot — pursue in parallel.** CORNERSTONE's 50%
  university subsidy takes the smallest block to £4,437.50[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)]; EU academic status halves
  imec's quarter block to €10,500[EUROPRACTICE 2026 run schedules and prices — https://europractice-ic.com/schedules-prices-2026/ (accessed 2026-11-27)]. A partner turns photonics from £8,875 into a feasible
  ask and eventually proves real photonic MVM hardware.
- **(d) Paid CORNERSTONE minimum block — not now.** £8,875 passive-only (heaters £14,700; active
  £34,500) is 17.75× the entire $500 budget at GBP/USD parity, more at any realistic
  rate[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)]. Requires an explicit budget decision.

Sequencing: (a) immediately, (b) at the March 2027 registration, (c) as standing outreach, (d)
only after a budget review.

## Key sources

1. Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)
2. One year of experience with IHP OpenMPW shuttles: a review (FSiC 2025, K. Herman) — https://wiki.f-si.org/images/5/50/FSiC2025_TapeOut.pdf (accessed 2026-11-27)
3. IHP Schedule and Price List — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/schedule-price-list (accessed 2026-11-27)
4. IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)
5. IHP MPW and Prototyping Service — https://www.ihp-microelectronics.com/services/research-services/mpw-prototyping-service (accessed 2026-11-27)
6. CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)
7. CORNERSTONE Multi-Project Wafer (MPW) Service — https://cornerstone.sotonfab.co.uk/mpw/how-it-works/ (accessed 2026-11-27)
8. ChipFoundry — https://chipfoundry.io/ (accessed 2026-11-27)
9. ChipFoundry IP Catalog — https://chipfoundry.io/ip-catalog (accessed 2026-11-27)
10. Tiny Tapeout — https://tinytapeout.com/ (accessed 2026-11-27)
11. Tiny Tapeout FAQ — https://tinytapeout.com/faq/ (accessed 2026-11-27)
12. 800G-EPCD: 400G/800G PAM4 Optical Transceiver Analog Front-End (GitHub, v-er) — https://github.com/v-er/800G-EPCD (accessed 2026-11-27)
13. AIM Photonics Silicon Photonics MPW Pricing — https://www.aimphotonics.com/mpw-pricing (accessed 2026-11-27)
14. EUROPRACTICE 2026 run schedules and prices — https://europractice-ic.com/schedules-prices-2026/ (accessed 2026-11-27)
15. BeamQ 1550nm DFB laser category — https://beamq.com/1550nm-dfb-laser-c-259_263.html (accessed 2026-11-27)
16. Thorlabs TLX1 Benchtop Tunable Laser Source, C-Band — https://www.thorlabs.com/item/tlx1 (accessed 2026-11-27)
17. Thorlabs FPC562 Fiber Polarization Controller — https://www.thorlabs.com/item/FPC562 (accessed 2026-11-27)
18. Opt Lasers TEC Controllers for Laser Diodes — https://optlasers.com/tec-controllers/ (accessed 2026-11-27)
19. DigiKey: Analog Devices ADALM2000 — https://www.digikey.ie/en/products/detail/analog-devices-inc/ADALM2000/7019661 (accessed 2026-11-27)
20. Advanced Fiber Resources: Detachable Collimator Array (FAU edge coupling) — https://www.fiber-resources.com/FiberArray/457.html (accessed 2026-11-27)
21. Ossila Probe Stations — https://www.ossila.com/collections/probe-station (accessed 2026-11-27)

## Open questions

- IHP free-area continuation: the funded free runs covered 2024–2025; the docs say continuation
  "is to be worked out" and 2026+ open-source runs currently carry per-mm² prices[Welcome to IHP-Open-DesignLib documentation! — https://ihp-open-ip.readthedocs.io/en/latest/ (accessed 2026-11-27)][IHP Open-Silicon MPW Access (IHP Services) — https://www.ihp-microelectronics.com/services/research-and-prototyping-service/mpw-prototyping-service/low-cost-open-source-mpw-access-1 (accessed 2026-11-27)]. Watch IHP announcements.

> In the project, a continuation for the provision of free area for the open source community is to be worked out.

- IHP sample purchase: only rental was verified — a "buy" option is NOT FOUND — could not verify.
- CORNERSTONE call frequency: "up to 6 calls per year" not stated on the schedule page (derived
  counts: four launches in 2026, eight in 2027); CORNERSTONE PDK licensing terms not on the
  fetched pages — NOT FOUND — could not verify[CORNERSTONE MPW Schedule and Costs — https://cornerstone.sotonfab.co.uk/mpw/mpw-schedule-costs/ (accessed 2026-11-27)][CORNERSTONE Multi-Project Wafer (MPW) Service — https://cornerstone.sotonfab.co.uk/mpw/how-it-works/ (accessed 2026-11-27)].
- VTT photonics MPW pricing: no public price; offering PDFs offline — NOT FOUND — could not
  verify.
- Edge-coupler FAU prices and low-cost probe-station prices: quote-only / not exposed — NOT
  FOUND — could not verify[Advanced Fiber Resources: Detachable Collimator Array (FAU edge coupling) — https://www.fiber-resources.com/FiberArray/457.html (accessed 2026-11-27)][Ossila Probe Stations — https://www.ossila.com/collections/probe-station (accessed 2026-11-27)].
- Tiny Tapeout static tile pricing: calculator-only; no public static price — NOT FOUND — could
  not verify[Tiny Tapeout FAQ — https://tinytapeout.com/faq/ (accessed 2026-11-27)]. Tiny Tapeout/ChipFoundry "IHP analog / custom-GDS" templates: only SKY analog
  plus IHP Wokwi/Verilog templates were found — NOT FOUND — could not verify[Tiny Tapeout — https://tinytapeout.com/ (accessed 2026-11-27)].
- Currency: EUR/GBP prices were not converted to USD (no FX source fetched); comparisons use
  native-currency figures only.
