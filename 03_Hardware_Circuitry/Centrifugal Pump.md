---
domain: hardware
tags:
  - perfusion
  - abcp
  - pump
  - hardware
  - circuitry
  - ecmo
  - non-occlusive
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
---

# Centrifugal Pump

## Overview
- **Non-occlusive, kinetic blood pump** that accelerates blood via a magnetically coupled spinning rotor (either a **constrained-vortex** cone or a **vaned impeller**), converting rotational kinetic energy into pressure head and forward flow.
- **Bearing Architectures:**
  - **Magnetically Levitated (Bearingless):** Impeller floats in a magnetic field with zero mechanical contact (e.g., [[CentriMag]]), minimizing heat generation, shear stress, and thrombosis for prolonged support.
  - **Pivot Bearing (Single-Point Sapphire or Ceramic/Polymer):** Low-friction pivot designs — e.g., single-point sapphire bearing (Rotaflow) or ceramic/polymer pivot bearings (Affinity CP, Revolution) — widely used for routine adult CPB and ECLS.
- **Clinical Roles:**
  - Primary systemic arterial pump in most adult CPB centers.
  - Standard pump for [[Veno-Arterial ECMO Circuit]], [[Veno-Venous ECMO Circuit]], [[Kinetic-Assisted Venous Drainage]] (KAVD), and [[Left Heart Bypass]] due to zero tubing spallation and lower [[Hemolysis on CPB]] during prolonged runs.
- **Hemodynamic Behavior:** **Preload- and afterload-dependent** — at any fixed RPM, flow decreases as downstream resistance (SVR, [[Arterial Cannulae]] pressure drop, oxygenator thrombosis) increases or as inlet preload falls.

## Clinical Targets & Formulas
- **Centrifugal Pump Affinity Laws (Scaling Relations):**
  $$Q \propto \text{RPM}, \qquad \Delta P \propto \text{RPM}^2, \qquad \text{Power} \propto \text{RPM}^3$$
- **Kinetic Pressure Head Relationship:**
  $$\Delta P \propto \frac{1}{2}\rho (\omega r)^2$$
  where $\rho$ is blood density, $\omega$ is angular velocity, and $r$ is impeller radius. On the **H–Q (Head Pressure vs Flow) curve**, increasing afterload ($\Delta P$) reduces forward flow ($Q$); at $Q = 0$ (clamped outlet), pressure plateaus safely at the **shutoff head** (typically $400\text{--}700\text{ mmHg}$ at clinical RPM) rather than spiking to line-rupture levels.
- **Forward-Bias RPM Prior to Unclamping Arterial Line:**
  - Establish **$\approx 1200\text{--}1800\text{ RPM}$** (generating pump outlet pressure **$20\text{--}50\text{ mmHg}$ above patient [[Mean Arterial Pressure]]**) *before* releasing the arterial line clamp during [[Initiation of Cardiopulmonary Bypass]] to prevent retrograde blood flow.
- **Inlet Negative Pressure Limits (ECLS / [[Kinetic-Assisted Venous Drainage]]):**
  - Target venous inlet pressure less negative than **$-60\text{ to }-100\text{ mmHg}$**; severe gaseous cavitation and [[Hemolysis on CPB]] accelerate rapidly below **$-150\text{ to }-300\text{ mmHg}$**.
- **Mandatory Monitoring & Safety Hardware:**
  - **External Ultrasonic Transit-Time Flow Probe** on the arterial outlet (required because RPM does **not** equal flow), equipped with **low-flow** and **retrograde-flow alarms**.
  - Servo-linked [[Level Sensor]], [[Bubble Detector]], and [[Line Pressure Transducer]] (AmSECT Standards).

## Pearls & Pitfalls
- **Retrograde Exsanguination Risk (CRITICAL):** Because a centrifugal pump is **non-occlusive**, whenever the pump stops (power failure, console fault, or RPM drops below patient MAP), arterial blood will **rapidly flow backward** from the aorta through the [[Hollow-Fiber Membrane Oxygenator]] into the [[Hard-Shell Venous Reservoir]], exsanguinating the patient — **immediately clamp the arterial line** (or use a servo-controlled arterial clamp / one-way flow check) whenever stopping the pump.
- **Cannot Rely on RPM Alone for Flow:** A sudden rise in patient SVR, a kinked arterial cannula, or [[Aortic Dissection on CPB]] will maintain normal RPM while true flow ($Q$) and [[DO2i]] plummet — always verify forward flow directly on the **ultrasonic flow meter**.
- **Not Immune to Air Embolism:** Although gross air boluses ($> 30\text{--}50\text{ mL}$) break the fluid vortex and **de-prime** the pump (halting flow), smaller air boluses ($< 20\text{--}30\text{ mL}$) and microbubbles **will still be pumped** into the arterial line — [[Level Sensor]] and [[Bubble Detector]] interlocks remain mandatory.
- **Dead-Heading (Zero-Flow) Heat & Thrombosis:** Spinning the impeller against a clamped outlet or running at very low flow ($< 0.5\text{--}1.0\text{ L/min}$) converts mechanical energy into **heat** within the stagnant blood volume, rapidly causing thermal hemolysis, protein denaturation, and **pump-head thrombosis** ([[Clotted Circuit or Oxygenator Thrombosis]]).
- **Venous Suck-Down & Cavitation:** In closed ECLS circuits ([[Veno-Arterial ECMO Circuit]] / [[Veno-Venous ECMO Circuit]]), excessive RPM relative to venous return collapses the vena cava around the cannula (**chattering** / [[Venous Line Obstruction or Chattering]]), creating extreme negative inlet pressure, microbubble cavitation, and severe [[Hemolysis on CPB]] — treat by reducing RPM first, then evaluating volume status and cannula position.
- **Hand-Cranking Backup:** During [[Electrical Power Failure and Hand Cranking]], an emergency manual hand-crank drive must be rapidly coupled to the disposable centrifugal head (or clamp arterial line during the brief transfer to prevent retrograde flow).
