---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - pump-failure
  - raceway-rupture
  - crisis-management
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mejak BL, Stammers A, Rauch E, Vang S, Viessman T. A Retrospective Study on Perfusion Incidents and Safety Devices (Perfusion, 2000)"
  - "Palazzolo JA, et al. Mechanical and Electrical Failure Modes of Extracorporeal Blood Pumps (J Extra Corpor Technol)"
---

# Pump Head or Raceway Failure

## Overview
- **Pump Head or Raceway Failure** is an acute mechanical, electrical, or tubing failure of the primary arterial **[[Roller Pump]]** or **[[Centrifugal Pump]]** that causes immediate loss of forward systemic perfusion, catastrophic exsanguination (raceway rupture), or massive **[[Massive Air Embolism|air entrainment]]**.
- **Primary Failure Modes:**
  1. **Roller Pump Mechanical / Motor Failure:** Drive motor seizure, broken belt/gear, controller failure, or power loss to the arterial pump module (see **[[Electrical Power Failure and Hand Cranking]]**).
  2. **Raceway Tubing Rupture / Spallation / Creep:** Fatigue cracking or blowout of the **[[Roller Pump]]** raceway boot (commonly silicone, Tygon, or PVC) due to **over-occlusion**, prolonged high-RPM operation, or manufacturing defect—resulting in rapid blood loss into the pump well and/or air entrainment on the suction side.
  3. **Centrifugal Pump Cone / Drive Failure:** Magnetic **decoupling** (sudden drop to zero flow with high RPM and screeching/chattering sound), impeller bearing seizure/thrombosis, cracked cone housing, or drive console failure.
- **Immediate Crisis Response Algorithm:**
  1. **Announce Emergency Immediately:** Notify surgeon and anesthesiologist (*"Arterial pump failure — stopping flow / clamping lines"*) and call for a **second perfusionist**.
  2. **Prevent Retrograde Exsanguination & Air Entry:**
     - **Clamp the arterial line immediately** (critical for **[[Centrifugal Pump|centrifugal pumps]]**, which are **non-occlusive** and will rapidly siphon arterial blood backward into the venous reservoir if stopped or decoupled!).
     - **Clamp the venous line** to prevent patient exsanguination into the reservoir while arterial flow is zero.
  3. **Differentiate Motor Failure vs. Raceway/Head Failure:**
     - **If Roller Pump Motor Fails (Tubing Intact):** Disengage/turn off pump power, attach the **hand crank**, ensure arterial/venous clamps are removed once cranking begins, and **hand-crank in the correct forward direction** (verify flow direction arrow!). If a **slave/auxiliary roller head** (e.g., sucker or cardioplegia pump) is available on the console, transfer the raceway tubing to the working pump head after confirming correct occlusion and rotation direction.
     - **If Raceway Tubing Ruptures:**
       1. Stop pump; clamp **inlet (reservoir-to-pump)** and **outlet (pump-to-oxygenator)** tubing on both sides of the ruptured raceway, plus arterial/venous lines.
       2. Cut out the ruptured raceway segment and splice in a **pre-cut sterile replacement raceway boot** (matching internal diameter, e.g., $1/2\text{"}$ or $3/8\text{"}$) using sterile straight connectors, OR transfer to a **backup centrifugal pump head** / spare roller head.
       3. Re-prime and **debubble** via the reservoir/oxygenator recirculation line, verify **[[Pump Occlusion Calibration|occlusion]]** and **[[Bubble Detector]]**, unclamp, and resume CPB.
     - **If Centrifugal Pump Fails / Decouples:**
       1. Clamp arterial line immediately (prevent retrograde flow).
       2. **If decoupled:** Reduce RPM to **0**, wait for magnetic re-engagement, then slowly ramp RPM up until forward flow exceeds patient MAP before unclamping the arterial line.
       3. **If motor/console fails:** Transfer the **[[Centrifugal Pump]]** cone immediately to the **backup hand-crank drive unit** (mandatory at bedside per AmSECT standards) and crank to maintain target flow, OR swap to the backup drive console.
       4. **If cone housing cracks or thromboses:** Clamp inlet and outlet of the cone, swap in a **primed backup centrifugal cone** (wet-to-wet), debubble via recirculation loop, verify forward flow, and unclamp.

