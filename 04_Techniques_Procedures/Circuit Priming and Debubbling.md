---
domain: technique
tags:
  - perfusion
  - abcp
  - priming
  - debubbling
  - cpb-conduct
  - safety
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (Ann Thorac Surg, 2021)"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Circuit Priming and Debubbling

## Overview
- **Systematic preparation, fluid filling, and complete air evacuation** of the cardiopulmonary bypass (CPB) circuit prior to patient cannulation to prevent gaseous microemboli (GME), **[[Massive Air Embolism]]**, and excessive hemodilution.
- **Pre-Prime $\text{CO}_2$ Flushing:**
  - Flushing the dry circuit (especially the **[[Hollow-Fiber Membrane Oxygenator]]** and **[[Arterial Line Filter]]**) with $100\%$ medical-grade $\text{CO}_2$ displaces room air ($\approx 78\%$ poorly soluble nitrogen).
  - Because $\text{CO}_2$ is **$\approx 40\text{--}50\times$ more soluble in aqueous solutions/blood than $\text{N}_2$** (and $\approx 20\text{--}25\times$ more soluble than $\text{O}_2$), any residual microscopic gas pockets dissolve rapidly into the prime fluid rather than persisting as stable nitrogen microbubbles.
- **Prime Fluid Selection & Additives:**
  - **Balanced Crystalloid Base:** Plasma-Lyte A or Normosol-R (physiological pH $7.4$, isotonic, calcium-free, low chloride—avoids the hyperchloremic metabolic acidosis of $0.9\%$ normal saline and prevents citrate-calcium clotting if blood is added).
  - **Colloids (Optional/Institutional):** $5\%$ or $25\%$ **Albumin** ($25\text{--}50\text{ g}$) helps maintain colloid oncotic pressure (COP), coats hydrophobic circuit surfaces to reduce platelet adhesion/consumption, and attenuates tissue edema; hydroxyethyl starches (HES) are avoided due to coagulopathy and **[[Acute Kidney Injury on CPB|AKI]]** risk.
  - **Standard Pharmacologic Additives:**
    - **[[Unfractionated Heparin]]:** Typically $5{,}000\text{--}10{,}000\text{ units}$ (or $3\text{--}5\text{ units/mL}$ prime) to anticoagulate the priming volume and prevent contact-phase clotting upon initiation.
    - **[[Mannitol]]:** Often $12.5\text{--}25\text{ g}$ ($0.25\text{--}0.5\text{ g/kg}$) for osmotic diuresis and free-radical scavenging.
    - **[[Sodium Bicarbonate]]:** $25\text{--}50\text{ mEq}$ when using acidic crystalloids or blood-primed pediatric circuits to normalize prime pH.
    - **Packed Red Blood Cells (pRBCs):** Added selectively (pediatrics, severe baseline anemia, or small BSA) to keep dilutional Hct above target; washed via **[[Autotransfusion Cell Saver]]** or pre-ultrafiltered via **[[Hemoconcentrator]]** to remove excess $\text{K}^+$ and lactate.
- **Debubbling Sequence:** Gravity-fill the **[[Hard-Shell Venous Reservoir]]**, pump head ([[Roller Pump]] or [[Centrifugal Pump]]), and oxygenator slowly from bottom to top $\rightarrow$ circulate through the **[[Arterial Line Filter]]** and purge line $\rightarrow$ gently tap/agitate connectors, filter housing, oxygenator manifold, and arterial-venous loop $\rightarrow$ recirculate at high flow ($4\text{--}6\text{ L/min}$) with intermittent occlusion/pressure cycling to dislodge adherent microbubbles $\rightarrow$ verify complete air clearance before passing lines to the sterile field.

## Clinical Targets & Formulas
- **Dilutional Hematocrit on CPB (Predicted $\text{Hct}_{\text{CPB}}$):**
  $$\text{Hct}_{\text{CPB}} = \frac{\text{EBV} \times \text{Hct}_{\text{initial}}}{\text{EBV} + V_{\text{prime}}}$$
  - **Estimated Blood Volume ($\text{EBV}$):** Adult male $\approx 70\text{ mL/kg}$; adult female $\approx 65\text{ mL/kg}$; neonates/infants $\approx 80\text{--}85\text{ mL/kg}$.
  - **Target Adult Dilutional Hct:** Maintain **$\ge 21\text{--}24\%$** ($\text{Hb} \ge 7.0\text{--}8.0\text{ g/dL}$) and **[[DO2i]] $\ge 270\text{--}280\text{ mL/min/m}^2$** (see [[Goal-Directed Perfusion]]).
- **Typical Prime Volumes & $\text{CO}_2$ Flush Targets:**
  - **Modern Adult CPB Prime Volume:** **$800\text{--}1400\text{ mL}$** (further reduced by **[[Retrograde Autologous Priming|RAP]]** and **[[Venous Antegrade Priming|VAP]]** to $300\text{--}600\text{ mL}$ net crystalloid).
  - **$\text{CO}_2$ Flush Parameters:** **$2\text{--}5\text{ L/min}$ for $2\text{--}5\text{ minutes}$** (ensure an open vent/exhaust port so the circuit does not over-pressurize during flushing).
- **Recirculation & Debubbling Targets:**
  - **Prime Temperature:** Warm prime to **$35\text{--}37^\circ\text{C}$** via **[[Heater-Cooler Unit]]** before initiation (warming reduces gas solubility, driving dissolved air out of solution so it is purged *before* patient connection—Henry's Law).
  - **Arterial Filter Purge Line:** Open during priming and debubbling (continuous or intermittent per institutional protocol and [[One-Way Purge and Vent Valves]] configuration); verify zero visible bubbles in the arterial line and **[[Bubble Detector]]** armed and functional.
  - **Line Pressure & Occlusion Check:** Verify **[[Pump Occlusion Calibration]]** (roller pump) and zero **[[Line Pressure Transducer]]** at patient heart level before going on bypass.

## Pearls & Pitfalls
- **Warm the Prime *Before* Going on Bypass (Henry's Law):** Cold prime holds more dissolved gas; if cold prime is infused and suddenly warmed in the patient or heat exchanger, dissolved gas comes out of solution as **gaseous microemboli**. Warming and recirculating the prime at $37^\circ\text{C}$ purges out-gassed air into the venous reservoir prior to initiation.
- **Gravity-Fill Slowly Before Starting the Pump:** Turning the arterial pump on at high RPM into a dry oxygenator or filter traps air in the hollow-fiber bundle ("air locking") and creates persistent microfoam; always gravity-fill the oxygenator and pump head slowly from the lowest point upward.
- **Never Pressurize a Closed Circuit During $\text{CO}_2$ Flush:** Ensure the venous reservoir vent port is open and unobstructed during $\text{CO}_2$ flushing; trapping gas in a sealed circuit can rupture the oxygenator fibers or reservoir welds.
- **Verify All Shunts, Purge Lines, and Cardioplegia Circuits Are Debubbled:** Unpurged **[[Hemoconcentrator]]** manifolds, sampling manifolds, arterial filter bypass loops, and **[[Cardioplegia Delivery Cannulae|cardioplegia]]** delivery systems are classic hidden reservoirs of air; confirm the arterial filter bypass loop is **clamped** prior to initiation (see [[Pre-Bypass Safety Checklist]]).
- **Check Oxygenator Gas-to-Blood Pressure Gradient:** Keep the oxygenator sweep gas **OFF** during priming and debubbling; running sweep gas against an unpressurized or static liquid side can force gas across microporous polypropylene hollow fibers into the blood compartment (see [[Hollow-Fiber Membrane Oxygenator]]).
