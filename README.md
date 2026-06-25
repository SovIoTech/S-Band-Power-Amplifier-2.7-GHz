# 2.7 GHz S Band Power Amplifier

A 2.7 GHz S band power amplifier built around a packaged transistor. Matching networks tuned against the client substrate, stability factors k and mu verified across the band, low pass harmonic filter on the output to push the second and third harmonics down.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in S band radar and high power test instrumentation at 2.7 GHz. A client building a weather radar transmit chain or an S band test source needs a power amplifier that hits the rated output, does not oscillate, and does not pollute the spectrum with second and third harmonics. The hard parts are stability and harmonics. A PA that is conditionally stable can break into oscillation when the load impedance walks, and a PA without a clean output filter shows up on a spectrum analyser as a comb of harmonics that fail emission limits. This design pins both. The input and output matching are tuned for the actual substrate the client orders, not a vendor reference, k and mu are checked across the band not just at centre, the bias path uses a quarter wave choke with staggered decoupling so the RF rail does not modulate the gate, and the low pass output filter puts the second harmonic at 5.4 GHz and the third at 8.1 GHz well below the spec limit.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2025-12-06.pdf` | Schematic. |
| `PCB_PCB1_2025-12-06.pdf` | PCB artwork. |
| `Gerber_PCB1_2025-12-06.zip` | Manufacturable gerber set. |
| `ProPrj_PA_Design_2p7_GHz_2025-12-06.epro` | EasyEDA Pro project file. Open this to edit. |
| `Visuals/` | Plots, layout renders and screenshots used in the case study. |

## Stack

Packaged S band transistor, EasyEDA Pro for schematic and PCB, low loss substrate sized for 2.7 GHz, quarter wave choke with staggered decoupling on the bias path.
