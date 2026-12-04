---
domain: technique
tags:
  - perfusion
  - abcp
  - safety
  - checklist
  - pre-bypass
  - cpb-conduct
  - technique
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Pre-Bypass Safety Checklist

## Overview
- Standardized, mandatory pre-initiation verification protocol (AmSECT Standard 4 — *Checklist*; EACTS Class I recommendation) performed **before every CPB case** to prevent catastrophic mechanical, gas-supply, anticoagulation, and air-embolism errors.
- Must be executed systematically—ideally via a **challenge-response** or **two-person verification** format—and documented as a permanent part of the perfusion record.
- Covers seven core safety domains:
  1. **Patient & Plan Verification:** Confirm patient identity, allergies (especially [[Unfractionated Heparin|heparin]]/[[Heparin-Induced Thrombocytopenia|HIT]], [[Protamine Sulfate|protamine]], fish/latex, cold agglutinins), BSA, target flow rates, baseline labs (Hb/Hct, platelets, baseline [[Activated Clotting Time|ACT]]), and blood product availability.
  2. **Electrical & Mechanical Readiness:** Main console plugged into **uninterruptible red emergency power** outlet; battery backup fully charged; **hand cranks** immediately accessible on the heart-lung machine ([[Electrical Power Failure and Hand Cranking]]); spare [[Centrifugal Pump|centrifugal drive]] / [[Roller Pump|roller head]] available.
  3. **Gas Supply & Vaporizer:** Wall $\text{O}_2$ and air hoses connected with secure fittings; backup **E-cylinder $\text{O}_2$** tank checked ($\ge 1000\text{ psi}$); [[Gas Blender and Vaporizer]] calibrated, sweep gas flow confirmed, and oxygen analyzer active ([[Oxygenator Gas Supply Failure]]); waste anesthetic gas scavenging connected.
  4. **Circuit Integrity, Priming & Debubbling:** All tubing connections zip-tied/secured; [[Circuit Priming and Debubbling]] complete with zero visible air in [[Hollow-Fiber Membrane Oxygenator|oxygenator]], [[Arterial Line Filter]], and arterial/cardioplegia lines; [[Pump Occlusion Calibration]] verified for arterial, cardioplegia, and sucker/vent roller pumps; correct tubing direction verified (suckers draw *in*, arterial/cardioplegia pump *out*); [[One-Way Purge and Vent Valves]] oriented properly.
  5. **Safety Devices & Alarms Enabled:** [[Level Sensor]] armed and servo-regulated to arterial pump; [[Bubble Detector]] armed and servo-regulated (tested with simulated air/probe check); [[Line Pressure Transducer]] zeroed to atmospheric pressure with high-pressure alarm and servo-cutoff active; [[Vacuum-Assisted Venous Drainage|VAVD]] negative/positive pressure relief valves tested.
  6. **Thermal & Cardioplegia Systems:** [[Heater-Cooler Unit]] filled, circulating, leak-checked ([[Heater-Cooler Leak and Blood-to-Water Contamination]]), and positioned to exhaust away from the sterile field; cardioplegia circuit primed, debubbled, and delivery ratio/temperature verified ([[Del Nido Cardioplegia]], [[Buckberg Cardioplegia]], [[HTK Custodiol Cardioplegia]]).
  7. **Anticoagulation & Communication:** Confirm systemic heparin dose delivered and therapeutic [[Activated Clotting Time|ACT]] achieved ([[Anticoagulation Monitoring Protocol]]) prior to cannulation and [[Initiation of Cardiopulmonary Bypass]].

## Clinical Targets & Formulas
- **Body Surface Area (Mosteller Formula) & Target Flow Calculation:**
  $$\text{BSA (m}^2\text{)} = \sqrt{\frac{\text{Height (cm)} \times \text{Weight (kg)}}{3600}}$$
  $$Q_{\text{target}} = \text{CI} \times \text{BSA} \quad (\text{Adult CI} = 2.2\text{--}2.4\text{ L/min/m}^2;\ \text{Neonates/Infants} = 2.5\text{--}3.2\text{ L/min/m}^2)$$
