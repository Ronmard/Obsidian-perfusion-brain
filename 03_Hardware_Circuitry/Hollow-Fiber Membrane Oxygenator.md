---
domain: hardware
tags:
  - perfusion
  - abcp
  - oxygenator
  - hardware
  - circuitry
  - gas-exchange
  - microporous
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "ISO 7199: Cardiovascular implants and artificial organs — Blood-gas exchangers (oxygenators)"
---

# Hollow-Fiber Membrane Oxygenator

## Overview
- **Primary artificial lung** for routine cardiopulmonary bypass (CPB), composed of thousands of **microporous polypropylene (PP) hollow fibers** ($200\text{--}300\ \mu\text{m}$ outer diameter; pore size $0.03\text{--}0.05\ \mu\text{m}$) bundled around an integrated heat exchanger core.
- **Extraluminal Blood Flow Design (Modern Standard):** Venous blood flows **outside** the hollow fibers while sweep gas flows **inside** the fiber lumens; countercurrent or cross-flow geometry breaks up the blood boundary layer, maximizes gas transfer efficiency, minimizes prime volume ($150\text{--}275\text{ mL}$ for adult units), and lowers transmembrane pressure drop compared to legacy intraluminal-blood designs.
- **Gas Exchange Mechanism:**
  - Initially, direct microscopic gas-blood interfaces exist at the hydrophobic micropores; within minutes of blood contact, a thin **proteinaceous plasma layer** coats the pores, creating a functional diffusion barrier.
  - **$O_2$ transfer** is governed primarily by **$F_iO_2$** from the [[Gas Blender and Vaporizer]], blood path residence time, and membrane surface area ($1.5\text{--}2.5\text{ m}^2$ adult).
  - **$CO_2$ transfer** is governed primarily by **sweep gas flow rate** (ventilation), as $CO_2$ is $\approx 20\times$ more diffusible than $O_2$ across the membrane.
- **Integrated Components:** Most modern CPB oxygenators incorporate an integrated **heat exchanger** (upstream of the fiber bundle to prevent cold-to-warm gas outgassing), an integrated **[[Arterial Line Filter]]** ($25\text{--}40\ \mu\text{m}$ screen), and [[Biocompatible Circuit Coatings]] (heparin-bonded or phosphorylcholine/polymer surfaces).
- **Duration Limitation:** Microporous polypropylene fibers are designed for **short-term CPB ($\le 6\text{ hours}$)**; prolonged use leads to **plasma leakage (wetting out)**, requiring a solid-membrane [[Polymethylpentene Oxygenator]] for ECLS/ECMO.

## Clinical Targets & Formulas
- **Fick's Law of Diffusion (Membrane Gas Transfer):**
  $$\dot{V}_{gas} = \frac{A \cdot D \cdot \Delta P}{T}$$
  where $A$ is membrane surface area, $D$ is gas diffusivity/solubility coefficient, $\Delta P$ is the partial pressure gradient across the membrane, and $T$ is effective diffusion thickness (fiber wall + blood boundary layer).
- **Rated Blood Flow (ISO 7199 Reference Flow):**
  - Maximum blood flow rate ($Q_{\max}$, typically **$5\text{--}7\text{ L/min}$** for adult units) at which the oxygenator raises standardized venous blood ($Hb = 12\text{ g/dL}$, $S_vO_2 = 65\%$) to **$S_aO_2 \ge 95\%$** ($O_2$ transfer $\approx 45\text{ mL }O_2/\text{L blood}$).
  - Adult $O_2$ transfer capacity: typically **$350\text{--}450\text{ mL/min}$** at rated flow.
- **Transmembrane Pressure Drop ($\Delta P_{\text{oxy}}$):**
  $$\Delta P_{\text{oxy}} = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - Normal adult CPB range: **$50\text{--}120\text{ mmHg}$** (varies with flow, hematocrit, and temperature/viscosity).
  - **Warning threshold:** Progressive rise $> 150\text{--}200\text{ mmHg}$ or rapid upward trend at constant flow suggests **high-pressure excursion (HPE)** or **[[Clotted Circuit or Oxygenator Thrombosis]]**.
- **Sweep Gas-to-Blood Flow Ratio ($V/Q$):**
  - Typical initial adult CPB setting: **$0.5:1\text{ to }1:1$** (adjusted via [[Inline Blood Gas Monitor]] and ABGs for [[Alpha-Stat vs pH-Stat Blood Gas Management]]).
  - Always maintain **blood-side pressure $>$ gas-side pressure** (and keep gas exhaust port completely unobstructed) to prevent gas embolization across micropores.
- **Arterial Target Parameters:**
  - $P_aO_2$: **$150\text{--}250\text{ mmHg}$** (avoid extreme hyperoxia $> 300\text{ mmHg}$ to limit oxidative stress and microbubble stability).
  - $P_aCO_2$: **$35\text{--}45\text{ mmHg}$** (uncorrected at $37^\circ\text{C}$ under alpha-stat).

## Pearls & Pitfalls
- **Gas-to-Blood Microembolism (Obstructed Exhaust Port):** Because microporous fibers have open pores, **occluding the gas exhaust port** causes gas-side pressure to exceed blood-side pressure, forcing sweep gas directly across the micropores into the arterial blood ([[Massive Air Embolism]]) — never cap, kink, or attach uncontrolled wall suction directly to the gas outlet; always use an open/atmospheric scavenger interface.
- **Plasma Leakage ("Wetting Out"):** Over prolonged runs ($> 6\text{ hours}$), phospholipids and surfactant-like proteins reduce fiber hydrophobicity, allowing plasma to weep through the micropores into the gas lumen. Signs: **yellow frothy fluid dripping from the gas exhaust port**, worsening $CO_2$ removal, and falling $P_aO_2$ — requires [[Oxygenator Failure and Changeout]] (or prophylactic use of a [[Polymethylpentene Oxygenator]]).
- **High-Pressure Excursion (HPE):** Transient, acute rise in $\Delta P_{\text{oxy}}$ occurring minutes after [[Initiation of Cardiopulmonary Bypass]] (often in cold blood or platelet-hyperreactive patients) due to platelet aggregation/fibrin deposition on the inlet face. Differentiate from true thrombosis by checking [[Activated Clotting Time]] (ACT), administering additional [[Unfractionated Heparin]] if subtherapeutic, warming the blood if cold-agglutinin-related, and preparing for [[Oxygenator Failure and Changeout]] if pressure continues climbing.
- **Volatile Anesthetic Transfer:** Microporous polypropylene fibers readily transfer volatile anesthetics ([[Isoflurane]], [[Sevoflurane]]) from the [[Gas Blender and Vaporizer]] into blood (unlike non-porous [[Polymethylpentene Oxygenator]] membranes, which severely impair volatile agent diffusion).
- **Water-to-Blood Leak Risk:** If the integrated heat exchanger leaks, water pressure (if pressurized) can enter the blood path causing massive [[Hemolysis on CPB]] and contamination ([[Heater-Cooler Leak and Blood-to-Water Contamination]]); negative-pressure water systems or blood-side pressure $>$ water-side pressure reduce this risk.
- **Oxygenator Failure Checklist:** If $P_aO_2$ drops unexpectedly, first verify **gas line connection, $F_iO_2$ setting, and [[Oxygenator Gas Supply Failure]]** before diagnosing membrane failure — check post-oxygenator blood gas vs pre-oxygenator blood gas to confirm impaired transfer.
