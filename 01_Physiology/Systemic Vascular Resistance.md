---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemodynamics
  - afterload
  - vasoplegia
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
---

# Systemic Vascular Resistance

## Overview
- **Systemic Vascular Resistance ($SVR$):** Total hydraulic resistance offered by the systemic arterial circulation (predominantly the **arterioles**, which account for ~60–70% of total resistance) against blood flow leaving the left ventricle or arterial CPB cannula.
- **Primary Determinant of LV Afterload & [[Mean Arterial Pressure]]:** Governed by **Hagen-Poiseuille's Law** (see [[Poiseuille Law and Cannula Pressure Drop]]), where resistance is inversely proportional to the **fourth power of vessel radius ($r^4$)** and directly proportional to **blood viscosity ($\eta$)** and vessel length ($L$).
- **Dynamic Behavior on CPB:**
  - **Initial drop at [[Initiation of Cardiopulmonary Bypass]]:** Abrupt hemodilution from crystalloid prime acutely lowers blood viscosity ($\eta$) and dilutes circulating catecholamines, causing an immediate transient fall in $SVR$ and [[Mean Arterial Pressure]] (see [[Cardiopulmonary Bypass SIRS & Hemodilution]]).
  - **Progressive rise during hypothermic CPB:** Hypothermia increases blood viscosity ($\sim 2\%$ per $1^\circ\text{C}$ cooling) and triggers endogenous catecholamine release / non-pulsatile vasoconstriction.
  - **Pathologic collapse in [[Vasoplegic Syndrome]]:** Complement activation, nitric oxide ($\text{NO}$) overproduction, ATP-sensitive $\text{K}^+$ channel activation, and relative vasopressin deficiency produce profound low-$SVR$ distributive shock (see [[Refractory Vasoplegia Algorithm]]).
- **Pharmacologic Modulation:**
  - **Increase $SVR$:** [[Phenylephrine]], [[Norepinephrine]], [[Vasopressin]], [[Methylene Blue]], [[Hydroxocobalamin]].
  - **Decrease $SVR$:** [[Isoflurane]] / [[Sevoflurane]] (via [[Gas Blender and Vaporizer]]), [[Nicardipine]], [[Clevidipine]], [[Sodium Nitroprusside]], [[Nitroglycerin]], [[Milrinone]].

## Clinical Targets & Formulas
- **Standard $SVR$ Formula (Metric / Dynes):**
  $$SVR = \frac{MAP - CVP}{CO} \times 80 \quad (\text{dyn}\cdot\text{s}\cdot\text{cm}^{-5})$$
  - On full CPB with an empty right atrium, $CVP \approx 0\text{ mmHg}$ and $CO = \text{Pump Flow (L/min)}$.
- **Wood Units Conversion:**
  $$SVR \text{ (Wood units)} = \frac{MAP - CVP}{CO} \quad (\text{mmHg}\cdot\text{min/L})$$
  $$1\text{ Wood unit} = 80\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$$
- **Indexed Systemic Vascular Resistance ($SVRI$):**
  $$SVRI = \frac{MAP - CVP}{CI} \times 80 = SVR \times \text{BSA} \quad (\text{dyn}\cdot\text{s}\cdot\text{cm}^{-5}\cdot\text{m}^2)$$
- **Poiseuille Resistance Relationship:**
  $$R = \frac{8 \eta L}{\pi r^4}$$
  - Halving arteriolar radius increases resistance **16-fold** ($2^4$).
- **Clinical Reference Ranges:**
  - **Normal adult $SVR$:** $800\text{--}1200\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$ ($10\text{--}15\text{ Wood units}$).
  - **Normal adult $SVRI$:** $1970\text{--}2390\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}\cdot\text{m}^2$.
  - **[[Vasoplegic Syndrome]] diagnostic threshold:** $SVR < 800\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$ (or $SVRI < 1500\text{--}1600$) with $CI > 2.2\text{ L/min/m}^2$ and $MAP < 60\text{--}65\text{ mmHg}$ despite high-dose vasopressors.
  - **Elevated $SVR$ (hypertension / vasoconstriction on CPB):** $SVR > 1400\text{--}1600\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$ (risks aortic cannulation site bleeding, high line pressure, and impaired microcirculatory perfusion).

## Pearls & Pitfalls
- **Never confuse $SVR$ with arterial line pressure:** High circuit line pressure on the [[Line Pressure Transducer]] with a **normal or low patient $MAP$** points to mechanical cannula/circuit obstruction or [[Aortic Dissection on CPB]]—not high $SVR$ (see [[High Arterial Line Pressure Algorithm]]).
- **Flow first, pressure second:** Treating low $MAP$ on CPB with excessive [[Phenylephrine]] or [[Norepinephrine]] when pump flow is suboptimal elevates $SVR$ at the expense of renal and splanchnic microcirculatory perfusion—always verify adequate pump flow and [[DO2i]] before escalating vasopressors.
- **Hemodilution & [[Retrograde Autologous Priming]] (RAP):** Reducing crystalloid prime volume via [[Retrograde Autologous Priming]] preserves hematocrit and blood viscosity ($\eta$), blunting the classic post-initiation $SVR$ and $MAP$ drop.
- **Preoperative medication triggers for low $SVR$:** Preoperative **ACE inhibitors**, **ARBs**, **amiodarone**, and prolonged preoperative **LVAD/heart failure** therapy markedly increase the incidence of post-CPB [[Vasoplegic Syndrome]]; have [[Vasopressin]] and [[Methylene Blue]] readily available.
- **[[Centrifugal Pump]] afterload sensitivity:** Unlike a [[Roller Pump]] (fixed stroke volume regardless of afterload), a [[Centrifugal Pump]] is **afterload-sensitive**—an acute surge in $SVR$ directly reduces forward pump flow unless RPM is increased.
