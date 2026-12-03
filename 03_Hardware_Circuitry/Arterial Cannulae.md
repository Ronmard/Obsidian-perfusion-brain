---
domain: hardware
tags:
  - perfusion
  - abcp
  - cannulae
  - arterial-cannulation
  - fluid-dynamics
  - hardware
  - circuitry
  - aorta
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Arterial Cannulae

## Overview
- **High-pressure outflow conduit** connecting the systemic arterial line of the CPB or [[Veno-Arterial ECMO Circuit]] to the patient's arterial tree (typically the distal ascending aorta, or peripheral vessels such as the femoral, axillary/subclavian, or innominate artery; see [[Aortic Root, Arch & Great Vessel Anatomy]] and [[Peripheral Cannulation Vasculature]]).
- **The Narrowest Point of the CPB Circuit:** Because the arterial cannula tip has the smallest internal diameter ($ID$) in the entire extracorporeal circuit, it accounts for the **majority of total arterial line resistance**, peak shear stress, and jet exit velocity (governed by [[Poiseuille Law and Cannula Pressure Drop]]).
- **Major Cannula Designs:**
  - **Standard Straight / Curved-Tip End-Hole Cannulae:** Simple single end-hole design; curved/beveled tips allow easy insertion into the ascending aorta but produce a **focused, high-velocity jet** ("sandblasting" risk against atheromatous aortic wall).
  - **Dispersion-Tip (Diffuser) Cannulae (e.g., EZ Glide, Select 3D, EOPA 3D, Soft-Flow):** Incorporate side-ports, internal baffles, or spiral flutes to **dissipate kinetic energy** and widen the exit plume, lowering peak exit jet velocity and reducing atheroembolism and endothelial shear injury.
  - **Wire-Reinforced (Armored) Flexible Cannulae:** Embedded stainless-steel coil prevents kinking during acute angulation, ideal for **peripheral cannulation** (femoral/axillary), [[Minimally Invasive and Robotic CPB]], and [[Veno-Arterial ECMO Circuit]].
  - **Pediatric / Neonatal Arterial Cannulae:** Thin-walled, short-tapered tips ($6\text{--}14\text{ Fr}$) engineered to maximize internal lumen-to-outer-diameter ratio and minimize pressure drop at low flows.
- **Common Cannulation Sites & Trade-Offs:**
  - **Distal Ascending Aorta (Standard):** Antegrade physiologic flow, largest caliber ($20\text{--}24\text{ Fr}$ in adults), lowest resistance; avoid calcified "porcelain" aorta (use epiaortic ultrasound).
  - **Right Axillary / Subclavian Artery (often via $8\text{ mm}$ Dacron side-graft):** Antegrade flow, avoids atheromatous descending aorta, and enables seamless transition to unilateral **[[Antegrade Cerebral Perfusion]] (ACP)** during aortic arch surgery / [[Deep Hypothermic Circulatory Arrest]] (DHCA).
  - **Common Femoral Artery:** Rapid percutaneous or open access for redo sternotomy, [[Minimally Invasive and Robotic CPB]], or emergent [[Veno-Arterial ECMO Circuit]]; carries risk of **retrograde atheroembolism**, **distal limb ischemia** (requiring a $6\text{--}8\text{ Fr}$ distal perfusion cannula), and **[[Differential Hypoxemia Management]] (Harlequin Syndrome)** on VA-ECMO.

## Clinical Targets & Formulas
- **French Sizing & Internal Diameter:**
  $$\text{Outer Diameter (mm)} = \frac{\text{French (Fr)}}{3} \quad \text{(e.g., } 24\text{ Fr} \approx 8.0\text{ mm OD)}$$
  - **Wall thickness matters:** Thin-walled metal-tipped or reinforced cannulae have a **larger $ID$** for the same French size, dramatically reducing resistance since $R \propto \frac{1}{r^4}$ ([[Poiseuille Law and Cannula Pressure Drop]]).
