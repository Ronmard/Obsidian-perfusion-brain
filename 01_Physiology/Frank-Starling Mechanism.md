---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemodynamics
  - preload
  - contractility
status: verified
sources:
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Frank-Starling Mechanism

## Overview
- **Frank-Starling Law of the Heart:** Intrinsic heterometric autoregulation whereby an increase in **ventricular preload** (end-diastolic volume, $EDV$, and myocardial fiber stretch) increases **stroke volume ($SV$)** and mechanical force of contraction up to an optimal physiological limit.
- **Cellular Mechanism:**
  - Stretching cardiac myocytes toward optimal sarcomere length optimizes **actin-myosin cross-bridge overlap**.
  - **Length-dependent calcium sensitivity:** Sarcomere stretch decreases interfilament lattice spacing and increases troponin C affinity for $\text{Ca}^{2+}$ (see [[Calcium Homeostasis]]), producing greater force at the same intracellular $[\text{Ca}^{2+}]$.
- **Curve Modulators (Shifts vs. Movement Along the Curve):**
  - **Movement along the curve:** Changes in **preload** ($EDV$, venous return, blood volume, CPB venous clamping during [[Weaning and Separation from CPB]]).
  - **Upward/leftward shift (greater $SV$ for a given $EDV$):** Increased **inotropy/contractility** ([[Epinephrine]], [[Dobutamine]], [[Milrinone]], [[Dopamine]], [[Calcium Homeostasis]] optimization) or decreased **afterload** (lower [[Systemic Vascular Resistance]]).
  - **Downward/rightward shift (lower $SV$ for a given $EDV$):** Myocardial stunning/ischemia, cardioplegia-induced depression, acidosis, beta-blockers, volatile anesthetics ([[Isoflurane]], [[Sevoflurane]]), or acute increase in afterload (high [[Systemic Vascular Resistance]] or [[Pulmonary Vascular Resistance]]).
- **Perfusion & MCS Relevance:**
  - Guides volume loading vs. inotropic support during [[Weaning and Separation from CPB]].
  - Explains why over-distending a stunned post-CPB ventricle or an unloaded LV on [[Veno-Arterial ECMO Circuit]] pushes the myocardium onto the flat/descending limb, worsening wall tension and subendocardial ischemia (see [[LV Unloading on VA-ECMO]] and [[Left Ventricular Vent]]).

## Clinical Targets & Formulas
- **Stroke Volume & Preload Relationship:**
  $$SV = EDV - ESV \qquad EF = \frac{SV}{EDV} \times 100\%$$
  $$CO = HR \times SV$$
  - See [[Cardiac Output and Cardiac Index]].
- **Laplace's Law (Myocardial Wall Stress / Tension):**
  $$\sigma = \frac{P \cdot r}{2h}$$
  - Where $P$ is transmural ventricular pressure, $r$ is chamber radius, and $h$ is wall thickness. Over-distension ($r \uparrow$, $P \uparrow$) markedly increases wall stress and myocardial oxygen demand ($MVO_2$) while compressing subendocardial vessels (lowering [[Coronary Perfusion Pressure]]).
- **Sarcomere Length Thresholds:**
  - **Normal resting sarcomere length:** $\sim 1.8\text{--}2.0\text{ }\mu\text{m}$.
  - **Optimal sarcomere length ($L_{\max}$):** **$2.2\text{ }\mu\text{m}$** (maximum active force generation).
  - **Overstretch limit:** $> 2.2\text{--}2.3\text{ }\mu\text{m}$ yields no further gain in stroke volume (flat plateau; in dilated/failing hearts, functional descent due to functional mitral/tricuspid regurgitation and subendocardial ischemia).
- **Clinical Preload Targets during [[Weaning and Separation from CPB]]:**
  - **Normal adult $LVEDP$ / $PCWP$:** $8\text{--}12\text{ mmHg}$ (often targeted **$10\text{--}15\text{ mmHg}$** post-CPB in stiff/hypertrophied ventricles; avoid $> 18\text{--}20\text{ mmHg}$).
  - **Normal adult $CVP$ (RV preload surrogate):** $4\text{--}8\text{ mmHg}$ (typically **$6\text{--}12\text{ mmHg}$** during separation; avoid $> 15\text{ mmHg}$ to prevent RV over-distension and hepatic/renal congestion).
  - **Fluid Responsiveness:** Stroke volume increase **$\ge 10\text{--}15\%$** after a controlled preload challenge confirms the patient is on the **ascending (preload-responsive) limb** of the Frank-Starling curve.

## Pearls & Pitfalls
- **Pressure $\neq$ Volume (Ventricular Compliance):** $CVP$ and $PCWP$ are **pressure** surrogates for **volume** ($EDV$). In stiff, non-compliant hearts (LV hypertrophy, diastolic dysfunction, post-CPB myocardial edema, pericardial tamponade), high filling pressures ($PCWP$ $18\text{ mmHg}$) may correspond to a **low $EDV$**; confirm true chamber filling with **TEE** during [[Weaning and Separation from CPB]].
- **Avoid the flat limb during CPB weaning:** Aggressively transfusing volume from the [[Hard-Shell Venous Reservoir]] into a failing ventricle on the flat portion of the curve does **not** raise $CO$; instead, it increases $LVEDP$/$CVP$, triggers pulmonary edema, dilates the mitral/tricuspid annulus, and reduces [[Coronary Perfusion Pressure]]. Switch to inotropes ([[Epinephrine]], [[Milrinone]], [[Dobutamine]]) or mechanical support ([[Intra-Aortic Balloon Pump]], [[Impella]]).
- **Neonatal / Pediatric myocardium has a flat Frank-Starling curve:** Immature neonatal myocardium has fewer myofibrils, lower compliance, and operates near the peak of its Frank-Starling curve at baseline—**[[Cardiac Output and Cardiac Index]] in neonates is predominantly heart-rate dependent**, with limited stroke-volume reserve (see [[Pediatric and Neonatal CPB]]).
- **RV vs. LV preload sensitivity:** The thin-walled RV is highly **afterload-sensitive** ([[Pulmonary Vascular Resistance]]) and easily over-distended; excessive volume loading shifts the interventricular septum leftward (ventricular interdependence), impairing LV preload and dropping $CO$.
- **Autoregulatory matching of RV and LV output:** In normal physiology, the Frank-Starling mechanism automatically balances right and left ventricular outputs beat-to-beat so neither the pulmonary nor systemic circulation becomes congested.
