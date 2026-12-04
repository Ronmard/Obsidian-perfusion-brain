---
domain: hardware
tags:
  - perfusion
  - abcp
  - line-pressure
  - pressure-transducer
  - safety-devices
  - servo-regulation
  - hardware
  - circuitry
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Line Pressure Transducer

## Overview
- **Mandatory hemodynamic and circuit-safety monitor** (AmSECT Standard) used to continuously measure intraluminal pressures across the extracorporeal circuit—primarily on the **systemic arterial line** and **cardioplegia delivery line**—and **servo-regulate** (slow or stop) blood pumps during dangerous over-pressurization.
- **Operating Principle (Wheatstone Bridge Strain Gauge):**
  - Circuit pressure deflects a flexible silicon diaphragm bonded to piezoresistive elements wired in a **Wheatstone bridge**.
  - Mechanical strain alters electrical resistance proportional to applied pressure, producing a millivolt output amplified and displayed in $\text{mmHg}$ on the heart-lung machine console.
  - Connected to the circuit via either a **fluid-filled non-compliant pressure line** or an **air-coupled disposable pressure isolator** (hydrophobic $0.2\ \mu\text{m}$ membrane protector) to maintain sterility and prevent blood contact with reusable sensors.
- **Primary Monitoring Sites:**
  - **Pre-Oxygenator (Pump Outlet):** Detects rising resistance across the [[Hollow-Fiber Membrane Oxygenator]] (thrombosis, fibrin deposition, or high-pressure excursion).
  - **Post-Oxygenator / Systemic Arterial Line:** Reflects combined resistance of the [[Arterial Line Filter]], arterial tubing, [[Arterial Cannulae]], and patient [[Systemic Vascular Resistance]] ([[Mean Arterial Pressure]]).
  - **Cardioplegia Delivery Line & Coronary Sinus:** Protects against coronary ostial/sinus barotrauma during [[Antegrade Cardioplegia Delivery]] and [[Retrograde Cardioplegia Delivery]].
  - **Venous Reservoir / VAVD & Vent Lines:** Monitors negative pressure during [[Vacuum-Assisted Venous Drainage]] and prevents excessive suction via the [[Left Ventricular Vent]].

## Clinical Targets & Formulas
- **Trans-Oxygenator Pressure Gradient ($\Delta P_{\text{oxy}}$):**
  $$\Delta P_{\text{oxy}} = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - Rising $\Delta P_{\text{oxy}}$ at constant blood flow ($Q$) is the earliest hemodynamic indicator of [[Clotted Circuit or Oxygenator Thrombosis]] or abnormal protein/platelet deposition (high-pressure excursion).
- **Hydrostatic Pressure Offset (Fluid-Filled Systems):**
  $$\Delta P_{\text{hydrostatic}} = \rho g h \qquad \left(1\text{ mmHg} \approx 1.36\text{ cmH}_2\text{O} \implies 10\text{ cm vertical shift} \approx 7.4\text{ mmHg}\right)$$
- **Standard Clinical Pressure Targets & Alarm Thresholds:**
  - **Post-Oxygenator Arterial Line Pressure:**
    - Normal operating range: **$150\text{--}250\text{ mmHg}$** (varies with [[Poiseuille Law and Cannula Pressure Drop]]).
    - High-pressure warning alarm: **$\approx 250\text{--}300\text{ mmHg}$**.
    - Mandatory **servo-slow / servo-stop** limit: **$\le 300\text{--}350\text{ mmHg}$** (never exceed $350\text{--}400\text{ mmHg}$ to prevent tubing rupture or [[Arterial Line Disruption or Disconnection]]).
  - **Pre-Oxygenator Pressure & $\Delta P_{\text{oxy}}$:**
    - Typical baseline $\Delta P_{\text{oxy}}$: **$40\text{--}100\text{ mmHg}$** at full adult flow (oxygenator-specific).
    - Alert threshold: $\Delta P_{\text{oxy}}$ rising **$> 100\text{--}150\text{ mmHg}$ above baseline** or **$P_{\text{pre-oxy}} > 350\text{--}400\text{ mmHg}$** warrants immediate [[Activated Clotting Time]] check, anticoagulation review, and preparation for [[Oxygenator Failure and Changeout]].
  - **Cardioplegia Pressures:**
    - **Antegrade** (measured at delivery line): typically **$150\text{--}250\text{ mmHg}$** (aortic root pressure target **$60\text{--}100\text{ mmHg}$**).
    - **Retrograde** (measured at [[Cardioplegia Delivery Cannulae]] tip in the coronary sinus): target **$25\text{--}40\text{ mmHg}$**; **never exceed $50\text{ mmHg}$** (risk of coronary sinus rupture).
  - **[[Vacuum-Assisted Venous Drainage]] (VAVD) Pressure:**
    - Typical range: **$-20$ to $-40\text{ mmHg}$**; do not exceed **$-60\text{ mmHg}$** vacuum (keep between $0$ and $-60\text{ mmHg}$, with positive- and negative-pressure relief valves on the [[Hard-Shell Venous Reservoir]]).
- **Pre-Bypass Verification ([[Pre-Bypass Safety Checklist]]):**
  - Zero transducer to atmospheric pressure at the reference plane prior to [[Initiation of Cardiopulmonary Bypass]], confirm directional pressure response, and test active **servo-regulation** (pump slowdown/stop) at the high-pressure limit.

## Pearls & Pitfalls
- **Monitor Both Pre- and Post-Oxygenator Pressures:** Relying solely on a post-oxygenator transducer misses [[Clotted Circuit or Oxygenator Thrombosis]]—as the oxygenator clots, post-oxygenator pressure stays normal or *falls* while pre-oxygenator pressure spikes toward raceway or connector rupture.
- **Immediate High Arterial Line Pressure on Initiation:** A sudden spike in arterial line pressure during test transfusion or [[Initiation of Cardiopulmonary Bypass]] demands immediate execution of the [[High Arterial Line Pressure Algorithm]]—rule out a retained arterial clamp, kinked tubing, malpositioned [[Arterial Cannulae]] against the aortic wall, or acute [[Aortic Dissection on CPB]].
- **Isolator Membrane Wetting & Air Leaks:** In air-coupled transducers, blood or prime wetting the hydrophobic isolator filter causes severely damped or frozen readings; conversely, a loose luer lock leaks air, causing falsely low readings that **defeat high-pressure servo-protection**.
- **[[Roller Pump]] vs. [[Centrifugal Pump]] Over-Pressurization:** A [[Roller Pump]] is a positive-displacement device that generates virtually unlimited pressure against an occlusion (rupturing tubing/connectors unless servo-stopped). A [[Centrifugal Pump]] is non-occlusive and pressure-limited by RPM, so high downstream resistance drops forward flow rather than bursting tubing—yet arterial pressure monitoring remains mandatory to detect [[Aortic Dissection on CPB]] or cannula malposition.
- **Zero-Level Sensitivity in Low-Pressure Circuits:** A $10\text{ cm}$ transducer height error ($\approx 7.4\text{ mmHg}$) is clinically minor on a $200\text{ mmHg}$ arterial line, but represents a **20–25% error** during [[Retrograde Cardioplegia Delivery]] ($30\text{ mmHg}$ target) where accurate coronary sinus pressure prevents rupture.
