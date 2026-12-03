---
domain: hardware
tags:
  - perfusion
  - abcp
  - roller-pump
  - occlusion
  - safety
  - pre-bypass
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Pump Occlusion Calibration

## Overview
- Pre-bypass mechanical calibration of the clearance between the opposing rollers and the semicircular backing plate (raceway) of a [[Roller Pump]], performed during [[Circuit Priming and Debubbling]] and verified on the [[Pre-Bypass Safety Checklist]].
- **Clinical Objective:** Achieve a **"just non-occlusive"** setting — tight enough to deliver accurate forward flow against physiological afterload and prevent retrograde flow at zero RPM, yet loose enough to avoid crushing red blood cells, shredding platelets, generating tubing spallation, or rupturing the raceway.
- **Applies To:** Systemic arterial [[Roller Pump]], cardioplegia delivery pump, [[Left Ventricular Vent]] pump, and cardiotomy suction pumps (each adjusted according to its specific pressure and hemolysis profile).
- **Two Standard Calibration Techniques:**
  - **Static Fluid Column (Hydrostatic Drop) Method:** Uses gravity head pressure from a vertical fluid-filled tubing column on the pump outlet to set precise, reproducible non-occlusive clearance.
  - **Dynamic Pressure Drop Method:** Uses the circuit's [[Line Pressure Transducer]] against a clamped outlet to evaluate pressure decay under realistic arterial line pressure ($250\text{--}300\text{ mmHg}$).

## Clinical Targets & Formulas
- **Hydrostatic Pressure Conversion (Static Column Method):**
  $$P_{\text{mmHg}} = \frac{h_{\text{cmH}_2\text{O}}}{1.36}$$
  - A **$75\text{--}100\text{ cm}$** ($30\text{--}40\text{ inch}$) vertical fluid column above the pump head generates **$\approx 55\text{--}74\text{ mmHg}$** of hydrostatic backpressure.
- **Static Fluid Column Drop Target (Arterial Roller Pump):**
  - Tighten occlusion until the fluid meniscus stops falling, then slowly release until the fluid column drops at **$1\text{ cm/min}$** at $75\text{--}100\text{ cm}$ height (equivalently **$1\text{ inch/min}$** at $30\text{ inches}$ height).
- **Dynamic Pressure Drop Target (Closed-Circuit Transducer Method):**
  - Clamp distal to the [[Line Pressure Transducer]], slowly advance pump to **$250\text{--}300\text{ mmHg}$**, and stop the pump.
  - Target a slow, steady pressure decay (**$\approx 1\text{--}2\text{ mmHg/sec}$**, or falling from $250\text{ mmHg}$ toward $150\text{--}200\text{ mmHg}$ over $30\text{--}60\text{ sec}$):
    - **Zero pressure drop** (needle stays fixed at $300\text{ mmHg}$) $\rightarrow$ **over-occluded**.
    - **Rapid collapse** ($< 100\text{ mmHg}$ within seconds) $\rightarrow$ **under-occluded**.
- **Auxiliary Pump Occlusion Targets:**
  - **Cardiotomy Suction & [[Left Ventricular Vent]]:** Set **just occlusive / slightly under-occlusive** (minimal compression needed to aspirate smoothly) to minimize mechanical [[Hemolysis on CPB]] and excessive negative chamber pressure.
  - **Cardioplegia Pump:** Set **just non-occlusive** at typical delivery line pressures ($150\text{--}300\text{ mmHg}$).
- **Symmetry Check:** Always rotate the pump head **$180^\circ$** and test **both rollers** independently; secure the mechanical **occlusion lock** immediately after calibration.

## Pearls & Pitfalls
- **Over-Occlusion Hazards:** Excessively tight rollers crush red blood cells (causing severe [[Hemolysis on CPB]], elevated plasma-free hemoglobin, and hemoglobinuria), cause [[Platelet Physiology and Dysfunction]], accelerate PVC **spallation**, increase motor heat/wear, and risk catastrophic tubing rupture ([[Pump Head or Raceway Failure]]).
- **Under-Occlusion Hazards:** Loose rollers permit **retrograde regurgitant slip** under high afterload — because the [[Roller Pump]] console calculates flow purely from $\text{RPM} \times \text{tubing ID}$, under-occlusion produces **falsely elevated flow displays** (masking occult low [[DO2i]] and lactic acidosis) while high-velocity regurgitant shear jets still cause [[Hemolysis on CPB]].
- **Asymmetric Roller Drop Rates:** If Roller A holds at $1\text{ cm/min}$ while Roller B drops rapidly, the pump head shaft or roller carriage is misaligned — do **not** over-tighten to compensate; remove the pump head from service and swap to a backup head.
- **Hypothermia Stiffens PVC Tubing:** During [[Hypothermia Physiology]] and [[Deep Hypothermic Circulatory Arrest]], PVC raceway tubing hardens and loses recoil, effectively tightening occlusion and increasing spallation; silicone or Tygon raceway inserts maintain more stable occlusion across wide temperature ranges.
- **Verify Direction & One-Way Valves Alongside Occlusion:** On [[Left Ventricular Vent]] and suction pumps, always pair occlusion calibration with a positive/negative direction test (fluid/thumb test) and inspect [[One-Way Purge and Vent Valves]] to prevent catastrophic air insufflation into the left ventricle ([[Massive Air Embolism]]).
- **Avoid Over-Pressurizing During Dynamic Testing:** Never exceed **$300\text{ mmHg}$** during closed-circuit dynamic occlusion checks to prevent blowing luer connectors or damaging [[Hollow-Fiber Membrane Oxygenator]] fibers.
