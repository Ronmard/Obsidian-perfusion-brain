---
domain: hardware
tags:
  - perfusion
  - abcp
  - impella
  - mcs
  - lv-unloading
  - micro-axial-pump
  - hardware
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Burkhoff et al., Hemodynamics of Mechanical Circulatory Support (J Am Coll Cardiol, 2015)"
  - "Møller et al., Microaxial Flow Pump or Standard Care in Infarct-Related Cardiogenic Shock (DanGer Shock, N Engl J Med, 2024)"
  - "Abiomed Impella Ventricular Support Systems Instructions for Use & Clinical Reference Manual"
---

# Impella

## Overview
- **Catheter-mounted percutaneous micro-axial continuous-flow blood pump** (Abiomed) positioned retrogradely across the **aortic valve** (LV support) or antegradely across the pulmonic valve (RV support) to directly decompress the ventricle and deliver active forward blood flow.
- **Hemodynamic Mechanism (Direct LV Unloading):**
  - Continuously aspirates blood from the **left ventricular cavity** (inlet cage) and expels it into the **ascending aorta** (outlet port), decoupling LV preload from systemic perfusion.
  - Simultaneously **reduces LVEDV, LVEDP, LV wall tension, and myocardial $\text{O}_2$ consumption ($\text{MVO}_2$)** while increasing **[[Cardiac Output and Cardiac Index|cardiac output]]**, **[[Mean Arterial Pressure|MAP]]**, and **[[Coronary Perfusion Pressure]]** ($\text{CPP} = \text{AoDP} - \text{LVEDP}$).
  - Shifts the LV pressure–volume (PV) loop **leftward and downward** (triangularization with loss of isovolumetric phases at high support levels).
- **Device Family & Flow Capacities:**
  - **Impella 2.5:** $12\text{ Fr}$ motor (percutaneous femoral); up to **$2.5\text{ L/min}$** (high-risk PCI).
  - **Impella CP (SmartAssist):** $14\text{ Fr}$ motor (percutaneous femoral/axillary); up to **$4.3\text{ L/min}$** peak ($\approx 3.5\text{--}3.7\text{ L/min}$ typical) — standard workhorse for cardiogenic shock and **[[LV Unloading on VA-ECMO]]** ("ECPELLA").
  - **Impella 5.5 (SmartAssist):** $21\text{ Fr}$ motor (surgical axillary artery graft or direct ascending aorta, pigtail-free); up to **$5.5\text{--}6.2\text{ L/min}$** (extended bridge-to-recovery/decision/transplant up to $14+$ days with ambulation).
  - **Impella RP / RP Flex:** $22\text{ Fr}$ motor (femoral or internal jugular venous); drains IVC/RA and ejects into the **main pulmonary artery** (up to **$4.0\text{--}4.4\text{ L/min}$**) for isolated acute RV failure.
- **Core Hardware & Purge System:** High-speed axial impeller (**$25{,}000\text{--}51{,}000\text{ RPM}$**), optical/differential pressure placement sensors (SmartAssist), **Automated Impella Controller (AIC)** console, and a pressurized **counter-current purge system** that continuously flushes the motor housing to prevent blood ingress and rotor thrombosis.
- **Contraindications:** **Mechanical aortic valve** (absolute), moderate-to-severe **aortic regurgitation** (creates futile regurgitant loop), **LV mural thrombus** (embolic risk), critical aortic stenosis ($\text{AVA} < 0.6\text{ cm}^2$), and severe aortic dissection or prohibitive iliofemoral atherosclerosis (for femoral access).

## Clinical Targets & Formulas
- **Performance Levels (P-Levels):**
  - **P0 (Off) to P9 (Max):** Never leave at **P0–P1** while positioned across the aortic valve (causes retrograde aortic-to-LV leak through the cannula); minimum ongoing support is **P2**.
