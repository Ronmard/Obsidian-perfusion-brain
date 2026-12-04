---
domain: technique
tags:
  - perfusion
  - abcp
  - kavd
  - venous-drainage
  - centrifugal-pump
  - blood-conservation
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "EACTS/EACTA/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery (Eur J Cardiothorac Surg, 2019)"
  - "Toomasian & McCarthy, Total Extracorporeal Circulation with Kinetic-Assisted Venous Drainage (Perfusion, 1998)"
---

# Kinetic-Assisted Venous Drainage

## Overview
- Assisted venous drainage technique that places a **[[Centrifugal Pump]]** inline on the venous return limb—between the patient's **[[Venous Cannulae]]** and the venous reservoir—to actively generate negative inlet pressure and augment venous return.
- **Circuit Compatibility & Advantages:**
  - Compatible with **both** a **[[Soft-Shell Venous Reservoir]]** (enabling a fully closed, low-prime circuit with minimized blood-air interface and attenuated **[[Systemic Inflammatory Response Syndrome]]**) and a **[[Hard-Shell Venous Reservoir]]** (which remains open to atmosphere, eliminating reservoir pressurization risk).
  - Enables smaller-diameter peripheral **[[Venous Cannulae]]** (e.g., femoral/jugular cannulation in **[[Minimally Invasive and Robotic CPB]]**), elevated pump positioning, and shorter venous tubing to reduce priming volume and hemodilution (**[[Cardiopulmonary Bypass SIRS & Hemodilution]]**).
- **Mandatory Circuit Components:**
  - Inline venous **[[Centrifugal Pump]]** (dedicated console/drive motor).
  - Continuous **venous inlet [[Line Pressure Transducer]]** located *upstream* (patient side) of the centrifugal pump to detect excessive negative pressure.
  - Clamped **parallel gravity-drainage bypass shunt** around the centrifugal head to allow immediate conversion to passive siphon drainage if the pump fails, de-primes, or during **[[Weaning and Separation from CPB]]**.

## Clinical Targets & Formulas
- **Total Venous Drainage Driving Pressure:**
  $$\Delta P_{\text{venous}} = \text{CVP} + \Delta P_{\text{gravity}} + |P_{\text{inlet, KAVD}}|$$
  - Governed by **[[Poiseuille Law and Cannula Pressure Drop]]**; kinetic negative pressure overcomes the high resistance ($R \propto 1/r^4$) of long, small-bore venous cannulae.
- **Operating Pressure & Speed Targets:**
  - **Routine Venous Inlet Pressure:** **$-20\text{ to }-40\text{ mmHg}$** (titrate to the lowest RPM achieving target systemic flow and **[[DO2i]]**).
  - **Maximum Safe Inlet Pressure Limit:** **$-60\text{ to }-80\text{ mmHg}$** (alarm/servo-regulate below $-60\text{ to }-80\text{ mmHg}$; unmonitored line occlusion can generate $-200\text{ to }-400\text{ mmHg}$, causing severe cavitation and **[[Hemolysis on CPB]]**).
  - **Typical Pump Speed:** **$800\text{--}1800\text{ RPM}$** (significantly lower than arterial centrifugal pump speeds due to minimal outlet afterload into the reservoir).
- **Air-Handling De-Prime Threshold:**
  - A venous **[[Centrifugal Pump]]** typically de-primes (loses flow) upon entraining a gross air bolus of **$\approx 30\text{--}50\text{ mL}$** (**[[Venous Air Lock]]**).

## Pearls & Pitfalls
- **Never Operate KAVD Without a Venous Inlet Pressure Transducer:** Unlike **[[Vacuum-Assisted Venous Drainage|VAVD]]** (where vacuum is ceiling-limited by a wall regulator and relief valve), a spinning **[[Centrifugal Pump]]** facing an occluded or kinked venous line (**[[Venous Line Obstruction or Chattering]]**) can pull extreme subatmospheric pressures ($> -200\text{ mmHg}$), triggering massive **[[Hemolysis on CPB]]**, dissolved-gas cavitation, and vena caval wall injury.
- **Microair Emulsification Hazard:** While a gross air bolus ($30\text{--}50\text{ mL}$) de-primes the head, continuous small air leaks around venous purse-string sutures are sheared by the high-speed impeller into fine **gaseous microemboli (GME)** that readily transit the venous reservoir and **[[Hollow-Fiber Membrane Oxygenator]]**. Maintain airtight venous cannulation, adequate reservoir level above the **[[Level Sensor]]**, and an active **[[Arterial Line Filter]]** and **[[Bubble Detector]]**.
- **Venous Air Lock Recovery Protocol:** If gross air de-primes the venous centrifugal head, immediately **reduce RPM to zero**, **clamp the venous pump limb**, **open the parallel gravity-bypass shunt** to restore siphon return (or momentarily lower arterial flow), purge air from the centrifugal head, and resume KAVD only after air is cleared.
- **Non-Occlusive Backflow Precaution:** Because a **[[Centrifugal Pump]]** is non-occlusive, always clamp the venous line before stopping the pump or separating from CPB so reservoir hydrostatic pressure cannot drive blood retrogradely toward the patient.
- **KAVD vs. [[Vacuum-Assisted Venous Drainage|VAVD]]:** Choose KAVD when using a **[[Soft-Shell Venous Reservoir]]** (closed system) or when avoiding sealed hard-shell reservoir pressurization hazards; choose VAVD for lower disposable cost, simpler circuitry, and reduced impeller-induced hemolysis/microair shearing.
