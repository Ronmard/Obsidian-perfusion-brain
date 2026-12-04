---
domain: hardware
tags:
  - perfusion
  - abcp
  - arterial-line-filter
  - filtration
  - microemboli
  - bubble-point
  - safety-devices
  - hardware
  - circuitry
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
---

# Arterial Line Filter

## Overview
- **Mandatory final embolic barrier** (AmSECT Standard; STS/SCA/AmSECT Class I recommendation) placed in the systemic arterial line **downstream of the [[Hollow-Fiber Membrane Oxygenator]]** and **upstream of the [[Arterial Cannulae]]** (and [[Bubble Detector]]) to capture particulate debris (fibrin, microthrombi, fat, calcium, tubing spallation) and **gaseous microemboli (GME)** prior to entering the patient's arterial circulation.
- **Filtration Mechanism — Screen vs. Depth Filters:**
  - **Screen Filters (Standard ALF):** Pleated woven polyester or nylon mesh with **fixed, uniform pore diameter** ($20\text{--}40\ \mu\text{m}$). Removes particulates by direct mechanical sieving and traps air via **tangential vortex buoyancy** plus the **wetted-screen surface-tension (bubble-point) barrier**.
  - **Depth Filters (Cardiotomy Reservoir):** Thick porous matrix (polyurethane foam, Dacron wool) with tortuous channels trapping debris via adsorption and impaction—used in the cardiotomy section of a [[Hard-Shell Venous Reservoir]], **not** as standalone arterial filters.
- **Standalone vs. Integrated ALF Configurations:**
  - **Standalone (External) ALF:** Separate clear polycarbonate housing featuring a tangential blood inlet (inducing centrifugal swirl to push buoyant air toward the apex), pleated screen, top **purge port** routed via a **[[One-Way Purge and Vent Valves]]** back to the [[Hard-Shell Venous Reservoir]], and a **clamped bypass loop** for emergency occlusion.
  - **Integrated ALF (Modern Oxygenators):** A $25\text{--}38\ \mu\text{m}$ screen wrapped concentrically around the outer perimeter of the [[Hollow-Fiber Membrane Oxygenator]] fiber bundle—reduces circuit prime volume ($\approx 150\text{--}250\text{ mL}$ saved), minimizes foreign surface area, and simplifies [[Circuit Priming and Debubbling]], though it eliminates a separate filter-only bypass loop.

## Clinical Targets & Formulas
- **Bubble-Point Pressure (Young–Laplace Equation):**
  $$\Delta P_{\text{bp}} = \frac{4 \gamma \cos\theta}{d}$$
  - $\gamma$: liquid surface tension ($\approx 55\text{--}72\text{ dyn/cm}$ for blood/crystalloid); $\theta$: wetting contact angle (hydrophilic screen $\to \cos\theta \approx 1$); $d$: pore diameter ($20\text{--}40\ \mu\text{m}$).
  - **Clinical Meaning:** Once wetted, liquid menisci across the pores resist gas passage until transmembrane pressure exceeds $\Delta P_{\text{bp}}$. Halving pore size ($40\ \mu\text{m} \to 20\ \mu\text{m}$) **doubles $\Delta P_{\text{bp}}$**, dramatically improving GME retention at the trade-off of slightly higher baseline $\Delta P$ and faster clogging if anticoagulation is subtherapeutic.
- **Pore Size & Pressure Benchmarks:**
  - **Standard ALF Pore Size:** **$20\text{--}40\ \mu\text{m}$** (contemporary standalone and integrated filters typically **$20\text{--}38\ \mu\text{m}$**; for comparison, standard blood transfusion filters are $170\text{--}260\ \mu\text{m}$).
  - **Normal Trans-Filter Pressure Drop ($\Delta P_{\text{ALF}}$):** **$\approx 10\text{--}30\text{ mmHg}$** at full adult CPB flow.
  - **Purge Line Shunt Flow:** An open continuous purge line (typically $1/8\text{"}$ tubing with [[One-Way Purge and Vent Valves]]) diverts **$\approx 100\text{--}300\text{ mL/min}$** back to the venous reservoir.
    $$Q_{\text{patient}} = Q_{\text{pump}} - Q_{\text{purge}} - Q_{\text{shunts}}$$
  - **True Patient Flow Measurement:** Always place the **ultrasonic arterial flow probe distal** to the ALF purge line and all recirculation/hemoconcentrator shunts so displayed flow reflects true patient delivery ([[Goal-Directed Perfusion]]).

## Pearls & Pitfalls
- **$\text{CO}_2$ Flushing Before [[Circuit Priming and Debubbling]]:** Flushing a dry ALF with $100\%\ \text{CO}_2$ ($2\text{--}4\text{ L/min}$ for $2\text{--}5\text{ min}$) displaces poorly soluble nitrogen ($\text{N}_2$); because $\text{CO}_2$ is **$\approx 22\text{--}25\times$ more soluble than $\text{O}_2$** and **$\approx 45\text{--}50\times$ more soluble than $\text{N}_2$** in aqueous prime, residual microbubbles trapped on the pleated screen dissolve rapidly rather than embolizing on bypass.
- **[[One-Way Purge and Vent Valves]] Orientation Is Critical:** Always confirm the one-way valve on the ALF purge line is oriented **away from the filter toward the venous reservoir** during the [[Pre-Bypass Safety Checklist]]. A missing or reversed valve—especially with [[Vacuum-Assisted Venous Drainage]] (VAVD)—can pull air into the arterial filter or cause retrograde arterial exsanguination.
- **Clamp the Purge Line Whenever the Arterial Pump Stops:** Leaving the ALF purge line open during [[Weaning and Separation from CPB]], [[Retrograde Autologous Priming]] (RAP), or circulatory arrest allows **retrograde arterial blood loss** from the patient's aorta back into the venous reservoir (and risks air entrainment if negative pressure develops).
- **Exceeding Bubble-Point Pressure Causes [[Massive Air Embolism]]:** An ALF is **not** an absolute barrier against gross air—if a large air bolus arrives and arterial line pressure exceeds $\Delta P_{\text{bp}}$, air is **forced across the wetted screen** into the systemic circulation. Rely on the [[Level Sensor]] and [[Bubble Detector]] servo-regulated to stop the arterial pump.
- **Standalone ALF Bypass Loop Pitfall:** Keep the bypass loop **strictly clamped** during routine CPB (an accidentally open clamp shunts unfiltered blood and GME directly to the patient). Open the bypass loop **only** for confirmed acute filter thrombosis ([[Clotted Circuit or Oxygenator Thrombosis]] / [[High Arterial Line Pressure Algorithm]]) while preparing immediate circuit intervention.
- **Why ECMO Circuits Omit Arterial Line Filters:** [[Veno-Arterial ECMO Circuit]] and [[Veno-Venous ECMO Circuit]] do **not** incorporate $20\text{--}40\ \mu\text{m}$ ALFs because prolonged support at lower anticoagulation targets (ACT $180\text{--}220\text{ s}$) would rapidly thrombose the fine screen; the [[Polymethylpentene Oxygenator]] serves as the primary embolic trap.
