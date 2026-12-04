---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - arterial-line-pressure
  - high-pressure-excursion
  - crisis-management
  - safety
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Riley JB. Arterial Line Filters Ranked for Gaseous Micro-Emboli Separation Performance (J Extra Corpor Technol, 2008)"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# High Arterial Line Pressure Algorithm

## Overview
- **High Arterial Line Pressure** is an acute or progressive elevation of circuit pressure measured by the **[[Line Pressure Transducer]]** (pre- and/or post-oxygenator) above safe operating limits ($> 250\text{--}300\text{ mmHg}$), creating immediate risk of **[[Arterial Line Disruption or Disconnection|tubing/connector blowout]]**, **[[Aortic Dissection on CPB]]**, **[[Hemolysis on CPB|shear-induced hemolysis]]**, **spallation**, and **oxygenator failure**.
- **Anatomic Localization Using Dual Pressure Monitoring ($\Delta P_{\text{oxy}} = P_{\text{pre}} - P_{\text{post}}$):**
  - **High $P_{\text{pre}}$ + Normal/Low $P_{\text{post}}$ ($\Delta P_{\text{oxy}}$ Elevated $\rightarrow$ Problem IS IN the Oxygenator):**
    - **[[Clotted Circuit or Oxygenator Thrombosis]]** (inadequate **[[Activated Clotting Time|ACT]]** / **[[Heparin Resistance]]**).
    - **High-Pressure Excursion (HPE)** of a **[[Hollow-Fiber Membrane Oxygenator]]** (platelet/cryofibrinogen/cold-agglutinin deposition on fiber bundle, often transient within 5–15 min of initiation or cooling).
    - Clotted integrated **[[Arterial Line Filter]]**.
  - **High $P_{\text{pre}}$ + High $P_{\text{post}}$ ($\Delta P_{\text{oxy}}$ Normal $\rightarrow$ Problem is DISTAL to the Oxygenator):**
    - **Patient/Cannula Causes (Most Urgent):** **[[Aortic Dissection on CPB]]**, **[[Arterial Cannulae|arterial cannula]]** tip malpositioned against the posterior aortic wall or innominate/subclavian orifice, aortic cross-clamp impinging on cannula tip, or undersized cannula for flow/hematocrit (**[[Poiseuille Law and Cannula Pressure Drop]]**).
    - **Circuit/Mechanical Causes:** Clamped or kinked arterial line (check under drapes!), obstructed external **[[Arterial Line Filter]]**, or severe systemic vasoconstriction (**high patient [[Mean Arterial Pressure|MAP]]** / **[[Systemic Vascular Resistance|SVR]]**).
- **Step-by-Step Crisis Management Algorithm:**
  1. **Immediately Reduce Arterial Pump Flow** (or **STOP pump** if line pressure $> 350\text{--}400\text{ mmHg}$ or **[[Aortic Dissection on CPB]]** is suspected) to prevent **[[Arterial Line Disruption or Disconnection]]**.
  2. **Communicate Immediately:** Alert surgeon and anesthesiologist (*"High arterial line pressure — $X\text{ mmHg}$, reducing flow to troubleshoot"*).
  3. **Rule Out Mechanical Occlusion First (3-Second Visual Scan):**
     - Verify **all arterial line clamps are fully open** (especially at initiation of CPB!).
     - Inspect tubing from pump head $\rightarrow$ oxygenator $\rightarrow$ **[[Arterial Line Filter]]** $\rightarrow$ surgical field for **kinks** or compression under drapes/retractors.
  4. **Check Patient [[Mean Arterial Pressure|MAP]] & Compare Pre- vs. Post-Oxygenator Pressures:**
     - **High Line Pressure + LOW Patient MAP (especially at initiation):** Suspect **[[Aortic Dissection on CPB]]**, cannula tip against aortic wall, or arterial line kink/clamp—**STOP pump**, ask surgeon to inspect/reposition **[[Arterial Cannulae|arterial cannula]]**, and check **TEE**.
     - **High Line Pressure + HIGH Patient MAP ($> 90\text{--}100\text{ mmHg}$):** High patient **[[Systemic Vascular Resistance|SVR]]**—administer vasodilator (**[[Nitroglycerin]]**, **[[Nicardipine]]**, **[[Clevidipine]]**, **[[Isoflurane]]**) or deepen anesthesia.
     - **High $P_{\text{pre}}$ + Normal/Low $P_{\text{post}}$ (Rising $\Delta P_{\text{oxy}}$):**
       - Check **[[Activated Clotting Time|ACT]]** immediately; administer additional **[[Unfractionated Heparin]]** (or **[[Antithrombin III Concentrate]]** if **[[Heparin Resistance]]**).
       - If **external [[Arterial Line Filter]]** is obstructed: open the **filter bypass loop** (only if equipped and per protocol—note loss of distal filtration).
       - If **High-Pressure Excursion (HPE)** is suspected (early on CPB, adequate ACT): check temperature (rewarming can help cold agglutinins), consider **[[Epoprostenol]] (prostacyclin, for platelet-mediated HPE)** or brief flow reduction; if $\Delta P_{\text{oxy}}$ continues rising or exceeds limits, perform immediate **[[Oxygenator Failure and Changeout]]**.
       - If **[[Clotted Circuit or Oxygenator Thrombosis]]** is confirmed: perform immediate **[[Oxygenator Failure and Changeout]]**.
  5. **Assess Cannula Sizing & Blood Viscosity (Persistent Moderate Elevation):**
     - If cannula is undersized for body surface area / flow demand, discuss adding a **second arterial cannula (Y-connector)** or optimizing hemodilution/temperature to lower blood viscosity ($\eta$).

