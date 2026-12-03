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
  - "Ranucci M, et al. Goal-directed perfusion to reduce acute kidney injury: A randomized trial (GIFT). J Thorac Cardiovasc Surg. 2018;156(5):1918-1927."
---

# O2ER

## Overview
- **Oxygen Extraction Ratio ($O_2ER$)** is the fraction (or percentage) of delivered arterial oxygen ([[DO2i]]) that is taken up and consumed by systemic tissues ([[VO2i]]) during capillary transit.
- Serves as the primary physiological buffer preserving aerobic metabolism when oxygen delivery declines: as [[DO2i]] falls (e.g., hemodilution or low pump flow), tissues increase capillary recruitment and extract a higher percentage of delivered $O_2$ so [[VO2i]] remains constant (**supply-independent phase**).
- Once extraction hits its physiological ceiling (**critical extraction ratio**, $O_2ER_{\text{crit}}$), further declines in [[DO2i]] cannot be compensated; [[VO2i]] falls linearly with supply (**supply-dependent phase**), triggering anaerobic glycolysis and hyperlactatemia ([[Lactate Metabolism]]).
- Directly governed by the [[Oxyhemoglobin Dissociation Curve]] (affecting capillary $O_2$ unloading), microvascular transit time, and regional vascular autoregulation ([[Autoregulation of Organ Blood Flow]]).
- Monitored indirectly and continuously on CPB via [[SvO2]] on an [[Inline Blood Gas Monitor]] (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).

## Clinical Targets & Formulas
- **Exact Oxygen Extraction Ratio ($O_2ER$):**
  $$O_2ER = \frac{VO_2}{DO_2} = \frac{VO_2i}{DO_2i} = \frac{C_aO_2 - C_vO_2}{C_aO_2}$$
  - Expressed as a decimal ($0.25$) or percentage ($25\%$).
- **Saturation-Based Clinical Approximation (neglecting dissolved $O_2$):**
  $$O_2ER \approx \frac{S_aO_2 - S_vO_2}{S_aO_2}$$
  - When $S_aO_2 \approx 1.00$ ($100\%$) on CPB, $O_2ER \approx 1 - S_vO_2$ (e.g., $S_vO_2 = 75\% \implies O_2ER \approx 25\%$).
- **Clinical Reference Ranges & Thresholds:**
  - **Normal resting adult:** $20\text{--}30\%$ ($0.20\text{--}0.30$).
  - **Optimal CPB target:** $20\text{--}25\%$ (corresponding to [[SvO2]] $\ge 75\%$).
  - **CPB warning / intervention threshold:** $> 30\text{--}35\%$ (triggers evaluation of pump flow, Hb, anesthesia depth, and temperature under [[Goal-Directed Perfusion (DO2i)]]).
  - **Critical extraction ceiling ($O_2ER_{\text{crit}}$):** $\sim 50\text{--}60\%$ in normal healthy tissues; significantly lower ($\sim 30\text{--}40\%$) in distributive shock, sepsis, or severe [[Systemic Inflammatory Response Syndrome]].
- **Organ-Specific Baseline Extraction Ratios:**
  - **Myocardium:** $60\text{--}75\%$ (minimal extraction reserve; relies almost entirely on coronary flow reserve and [[Coronary Perfusion Pressure]]).
  - **Brain:** $30\text{--}35\%$ (tracked regionally with [[Cerebral Oximetry]]).
  - **Splanchnic / Hepatic:** $25\text{--}30\%$.
  - **Kidneys:** $8\text{--}10\%$ overall (high cortical flow for GFR, yet the renal medulla operates near hypoxia at $P O_2 \approx 10\text{--}20\text{ mmHg}$, driving susceptibility to [[Acute Kidney Injury on CPB]]).

## Pearls & Pitfalls
- **Hyperoxia distorts the saturation approximation:** When $P_aO_2$ is high ($> 250\text{ mmHg}$) during hemodilution on CPB, dissolved $O_2$ contributes substantially to $C_aO_2$ and is consumed first; using $(S_aO_2 - S_vO_2)/S_aO_2$ alone **underestimates** true $O_2ER$ because hemoglobin remains saturated while dissolved $O_2$ is depleted.
- **Impaired extraction (falsely low $O_2ER$):** Microvascular shunting ([[Vasoplegic Syndrome]], sepsis, SIRS), left-shifted [[Oxyhemoglobin Dissociation Curve]] (hypothermia, alkalosis, low 2,3-DPG in stored PRBCs), or mitochondrial poisoning (cyanide toxicity from [[Sodium Nitroprusside]]) lower $O_2ER$ and elevate [[SvO2]] despite severe tissue hypoxia and rising lactate.
- **High $O_2ER$ is an early warning before lactatemia:** Rising $O_2ER$ ($> 30\%$) precedes metabolic acidosis and lactate elevation—intervening early by raising pump flow, optimizing Hb, or deepening anesthesia prevents crossing $DO_2i_{\text{crit}}$.
- **VA-ECMO and cardiac recovery:** During [[VA-ECMO Management and Weaning]], tracking $O_2ER$ (via venous drainage saturation) alongside lactate and arterial pulsatility helps distinguish adequate end-organ unloading from occult low-output states.
- **Regional vs. global mismatch:** Global $O_2ER$ can appear normal ($< 25\%$) while a specific vascular bed (e.g., renal medulla, gut, or cerebral hemisphere during malpositioned [[Arterial Cannulae]]) is ischemic; pair global $O_2ER$ with [[Cerebral Oximetry]], urine output, and [[Lactate Metabolism]].
