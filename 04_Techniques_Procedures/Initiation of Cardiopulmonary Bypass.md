---
domain: technique
tags:
  - perfusion
  - abcp
  - initiation
  - cpb-conduct
  - cannulation
  - safety
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "Kaplan's Cardiac Anesthesia, 8th Ed."
---

# Initiation of Cardiopulmonary Bypass

## Overview
- Controlled, closed-loop transition of circulatory and respiratory support from the native heart and lungs to the extracorporeal circuit after completion of the [[Pre-Bypass Safety Checklist]], therapeutic systemic anticoagulation, and arterial/venous cannulation.
- **Pre-Initiation Verification ("Going On" Gate):**
  - Confirm **therapeutic [[Activated Clotting Time|ACT]]** ($\ge 400\text{--}480\text{ s}$) per [[Anticoagulation Monitoring Protocol]] before cardiotomy suction or CPB initiation.
  - Confirm **[[Arterial Cannulae|aortic cannula]] patency** via **pulsatile arterial line waveform** matching patient's [[Mean Arterial Pressure|MAP]] and a **test infusion** ($50\text{--}100\text{ mL}$) showing normal, non-spiking line pressure (rules out [[Aortic Dissection on CPB]] or malposition).
  - Verify **recirculation line clamped**, **arterial filter purge line** appropriately managed, **sweep gas ON** ([[Gas Blender and Vaporizer]]), and all safety alarms ([[Level Sensor]], [[Bubble Detector]], [[Line Pressure Transducer]]) armed.
  - Perform **[[Retrograde Autologous Priming|RAP]]** and/or **[[Venous Antegrade Priming|VAP]]** prior to full flow if clinically indicated and hemodynamically tolerated.
- **Stepwise Transition Sequence:**
  1. **Closed-Loop Announcement:** Surgeon calls *"Go on bypass"*; perfusionist echoes *"Going on bypass"*, removes arterial clamp (after confirming forward centrifugal RPM > patient MAP to prevent retrograde backflow if using a [[Centrifugal Pump]]), and gradually ramps arterial pump flow ($0 \rightarrow 25\% \rightarrow 50\% \rightarrow 100\%$ target flow over $30\text{--}60\text{ s}$).
  2. **Venous Drainage Release:** Concurrently release venous clamp incrementally to match venous return with arterial inflow while monitoring [[Hard-Shell Venous Reservoir]] level, CVP, and PAP; engage [[Vacuum-Assisted Venous Drainage|VAVD]] only if gravity siphon is insufficient and reservoir is sealed.
  3. **Full Flow & Ventilation Off:** Once full calculated flow is reached with stable venous return, dark-to-bright color change across the [[Hollow-Fiber Membrane Oxygenator|oxygenator]], and flattened arterial pulse pressure, perfusionist announces **"Full flow"**; anesthesia discontinues mechanical ventilation (and switches volatile anesthetic delivery to the CPB vaporizer) and confirms zero-PEEP/deflated lungs.
  4. **Immediate Post-Initiation Audit:** Check arterial line pressure, [[Mean Arterial Pressure|MAP]], [[Inline Blood Gas Monitor]] ($S_vO_2$, Hb/Hct, $P_aO_2$), [[Cerebral Oximetry|NIRS]], venous return adequacy, and confirm [[Left Ventricular Vent]] / aortic root vent readiness if heart fibrillates or distends.

## Clinical Targets & Formulas
- **Target Full CPB Flow ($Q_{\text{full}}$):**
  $$Q_{\text{full}} = \text{CI} \times \text{BSA}$$
  - **Normothermic Adult:** $\text{CI} = 2.2\text{--}2.4\text{ L/min/m}^2$ (adjust dynamically to maintain **$DO_2i \ge 280\text{ mL/min/m}^2$** per [[Goal-Directed Perfusion]]).
  - **Pediatric / Neonatal:** $\text{CI} = 2.5\text{--}3.2\text{ L/min/m}^2$ (or $100\text{--}150\text{ mL/kg/min}$ in neonates).
- **Initial Gas & Hemodynamic Targets Upon Full Flow:**
  - **Initial Sweep Gas-to-Blood Flow Ratio:** **$0.5:1\text{ to }1:1$** (e.g., $2.5\text{--}4.0\text{ L/min}$ sweep for $4.5\text{--}5.0\text{ L/min}$ blood flow), $F_iO_2 = 0.6\text{--}0.8$ (titrate to $P_aO_2 = 150\text{--}250\text{ mmHg}$ and $P_aCO_2 = 35\text{--}45\text{ mmHg}$).
  - **[[Mean Arterial Pressure|MAP]]:** **$50\text{--}80\text{ mmHg}$** (initial transient drop to $40\text{--}50\text{ mmHg}$ common due to acute [[Cardiopulmonary Bypass SIRS & Hemodilution|hemodilution]] lowering blood viscosity and SVR; treat persistent MAP $< 50\text{ mmHg}$ with [[Phenylephrine]] or [[Norepinephrine]]).
  - **Arterial Line Pressure:** **$< 250\text{ mmHg}$** (typically $120\text{--}200\text{ mmHg}$ depending on cannula French size and flow; see [[Poiseuille Law and Cannula Pressure Drop]]).
  - **Venous Drainage Pressures:** CVP **$0\text{--}5\text{ mmHg}$**; PA diastolic/pulmonary wedge low with minimal pulse pressure; if using [[Vacuum-Assisted Venous Drainage|VAVD]], start at **$-15\text{ to }-30\text{ mmHg}$** (max $-40\text{ mmHg}$).
  - **[[SvO2]] & [[Cerebral Oximetry|NIRS]]:** $S_vO_2 \ge 70\text{--}75\%$; NIRS within **$20\%$ of baseline** (immediate unilateral drop warrants checking arterial cannula position/innominate perfusion).

## Pearls & Pitfalls
- **Retrograde Exsanguination via [[Centrifugal Pump]]:** Unlike an occlusive [[Roller Pump]], a centrifugal pump is non-occlusive; removing the arterial clamp before generating sufficient RPM ($> 1200\text{--}1500\text{ RPM}$, pressure > patient MAP) causes rapid **retrograde arterial backflow** into the reservoir and sudden hypotension/air entrainment.
- **High Arterial Line Pressure at Initiation = Emergency Until Proven Otherwise:** Abruptly rising arterial line pressure ($> 250\text{--}300\text{ mmHg}$) with low radial MAP or unilateral NIRS drop is the hallmark of **[[Aortic Dissection on CPB]]** or a malpositioned/clamped cannula—**stop arterial flow immediately** and follow the [[High Arterial Line Pressure Algorithm]].
- **Color Check & Gas Flow Verification:** Visually confirm venous blood is dark and arterial outflow is bright red within seconds of initiation; dark arterial blood indicates **[[Oxygenator Gas Supply Failure]]**, disconnected sweep line, or $F_iO_2$ error.
- **[[Venous Air Lock]] & [[Inadequate Venous Return]]:** Sudden drop in venous return during ramp-up may reflect a venous air lock, kinked tubing, [[Malpositioned Venous Cannula]], or excessive table-to-reservoir height deficiency—temporarily reduce arterial flow to protect reservoir level (preventing reservoir emptying and [[Massive Air Embolism]]) while troubleshooting with the surgeon.
- **Prevent Left Ventricular Distension:** In patients with aortic insufficiency or early ventricular fibrillation upon cooling/initiation, inadequate venous decompression or continued pulmonary venous return rapidly distends the LV (increasing wall tension and subendocardial ischemia)—notify the surgeon immediately to place a [[Left Ventricular Vent]] or cross-clamp and deliver cardioplegia.