## Clinical Targets & Formulas
- **Roller Pump Flow Delivery (Hand Cranking & Occlusion):**
  $$Q = \text{SV}_{\text{rev}} \times \text{RPM} = \left(\pi r^2 L_{\text{raceway}}\right) \times \text{RPM}$$
  *(where $L_{\text{raceway}}$ is the total effective compressed tubing length swept per full $360^\circ$ twin-roller revolution)*
  - Approximate stroke volume per revolution (typical $6\text{"}$ twin-roller pump head):
    - **$1/2\text{"}$ ID tubing:** $\approx 50\text{--}60\text{ mL/rev}$ (requires **$\sim 67\text{--}80\text{ RPM}$** for $4.0\text{ L/min}$).
    - **$3/8\text{"}$ ID tubing:** $\approx 25\text{--}35\text{ mL/rev}$ (requires **$\sim 115\text{--}160\text{ RPM}$** for $4.0\text{ L/min}$).
- **Centrifugal Pump Retrograde Flow Prevention:**
  - Never unclamp the arterial line on a **[[Centrifugal Pump]]** until pump RPM generates a forward pressure head **exceeding patient [[Mean Arterial Pressure|MAP]]** (typically **$> 1{,}500\text{--}1{,}800\text{ RPM}$**, confirmed by positive flow on the ultrasonic flow probe).
- **Acceptable Emergency Circulating Downtime:** Target **$< 60\text{--}90\text{ seconds}$** at normothermia; maintain **$\text{DO}_2i \ge 280\text{ mL/min/m}^2$** (**[[Goal-Directed Perfusion (DO2i)]]**, **[[DO2i]]**) as soon as flow is restored.
- **Occlusion Check Threshold (Roller Pump):** Target **just non-occlusive** ($1\text{ cm/min}$ drop at $75\text{--}100\text{ cm H}_2\text{O}$ column, i.e., **[[Pump Occlusion Calibration]]**); over-occlusion accelerates **raceway rupture**, **spallation**, and **[[Hemolysis on CPB|hemolysis]]**.

## Pearls & Pitfalls
- **Centrifugal Pump Decoupling Trap:** If a **[[Centrifugal Pump]]** decouples, **turning RPM higher makes it worse**—you MUST dial RPM all the way back to **zero** to re-couple the magnets, while keeping the arterial line **clamped** to prevent massive retrograde exsanguination!
- **Always Check Rotation Direction Before Transferring to a Spare Head:** Transferring the arterial raceway to a sucker/vent roller head without verifying **direction of rotation** and **tubing size/occlusion** can pump blood **backward** (sucking air out of the aorta or pressurizing the reservoir).
- **Inspect the Raceway Before Every Case:** Confirm tubing is properly seated in the tubing guides, free of twists, and that **[[Pump Occlusion Calibration]]** is set prior to initiation—most raceway ruptures occur due to **over-occlusion** or **tubing creep** against the pump housing.
- **Keep Backup Hardware Dedicated & Within Arm's Reach:** AmSECT guidelines require a **hand crank** for every arterial pump (roller or centrifugal), an **emergency lighting source**, sterile tubing clamps, scissors, and a spare **[[Centrifugal Pump]]** cone or raceway tubing set immediately available at the heart-lung machine.
- **Do Not Forget the Arterial Line Pressure & Bubble Interlocks:** When moving to an auxiliary pump head or hand-cranking, **safety interlocks** (**[[Level Sensor]]**, **[[Bubble Detector]]**, **[[Line Pressure Transducer]]** auto-shutoff) are **bypassed**—assign a dedicated observer to watch reservoir level and arterial pressure continuously.