- **Mandatory Pre-Bypass Alarm & Safety Thresholds:**
  - **Arterial [[Line Pressure Transducer]]:** Zeroed at level of oxygenator/aorta; high-pressure alarm typically **$250\text{--}300\text{ mmHg}$**, servo-cutoff **$300\text{--}350\text{ mmHg}$** (never disable).
  - **Cardioplegia Line Pressure:** High-pressure alarm **$250\text{--}300\text{ mmHg}$** (delivery line) and **$40\text{--}50\text{ mmHg}$** (coronary sinus pressure during [[Retrograde Cardioplegia Delivery]]).
  - **[[Level Sensor]]:** Placed above minimum operating volume of the [[Hard-Shell Venous Reservoir]] (typically **$300\text{--}500\text{ mL}$** adult, **$50\text{--}150\text{ mL}$** pediatric) with active servo-stop/slowdown.
  - **[[Bubble Detector]]:** Armed on arterial outflow (distal to oxygenator/arterial filter) and cardioplegia line; triggers immediate pump stop on macro-bubble ($\ge 300\text{--}500\ \mu\text{m}$ [$0.3\text{--}0.5\text{ mm}$] single-bubble diameter in adult $3/8\text{"}$ tubing, or $\ge 0.05\text{--}0.1\text{ mL}$ gross bolus / device-specific threshold).
  - **[[Pump Occlusion Calibration]]:** Set to **just non-occlusive** ($\sim 1\text{ cm/min}$ fluid column drop at $30\text{ in}$ / $76\text{ cm}$ hydrostatic head, or dynamic pressure drop $250 \rightarrow 200\text{ mmHg}$ in $10\text{ s}$).
  - **Backup $\text{O}_2$ Tank:** Minimum **$\ge 1000\text{ psi}$** (full E-cylinder $\approx 2000\text{ psi}$, holding $\sim 660\text{ L}$).
  - **[[Heater-Cooler Unit]] Water-to-Blood Gradient:** Verify pre-bypass temperature response; maintain gradient **$\le 10^\circ\text{C}$** during cooling/rewarming ([[Rewarming Protocol]]).

## Pearls & Pitfalls
- **Sucker/Vent Direction Check (Classic Catastrophe):** Always physically test cardiotomy suckers and [[Left Ventricular Vent]] with saline in the sterile field before insertion—a reversed roller pump head on an LV vent or root vent will pump room air directly into the left heart, causing fatal **[[Massive Air Embolism]]**.
- **Verify [[One-Way Purge and Vent Valves]]:** A backwards one-way valve on an LV vent prevents venting and risks LV distension; a missing or backwards valve on an arterial filter purge line can allow air entrainment during negative pressure or vacuum.
- **Confirm Gas Flow *Before* Going On Bypass:** Failure to turn on sweep gas or an occluded gas line is a leading preventable cause of immediate hypoxemia and hypercapnia upon [[Initiation of Cardiopulmonary Bypass]]—physically feel gas exiting the oxygenator exhaust port or verify exhaust capnography/flowmeter movement.
- **[[Vacuum-Assisted Venous Drainage|VAVD]] Safety Check:** Ensure the venous reservoir positive/negative pressure relief valves are unobstructed and the VAVD regulator is **OFF** (and reservoir vented to atmosphere) during priming and until venous drainage is established; pressurized sealed reservoirs can force air retrogradely up the venous line or into the arterial side.
- **Emergency Bypass Exception:** In true crash/emergent CPB, use a condensed **"Crash Checklist"** prioritizing (1) anticoagulation/[[Activated Clotting Time|ACT]], (2) debubbled arterial/venous lines, (3) sweep gas ON, (4) arterial line pressure & bubble/level sensors active, and (5) heater-cooler readiness—then complete remaining checks once stable flow is established.
