---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - metabolism
  - cpb
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "de Somer F, et al. O2 delivery and CO2 production during cardiopulmonary bypass as determinants of acute kidney injury. Crit Care. 2011;15(4):R192."
---

# VO2i

## Overview
- **Indexed Oxygen Consumption ($VO_2i$)** is the volume of oxygen consumed by systemic tissues per minute normalized to body surface area ($\text{mL } O_2/\text{min/m}^2$), reflecting global aerobic metabolic demand.
- Derived clinically via the **Fick principle** from blood flow index ([[Cardiac Output and Cardiac Index]] or CPB pump flow index $Q_i$) and the arteriovenous oxygen content difference ($C_aO_2 - C_vO_2$).
- Under normal aerobic conditions (when [[DO2i]] exceeds $DO_2i_{\text{crit}}$), $VO_2i$ is **supply-independent** and driven by metabolic determinants: core temperature, depth of anesthesia/neuromuscular blockade, systemic inflammation ([[Systemic Inflammatory Response Syndrome]]), shivering, and catecholamine stimulation.
- Below $DO_2i_{\text{crit}}$, oxygen extraction ([[O2ER]]) saturates and $VO_2i$ becomes **supply-dependent**, causing cellular energy failure and anaerobic glycolysis ([[Lactate Metabolism]]).
- Directly coupled to systemic carbon dioxide production ([[VCO2i]]) via the respiratory quotient ($RQ$) and inversely reflected by mixed venous oxygen saturation ([[SvO2]]) (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).

## Clinical Targets & Formulas
- **Fick Equation for Indexed Oxygen Consumption ($VO_2i$):**
  $$VO_2i = Q_i \times (C_aO_2 - C_vO_2) \times 10 \quad (\text{mL } O_2/\text{min/m}^2)$$
  - Expanded form:
    $$VO_2i = Q_i \times \left[1.34 \times \text{Hb} \times (S_aO_2 - S_vO_2) + 0.0031 \times (P_aO_2 - P_vO_2)\right] \times 10$$
- **Relationship to $DO_2i$ and $O_2ER$:**
  $$VO_2i = DO_2i \times O_2ER$$
- **Temperature Dependence (Van 't Hoff / $Q_{10}$ Law):**
  $$VO_{2i}(T_2) = VO_{2i}(T_1) \times Q_{10}^{\frac{T_2 - T_1}{10}}$$
  - Whole-body $Q_{10} \approx 2.0\text{--}2.3$ ($\sim 7\%$ decrease in $VO_2i$ per $1^\circ\text{C}$ drop in core temperature; see [[Q10 Temperature Coefficient]] and [[Hypothermia Physiology]]).
- **Respiratory Quotient ($RQ$):**
  $$RQ = \frac{VCO_2i}{VO_2i} \approx 0.7\text{--}1.0 \quad (\text{typically } \sim 0.8\text{--}0.85 \text{ during aerobic metabolism})$$
- **Clinical Reference Ranges:**
  - **Awake resting adult:** $110\text{--}160\text{ mL/min/m}^2$ ($\sim 3\text{--}4\text{ mL/kg/min}$).
  - **Anesthetized, paralyzed normothermic adult CPB ($37^\circ\text{C}$):** $70\text{--}110\text{ mL/min/m}^2$.
  - **Moderate hypothermia ($28^\circ\text{C}$):** $\sim 45\text{--}55\%$ of normothermic $VO_2i$ ($\sim 35\text{--}55\text{ mL/min/m}^2$).
  - **Deep hypothermia ($18^\circ\text{C}$, [[Deep Hypothermic Circulatory Arrest]]):** $\sim 20\text{--}27\%$ of normothermic whole-body $VO_2i$ ($\sim 15\text{--}25\text{ mL/min/m}^2$ at whole-body $Q_{10} \approx 2.0\text{--}2.3$), while cerebral $CMRO_2$ falls to $\sim 15\text{--}20\%$ of baseline (cerebral $Q_{10} \approx 2.4\text{--}2.7$).
  - **Neonates / infants:** Higher weight-adjusted baseline ($6\text{--}9\text{ mL/kg/min}$; see [[Pediatric and Neonatal CPB]]).

## Pearls & Pitfalls
- **Sudden $VO_2i$ surges during bypass:** Rapid [[Rewarming Protocol]], light anesthesia (inadequate [[Isoflurane]]/[[Sevoflurane]] or [[Propofol]]), wearing off of neuromuscular blockade, or [[Malignant Hyperthermia on CPB]] can sharply elevate $VO_2i$, driving down [[SvO2]] and widening the $C_aO_2 - C_vO_2$ gradient.
- **Reducing $VO_2i$ as a rescue maneuver:** When [[DO2i]] is constrained (e.g., severe anemia in [[Jehovahs Witness Bloodless Perfusion]] or [[Inadequate Venous Return]]), deepening anesthesia, ensuring paralysis, and inducing mild hypothermia ($32\text{--}34^\circ\text{C}$) directly lower $VO_2i$ and restore oxygen supply-demand balance.
- **Mathematical coupling pitfall:** Because both $DO_2i$ and Fick-calculated $VO_2i$ share $Q_i$ and $\text{Hb}$, measurement error in flow or inline Hb can create spurious supply-dependency; always corroborate low $VO_2i$ or rising extraction with [[Lactate Metabolism]], base deficit, and [[VCO2i]].
- **Paradoxically low $VO_2i$:** Can indicate either benign metabolic suppression (deep hypothermia, deep anesthesia) or catastrophic cellular dysoxia (histotoxic hypoxia from [[Sodium Nitroprusside]] cyanide toxicity, severe sepsis, or extreme left-shift of the [[Oxyhemoglobin Dissociation Curve]] impairing $O_2$ unloading).
- **Dissolved $O_2$ omission error:** Ignoring the $0.0031 \times (P_aO_2 - P_vO_2)$ term during hyperoxic CPB ($P_aO_2 > 250\text{ mmHg}$) underestimates true $VO_2i$ by up to $10\text{--}15\%$, especially during hemodilution.
