---
domain: hardware
tags:
  - perfusion
  - abcp
  - ecmo
  - va-ecmo
  - mcs
  - ecls
  - hardware
status: verified
sources:
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed. (2022)"
  - "ELSO Guidelines for Adult Cardiac Failure (2021)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Gajkowski et al., ELSO Guidelines for Adult and Pediatric Extracorporeal Membrane Oxygenation Circuits (ASAIO J, 2022)"
---

# Veno-Arterial ECMO Circuit

## Overview
- **Closed-loop extracorporeal life support (ECLS) circuit** configured in **parallel** with both the heart and lungs, draining deoxygenated systemic venous blood, passing it through a membrane gas exchanger, and returning oxygenated blood under pressure directly to the **systemic arterial tree** for full biventricular and respiratory support (see [[VA-ECMO Management and Weaning]]).
- **Minimalist Hardware Architecture:** Reservoir-free, short-length $3/8''$ PVC tubing with **[[Biocompatible Circuit Coatings]]** (heparin- or polymer-coated) to minimize prime volume ($\approx 500\text{--}700\text{ mL}$), attenuate [[Systemic Inflammatory Response Syndrome|SIRS]], and reduce [[ECMO Anticoagulation Management|anticoagulation]] requirements.
- **Core Circuit Components (In Series):**
  1. **Venous Drainage Cannula:** Long multi-stage $21\text{--}29\text{ Fr}$ femoral venous cannula advanced to the IVC–RA junction (peripheral) or right atrial cannula (central); sized via [[Poiseuille Law and Cannula Pressure Drop]] to minimize negative inlet pressures (see [[Venous Cannulae]] and [[Peripheral Cannulation Vasculature]]).
  2. **Blood Pump:** Magnetically levitated or low-friction **[[Centrifugal Pump]]** (e.g., Getinge Cardiohelp/Rotaflow, Abbott [[CentriMag]], Medtronic Bio-Console, LivaNova Revolution).
  3. **Membrane Oxygenator:** Non-microporous **[[Polymethylpentene Oxygenator]] (PMP)** hollow-fiber diffusion membrane (plasma-leak resistant for multi-week durability) with an integrated heat exchanger connected to a **[[Heater-Cooler Unit]]** and **[[Gas Blender and Vaporizer|gas blender]]** ($\text{FiO}_2$ and sweep gas).
  4. **Arterial Return Cannula:** $15\text{--}21\text{ Fr}$ femoral or axillary artery cannula (peripheral) or ascending aortic cannula (central) (see [[Arterial Cannulae]]).
  5. **Distal Perfusion Cannula (DPC):** $6\text{--}8\text{ Fr}$ antegrade catheter placed in the ipsilateral superficial femoral artery (SFA) and spliced off the arterial return limb to prevent ipsilateral lower-extremity ischemia.
  6. **Integrated Monitoring & Safety Sensors:** Ultrasonic flow probe, pre-pump (venous inlet) pressure, pre-oxygenator ($P_{\text{pre}}$) and post-oxygenator ($P_{\text{post}}$) pressures, inline $\text{SvO}_2$/Hct sensor, and optional [[Bubble Detector|bubble detector]]. Standard adult ECMO circuits omit both a **[[Hard-Shell Venous Reservoir|venous reservoir]]** and an **[[Arterial Line Filter|arterial line filter]]** to eliminate blood–air interfaces and low-flow stasis zones.

## Clinical Targets & Formulas
- **Target Circuit Flow & Indexed Oxygen Delivery:**
  $$Q_{\text{VA-ECMO}} = \text{CI}_{\text{target}} \times \text{BSA} \approx 2.2\text{--}2.5\text{ L/min/m}^2 \quad (\text{typically } 50\text{--}70\text{ mL/kg/min, or } 3.5\text{--}5.5\text{ L/min in adults})$$
  $$\text{DO}_2\text{i} = \text{Flow Index} \times \left(1.34 \times \text{Hb} \times \text{SaO}_2 + 0.0031 \times \text{PaO}_2\right) \times 10 \ge 280\text{--}300\text{ mL/min/m}^2$$