## Clinical Targets & Formulas
- **Trans-Oxygenator Pressure Drop ($\Delta P_{\text{oxy}}$):**
  $$\Delta P_{\text{oxy}} = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - **Normal $\Delta P_{\text{oxy}}$ at $4\text{--}5\text{ L/min}$:** **$40\text{--}100\text{ mmHg}$** (varies by oxygenator model, hematocrit, and temperature).
  - **Warning / Changeout Threshold:** $\Delta P_{\text{oxy}} > 150\text{--}200\text{ mmHg}$ (or rapid doubling from baseline) indicates **oxygenator thrombosis** or **HPE**—prepare immediately for **[[Oxygenator Failure and Changeout]]**.
- **Poiseuille's Law (Determinants of Line Pressure — [[Poiseuille Law and Cannula Pressure Drop]]):**
  $$\Delta P = \frac{8 \eta L Q}{\pi r^4}$$
  *(Line pressure rises linearly with blood viscosity $\eta$ [increases with high Hct and hypothermia] and flow $Q$, and inversely with the **fourth power of cannula/tubing radius $r^4$**)*
- **Arterial Line Pressure Operating & Safety Limits:**
  - **Normal operating arterial line pressure:** **$150\text{--}250\text{ mmHg}$** at full flow.
  - **Servo-regulation / alarm threshold:** Set audible alarm at **$250\text{--}300\text{ mmHg}$**; automatic pump slow-down/stop (servo-regulation) at **$300\text{--}350\text{ mmHg}$** (per AmSECT guidelines, a **[[Roller Pump]]** must have pressure servo-regulation to prevent tubing rupture).
  - **Critical rupture risk:** Pressures **$> 400\text{--}500\text{ mmHg}$** risk acute connector separation or oxygenator housing rupture.

## Pearls & Pitfalls
- **Roller Pump vs. Centrifugal Pump Behavior:** A **[[Roller Pump]]** is non-pressure-limiting and will generate $> 1000\text{ mmHg}$ against a closed clamp—blowing tubing off connectors in seconds unless **pressure servo-regulation** is active; a **[[Centrifugal Pump]]** is afterload-sensitive (flow drops to zero against an obstruction, capping pressure near its maximum head pressure), though it can still generate significant heat and **[[Hemolysis on CPB|hemolysis]]** if churning against a closed line.
- **High-Pressure Excursion (HPE) Is Not Always Clot:** HPE occurs in $0.5\%\text{--}4\%$ of CPB cases (usually within 15 minutes of initiation) due to transient platelet activation and protein/fibrinogen micro-aggregation on hollow fibers despite a therapeutic **[[Activated Clotting Time|ACT]]** ($> 480\text{ s}$)—however, never assume HPE is benign if $\Delta P_{\text{oxy}}$ keeps climbing; have a backup oxygenator ready.
- **Never Ignore Pre-Oxygenator Pressure:** Monitoring *only* post-oxygenator arterial line pressure blinds you to an impending **[[Clotted Circuit or Oxygenator Thrombosis]]** until the oxygenator completely fails or ruptures—always monitor both $P_{\text{pre}}$ and $P_{\text{post}}$ (or $\Delta P_{\text{oxy}}$).
- **Check the Transducer Before Panicking (Only If Patient MAP & Flow Are Normal):** A zero-drift or damped/kinked transducer line can falsely read high, *but* always verify visually and reduce flow first if there is any doubt—never silence a high-pressure alarm without confirming the physical circuit is patent.
- **Hypothermia + High Hematocrit Raises Line Pressure Physiologically:** Cooling blood from $37^\circ\text{C}$ to $20^\circ\text{C}$ increases viscosity $\eta$ by $\sim 2\text{--}3\%$ per $^\circ\text{C}$ ($\sim 40\%\text{--}50\%$ total rise), predictably increasing line pressure and $\Delta P_{\text{oxy}}$ without any mechanical obstruction or clot.
