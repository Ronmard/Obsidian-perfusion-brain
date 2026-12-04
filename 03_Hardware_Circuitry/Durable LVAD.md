---
domain: hardware
tags:
  - perfusion
  - abcp
  - lvad
  - durable-lvad
  - mcs
  - heartmate-3
  - hardware
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mehra et al., Five-Year Outcomes in Patients With Fully Magnetically Levitated vs Axial-Flow Left Ventricular Assist Devices in the MOMENTUM 3 Randomized Trial (JAMA, 2022)"
  - "ISHLT Guidelines for Mechanical Circulatory Support (J Heart Lung Transplant, 2023)"
  - "Abbott HeartMate 3 Left Ventricular Assist System Instructions for Use"
---

# Durable LVAD

## Overview
- **Implantable, continuous-flow mechanical circulatory support (MCS) device** designed for long-term left ventricular unloading in end-stage heart failure (NYHA Class IV / INTERMACS profiles 1–4) as **Bridge to Transplant (BTT)**, **Destination Therapy (DT)**, **Bridge to Candidacy (BTC)**, or rarely **Bridge to Recovery (BTR)**.
- **Device Architecture & Generations:**
  - **1st Generation (Pulsatile Volume-Displacement, e.g., HeartMate XVE):** Large pre-peritoneal pump with mechanical valves; obsolete due to bearing/diaphragm failure and infection.
  - **2nd Generation (Continuous-Flow Axial, e.g., HeartMate II):** Mechanical ruby ball-and-cup bearings driving an axial impeller; higher shear stress, pump thrombosis, and acquired von Willebrand syndrome.
  - **3rd Generation (Continuous-Flow Centrifugal, e.g., HeartMate 3 [HM3]):** Current clinical standard; **fully magnetically levitated (Full MagLev)** intrapericardial [[Centrifugal Pump]] with wide blood-flow passages and no mechanical bearings or hydrodynamic contact surfaces—virtually eliminating pump thrombosis (MOMENTUM 3 trial).
- **Anatomical & Circuit Configuration:**
  - **Inflow Cannula:** Inserted into the left ventricular apex (oriented toward the mitral valve, avoiding the interventricular septum and free wall).
  - **Pump Housing:** Sits within the pericardial space (HM3) and connects via a Dacron **outflow graft** anastomosed end-to-side to the ascending aorta (or descending aorta in select reoperations).
  - **Driveline & External System:** Percutaneous tunneled driveline exits the abdominal wall to a wearable **system controller** powered by dual rechargeable lithium-ion batteries (or AC power module).
- **Artificial Pulse (HeartMate 3):** Programmed asynchronous rotor speed modulation every **$2\text{ seconds}$** (active when set speed $> 4000\text{ RPM}$: drops **$2000\text{ RPM}$ below baseline** for $0.15\text{ s}$, then increases by $4000\text{ RPM}$ to **$2000\text{ RPM}$ above baseline** for $0.20\text{ s}$, before returning to baseline) to wash out the impeller housing and reduce stasis/thrombosis—does **not** necessarily produce a palpable radial pulse.

## Clinical Targets & Formulas
- **HeartMate 3 Operating Parameters:**
  - **Pump Speed:** Typical clinical range **$4800\text{--}6200\text{ RPM}$** (operating limits $3000\text{--}9000\text{ RPM}$).
  - **Estimated Flow:** **$3.5\text{--}6.0\text{ L/min}$** (calculated from rotor speed and power draw—not directly measured by an ultrasonic probe; requires accurate hematocrit entry).
  - **Power Consumption:** Typically **$3.5\text{--}6.5\text{ W}$** (sustained spike $> 8\text{--}10\text{ W}$ or gradual upward drift suggests pump thrombosis or high afterload).
  - **Pulsatility Index (PI):**
    $$\text{PI} = \frac{Q_{\max} - Q_{\min}}{Q_{\text{avg}}} \times 10$$
    - Typical target **$2.0\text{--}6.0$**; reflects native LV contractility and preload (low PI = hypovolemia, RV failure, tamponade, or excessive RPM; high PI = native recovery, hypervolemia, or aortic insufficiency).
- **Hemodynamic & Perfusion Targets:**
  - **[[Mean Arterial Pressure|MAP]]:** **$70\text{--}80\text{ mmHg}$** (strictly keep **$< 90\text{ mmHg}$**; continuous-flow centrifugal pumps are highly afterload-sensitive, and hypertension reduces LVAD flow and increases hemorrhagic stroke risk).
  - **Blood Pressure Measurement:** Often non-pulsatile (pulse pressure $< 15\text{ mmHg}$); use **Doppler opening pressure** (approximates MAP) or an arterial line intraoperatively/in ICU.
  - **RV Preload & Interventricular Septum:** Target **CVP $8\text{--}12\text{ mmHg}$** and midline interventricular septum on TEE during [[Weaning and Separation from CPB]] (avoid over-unloading the LV, which shifts the septum leftward and precipitates RV failure).
- **Anticoagulation Targets (HeartMate 3):**
  - **Warfarin:** Target **INR $2.0\text{--}3.0$** (bridged post-op with [[Unfractionated Heparin]] or [[Bivalirudin]] once surgical bleeding resolves).
  - **Antiplatelet:** **Aspirin** historically $81\text{--}325\text{ mg/day}$ (ARIES-HM3 trial demonstrated aspirin avoidance reduces nonsurgical bleeding without increasing thromboembolism in HM3 patients).

## Pearls & Pitfalls
- **CPB Weaning & RV Protection Are Critical:** During implantation on CPB, de-air the LV thoroughly under TEE guidance before starting the LVAD at low speed ($\approx 3000\text{--}4000\text{ RPM}$); aggressively support the RV with **[[Inhaled Nitric Oxide]]** or **[[Epoprostenol]]**, **[[Milrinone]]**, **[[Epinephrine]]**, and optimized ventilation to prevent acute RV failure requiring a temporary RVAD (e.g., [[CentriMag]]).
- **Suction Events:** Excessive RPM, hypovolemia, tamponade, or RV failure collapses the LV cavity around the inflow cannula—causing **low-flow alarms, low PI, ventricular arrhythmias, and leftward septal shift**; immediately **reduce RPM** and treat the underlying cause (volume, RV support, or tamponade drainage).
- **Aortic Insufficiency (AI) on LVAD:** Even moderate AI creates a **closed recirculation loop** (outflow graft $\rightarrow$ ascending aorta $\rightarrow$ regurgitant aortic valve $\rightarrow$ LV $\rightarrow$ LVAD inflow), causing high displayed pump flow with poor systemic perfusion; moderate-or-greater AI is typically repaired (e.g., Park stitch or bioprosthetic AVR) at the time of LVAD implant.
- **Acquired von Willebrand Syndrome & GI Bleeding:** High shear stress across the impeller cleaves high-molecular-weight von Willebrand factor (vWF) multimers, predisposing patients to **arteriovenous malformation (AVM) gastrointestinal bleeding** and mucosal hemorrhage.
- **CPB Conduct in Patients With an Existing Durable LVAD:** When returning a durable LVAD patient to CPB, **turn the LVAD down to minimum speed or off and clamp the outflow graft** once full CPB flow is established to prevent air entrainment through the inflow cannula or systemic steal; never leave a stopped LVAD unclamped during native ejection (causes severe retrograde aortic regurgitation through the graft).
