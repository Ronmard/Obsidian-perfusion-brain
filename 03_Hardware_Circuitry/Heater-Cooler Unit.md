---
domain: hardware
tags:
  - perfusion
  - abcp
  - heater-cooler
  - thermoregulation
  - hardware
  - circuitry
  - infection-control
status: draft
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Temperature Management During Cardiopulmonary Bypass (2015)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "FDA & CDC Safety Communications on Nontuberculous Mycobacteria (Mycobacterium chimaera) and Heater-Cooler Devices"
---

# Heater-Cooler Unit

## Overview
- **Extracorporeal thermal regulation console** that circulates temperature-controlled water through closed tubing loops to the **integrated heat exchanger** of the [[Hollow-Fiber Membrane Oxygenator]] (or [[Polymethylpentene Oxygenator]]), the **cardioplegia heat exchanger**, and optional patient warming/cooling blankets.
- **Operating Principle:** Uses countercurrent water-to-blood thermal transfer across high-conductivity stainless steel, aluminum, or polymer-coated heat-exchanger coils/plates (blood and water remain strictly separated by the metallic/polymer barrier).
- **Primary Clinical Roles:**
  - Induce controlled systemic hypothermia ([[Hypothermia Physiology]], [[Hypothermia Physiology]]) and [[Deep Hypothermic Circulatory Arrest]] (DHCA) to lower cerebral and myocardial metabolic demand ($Q_{10}$ effect).
  - Execute controlled, neuroprotective rewarming ([[Rewarming Protocol]]) prior to [[Weaning and Separation from CPB]].
  - Deliver cold ($4\text{--}8^\circ\text{C}$) or warm ($37^\circ\text{C}$, [[Hot Shot Terminal Reperfusion]]) cardioplegia solutions via an independent cardioplegia water circuit.
- **System Architectures:**
  - **Water-Bath Tank Units** (e.g., LivaNova 3T, Maquet HCU 40): Dual-tank or single-tank ice-bank/compressor systems using sterile/filtered water; require strict disinfection and exhaust-plume management.
  - **Glycol-Based / Tankless Closed-Loop Units** (e.g., Spectrum Medical Quantum Heater-Cooler): Closed glycol/coolant systems designed to eliminate open water tanks and aerosolized *Mycobacterium chimaera* risk.

## Clinical Targets & Formulas
- **Heat Exchanger Performance Factor ($PF$):**
  $$PF = \frac{T_{\text{blood,out}} - T_{\text{blood,in}}}{T_{\text{water,in}} - T_{\text{blood,in}}}$$
  - Ranges from $0$ to $1$ (typical adult CPB oxygenator heat exchangers achieve **$PF \approx 0.45\text{--}0.65$** at $5\text{ L/min}$ blood flow); higher water flow ($10\text{--}15\text{ L/min}$) and countercurrent flow maximize $PF$.
- **STS/SCA/AmSECT Temperature Management Limits (Class I/IIa):**
  - **Maximum Arterial Outlet Blood Temperature:** **$\le 37.0^\circ\text{C}$** at all times to prevent cerebral hyperthermia and neurocognitive injury ([[Cerebral Autoregulation]]).
  - **Maximum Temperature Gradients ($\Delta T$):**
    - **Arterial-to-venous blood gradient ($\Delta T_{A\text{-}V}$ during rewarming):** **$\le 4^\circ\text{C}$** once arterial blood **$\ge 30^\circ\text{C}$** (STS/SCA/AmSECT Class I); **$\le 10^\circ\text{C}$** when arterial blood **$< 30^\circ\text{C}$** (or during cooling).
    - **Water-to-blood gradient ($\Delta T_{\text{water-blood}}$):** **$\le 10^\circ\text{C}$** during both cooling and rewarming; never exceed water temperature of **$40\text{--}42^\circ\text{C}$** (risk of protein denaturation and [[Hemolysis on CPB]]).
  - **Maximum Rewarming Rate:** **$\le 0.5^\circ\text{C/min}$** (when blood temperature $> 30^\circ\text{C}$, many protocols restrict to **$0.2\text{--}0.5^\circ\text{C/min}$**) to avoid cerebral venous desaturation ($S_vO_2$ / NIRS drop) and gaseous microemboli (GME) outgassing.
- **Henry's Law (Gas Solubility & Outgassing):**
  $$C = k_H \cdot P_{gas}$$
  - Gas solubility ($k_H$) **decreases** as temperature **increases** ($\approx 1.5\text{--}2\%$ drop per $^\circ\text{C}$). Rapid warming of cold, gas-saturated blood causes dissolved $O_2$ and $N_2$ to come out of solution as **gaseous microemboli** — which is why the heat exchanger is always positioned **upstream** of the oxygenator fiber bundle and [[Arterial Line Filter]].
- **Water Pressure Safety:**
  - Keep circulating water pressure **below blood-side pressure** (or use negative-pressure water draw systems) so any heat-exchanger pinhole leaks **blood into water** rather than forcing non-sterile water into the patient's bloodstream.

## Pearls & Pitfalls
- ***Mycobacterium chimaera* Aerosol Contamination (High-Yield):** Water-tank heater-cooler units (notably legacy Stockert/LivaNova 3T units) can harbor nontuberculous mycobacteria (*M. chimaera*) biofilms that aerosolize via the rear exhaust fan into the sterile surgical field, causing delayed (months-to-years) prosthetic valve endocarditis and disseminated infection. **Mitigation:** Position the unit as far from the surgical table as possible, direct exhaust **away from the sterile field** toward the OR return air vent (or use dedicated ducted exhaust/closed glycol units), and adhere strictly to manufacturer disinfection and water-filtration schedules.
- **Heat-Exchanger Leak ([[Heater-Cooler Leak and Blood-to-Water Contamination]]):** Suspect immediately if **water turns pink/red**, or if the patient develops sudden **hemolysis/hemoglobinuria**, dilutional hyponatremia, unexplained volume gain in the [[Hard-Shell Venous Reservoir]], or acute hyperkalemia — **immediately clamp and disconnect the water lines** from the leaking heat exchanger and prepare for [[Oxygenator Failure and Changeout]].
- **Cold-Blood Outgassing Prevention:** Never warm cold prime or cold blood rapidly across a $> 10^\circ\text{C}$ gradient; always verify **arterial outlet temperature probe** accuracy (not just nasopharyngeal or bladder temperature) because arterial blood reaches hyperthermic temperatures ($> 37.5^\circ\text{C}$) minutes before core probes reflect it.
- **Core Temperature Monitoring Sites:** **Nasopharyngeal (NP)** or **arterial outlet** temperature best tracks **brain temperature** during cooling/rewarming; **bladder** and **rectal** probes lag behind by $2\text{--}4^\circ\text{C}$ and reflect peripheral/splanchnic equilibration (important to prevent **afterdrop** after [[Weaning and Separation from CPB]]).
- **Thermal Over-Temperature Alarm:** Verify the heater-cooler's independent high-temperature safety cutoff ($\approx 41\text{--}42^\circ\text{C}$) and oxygenator arterial blood temperature probe during the [[Pre-Bypass Safety Checklist]].
