---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - goal-directed-perfusion
  - cpb
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Ranucci M, et al. Oxygen delivery during cardiopulmonary bypass and acute renal failure after coronary operations. Ann Thorac Surg. 2005;80(6):2213-2220."
  - "Ranucci M, et al. Goal-directed perfusion to reduce acute kidney injury: A randomized trial (GIFT). J Thorac Cardiovasc Surg. 2018;156(5):1918-1927."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "AmSECT Oxygen Delivery (DO2i) Calculation Chart"
---

# DO2i

## Overview
- **Indexed Oxygen Delivery ($DO_2i$)** is the total volume of oxygen delivered to the systemic microcirculation per minute, normalized to body surface area ($\text{mL } O_2/\text{min/m}^2$).
- Determined by the product of blood flow index ([[Cardiac Output and Cardiac Index]] or CPB pump flow index $Q_i$) and arterial oxygen content ($C_aO_2$), making hemoglobin concentration and pump flow the two primary modifiable levers during CPB.
- Serves as the cornerstone physiological parameter of [[Goal-Directed Perfusion (DO2i)]] and [[Goal-Directed Perfusion]]—replacing static BSA-based flow targets with dynamic oxygen-supply management to prevent tissue hypoxia and [[Acute Kidney Injury on CPB]].
- Above the **critical indexed oxygen delivery** ($DO_2i_{\text{crit}}$), systemic [[VO2i]] remains supply-independent via compensatory rises in [[O2ER]]; below $DO_2i_{\text{crit}}$, aerobic metabolism fails and cells transition to anaerobic glycolysis ([[Lactate Metabolism]]).
- Continuously tracked on bypass using an [[Inline Blood Gas Monitor]] integrated with arterial pump flow telemetry (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).

## Clinical Targets & Formulas
- **Indexed Oxygen Delivery ($DO_2i$):**
  $$DO_2i = Q_i \times C_aO_2 \times 10 \quad (\text{mL } O_2/\text{min/m}^2)$$
  $$DO_2i = Q_i \times \left[(1.34 \times \text{Hb} \times S_aO_2) + (0.0031 \times P_aO_2)\right] \times 10$$
  - $Q_i = \frac{Q\text{ (L/min)}}{\text{BSA (m}^2\text{)}}$; $\text{Hb}$ in $\text{g/dL}$ ($\approx \text{Hct}/3$); $S_aO_2$ as a decimal; $P_aO_2$ in $\text{mmHg}$; factor $10$ converts $\text{dL}$ to $\text{L}$.
- **Pump Flow Index ($Q_i$) Needed for Target $DO_2i$:**
  $$Q_i = \frac{DO_2i_{\text{target}}}{C_aO_2 \times 10}$$
- **Clinical Reference Ranges & Thresholds:**
  - **Normal resting awake adult:** $500\text{--}600\text{ mL/min/m}^2$.
  - **Normothermic / mild hypothermic adult CPB target:** $\ge 280\text{--}300\text{ mL/min/m}^2$.
  - **Critical threshold ($DO_2i_{\text{crit}}$) on adult normothermic CPB:** $262\text{--}272\text{ mL/min/m}^2$ (time and area-under-curve below this nadir strongly predict postoperative AKI and hyperlactatemia).
  - **Pediatric / neonatal CPB target:** Higher metabolic demand requires elevated targets—typically $\ge 340\text{--}360\text{ mL/min/m}^2$ in infants and neonates ([[Pediatric and Neonatal CPB]]).
  - **$DO_2i / VCO_2i$ coupling ratio:** Maintain $> 5.0$ (ratio $< 5.0$ indicates anaerobic $CO_2$ generation from lactic acid buffering; see [[VCO2i]]).

### Oxygen Delivery ($DO_2i$) Calculation Chart
![[DO2i_Calculation_Chart.png]]
*Reference PDF: [[DO2i_Calculation_Chart.pdf]]*

## Pearls & Pitfalls
- **Hematocrit–flow trade-off:** Severe hemodilution ([[Cardiopulmonary Bypass SIRS & Hemodilution]]) drastically lowers $C_aO_2$; at $\text{Hb} = 7.5\text{ g/dL}$, $S_aO_2 = 1.00$, and $P_aO_2 = 200\text{ mmHg}$, a traditional flow index of $2.2\text{ L/min/m}^2$ yields $DO_2i \approx 235\text{ mL/min/m}^2$—well below $DO_2i_{\text{crit}}$.
- **Defend $DO_2i$ before transfusing:** Prioritize increasing pump flow (optimizing venous return or using [[Vacuum-Assisted Venous Drainage]]), minimizing prime dilution via [[Retrograde Autologous Priming]] and [[Venous Antegrade Priming]], and hemoconcentrating via [[Conventional Ultrafiltration]] before resorting to PRBC transfusion.
- **Dissolved $O_2$ contribution:** At $\text{Hb} = 10\text{ g/dL}$, increasing $P_aO_2$ from $150$ to $300\text{ mmHg}$ adds only $\sim 0.47\text{ mL/dL}$ to $C_aO_2$ ($\sim 3.3\%$ gain), so raising $F_iO_2$ is far less effective than raising pump flow or Hb; however, in extreme anemia (e.g., [[Jehovahs Witness Bloodless Perfusion]]), dissolved $O_2$ becomes a meaningful margin of safety.
- **Hypothermia shifts $DO_2i_{\text{crit}}$ downward:** Lower core temperature reduces [[VO2i]] according to the [[Q10 Temperature Coefficient]] ([[Hypothermia Physiology]]), allowing lower safe $DO_2i$ during cooling, but $DO_2i$ must be aggressively increased during [[Rewarming Protocol]] as metabolic demand surges.
- **High MAP does not equal high $DO_2i$:** Relying on vasopressors ([[Phenylephrine]], [[Norepinephrine]]) to maintain [[Mean Arterial Pressure]] without verifying $DO_2i$ can mask low-flow hypoperfusion and worsen end-organ ischemia.



