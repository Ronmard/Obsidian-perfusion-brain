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
  - "Ranucci M, et al. Oxygen delivery during cardiopulmonary bypass and acute renal failure after coronary operations. Ann Thorac Surg. 2005;80(6):2213-2220."
---

# Oxygen Delivery & Consumption (DO2, VO2, O2ER)

## Overview
- Quantifies the balance between systemic oxygen supply ([[DO2i]]) and tissue metabolic demand ([[VO2i]]) during [[Initiation of Cardiopulmonary Bypass]] and mechanical circulatory support.
- Oxygen is transported in arterial blood predominantly bound to hemoglobin ($>97\%$ at normal $P_aO_2$ and Hb) with a small fraction dissolved in plasma; dissolved $O_2$ becomes proportionally more meaningful during severe hemodilution and hyperoxia on CPB.
- Above the **critical oxygen delivery** ($DO_{2\text{crit}}$) threshold, $VO_2$ is **supply-independent**—tissues maintain aerobic metabolism by increasing the [[O2ER]] as $DO_2$ falls.
- Below $DO_{2\text{crit}}$, extraction reaches its physiological ceiling ($O_2ER_{\text{crit}}$), $VO_2$ becomes **supply-dependent**, and cells shift to anaerobic glycolysis, driving hyperlactatemia ([[Lactate Metabolism]]) and metabolic acidosis.
- Monitored continuously on CPB via [[Inline Blood Gas Monitor]] ([[SvO2]], Hb/Hct, $P_aO_2$), pump flow, and serial arterial/venous blood gases.

## Clinical Targets & Formulas
- **Oxygen-Carrying Capacity ($O_2\text{ Capacity}$, in $\text{mL } O_2/\text{dL}$):**
  $$O_2\text{ Capacity} = 1.34 \times \text{Hb}$$
  - Maximum volume of $O_2$ chemically bound by hemoglobin at $100\%$ saturation ($S O_2 = 1.00$), excluding dissolved $O_2$; $\text{Hb}$ in $\text{g/dL}$; Hüfner's constant $= 1.34\text{ mL } O_2/\text{g Hb}$ in vivo (theoretical pure $\text{Hb} = 1.39\text{ mL } O_2/\text{g Hb}$).
  - Normal adult value ($\text{Hb } 12\text{--}16\text{ g/dL}$): $\approx 16.1\text{--}21.4\text{ mL } O_2/\text{dL}$ ($\sim 20.1\text{ mL } O_2/\text{dL}$ at $\text{Hb} = 15\text{ g/dL}$).
  - Relates directly to saturation ($S O_2 = \frac{O_2\text{ bound to Hb}}{O_2\text{ Capacity}} \times 100\%$) and oxygen content ($C_aO_2 = (O_2\text{ Capacity} \times S_aO_2) + (0.0031 \times P_aO_2)$); depends strictly on functional $\text{Hb}$ (reduced by hemodilution, $\text{COHb}$, and $\text{MetHb}$, unaffected by $P_aO_2$ or shifts in the [[Oxyhemoglobin Dissociation Curve]]).
- **Arterial and Venous Oxygen Content ($C_aO_2$, $C_vO_2$, in $\text{mL } O_2/\text{dL}$):**
  $$C_aO_2 = (1.34 \times \text{Hb} \times S_aO_2) + (0.0031 \times P_aO_2)$$
  $$C_vO_2 = (1.34 \times \text{Hb} \times S_vO_2) + (0.0031 \times P_vO_2)$$
  - $\text{Hb}$ in $\text{g/dL}$; $S_aO_2$ and $S_vO_2$ as decimals (e.g., $0.99$); $P_aO_2$ and $P_vO_2$ in $\text{mmHg}$; Hüfner's constant $= 1.34\text{ mL } O_2/\text{g Hb}$ (range $1.34\text{--}1.39$); normal $C_aO_2 \approx 16\text{--}20\text{ mL/dL}$.
