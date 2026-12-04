---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - oxygenator-failure
  - crisis-management
  - hardware-failure
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Groom RC, Forest RJ, Cormack JE, et al. Parallel Replacement of the Oxygenator That Is Not Transferring Oxygen: The PRONTO Procedure (Perfusion, 2002)"
  - "Fisher AR, Baker M, Buffin M, et al. Normal and Abnormal Trans-Membrane Pressure Gradients During Cardiopulmonary Bypass (Perfusion, 2003)"
---

# Oxygenator Failure and Changeout

## Overview
- **Oxygenator Failure** during cardiopulmonary bypass is the acute or progressive loss of **gas exchange** (hypoxemia and/or hypercapnia), **structural integrity** (plasma leakage, blood-to-water heat exchanger leak), or **blood-path patency** (**[[Clotted Circuit or Oxygenator Thrombosis|high transmembrane pressure drop / thrombosis]]**) requiring rapid troubleshooting and, if uncorrectable, emergent **oxygenator changeout**.
- **Rule Out Extrinsic Gas-Supply Causes First (Before Changing Out!):**
  - Check **[[Gas Blender and Vaporizer]]** settings ($\text{FiO}_2$ and sweep flow), wall $\text{O}_2$ pipeline supply, E-cylinder backup, gas tubing kinks/disconnections, and **[[Oxygenator Gas Supply Failure]]**.
  - Verify **[[Inline Blood Gas Monitor]]** calibration against a laboratory arterial blood gas (ABG) and check blood color visually.
  - Check for **wetting / condensation** in microporous polypropylene fibers (sigh/flush gas path briefly with high sweep flow at $8\text{--}10\text{ L/min}$ for $5\text{--}10\text{ s}$ if gas exhaust is unobstructed).
  - Check **[[Activated Clotting Time|ACT]]** immediately ($> 480\text{ s}$) and rule out **[[Heparin Resistance]]** or **[[Antithrombin III]]** deficiency if **high transmembrane pressure ($\Delta P$)** is present.
- **Primary Modes of True Oxygenator Failure:**
  1. **Gas-Transfer Failure:** Refractory arterial hypoxemia ($\text{PaO}_2 < 100\text{ mmHg}$ at $\text{FiO}_2 = 1.0$) or severe hypercapnia despite maximal sweep gas flow and verified $\text{O}_2$ delivery.
  2. **High Pressure Excursion (HPE) / Thrombosis:** Sudden or progressive rise in **pre-oxygenator pressure** and **transmembrane pressure gradient ($\Delta P$)** caused by platelet/fibrin deposition, **[[Heparin Resistance]]**, cold agglutinins, or cryoglobulins (**[[Clotted Circuit or Oxygenator Thrombosis]]**).
  3. **Blood-to-Water Heat Exchanger Leak:** Visible blood in **[[Heater-Cooler Unit]]** water lines or sudden unexplained hemolysis/hemodilution/hyponatremia (**[[Heater-Cooler Leak and Blood-to-Water Contamination]]**).
  4. **Severe Plasma Leakage:** Yellowish frothy fluid weeping from the gas exhaust port in microporous polypropylene **[[Hollow-Fiber Membrane Oxygenator|oxygenators]]** (common during prolonged runs $> 6\text{ hours}$); **[[Polymethylpentene Oxygenator|PMP oxygenators]]** resist plasma leak.
- **Emergency Changeout Procedure (Classic Serial Changeout vs. PRONTO Parallel Technique):**
  - **Call for help immediately** (second perfusionist) and notify surgeon and anesthesiologist (*"Oxygenator failure — preparing emergency changeout"*).
  - **Bridge / Patient Protection:** Cool patient if feasible to reduce $\text{VO}_2$ (**[[Hypothermia Physiology|$Q_{10}$ effect]]**), ventilate lungs if the heart can eject or partial bypass is possible, and confirm **[[Activated Clotting Time|ACT]]** $> 480\text{ s}$ (give supplemental **[[Unfractionated Heparin|heparin]]** if thrombosis is suspected).
  - **Setup New Oxygenator:** Mount backup **[[Hollow-Fiber Membrane Oxygenator]]** on spare holder, prime and thoroughly **debubble** with balanced crystalloid (via dedicated recirculation/prime bag), connect $\text{O}_2$ sweep gas and **[[Heater-Cooler Unit]]** water lines.
  - **Swap-Out (Circulatory Arrest Window — Target $< 60\text{--}90\text{ seconds}$):**
    1. Stop arterial pump; clamp venous line, arterial line, and pump-to-oxygenator (inlet) tubing; double-clamp and cut inlet and outlet lines of the failed oxygenator.
    2. Transfer blood-filled inlet and outlet tubing to the primed replacement oxygenator using **wet-to-wet sterile connections** (eliminate all air).
    3. Recirculate briefly via the **arteriovenous (AV) purge/shunt** if needed to clear microbubbles, confirm **[[Bubble Detector]]** is clear, unclamp arterial and venous lines, and resume CPB flow.
  - **PRONTO Procedure (Parallel Replacement):** Pre-placed Y-connectors on oxygenator inlet/outlet allow priming the backup oxygenator in parallel and switching over with **$< 15\text{--}30\text{ seconds}$** of interrupted flow.