- **Purge System Operating Targets:**
  - **Purge Flow:** **$2\text{--}30\text{ mL/hr}$**
  - **Purge Pressure:** **$300\text{--}1100\text{ mmHg}$** ($< 300\text{ mmHg}$ indicates leak/disconnection; $> 1100\text{ mmHg}$ indicates kinked line or biomaterial/thrombus buildup in the motor seal).
  - **Purge Solution:** Standard **$\text{D}_5\text{W}$ with [[Unfractionated Heparin]] ($25\text{ U/mL}$)**; use **[[Sodium Bicarbonate]] ($25\text{ mEq/L}$ in $\text{D}_5\text{W}$)** in patients with **[[Heparin-Induced Thrombocytopenia|HIT]]** or severe bleeding.
  - **Purge Heparin Delivery Formula:**
    $$\text{Purge Heparin Rate (U/hr)} = \text{Purge Flow (mL/hr)} \times \text{Heparin Concentration (U/mL)}$$
- **Echocardiographic Positioning Targets (TTE / TEE):**
  - **Impella CP:** Inlet cage **$3.5\text{ cm}$** below the aortic valve annulus in the mid-LV cavity (clear of the anterior mitral leaflet, chordae, and septum).
  - **Impella 5.5:** Inlet area **$5.0\text{ cm}$** below the aortic valve annulus.
- **Anticoagulation & Hemolysis Surveillance:**
  - **Systemic Anticoagulation:** [[Unfractionated Heparin]] (accounting for purge heparin delivery) targeting **[[Activated Clotting Time|ACT]] $\ge 250\text{ s}$ during insertion** (prior to removing the peel-away sheath dilator), then **anti-Xa $0.2\text{--}0.4\text{ IU/mL}$**, **aPTT $55\text{--}75\text{ s}$**, or **ACT $160\text{--}180\text{ s}$** during maintenance support (ACT $< 150\text{ s}$ prior to sheath removal).
  - **Hemolysis Markers:** Monitor **plasma-free hemoglobin (pfHb $< 20\text{--}40\text{ mg/dL}$)**, LDH, haptoglobin, and urine color (hemoglobinuria signals malposition or suction).

## Pearls & Pitfalls
- **Suction Alarms & Hemolysis = Check Position & Preload First:** Because Impella is **preload-dependent** and spins at $> 30{,}000\text{ RPM}$, hypovolemia, RV failure, cardiac tamponade, or catheter malposition (inlet wedged against the LV wall or mitral subvalvular apparatus) triggers **suction alarms** and severe shear-induced **[[Hemolysis on CPB|hemolysis]]**—immediately decrease the P-level by 1–2 notches, obtain a bedside **echocardiogram**, and evaluate volume/RV status.
- **Never Use Normal Saline in the Purge System:** $\text{D}_5\text{W}$ provides the required viscosity to maintain purge seal pressure ($300\text{--}1100\text{ mmHg}$); normal saline corrodes motor components and compromises the hydro-dynamic barrier.
- **AIC Waveform Troubleshooting:**
  - **Ventricularized aortic placement signal** (diastolic pressure drops to LV levels) $\rightarrow$ catheter migrated **too deep into the LV**.
  - **Flat/dampened motor current** with loss of pulsatility $\rightarrow$ catheter pulled back **into the aorta** (or complete LV unloading with closed aortic valve—always confirm by echo before advancing/retracting).
- **ECPELLA (VA-ECMO + Impella) Balance:** When paired with a [[Veno-Arterial ECMO Circuit]] for **[[LV Unloading on VA-ECMO]]**, high VA-ECMO drainage can over-empty the LV and provoke Impella suction—typically start Impella at **P2–P4** to vent the LV, then step up P-level as VA-ECMO flow is weaned.
- **DanGer Shock Trial Context:** Demonstrated a 180-day all-cause mortality reduction with routine micro-axial flow pump (Impella CP) use in carefully selected STEMI-related cardiogenic shock patients (excluding comatose post-arrest patients), balanced against higher rates of bleeding, limb ischemia, and renal replacement therapy.
