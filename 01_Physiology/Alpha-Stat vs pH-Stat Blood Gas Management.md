---
domain: physiology
tags:
  - perfusion
  - abcp
  - acid-base
  - blood-gas
  - hypothermia
  - neuroprotection
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Murkin JM, et al. Influence of alpha-stat versus pH-stat acid-base management on neurobehavioral outcome after cardiopulmonary bypass. J Thorac Cardiovasc Surg. 1995;110(2):349-362."
  - "du Plessis AJ, et al. Perioperative effects of alpha-stat versus pH-stat strategies for deep hypothermic cardiopulmonary bypass in infants. J Thorac Cardiovasc Surg. 1997;114(6):991-1001."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
---

# Alpha-Stat vs pH-Stat Blood Gas Management

## Overview
- Defines two physiological strategies for managing $P_aCO_2$ and pH during hypothermic CPB as blood cooling increases $CO_2$ gas solubility (Henry's law) and decreases water dissociation (increasing $pK_w$ and neutral water pH, $pN$), causing actual (in-vivo) $P_aCO_2$ to fall and pH to rise.
- **Alpha-Stat Management:** Blood gases are measured at $37^\circ\text{C}$ (**temperature-uncorrected**) and maintained at normal values ($\text{pH } 7.40$, $P_aCO_2\ 40\text{ mmHg}$).
  - Preserves a constant degree of ionization ($\alpha \approx 0.55$) of histidine imidazole rings in intracellular proteins, maintaining intracellular electrochemical neutrality ($[\text{OH}^-]/[\text{H}^+]$ ratio) and optimal enzymatic function.
  - Preserves [[Cerebral Autoregulation]] and cerebral blood flow–metabolism ($CBF/CMRO_2$) coupling; lowers cerebral blood flow proportionally to metabolic reduction, decreasing cerebral microembolic load.
  - **Preferred in adult hypothermic CPB** (reduces atheroembolic neurologic injury).
- **pH-Stat Management:** Blood gases are **temperature-corrected** to the patient's actual core temperature and maintained at $\text{pH } 7.40$ and $P_aCO_2\ 40\text{ mmHg}$ by adding $CO_2$ ($2\text{--}5\%$) to the [[Gas Blender and Vaporizer]] sweep gas or reducing sweep gas flow.
  - Produces relative hypercapnia and respiratory acidosis when read at $37^\circ\text{C}$, causing potent cerebral vasodilation ("luxury perfusion") that uncouples CBF from $CMRO_2$.
  - Accelerates and homogenizes deep brain cooling, suppresses $CMRO_2$, and shifts the [[Oxyhemoglobin Dissociation Curve]] rightward (Bohr effect) to offset hypothermia-induced leftward shift.
  - **Preferred in pediatric/neonatal [[Deep Hypothermic Circulatory Arrest]] (DHCA)** and cyanotic patients with aortopulmonary collaterals (low embolic risk, superior cerebral cooling and neuroprotection).

## Clinical Targets & Formulas
- **Rosenthal Temperature Correction Factors (relative to $37^\circ\text{C}$):**
  $$\Delta \text{pH} \approx +0.015 \text{ per } 1^\circ\text{C drop below } 37^\circ\text{C}$$
  $$\Delta P_aCO_2 \approx -4.4\% \text{ per } 1^\circ\text{C drop below } 37^\circ\text{C} \quad (\approx -2\text{ mmHg per } 1^\circ\text{C near } 37^\circ\text{C})$$
- **Example Comparison at $20^\circ\text{C}$ Core Temperature ($\Delta T = -17^\circ\text{C}$):**

| Strategy | Read at $37^\circ\text{C}$ (Uncorrected) | Actual In-Vivo at $20^\circ\text{C}$ (Corrected) | Total $CO_2$ Content | [[Cerebral Autoregulation]] |
| :--- | :--- | :--- | :--- | :--- |
| **Alpha-Stat** | $\text{pH } 7.40$, $P_aCO_2\ 40\text{ mmHg}$ | $\text{pH } \approx 7.65$, $P_aCO_2 \approx 18\text{ mmHg}$ | Constant (normal) | **Preserved** (flow–metabolism coupled) |
| **pH-Stat** | $\text{pH } \approx 7.15$, $P_aCO_2 \approx 85\text{ mmHg}$ | $\text{pH } 7.40$, $P_aCO_2\ 40\text{ mmHg}$ | **Increased** ($CO_2$ added) | **Lost** (pressure-passive vasodilation) |

- **Clinical Targets:**
  - **Alpha-Stat (Adult CPB):** $37^\circ\text{C}$-measured $\text{pH } 7.35\text{--}7.45$, $P_aCO_2\ 35\text{--}45\text{ mmHg}$ (regardless of core temperature).
  - **pH-Stat (Pediatric Cooling / DHCA):** Temperature-corrected $\text{pH } 7.35\text{--}7.45$, $P_aCO_2\ 35\text{--}45\text{ mmHg}$ (monitored via [[Inline Blood Gas Monitor]] in temp-corrected mode).
  - **Hybrid / Crossover Strategy (Pediatric DHCA):** Use **pH-stat** during cooling to $18^\circ\text{C}$ for rapid, uniform cerebral cooling, then switch to **alpha-stat** just prior to circulatory arrest (to wash out excess intracellular acid) and throughout [[Rewarming Protocol]] (to restore autoregulation and limit reperfusion edema/hyperemia).

## Pearls & Pitfalls
- **Minimal difference at mild hypothermia:** Above $32^\circ\text{C}$, the physiological divergence between alpha-stat and pH-stat is negligible ($\Delta \text{pH} < 0.075$); clinical impact becomes pronounced during moderate-to-deep hypothermia ($< 28^\circ\text{C}$).
- **Embolic risk in adults with pH-stat:** Because pH-stat increases cerebral blood flow disproportionately to metabolic demand, it delivers more gaseous and particulate microemboli to the brain—avoid in elderly or atherosclerotic adult cardiac surgery patients.
- **Remember to turn off $CO_2$ sweep before rewarming:** Failing to discontinue added $CO_2$ during [[Rewarming Protocol]] causes severe respiratory acidosis, elevated pulmonary vascular resistance ([[Pulmonary Vascular Resistance]]), and myocardial depression upon [[Weaning and Separation from CPB]].
- **[[Henderson-Hasselbalch Equation]] and neutral water pH:** Neutrality of water ($pN$, where $[\text{H}^+] = [\text{OH}^-]$) rises from $6.8$ at $37^\circ\text{C}$ to $\sim 7.05$ at $20^\circ\text{C}$—parallel to alpha-stat blood pH—explaining why alpha-stat preserves constant relative alkalinity ($pH - pN \approx 0.6$).
- **[[Cerebral Oximetry]] (NIRS) signature:** Switching from alpha-stat to pH-stat during cooling typically raises cerebral $rSO_2$ due to hypercapnic cerebral vasodilation and rightward Bohr shift; ensure [[Inline Blood Gas Monitor]] display mode matches the chosen institutional strategy.
