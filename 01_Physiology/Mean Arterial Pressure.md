---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemodynamics
  - blood-pressure
  - perfusion-pressure
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "EACTS/EACTA/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery (2019)"
---

# Mean Arterial Pressure

## Overview
- **Mean Arterial Pressure ($MAP$):** Time-weighted average arterial blood pressure across a single cardiac cycle; represents the primary upstream driving pressure for systemic organ perfusion (see [[Autoregulation of Organ Blood Flow]] and [[Cerebral Autoregulation]]).
- **Hemodynamic Determinants:** Governed by the hydraulic analog of Ohm's Law—the product of [[Cardiac Output and Cardiac Index]] (or CPB pump flow) and [[Systemic Vascular Resistance]] ($SVR$), plus downstream central venous pressure ($CVP$).
- **Physiological Weighting:** Because diastole occupies roughly two-thirds of the cardiac cycle at normal resting heart rates, $MAP$ lies closer to diastolic blood pressure ($DBP$) than systolic blood pressure ($SBP$).
- **CPB Context:**
  - During non-pulsatile CPB, pulse pressure ($SBP - DBP$) narrows to near zero, making $MAP$ directly equal to the continuous arterial line pressure.
  - Abrupt hypotension at [[Initiation of Cardiopulmonary Bypass]] is typically driven by acute hemodilution lowering blood viscosity and $SVR$ (see [[Cardiopulmonary Bypass SIRS & Hemodilution]]).
  - Persistent low $MAP$ despite adequate pump flow ($CI \ge 2.2\text{--}2.4\text{ L/min/m}^2$) indicates [[Vasoplegic Syndrome]] (see [[Refractory Vasoplegia Algorithm]]).

## Clinical Targets & Formulas
- **Standard Clinical Approximation (Normal HR):**
  $$MAP \approx DBP + \frac{1}{3}(SBP - DBP) = \frac{SBP + 2(DBP)}{3}$$
- **Exact Waveform Integral (Arterial Transducer Calculation):**
  $$MAP = \frac{1}{T} \int_0^T P(t)\,dt$$
- **Ohm's Law Hemodynamic Relationship:**
  $$MAP = \left(\frac{CO \times SVR}{80}\right) + CVP$$
  - Where $CO$ is in $\text{L/min}$, $SVR$ is in $\text{dyn}\cdot\text{s}\cdot\text{cm}^{-5}$, and $MAP$, $CVP$ are in $\text{mmHg}$.
- **Organ Perfusion Pressure Gradients:**
  - **Cerebral Perfusion Pressure:** $CPP_{\text{cerebral}} = MAP - ICP$ (or $MAP - CVP$, whichever is higher).
  - **Renal Perfusion Pressure:** $RPP = MAP - CVP$ (or $MAP - \text{IAP}$).
- **Clinical Targets:**
  - **Normal Adult Resting $MAP$:** $70\text{--}100\text{ mmHg}$.
  - **Standard Adult CPB Target $MAP$:** $50\text{--}80\text{ mmHg}$ (EACTS/EACTA/EBCP guidelines recommend targeting **$50\text{--}80\text{ mmHg}$**; routinely maintained **$60\text{--}70\text{ mmHg}$**).
  - **High-Risk CPB Patients (chronic hypertension, carotid stenosis, prior stroke, CKD, elderly):** Target **$65\text{--}80\text{ mmHg}$** to stay above a right-shifted [[Cerebral Autoregulation]] lower limit and reduce [[Acute Kidney Injury on CPB]].
  - **Pediatric / Neonatal CPB Target $MAP$:** Typically **$30\text{--}50\text{ mmHg}$** depending on age/weight (neonates often $30\text{--}40\text{ mmHg}$).
  - **Hypertension Threshold on CPB:** Sustained $MAP > 85\text{--}90\text{ mmHg}$ increases risk of aortic cannulation bleeding, aortic dissection, and cerebral hyperperfusion; treat with [[Isoflurane]]/[[Sevoflurane]], [[Nicardipine]], [[Clevidipine]], or [[Sodium Nitroprusside]].

## Pearls & Pitfalls
- **Radial-to-femoral arterial pressure gradient:** After hypothermic CPB and rewarming, peripheral vasoconstriction or radial artery vasospasm can cause radial $MAP$ to **underestimate central aortic $MAP$ by $10\text{--}30\text{ mmHg}$**; verify against a femoral arterial line or direct aortic root pressure before escalating vasopressors ([[Phenylephrine]], [[Norepinephrine]], [[Vasopressin]]).
- **Tachycardia invalidates the $\frac{1}{3}$ rule:** At high heart rates, diastole shortens disproportionately relative to systole, so $MAP$ shifts closer to the arithmetic mean of $SBP$ and $DBP$; always rely on the transducer's electronic waveform integration.
- **$MAP$ alone does not guarantee oxygen delivery:** A "normal" $MAP$ achieved via high-dose vasopressors at low pump flow masks tissue hypoperfusion—always pair $MAP$ targets with [[Goal-Directed Perfusion]] ([[DO2i]] $> 280\text{ mL/min/m}^2$), [[SvO2]], [[Cerebral Oximetry]], and [[Lactate Metabolism]].
- **Transducer leveling error:** Every **$10\text{ cm}$** ($3.9\text{ in}$) of vertical transducer misleveling introduces a **$7.4\text{ mmHg}$** error in $MAP$ ($1\text{ mmHg} = 1.36\text{ cmH}_2\text{O}$); re-zero at the phlebostatic axis after table height adjustments.
- **High $MAP$ during aortic cannulation or decannulation:** Briefly lower $SBP < 100\text{ mmHg}$ (or $MAP$ $55\text{--}65\text{ mmHg}$) during aortic cannulation, cross-clamping, and decannulation to minimize the risk of [[Aortic Dissection on CPB]].
