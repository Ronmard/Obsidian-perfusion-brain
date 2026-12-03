---
domain: physiology
tags:
  - perfusion
  - abcp
  - hypothermia
  - thermoregulation
  - organ-protection
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Engelman R, et al. STS/SCA/AmSECT Clinical Practice Guidelines: Temperature Management During Cardiopulmonary Bypass. Ann Thorac Surg. 2015;100(2):748-757."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Hypothermia Physiology

## Overview
- **Hypothermia Physiology** describes the multi-organ metabolic, hemodynamic, rheologic, hematologic, and acid-base adaptations triggered by intentional systemic cooling via the [[Heater-Cooler Unit]] and [[Hollow-Fiber Membrane Oxygenator]] heat exchanger during cardiopulmonary bypass.
- **Primary clinical purpose:** Reduces whole-body and cerebral metabolic oxygen consumption ([[VO2i]], $CMRO_2$) according to the [[Q10 Temperature Coefficient]], widening the ischemic safety margin during reduced flow, [[Deep Hypothermic Circulatory Arrest]] (DHCA), and complex aortic or congenital reconstructions.
- **Cardiovascular & rheologic effects:**
  - Blood viscosity increases by $\sim 2\%$ per $1^\circ\text{C}$ decrease, elevating [[Systemic Vascular Resistance]] (SVR) and afterload; on CPB, this is partially offset by intentional hemodilution ([[Cardiopulmonary Bypass SIRS & Hemodilution]]).
  - Progressive sinus bradycardia, PR/QRS/QT prolongation, Osborn (J) waves ($< 32^\circ\text{C}$), and spontaneous ventricular fibrillation ($< 28\text{--}30^\circ\text{C}$).
- **Respiratory, acid-base & oxygen transport:**
  - Shifts the [[Oxyhemoglobin Dissociation Curve]] leftward ($P_{50}$ falls), increasing $Hb\text{--}O_2$ affinity; compensated by increased physical solubility of $O_2$ and $CO_2$ in plasma and decreased [[VO2i]].
  - Increased $CO_2$ solubility lowers $P_aCO_2$ and raises blood pH at the patient's true temperature, forming the basis for [[Alpha-Stat vs pH-Stat Blood Gas Management]].
- **Hematologic & hemostatic effects:**
  - Reversible [[Platelet Physiology and Dysfunction]] (impaired thromboxane $A_2$ synthesis, reduced glycoprotein Ib/IIb-IIIa adhesion, splenic/hepatic sequestration) and slowed enzymatic [[Coagulation Cascade]] activity below $34^\circ\text{C}$.
- **Renal, endocrine & pharmacokinetic effects:**
  - Cold diuresis (impaired tubular reabsorption and blunted ADH response), suppressed pancreatic [[Insulin]] release with peripheral insulin resistance (hyperglycemia), intracellular $K^+$ shift during cooling ([[Potassium Homeostasis]]), and reduced hepatic/renal clearance of [[Unfractionated Heparin]], volatile anesthetics, and neuromuscular blockers.

## Clinical Targets & Formulas
- **Traditional CPB Classification:**
  - **Mild:** $32\text{--}35^\circ\text{C}$
  - **Moderate:** $28\text{--}32^\circ\text{C}$
  - **Deep:** $18\text{--}28^\circ\text{C}$ (classic DHCA target: $18\text{--}20^\circ\text{C}$)
  - **Profound:** $< 18^\circ\text{C}$
  - *Aortic Consensus DHCA Scale (Yan et al., 2013):* Mild $28.1\text{--}34^\circ\text{C}$, Moderate $20.1\text{--}28^\circ\text{C}$, Deep $14.1\text{--}20^\circ\text{C}$, Profound $\le 14^\circ\text{C}$ (see [[Deep Hypothermic Circulatory Arrest]]).