- **Hagen–Poiseuille Resistance & Exit Jet Velocity:**
  $$\Delta P = \frac{8 \eta L Q}{\pi r^4} \qquad \text{and} \qquad v = \frac{Q}{A} = \frac{Q}{\pi r^2}$$
  - Halving the radius increases pressure drop **16-fold** and exit velocity **4-fold**, rapidly transitioning flow from laminar to turbulent ($Re > 2000\text{--}4000$).
- **Pressure Drop & Line Pressure Targets:**
  - **Cannula Pressure Drop ($\Delta P_{\text{cannula}}$):** Target **$< 100\text{ mmHg}$** at full calculated CPB flow ($CI = 2.2\text{--}2.4\text{ L/min/m}^2$).
  - **Total Systemic Arterial Line Pressure (measured at [[Line Pressure Transducer]]):** Maintain **$< 250\text{--}300\text{ mmHg}$** (alarm/servo-limit typically set at **$300\text{ mmHg}$**; values $> 300\text{ mmHg}$ risk [[Hemolysis on CPB]], spallation, and [[Arterial Line Disruption or Disconnection]]).
  - **Typical Adult Sizing:** **$20\text{--}24\text{ Fr}$** for ascending aorta (flow $4\text{--}6\text{ L/min}$); **$15\text{--}21\text{ Fr}$** for femoral/axillary cannulation.
- **Pre-Bypass Test Transfusion Check:**
  - Before [[Initiation of Cardiopulmonary Bypass]], confirm **pulsatile arterial waveform** on the [[Line Pressure Transducer]] (matching patient's radial/femoral [[Mean Arterial Pressure]]) and perform a **$50\text{--}100\text{ mL}$ test infusion** observing normal line pressure rise ($< 150\text{ mmHg}$) to rule out subintimal placement ([[Aortic Dissection on CPB]]).

## Pearls & Pitfalls
- **Iatrogenic [[Aortic Dissection on CPB]]:** The most lethal complication of arterial cannulation. Classic warning signs upon initiation: **abrupt spike in arterial line pressure** (see [[High Arterial Line Pressure Algorithm]]), **loss of radial/femoral MAP**, **rapid loss of venous return / reservoir volume**, and **blue/expanding aortic adventitia** (or new intimal flap on TEE). Immediately **stop the arterial pump**, notify the surgeon, and prepare for alternate site cannulation (axillary/femoral) and deep hypothermia.
- **Selective Arch Vessel Cannulation (Carotid/Innominate Hyperperfusion):** Advancing a long straight aortic cannula too far can direct the jet directly into the **innominate or left common carotid artery**, causing **unilateral cerebral hyperperfusion/edema** (asymmetrical [[Cerebral Oximetry]] [NIRS], unilateral facial suffusion, elevated right radial arterial pressure vs. femoral pressure)—reposition cannula tip depth immediately.
- **The "Sandblasting" Effect & Stroke Prevention:** A high-velocity jet from an undersized end-hole cannula aimed at the posterior aortic wall or arch dislodges mobile atheromatous plaque—select the **largest safe cannula** ($\Delta P < 100\text{ mmHg}$), consider **dispersion-tip designs**, and use **epiaortic ultrasound** to choose a plaque-free cannulation zone.
- **Cavitation & Microbubble Generation:** Excessive pressure drop across an undersized cannula ($> 100\text{--}150\text{ mmHg}$) creates local Bernoulli pressure drops at the tip orifice, promoting **red cell shear trauma ([[Hemolysis on CPB]])** and **microbubble degassing**.
- **Peripheral Femoral Cannulation Limb Ischemia:** An occlusive femoral arterial cannula ($17\text{--}21\text{ Fr}$) cuts off distal superficial femoral artery flow—always monitor **distal leg NIRS ([[Cerebral Oximetry]])** and place a **$6\text{--}8\text{ Fr}$ antegrade distal perfusion cannula (DPC)** for prolonged CPB or [[Veno-Arterial ECMO Circuit]] runs.
- **Tie-Band Security:** Always verify that arterial cannula-to-tubing connectors are **double-zip-tied (tie-banded)** with tails aligned opposite each other to prevent catastrophic [[Arterial Line Disruption or Disconnection]] under high pressure.
