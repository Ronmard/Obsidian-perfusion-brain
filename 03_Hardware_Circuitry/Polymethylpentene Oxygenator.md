---
domain: hardware
tags:
  - perfusion
  - abcp
  - oxygenator
  - pmp
  - ecmo
  - ecls
  - hardware
  - circuitry
status: verified
sources:
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "ISO 7199: Cardiovascular implants and artificial organs — Blood-gas exchangers (oxygenators)"
---

# Polymethylpentene Oxygenator

## Overview
- **True solid-wall (non-porous), asymmetric hollow-fiber membrane oxygenator** engineered specifically for **prolonged extracorporeal life support** ([[Veno-Arterial ECMO Circuit]], [[Veno-Venous ECMO Circuit]], and extended CPB $> 6\text{ hours}$).
- **Membrane Architecture:**
  - Composed of **polymethylpentene (PMP)** hollow fibers featuring a porous spongy inner support layer sealed by an ultra-thin ($< 1\ \mu\text{m}$), **non-porous, solid outer skin** facing the blood phase.
  - Eliminates direct blood-to-gas contact at microscopic pores, preventing **plasma leakage ("wetting out")** and enabling multi-day to multi-week continuous operation (commonly **14–30+ days** before changeout).
- **Gas Exchange Mechanism:**
  - Operates by **pure solution-diffusion** across the solid PMP polymer skin (no open pores), maintaining high permeability to $O_2$ and $CO_2$ while acting as an absolute barrier to liquid plasma and bulk gas transfer.
  - Blood flows **extraluminally** (outside the fibers) in a low-resistance, stacked cross-flow fiber mat (e.g., Maquet Quadrox-iD, Eurosets A.L.ONE ECMO, LivaNova EOS ECMO), minimizing shear stress, prime volume ($\approx 200\text{--}250\text{ mL}$ adult), and transmembrane pressure drop.
- **Surface Coating:** Typically coated with [[Biocompatible Circuit Coatings]] (heparin-bonded such as Bioline or Carmeda, or polymer/phosphorylcholine coatings) to attenuate thrombin generation and platelet activation during prolonged runs.

## Clinical Targets & Formulas
- **Fick's Law Across a Solid PMP Membrane:**
  $$\dot{V}_{gas} = \frac{A \cdot P_m \cdot \Delta P}{T}$$
  where $P_m = D \cdot S$ is the polymer permeability (product of diffusivity $D$ and solubility $S$ in PMP), $A$ is surface area ($\approx 1.8\text{ m}^2$ adult Quadrox-iD), $\Delta P$ is partial pressure gradient, and $T$ is the non-porous skin thickness.
- **Rated Blood Flow & Gas Transfer (Adult PMP Units):**
  - Rated blood flow ($Q_{\max}$): typically **$7.0\text{ L/min}$** (ISO 7199 standard).
  - Maximum $O_2$ transfer: **$\approx 350\text{--}450\text{ mL/min}$**; $CO_2$ transfer: **$\approx 300\text{--}400\text{ mL/min}$** (highly responsive to sweep gas flow).
- **Transmembrane Pressure Gradient ($\Delta P_{\text{TMP}}$):**
  $$\Delta P_{\text{TMP}} = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - Normal adult ECLS range: **$15\text{--}50\text{ mmHg}$** (substantially lower than most microporous CPB [[Hollow-Fiber Membrane Oxygenator]] units due to low-resistance square-mat geometry).
  - **Thrombosis / Changeout Thresholds:**
    - Rising $\Delta P_{\text{TMP}}$ **$> 50\text{--}75\text{ mmHg}$** (or doubling from baseline at constant blood flow) indicates progressive fibrin/clot burden ([[Clotted Circuit or Oxygenator Thrombosis]]).
    - Post-oxygenator $P_aO_2$ **$< 150\text{--}200\text{ mmHg}$** at $F_iO_2 = 1.0$ (or declining $O_2$ transfer ratio $\Delta O_2 / Q$) signals membrane failure requiring [[ECMO Circuit Emergency Changeout]] or elective [[Oxygenator Failure and Changeout]].
- **Sweep Gas Sighing (Condensation Clearance):**
  - Periodically increase sweep gas flow to **$8\text{--}10\text{ L/min}$ for $5\text{--}15\text{ seconds}$** (e.g., every $8\text{--}12\text{ hours}$ or if $P_aCO_2$ drifts upward) to expel **water vapor condensation** ("sweating") from inside the fiber lumens without altering blood flow.

## Pearls & Pitfalls
- **Minimal Volatile Anesthetic Transfer (Board Classic):** Unlike microporous polypropylene fibers in a [[Hollow-Fiber Membrane Oxygenator]], the **solid PMP skin is poorly permeable to volatile anesthetics** ([[Isoflurane]], [[Sevoflurane]]). Patients on a PMP oxygenator during CPB or ECMO **cannot** be reliably anesthetized via a sweep-gas vaporizer — use **total intravenous anesthesia (TIVA)** (e.g., [[Propofol]], opioids, midazolam) to prevent intraoperative awareness.
- **Reduced Risk of Gas-to-Blood Embolism — Not Zero:** Because the PMP skin is non-porous, bulk sweep gas does not readily cross into blood during transient exhaust obstruction, and venous microbubbles are not vented across the membrane as easily as in microporous fibers. **Pitfall:** Air entrained on the venous side can still transit through the blood path if not purged via the pre-membrane de-airing port, and excessive gas-side pressure can still rupture fibers.
- **Water Condensation ("Sweating") vs. Plasma Leakage:** Clear, watery droplets from the gas exhaust port of a PMP oxygenator are normal **humidified water vapor condensation** (not plasma leakage). True plasma leakage is rare with PMP, but if yellow, proteinaceous, or blood-tinged fluid appears, suspect **fiber rupture** and prepare for [[Oxygenator Failure and Changeout]].
- **Monitoring Membrane Function (Post-Oxy ABG + Visual Inspection):** Routinely trend **post-oxygenator $P_aO_2$**, **$\Delta P_{\text{TMP}}$**, **D-dimer / fibrinogen / platelet count** (consumptive coagulopathy from circuit clot), and **plasma-free hemoglobin** ([[Hemolysis on CPB]]), and inspect both the dark (venous/inlet) and bright (arterial/outlet) faces with a flashlight for white fibrin strands or dark thrombus.
- **No Integrated Arterial Line Filter on Standard ECMO PMP Units:** Most ECMO-dedicated PMP oxygenators (e.g., Quadrox-iD) omit an integrated $40\ \mu\text{m}$ [[Arterial Line Filter]] to avoid clot accumulation during multi-week support; the fiber mat itself acts as a coarse trap, making meticulous [[Circuit Priming and Debubbling]] and air prevention essential.
- **Cost & Clinical Selection:** PMP oxygenators cost significantly more than microporous polypropylene units and are reserved for ECMO/ECLS, complex long-duration cases ($> 6\text{ hours}$), or centers standardizing on single-platform ECLS-ready circuits.