- **Metabolic & Rheologic Scaling ($Q_{10}$ Relationship):**
  $$Q_{10} = \left(\frac{R_2}{R_1}\right)^{\frac{10}{T_2 - T_1}} \quad \Longleftrightarrow \quad R_2 = R_1 \cdot Q_{10}^{\frac{T_2 - T_1}{10}}$$
  - **Whole-body $Q_{10}$:** $\sim 2.0\text{--}2.3$ ([[VO2i]] decreases by $\sim 7\%$ per $1^\circ\text{C}$ drop; $\sim 50\%$ reduction per $10^\circ\text{C}$).
  - **Cerebral $Q_{10}$ ($CMRO_2$):** $\sim 2.2\text{--}2.7$ in adults; $\sim 3.0\text{--}3.6$ in neonates/infants. At $18^\circ\text{C}$, $CMRO_2$ falls to $\sim 12\text{--}20\%$ of normothermic baseline, permitting safe [[Deep Hypothermic Circulatory Arrest]] for $\sim 30\text{--}45\text{ min}$ (longer durations require [[Antegrade Cerebral Perfusion]] or [[Retrograde Cerebral Perfusion]]).
  - Blood viscosity rises $\sim 2\%$ per $1^\circ\text{C}$ drop (hematocrit-dependent).
  - $O_2$ physical solubility increases from $0.0031\text{ mL } O_2/\text{dL/mmHg}$ at $37^\circ\text{C}$ to $\sim 0.0044\text{ mL } O_2/\text{dL/mmHg}$ at $20^\circ\text{C}$.
- **STS/SCA/AmSECT Thermal Management Limits ([[Rewarming Protocol]]):**
  - **Oxygenator arterial outlet temperature:** Strictly $\le 37.0^\circ\text{C}$ (Class I) to prevent cerebral hyperthermia.
  - **Arterial-to-venous blood gradient ($\Delta T_{A\text{-}V}$):** $\le 4^\circ\text{C}$ once arterial blood $\ge 30^\circ\text{C}$ (STS/SCA/AmSECT Class I); $\le 10^\circ\text{C}$ when arterial blood $< 30^\circ\text{C}$ or during cooling.
  - **Water-to-blood gradient:** $\le 10^\circ\text{C}$ across the heat exchanger to prevent dissolved gas outgassing and gaseous microemboli.
  - **Rewarming rate:** $\le 0.5^\circ\text{C/min}$ once core temperature exceeds $30^\circ\text{C}$.
- **Temperature Monitoring Sites:**
  - **Arterial outlet probe:** Best real-time surrogate for cerebral perfusate temperature during rewarming.
  - **Nasopharyngeal / Tympanic / Esophageal:** Core and brain temperature surrogates (rapid response).
  - **Bladder / Rectal:** Peripheral and shell temperature surrogates (lag behind core; guide prevention of afterdrop).

## Pearls & Pitfalls
- **Hyperthermia is neurotoxic:** Cerebral temperatures $> 37.5^\circ\text{C}$ during rewarming accelerate $CMRO_2$, worsen excitotoxicity and blood-brain barrier injury, and independently increase postoperative stroke and neurocognitive dysfunction.
- **Afterdrop phenomenon:** Rapid rewarming warms central organs faster than skeletal muscle and adipose tissue; after [[Weaning and Separation from CPB]], core temperature falls $1\text{--}2^\circ\text{C}$ as heat redistributes peripherally. Target bladder/rectal $\ge 35.5\text{--}36.0^\circ\text{C}$ before separation to avoid post-CPB coagulopathy and shivering (which elevates [[VO2i]] by $200\text{--}400\%$).
- **Spurious ACT prolongation:** Hypothermia prolongs [[Activated Clotting Time]] (ACT) independent of actual heparin concentration; avoid under-dosing [[Unfractionated Heparin]] during deep hypothermia by tracking heparin levels with a [[Heparin Management System]] (HMS) or scheduled redosing.
- **Rebound hyperkalemia on rewarming:** Cooling drives $K^+$ intracellularly; aggressive $K^+$ replacement while cold can precipitate [[Severe Hyperkalemia on CPB]] as $K^+$ shifts back out during rewarming.
- **Cold agglutinins:** High-titer cold agglutinins ($> 1:64$ or thermal amplitude $> 20\text{--}25^\circ\text{C}$) cause microvascular sludging and [[Hemolysis on CPB]] if blood cools below the thermal amplitude—maintain normothermic/warm blood perfusion and warm cardioplegia.