- **Transmembrane Pressure Gradient ($\Delta P$):**
  $$\Delta P = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - Normal: **$10\text{--}40\text{ mmHg}$** (flow- and device-dependent).
  - **Alarm / Changeout Trigger:** Rapidly rising $\Delta P$ (**$> 50\text{--}60\text{ mmHg}$** or $> 2\times$ baseline at constant flow) coupled with declining post-oxygenator $\text{PaO}_2$ ($< 150\text{--}200\text{ mmHg}$ at $\text{FiO}_2$ $1.0$) indicates **[[Clotted Circuit or Oxygenator Thrombosis]]** requiring **[[ECMO Circuit Emergency Changeout]]**.
- **Circuit Pressure Safety Limits:**
  - **Pre-pump (venous drainage) pressure:** Maintain **$> -60\text{ to } -80\text{ mmHg}$** (pressures $< -100\text{ mmHg}$ cause **cavitation**, **[[Hemolysis on CPB|hemolysis]]**, and **[[Venous Line Obstruction or Chattering|chattering]]**).
  - **Pre-oxygenator / Arterial line pressure:** Maintain **$< 300\text{--}350\text{ mmHg}$** (higher pressures risk tubing disconnection, hemolysis, or cannula malposition).
- **Distal Perfusion Cannula (DPC) Targets:**
  - Target DPC flow: **$100\text{--}250\text{ mL/min}$** (verify with ultrasonic flow probe).
  - Monitor ipsilateral calf **[[Cerebral Oximetry|somatic NIRS]]** (target $\ge 50\%$ and within $15\%$ of contralateral leg) and hourly Doppler pedal pulses.
- **Sweep Gas & Gas Exchange:**
  - Initial sweep-to-blood flow ratio **$1:1$**, titrated to $\text{PaCO}_2$ **$35\text{--}45\text{ mmHg}$**; $\text{FiO}_2$ titrated to patient $\text{SaO}_2 > 92\text{--}95\%$ and post-oxygenator $\text{PaO}_2 > 200\text{ mmHg}$ (at $\text{FiO}_2$ $1.0$).

## Pearls & Pitfalls
- **Preload & Afterload Sensitivity (No Reservoir):** Because the closed [[Centrifugal Pump]] circuit has no compliance reservoir, hypovolemia, cardiac tamponade, or cannula malposition immediately causes negative inlet spikes and **[[Venous Line Obstruction or Chattering|venous chattering]]**, while elevated [[Systemic Vascular Resistance|SVR]] directly reduces pump flow at constant RPM.
- **[[Differential Hypoxemia Management|Harlequin (North–South) Syndrome]]:** In peripheral femoro-femoral VA-ECMO, retrograde oxygenated flow from the femoral cannula competes with antegrade poorly oxygenated blood ejected by a recovering LV with failing lungs—always sample **right radial arterial blood gases** (reflecting innominate/cerebral perfusion) and trend bilateral **[[Cerebral Oximetry|NIRS]]**.
- **Retrograde Afterload & LV Distension:** Retrograde arterial perfusion increases aortic root afterload; if the failing LV cannot open the aortic valve (loss of pulse pressure $< 10\text{--}15\text{ mmHg}$), blood stagnates in the LV/aortic root causing pulmonary edema and LV thrombosis—intervene early with **[[LV Unloading on VA-ECMO]]** (e.g., [[Impella]]/"ECPELLA", [[Intra-Aortic Balloon Pump|IABP]], atrial septostomy, or [[Left Ventricular Vent|surgical LV vent]]).
- **Pre-Pump Air Entrainment Hazard:** Never open stopcocks or infuse medications on the **negative-pressure (pre-pump)** side without strict air-free protocol—ambient air is instantly drawn into the centrifugal head, causing **air lock** and catastrophic **[[Massive Air Embolism]]** (no arterial filter is present downstream).
- **Avoid Unnecessary Bridges & Low-Flow Stasis:** Open or intermittently clamped A–V bridges and unused manifold pigtails create low-shear stasis zones that seed thrombus; keep circuits streamlined and visually inspect the PMP oxygenator and pump head daily with a flashlight for fibrin/clot deposition.
