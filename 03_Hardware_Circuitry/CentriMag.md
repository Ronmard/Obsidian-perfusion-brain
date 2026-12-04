---
domain: hardware
tags:
  - perfusion
  - abcp
  - centrimag
  - mcs
  - vad
  - centrifugal-pump
  - hardware
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Borisenko et al., The Use of CentriMag Circulatory Support System in Patients with Cardiogenic Shock: Meta-Analysis (J Thorac Cardiovasc Surg, 2014)"
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed. (2022)"
  - "Abbott CentriMag Circulatory Support System Operating Manual"
---

# CentriMag

## Overview
- **Extracorporeal magnetically levitated (bearingless) [[Centrifugal Pump]]** (Abbott) engineered for short-to-intermediate-term temporary surgical mechanical circulatory support (FDA-cleared up to $30\text{ days}$ for LVAD/RVAD/BiVAD) and widely utilized as the blood pump in **[[Veno-Arterial ECMO Circuit|VA-ECMO]]** and **[[Veno-Venous ECMO Circuit|VV-ECMO]]** circuits.
- **Full Magnetic Levitation (MagLev) Design:**
  - Electromagnetic coils in the motor drive **suspend and spin the rotor completely free of mechanical bearings, shafts, and seals**.
  - Eliminates friction, localized heat generation, mechanical wear, and seal-zone blood stasis—substantially lowering **[[Hemolysis on CPB|hemolysis]]**, platelet activation, and pump-head thrombosis compared with shaft-bearing centrifugal pumps.
- **Versatile Clinical Configurations:**
  - **Temporary LVAD:** Left atrial (LA) or LV apical inflow cannula $\rightarrow$ ascending aortic outflow cannula.
  - **Temporary RVAD:** Right atrial (RA) or femoral venous inflow $\rightarrow$ main pulmonary artery (PA) outflow (or paired with a dual-lumen percutaneous ProtekDuo cannula for post-[[Durable LVAD|LVAD]] or post-cardiotomy RV failure).
  - **Temporary BiVAD:** Dual independent CentriMag pump heads and consoles providing full biventricular bridge-to-recovery, bridge-to-decision, bridge-to-[[Durable LVAD]], or bridge-to-transplant.
  - **ECMO Drive Platform:** Easily paired in series with a **[[Polymethylpentene Oxygenator]] (PMP)**; a miniaturized **PediMag** version ($14\text{ mL}$ prime, $1/4''$ ports, up to $1.7\text{ L/min}$) supports neonates and infants.
- **Hardware Components:** Single-use polycarbonate pump head ($31\text{ mL}$ prime, $3/8''$ inlet/outlet ports), reusable magnetic motor drive, primary console with internal battery ($\approx 60\text{--}120\text{ min}$ runtime), **mandatory bedside backup console and spare motor**, and an external clamp-on ultrasonic flow probe.

## Clinical Targets & Formulas
- **Adult CentriMag Operating Specifications:**
  - **Flow Range:** **$0\text{--}9.9\text{ L/min}$** (typical adult VAD/ECMO support **$3.5\text{--}6.0\text{ L/min}$**).
  - **Rotational Speed:** **$0\text{--}5500\text{ RPM}$** (typical clinical range **$2500\text{--}4500\text{ RPM}$**; sustained $> 4500\text{--}5000\text{ RPM}$ against high resistance increases shear stress).
  - **Priming Volume:** **$31\text{ mL}$** (adult CentriMag) / **$14\text{ mL}$** (PediMag).
  - **Maximum Pressure Capability:** Up to **$\approx 600\text{ mmHg}$** (keep routine circuit outflow pressure **$< 300\text{--}350\text{ mmHg}$**).
- **Centrifugal Pump Affinity Relationships:**
  $$Q \propto \text{RPM}, \qquad \Delta P \propto \text{RPM}^2$$
  - Directly **preload-dependent** and **afterload-sensitive**: increased [[Systemic Vascular Resistance|SVR]] (LVAD) or [[Pulmonary Vascular Resistance|PVR]] (RVAD) decreases flow at fixed RPM, while hypovolemia or tamponade decreases flow and causes inlet suction.
- **Minimum Flow & BiVAD Balancing Targets:**
  - **Minimum Safe Continuous Flow:** Maintain **$\ge 1.5\text{--}2.0\text{ L/min}$** (briefly $1.0\text{--}1.5\text{ L/min}$ only during fully anticoagulated echo-guided weaning trials) to prevent stasis and cannula/rotor thrombosis.
  - **BiVAD Flow Differential:** Typically target **LVAD flow $\approx 0.3\text{--}0.5\text{ L/min}$ greater than RVAD flow** (accounting for bronchial venous return), guided by CVP ($8\text{--}12\text{ mmHg}$), LAP/PCWP ($8\text{--}14\text{ mmHg}$), and midline interventricular septum on echocardiography.
- **Anticoagulation Targets:**
  - [[Unfractionated Heparin]] (or [[Bivalirudin]] for [[Heparin-Induced Thrombocytopenia|HIT]]) targeting **aPTT $50\text{--}70\text{ s}$** or **anti-Xa $0.2\text{--}0.4\text{ IU/mL}$** (typically initiated $12\text{--}24\text{ h}$ post-implantation once surgical mediastinal bleeding subsides to $< 50\text{--}100\text{ mL/hr}$).

## Pearls & Pitfalls
- **No Hand Crank — Bedside Backup Console & Motor Are Mandatory:** Because the impeller is magnetically levitated, the CentriMag **cannot be hand-cranked** during electrical or console failure—a fully charged **backup console and spare motor drive** must remain immediately at the bedside at all times (see [[Electrical Power Failure and Hand Cranking]] and [[Pump Head or Raceway Failure]]).
- **Non-Occlusive = Immediate Backflow on Pump Stop:** Like all [[Centrifugal Pump|centrifugal pumps]], an unexpected pump stop or zero-RPM event allows **instantaneous retrograde blood flow** (aorta $\rightarrow$ LA/LV in LVAD; PA $\rightarrow$ RA in RVAD), causing acute cardiovascular collapse—**immediately clamp the outflow tubing** whenever the pump stops unexpectedly.
- **Inflow Suction & Tubing Chatter:** Sudden flow drops accompanied by rhythmic inflow tubing oscillation ("chatter") signify **inflow obstruction** (hypovolemia, cardiac tamponade, cannula malposition, or RV failure limiting LVAD preload)—**immediately reduce RPM** to break suction, then evaluate volume status, echocardiography, and cannula position.
- **Ultrasonic Flow Probe Coupling Artifacts:** Dried ultrasound gel or a misaligned clamp-on probe displays `"---"` or falsely low flow while actual perfusion is intact; always verify arterial waveform, [[Mean Arterial Pressure|MAP]], and tubing vibration before blindly escalating RPM.
- **Zero-Flow Thrombosis Risk:** If the pump remains stopped for more than a few minutes without full systemic anticoagulation, **do not blindly restart**—inspect the pump head and cannulae for clot and prepare for sterile head/circuit exchange to prevent catastrophic systemic or pulmonary thromboembolism.