## Clinical Targets & Formulas
- **Transmembrane Pressure Gradient ($\Delta P$):**
  $$\Delta P = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - **Normal $\Delta P$:** Typically **$50\text{--}120\text{ mmHg}$** at rated blood flow (manufacturer-specific; consult IFU).
  - **High Pressure Excursion (HPE) / Failure Threshold:** **$\Delta P > 250\text{--}300\text{ mmHg}$** or **$P_{\text{pre-oxy}} > 350\text{--}400\text{ mmHg}$** (risk of tubing blow-off, hemolysis, and acute flow loss).
- **Oxygen Transfer Rate ($\dot{V}\text{O}_{2,\text{oxy}}$):**
  $$\dot{V}\text{O}_{2,\text{oxy}} = Q_b \times (C_{a\text{O}_2} - C_{v\text{O}_2}) \times 10$$
  *(where $Q_b$ is blood flow in $\text{L/min}$ and $C_{\text{O}_2}$ is in $\text{mL O}_2/\text{dL}$; failure is suspected when $\text{PaO}_2 < 100\text{--}150\text{ mmHg}$ on $\text{FiO}_2 = 1.0$ with normal $Q_b$ and $\text{SvO}_2$)*
- **Gas-to-Blood Flow Ratio (Sweep : $Q_b$):**
  - Normal operating range: **$0.5:1$ to $1:1$**.
  - Rising requirement ($> 2:1$ sweep-to-blood ratio) to maintain $\text{PaCO}_2\ 35\text{--}45\text{ mmHg}$ is an early warning sign of **membrane fouling, condensation, or clot formation**.
- **Changeout Downtime Target:** **$< 60\text{--}90\text{ seconds}$** of circulatory arrest at normothermia (longer tolerance only under hypothermia).

## Pearls & Pitfalls
- **Never Replace an Oxygenator Without First Checking the Gas Line:** The #1 mimicker of oxygenator failure is a **disconnected, kinked, or empty $\text{O}_2$ supply** (**[[Oxygenator Gas Supply Failure]]**) or an uncalibrated **[[Gas Blender and Vaporizer]]**—always switch to a verified backup E-cylinder $\text{O}_2$ tank directly into the oxygenator gas inlet as a 5-second diagnostic test.
- **High Pressure Excursion (HPE) Often Occurs Within Minutes of Initiation:** Platelets adhere to the membrane shortly after CPB start; if $\Delta P$ climbs rapidly, administer **[[Unfractionated Heparin]]** (verify ACT) and consider **[[Epoprostenol|epoprostenol]] (prostacyclin, for platelet-mediated HPE)** only if transient—never ignore a climbing $P_{\text{pre-oxy}}$ above **$300\text{ mmHg}$**, as tubing rupture or complete occlusion is imminent.
- **Transfer All Auxiliary Lines Carefully:** Remember to clamp and transfer (or temporarily isolate) the **[[Cardioplegia Delivery Cannulae|cardioplegia]]** takeoff, **[[Hemoconcentrator]]** line, and **[[Arterial Line Filter]]** purge line so air is not entrained into the new oxygenator.
- **Keep a Spare Oxygenator & Emergency Tubing Clamps Immediately Available:** Per AmSECT standards, a backup oxygenator, sterile tubing cutters, and extra clamps must be in the OR suite during every CPB case, and teams should perform periodic **changeout simulation drills**.
- **Check Temperature & Anticoagulation Post-Changeout:** Re-verify **[[Activated Clotting Time|ACT]]**, arterial blood gas, **[[Line Pressure Transducer]]** zeroing, and **[[Bubble Detector]]** arming immediately after resuming bypass.
