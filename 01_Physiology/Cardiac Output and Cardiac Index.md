---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemodynamics
  - cardiac-output
  - flow-calculation
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
---

# Cardiac Output and Cardiac Index

## Overview
- **Cardiac Output ($CO$):** Total volume of blood ejected by each ventricle per minute ($\text{L/min}$), determined by the product of **heart rate ($HR$)** and **stroke volume ($SV$)**.
- **Stroke Volume Determinants:**
  - **Preload:** End-diastolic myocardial fiber stretch (governed by the [[Frank-Starling Mechanism]] and venous return).
  - **Afterload:** Ventricular wall tension required to overcome outflow impedance—principally [[Systemic Vascular Resistance]] (left ventricle) and [[Pulmonary Vascular Resistance]] (right ventricle).
  - **Contractility (Inotropy):** Intrinsic myocardial force generation independent of preload and afterload, modulated by sympathetic tone, intracellular [[Calcium Homeostasis]], and inotropes ([[Epinephrine]], [[Dobutamine]], [[Milrinone]]).
- **Cardiac Index ($CI$):** $CO$ normalized to **body surface area (BSA)** ($\text{L/min/m}^2$), allowing standardized comparison across patient sizes and serving as the primary basis for **calculated CPB pump flow** during [[Initiation of Cardiopulmonary Bypass]] and [[Goal-Directed Perfusion]].
- **Perfusion Equivalence:** On full CPB with an arrested heart, the arterial [[Roller Pump]] or [[Centrifugal Pump]] completely replaces native $CO$; pump flow is calculated as $\text{Target } CI \times \text{BSA}$ and adjusted continuously for temperature ([[Hypothermia Physiology]]), hemoglobin, [[DO2i]], and [[SvO2]].

## Clinical Targets & Formulas
- **Fundamental Equations:**
  $$CO = \frac{HR \times SV\ (\text{mL})}{1000} \quad (\text{L/min})$$
  $$CI = \frac{CO}{\text{BSA}} \quad (\text{L/min/m}^2)$$
  $$SV = EDV - ESV \quad (\text{mL}), \qquad EF = \frac{SV}{EDV} \times 100 \quad (\%)$$
- **Mosteller BSA Formula (Standard Clinical Calculation):**
  $$\text{BSA } (\text{m}^2) = \sqrt{\frac{\text{Height (cm)} \times \text{Weight (kg)}}{3600}}$$
- **Fick Principle (Gold-Standard $CO$ Derivation):**
  $$CO = \frac{VO_2}{(C_aO_2 - C_vO_2) \times 10} \quad (\text{L/min})$$
- **Ohm's Law Hemodynamic Relationship:**
  $$CO = \frac{MAP - CVP}{SVR} \times 80$$
- **Clinical Reference Ranges & CPB Flow Targets:**
  - **Normal adult resting $CO$:** $4.0\text{--}8.0\text{ L/min}$ (normal $SV = 60\text{--}100\text{ mL/beat}$, normal $LVEF = 55\text{--}70\%$).
  - **Normal adult $CI$:** $2.5\text{--}4.0\text{ L/min/m}^2$.
  - **Low Cardiac Output Syndrome (LCOS) / Cardiogenic Shock:** $CI < 2.0\text{--}2.2\text{ L/min/m}^2$ (typically with $PCWP > 15\text{--}18\text{ mmHg}$, [[SvO2]] $< 60\%$, rising lactate).
  - **Adult normothermic CPB target $CI$:** **$2.2\text{--}2.4\text{ L/min/m}^2$** (increased to $2.5\text{--}2.8\text{ L/min/m}^2$ if hemodiluted to maintain [[DO2i]] $> 280\text{ mL/min/m}^2$).
  - **Hypothermic CPB target $CI$:** $\sim 1.8\text{--}2.0\text{ L/min/m}^2$ at $28\text{--}30^\circ\text{C}$; $\sim 1.2\text{--}1.6\text{ L/min/m}^2$ at $20\text{--}24^\circ\text{C}$.
  - **Pediatric / Neonatal CPB flow targets:** Higher metabolic demand requires **$2.6\text{--}3.2\text{ L/min/m}^2$** (or weight-based $100\text{--}150\text{ mL/kg/min}$ in neonates; see [[Pediatric and Neonatal CPB]]).

## Pearls & Pitfalls
- **Actual vs. ideal body weight in morbid obesity:** Using actual weight to calculate BSA in patients with $\text{BMI} > 35\text{--}40\text{ kg/m}^2$ can overestimate required pump flow because adipose tissue has lower metabolic demand than lean mass; many centers cap BSA or use adjusted body weight while titrating flow to [[DO2i]], [[SvO2]], and [[Lactate Metabolism]].
- **Arterial flow probe vs. RPM display:** A [[Roller Pump]] with under-occluded tubing ([[Pump Occlusion Calibration]]) or an open shunt/purge line (e.g., [[Arterial Line Filter]] purge or hemoconcentrator shunt) delivers **less patient flow than displayed**; always verify true patient flow with an ultrasonic flow probe distal to all shunts—especially mandatory on a [[Centrifugal Pump]].
- **Thermodilution $CO$ pitfalls off CPB:** Tricuspid regurgitation, intracardiac shunts ([[Acyanotic Congenital Heart Defects]], [[Cyanotic Congenital Heart Defects]]), or rapid IV fluid boluses cause inaccurate pulmonary artery catheter thermodilution readings (TR typically underestimates true forward $CO$).
- **Heart-rate dependence in neonates and stiff ventricles:** Infants have relatively fixed, non-compliant ventricles with limited [[Frank-Starling Mechanism]] reserve, making $CO$ heavily **heart-rate dependent**; similarly, post-CPB hypertrophic or ischemic ventricles rely on atrial kick ($20\text{--}30\%$ of $CO$) and optimal pacing rate ($80\text{--}90\text{ bpm}$) during [[Weaning and Separation from CPB]].
- **Native $CO$ vs. [[VA-ECMO Management and Weaning]] flow:** Total systemic perfusion on VA-ECMO is the sum of native LV ejection plus ECMO pump flow; low native $CO$ with rising LV afterload risks LV distension and pulmonary edema (see [[LV Unloading on VA-ECMO]]).
