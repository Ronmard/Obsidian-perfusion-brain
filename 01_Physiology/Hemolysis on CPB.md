---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemolysis
  - hematology
  - acute-kidney-injury
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Vercaemst L. Hemolysis in cardiac surgery patients undergoing cardiopulmonary bypass: a review in search of a treatment algorithm. J Extra Corpor Technol. 2008;40(4):257-267."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Hemolysis on CPB

## Overview
- **Hemolysis on CPB** is the premature intravascular destruction of red blood cells (RBCs) within the extracorporeal circuit, releasing **plasma-free hemoglobin (pfHb)**, potassium ($K^+$), lactate dehydrogenase (LDH), and arginase-1 into the systemic circulation.
- **Primary Mechanical & Biophysical Mechanisms:**
  1. **Cardiotomy Suction & Air–Blood Interface (#1 Cause on CPB):** Mixing air with blood under high negative suction pressures generates violent surface-tension shear and bubble collapse—far more hemolytic than the main arterial pump.
  2. **Hydrodynamic Shear Stress & Turbulence:** Excessive shear ($> 1{,}500\text{--}3{,}000\text{ dyn/cm}^2$) across undersized [[Arterial Cannulae]] (high jet velocity / [[Poiseuille Law and Cannula Pressure Drop]]), kinked lines, or partially thrombosed [[Hollow-Fiber Membrane Oxygenator]] / [[Arterial Line Filter]].
  3. **Pump-Induced Trauma:** Over-occluded [[Roller Pump]] tubing (crushing RBCs) or high-RPM/low-flow heat and cavitation inside a [[Centrifugal Pump]] (or [[Impella]] / [[Veno-Arterial ECMO Circuit]] pump head thrombosis).
  4. **Excessive Negative Pressure (Cavitation):** Aggressive [[Vacuum-Assisted Venous Drainage]] (VAVD) or [[Kinetic-Assisted Venous Drainage]] (KAVD) causing venous line chattering and microcavitation.
- **Downstream Pathophysiology:**
  - **Nitric Oxide (NO) Scavenging:** Free oxyhemoglobin rapidly reacts with endothelial NO ($\text{HbO}_2 + \text{NO} \to \text{MetHb} + \text{NO}_3^-$), causing systemic and pulmonary **vasoconstriction**, microvascular hypoperfusion, and platelet activation.
  - **Renal Toxicity ([[Acute Kidney Injury on CPB]]):** Once plasma **haptoglobin** is saturated, free hemoglobin dimers filter across the glomerulus, causing direct proximal tubular oxidative injury (heme iron / Fenton reaction) and **heme-pigment cast obstruction** (exacerbated by acidic urine and low renal perfusion).
  - **Electrolyte & Coagulation Derangements:** Releases intracellular $K^+$ (contributing to [[Severe Hyperkalemia on CPB]]) and procoagulant RBC stroma.

## Clinical Targets & Formulas
- **Plasma-Free Hemoglobin (pfHb) Thresholds:**
  - **Normal baseline:** $< 5\text{--}10\text{ mg/dL}$ ($< 0.05\text{--}0.10\text{ g/L}$).
  - **Haptoglobin saturation threshold:** $\text{pfHb} \approx 100\text{--}150\text{ mg/dL}$ (above this, free Hb dimers appear in urine as **hemoglobinuria** — pink/red/tea-colored urine).
  - **Clinically significant hemolysis on CPB / ECMO:** $\text{pfHb} > 50\text{ mg/dL}$ warrants immediate circuit inspection; $> 100\text{ mg/dL}$ signals severe mechanical trauma or pump/oxygenator thrombosis.
- **Supporting Laboratory Markers:**
  - **Haptoglobin:** Drops to $< 25\text{--}30\text{ mg/dL}$ (or undetectable).
  - **LDH:** Markedly elevated ($> 1{,}000\text{--}2{,}500\text{ U/L}$ in severe MCS/ECMO hemolysis).
  - **Indirect (unconjugated) bilirubin & potassium:** Rise progressively with ongoing RBC destruction.
- **Shear Stress & Hemolysis Index (ASTM Standard for Blood Pumps):**
  - **Normalized Index of Hemolysis ($\text{NIH}$):**
    $$\text{NIH (g/100 L)} = \Delta \text{pfHb} \times V \times \frac{100 - \text{Hct}}{100} \times \frac{100}{Q \times T}$$
    where $V$ = circuit volume ($\text{L}$), $Q$ = flow rate ($\text{L/min}$), $T$ = time ($\text{min}$), and $\Delta \text{pfHb}$ is in $\text{g/L}$.
- **Circuit Mechanical Safety Limits to Minimize Hemolysis:**
  - **[[Arterial Cannulae]] line pressure:** Maintain $< 250\text{--}300\text{ mmHg}$ (avoid high-velocity jetting).
  - **[[Vacuum-Assisted Venous Drainage]] (VAVD):** Limit negative pressure to $-20\text{ to }-40\text{ mmHg}$ (avoid pressures more negative than $-60\text{ mmHg}$).
  - **[[Pump Occlusion Calibration]]:** Set [[Roller Pump]] to **just non-occlusive** ($1\text{ cm/min}$ drop at $30\text{ in}$ fluid column) rather than over-occluded.
  - **Cardiotomy suction:** Minimize roller RPM, avoid "skimming" air with blood, and divert heavily contaminated/turbulent shed blood to the [[Autotransfusion Cell Saver]].

## Pearls & Pitfalls
- **Hemoglobinuria vs. Hematuria:** Both turn urine red/pink, but **centrifuged urine** distinguishes them immediately: in true **hematuria** (Foley trauma), RBCs pellet to the bottom leaving clear supernatant; in **hemoglobinuria** (hemolysis), the supernatant remains red/pink and urine microscopy shows **no RBCs** despite positive blood on dipstick.
- **Cardiotomy suction is the #1 modifiable culprit on routine CPB:** Reducing unnecessary air-blood aspiration and using gentle, regulated suction cuts pfHb generation dramatically compared to focusing solely on the arterial pump.
- **Renal protection during acute hemoglobinuria:** Maintain high urine output ($> 1\text{--}2\text{ mL/kg/h}$) with adequate [[Mean Arterial Pressure]] and [[DO2i]], administer [[Mannitol]] (osmotic diuresis + free-radical scavenging) or [[Furosemide]], and consider **urinary alkalinization** with [[Sodium Bicarbonate]] (target urine $\text{pH} > 6.5\text{--}7.0$) to prevent acidic heme-cast precipitation in renal tubules.
- **Sudden hemolysis on ECMO/MCS = Pump Head Thrombosis until proven otherwise:** In [[Centrifugal Pump]] / [[Veno-Arterial ECMO Circuit]] or [[Impella]] patients, abrupt hemoglobinuria, rising LDH/pfHb, and abnormal pump noise/chatter or power spikes mandate urgent inspection and preparation for [[ECMO Circuit Emergency Changeout]] or [[Pump Head or Raceway Failure]].
- **[[Zero-Balance Ultrafiltration]] (ZBUF) & [[Conventional Ultrafiltration]] (CUF) limitation:** Standard hemoconcentrators have a molecular weight cutoff of $\sim 30\text{--}65\text{ kDa}$; tetrameric hemoglobin ($64.5\text{ kDa}$) is poorly cleared, though dissociated $\alpha\beta$ dimers ($\sim 32\text{ kDa}$) are partially filtered—eliminating the mechanical source of hemolysis remains the definitive treatment.