- **Oxygen Delivery ($DO_2$ and $DO_2i$):**
  $$DO_2 = Q \times C_aO_2 \times 10 \quad (\text{mL } O_2/\text{min})$$
  $$DO_2i = \text{CI} \times C_aO_2 \times 10 \quad (\text{mL } O_2/\text{min/m}^2)$$
  - $Q$ = blood flow or [[Cardiac Output and Cardiac Index]] in $\text{L/min}$; factor $10$ converts $\text{dL}$ to $\text{L}$.
  - Normal resting adult $DO_2i$: $500\text{--}600\text{ mL/min/m}^2$; normothermic CPB target: $\ge 280\text{ mL/min/m}^2$ (see [[Goal-Directed Perfusion (DO2i)]]).
- **Oxygen Consumption (Fick Equation, $VO_2$ and $VO_2i$):**
  $$VO_2 = Q \times (C_aO_2 - C_vO_2) \times 10 \quad (\text{mL } O_2/\text{min})$$
  $$VO_2i = \text{CI} \times (C_aO_2 - C_vO_2) \times 10 \quad (\text{mL } O_2/\text{min/m}^2)$$
  - Normal awake resting adult $VO_2i$: $110\text{--}160\text{ mL/min/m}^2$; anesthetized normothermic CPB: $70\text{--}110\text{ mL/min/m}^2$ (drops further with [[Hypothermia Physiology]]).
- **Oxygen Extraction Ratio ($O_2ER$):**
  $$O_2ER = \frac{VO_2}{DO_2} = \frac{C_aO_2 - C_vO_2}{C_aO_2} \approx \frac{S_aO_2 - S_vO_2}{S_aO_2}$$
  - Normal resting $O_2ER$: $20\text{--}30\%$ ($0.20\text{--}0.30$); CPB warning threshold: $> 30\text{--}35\%$; critical $O_2ER_{\text{crit}}$: $\sim 50\text{--}60\%$.
- **Mixed Venous Saturation ([[SvO2]]) Target on CPB:** $\ge 70\text{--}75\%$ ($< 65\%$ indicates inadequate $DO_2$ or excessive $VO_2$).

## Pearls & Pitfalls
- **Normal [[SvO2]] does not guarantee adequate regional perfusion:** Left-shifted [[Oxyhemoglobin Dissociation Curve]] (hypothermia, alkalosis), microvascular shunting ([[Cardiopulmonary Bypass SIRS & Hemodilution]]), sepsis, or cyanide toxicity (from [[Sodium Nitroprusside]]) can produce falsely reassuring high $S_vO_2$ despite cellular hypoxia.
- **Dissolved $O_2$ matters in severe anemia:** At $\text{Hb} = 7\text{ g/dL}$ and $P_aO_2 = 300\text{ mmHg}$, dissolved $O_2$ ($0.93\text{ mL/dL}$) provides nearly $9\%$ of total $C_aO_2$; avoid hyperoxia routinely to limit oxidative stress, but recognize its buffer role in extreme hemodilution (e.g., [[Jehovahs Witness Bloodless Perfusion]]).
- **Rewarming spikes $VO_2$:** Rapid [[Rewarming Protocol]] and light anesthesia sharply raise $VO_2i$, causing $S_vO_2$ to plummet unless pump flow or Hb is increased proactively.
- **Organ-specific extraction:** The myocardium normally extracts $60\text{--}75\%$ of delivered $O_2$ (coronary sinus $S_{cs}O_2 \approx 25\text{--}35\%$), leaving minimal extraction reserve—increased myocardial demand must be met by increased coronary blood flow ([[Coronary Perfusion Pressure]]).
- **Fick mathematical coupling:** Because $Q$ and $C_aO_2$ appear in both $DO_2$ and Fick-derived $VO_2$, measurement errors in flow or Hb can create artifactual supply-dependency unless $VO_2$ is corroborated by [[Lactate Metabolism]], base deficit, or [[VCO2i]].
