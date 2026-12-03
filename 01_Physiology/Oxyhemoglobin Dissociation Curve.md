---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - hemoglobin
  - acid-base
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "West's Respiratory Physiology: The Essentials, 11th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Oxyhemoglobin Dissociation Curve

## Overview
- Sigmoidal (S-shaped) graph plotting hemoglobin oxygen saturation ($S O_2$, y-axis) against partial pressure of oxygen ($P O_2$, x-axis), governed by **positive cooperativity** of the four heme subunits in tetrameric hemoglobin (transitioning from the low-affinity **T [tense]** state to the high-affinity **R [relaxed]** state as each $O_2$ molecule binds).
- **Flat upper plateau ($P O_2 > 60\text{ mmHg}$):** Protects arterial $O_2$ loading across the [[Hollow-Fiber Membrane Oxygenator]] or pulmonary alveoli despite moderate drops in $P_aO_2$.
- **Steep middle slope ($P O_2 = 15\text{--}60\text{ mmHg}$):** Facilitates rapid $O_2$ unloading to metabolically active capillaries across small drops in tissue $P O_2$, directly controlling [[O2ER]] and [[SvO2]].
- **Position of the curve is quantified by $P_{50}$**—the $P O_2$ at which hemoglobin is $50\%$ saturated:
  - **Right shift ($\uparrow P_{50}$, $\downarrow$ affinity):** Enhances $O_2$ **unloading** to tissues; driven by **$\uparrow [H^+]$ ($\downarrow \text{pH}$, Bohr effect)**, $\uparrow P CO_2$, $\uparrow \text{temperature}$, and $\uparrow \text{2,3-DPG}$ (mnemonic: *CADET, face right* — $CO_2$, Acid, 2,3-DPG, Exercise, Temperature).
  - **Left shift ($\downarrow P_{50}$, $\uparrow$ affinity):** Enhances $O_2$ **loading** but impairs capillary unloading; driven by $\downarrow [H^+]$ ($\uparrow \text{pH}$, alkalosis), $\downarrow P CO_2$, **hypothermia** ([[Hypothermia Physiology]]), $\downarrow \text{2,3-DPG}$ (stored PRBCs), fetal hemoglobin ($\text{HbF}$), carboxyhemoglobin ($\text{COHb}$), and methemoglobin ($\text{MetHb}$).
- Paired physiologically with the **Haldane effect** (deoxygenated hemoglobin has higher affinity for $CO_2$ and $H^+$, facilitating $CO_2$ pickup at tissues and $CO_2$ release at the oxygenator/lungs).

## Clinical Targets & Formulas
- **Hill Equation (Cooperative Binding Model):**
  $$S O_2 = \frac{(P O_2)^n}{(P O_2)^n + (P_{50})^n}$$
  - Hill coefficient $n \approx 2.7\text{--}2.8$ for normal adult hemoglobin ($\text{HbA}$); $n = 1$ (hyperbolic curve, no cooperativity) for myoglobin.
- **Standard Anchor Points (Normal Adult $\text{HbA}$ at $37^\circ\text{C}$, $\text{pH } 7.40$, $P CO_2 = 40\text{ mmHg}$):**
  - **$P_{50}$:** $26.6\text{--}27\text{ mmHg}$ $\implies S O_2 = 50\%$.
  - **Normal mixed venous point:** $P_vO_2 = 40\text{ mmHg} \implies S_vO_2 = 75\%$.
  - **Shoulder of curve:** $P O_2 = 60\text{ mmHg} \implies S O_2 \approx 90\%$ (mnemonic **30-60 / 40-75 / 60-90**).
  - **Normal arterial point:** $P_aO_2 = 95\text{--}100\text{ mmHg} \implies S_aO_2 \approx 97\text{--}98\%$.
- **Quantitative Shifts in $P_{50}$:**
  - **Fetal hemoglobin ($\text{HbF}$, $\alpha_2\gamma_2$):** $P_{50} \approx 19\text{--}20\text{ mmHg}$ (binds 2,3-DPG poorly, enabling placental $O_2$ transfer; key in [[Fetal Circulation & Transitional Physiology]] and [[Pediatric and Neonatal CPB]]).
  - **Temperature effect on $P_{50}$:** $\Delta \log_{10} P_{50} \approx +0.024 \text{ per } ^\circ\text{C}$ ($\sim 6\%$ decrease in $P_{50}$ per $1^\circ\text{C}$ cooling; at $20^\circ\text{C}$, $P_{50}$ drops to $\sim 9\text{--}10\text{ mmHg}$).
  - **Bohr effect (pH shift):** $\Delta \log_{10} P_{50} / \Delta \text{pH} \approx -0.48$ (each $0.1$ drop in pH increases $P_{50}$ by $\sim 11\%$).
  - **Myoglobin:** $P_{50} \approx 3\text{--}5\text{ mmHg}$ (hyperbolic, intracellular $O_2$ store).

## Pearls & Pitfalls
- **Hypothermia + Alpha-Stat vs. pH-Stat on CPB:** Cooling causes a profound **left shift** ($P_{50}$ drops to $\sim 10\text{ mmHg}$ at $20^\circ\text{C}$), markedly impairing $O_2$ unloading despite high [[SvO2]]. Using **pH-Stat** (adding $CO_2$ to maintain temperature-corrected $\text{pH } 7.40$) induces relative respiratory acidosis that **right-shifts** the curve back toward normal, partially counteracting the hypothermic left shift (see [[Alpha-Stat vs pH-Stat Blood Gas Management]]).
- **Stored PRBC transfusion & 2,3-DPG depletion:** Banked red blood cells lose 2,3-DPG rapidly over $1\text{--}2\text{ weeks}$ of storage, left-shifting the curve ($P_{50}$ drops toward $18\text{--}20\text{ mmHg}$); full 2,3-DPG regeneration in vivo takes $12\text{--}24\text{ hours}$, so acute transfusion raises [[DO2i]] immediately but may temporarily lag in capillary $O_2$ unloading.
- **High $S_vO_2$ during deep hypothermia is misleading:** Because of the extreme left shift, hemoglobin holds onto $O_2$ tightly—elevated [[SvO2]] during cooling or [[Deep Hypothermic Circulatory Arrest]] reflects both reduced [[VO2i]] and impaired unloading; dissolved $O_2$ (which increases in solubility at low temperature) supplies a much larger share of tissue $O_2$ delivery.
- **Carbon monoxide (CO) & methemoglobinemia:** Both cause a **left shift** of the remaining unoccupied heme sites *and* reduce total $O_2$-carrying capacity ($C_aO_2$), creating severe tissue hypoxia despite normal $P_aO_2$ (and falsely normal $S_pO_2$ on standard two-wavelength pulse oximetry; requires co-oximetry).
- **Avoid iatrogenic respiratory alkalosis during rewarming:** Excessive sweep gas on the [[Hollow-Fiber Membrane Oxygenator]] lowers $P_aCO_2$ and raises pH, left-shifting the curve just as [[VO2i]] peaks during [[Rewarming Protocol]]—and simultaneously causes cerebral vasoconstriction (see [[Cerebral Autoregulation]]).
