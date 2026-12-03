---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - monitoring
  - cpb
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
---

# SvO2

## Overview
- **Mixed Venous Oxygen Saturation ($S_vO_2$)** is the percentage of hemoglobin saturated with oxygen in mixed venous blood returning to the right heart (sampled from the pulmonary artery off-bypass, or continuously from the venous return line on CPB via an [[Inline Blood Gas Monitor]]).
- Represents the global real-time balance between systemic oxygen supply ([[DO2i]]) and tissue oxygen demand ([[VO2i]]), serving as the inverse clinical mirror of the [[O2ER]].
- Governed by four primary physiological determinants derived from the Fick equation: arterial oxygen saturation ($S_aO_2$), blood flow ([[Cardiac Output and Cardiac Index]] or CPB pump flow $Q$), hemoglobin concentration ($\text{Hb}$), and metabolic demand ([[VO2i]]).
- On CPB, venous line $S_vO_2$ reflects the flow-weighted average of superior vena cava (SVC), inferior vena cava (IVC), and coronary sinus blood returning through the [[Venous Cannulae]] (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).
- Distinct from central venous oxygen saturation ($S_{cv}O_2$, sampled from SVC/RA), which excludes IVC and coronary sinus blood and typically reads $2\text{--}5\%$ higher than true $S_vO_2$ in shock states due to splanchnic desaturation.

## Clinical Targets & Formulas
- **Fick Derivation of $S_vO_2$ (neglecting dissolved $O_2$):**
  $$S_vO_2 = S_aO_2 - \frac{VO_2}{Q \times \text{Hb} \times 1.34 \times 10} = S_aO_2 - \frac{VO_2i}{Q_i \times \text{Hb} \times 1.34 \times 10}$$
- **Relationship to $O_2ER$ (when $S_aO_2 \approx 100\%$):**
  $$S_vO_2 \approx 1 - O_2ER$$
- **Clinical Reference Ranges & Thresholds:**
  - **Normal physiological awake adult:** $65\text{--}75\%$ (corresponding to $P_vO_2 \approx 35\text{--}40\text{ mmHg}$).
  - **Target on normothermic / mild hypothermic CPB:** $\ge 70\text{--}75\%$ (ideal $75\text{--}85\%$).
  - **Moderate / deep hypothermia CPB:** Typically $80\text{--}90\%+$ due to reduced [[VO2i]] ([[Hypothermia Physiology]]) and left-shifted [[Oxyhemoglobin Dissociation Curve]].
  - **Intervention / warning threshold on CPB:** $< 65\text{--}70\%$ (indicates rising [[O2ER]] $> 30\text{--}35\%$ and impending inadequate [[DO2i]]).
  - **Critical / anaerobic threshold:** $< 50\text{--}60\%$ (strongly associated with tissue hypoxia and rising [[Lactate Metabolism]]).
  - **Target on VA-ECMO:** Venous drainage saturation $\ge 65\text{--}70\%$ ([[VA-ECMO Management and Weaning]]).

## Pearls & Pitfalls
- **Systematic 4-variable differential for falling $S_vO_2$ on CPB:**
  1. **$\downarrow$ Flow ($Q$):** Low pump flow, [[Inadequate Venous Return]], arterial line shunt/purge open, or unrecognized [[Aortic Dissection on CPB]].
  2. **$\downarrow$ Hemoglobin:** Acute hemodilution ([[Cardiopulmonary Bypass SIRS & Hemodilution]]) or surgical blood loss.
  3. **$\downarrow S_aO_2$:** [[Oxygenator Gas Supply Failure]], low $F_iO_2$ on [[Gas Blender and Vaporizer]], or [[Oxygenator Failure and Changeout]].
  4. **$\uparrow VO_2$:** [[Rewarming Protocol]], light anesthesia, shivering/loss of paralysis, or [[Malignant Hyperthermia on CPB]].
- **Falsely reassuring high $S_vO_2$ ($> 80\text{--}85\%$ at normothermia):** Does **not** guarantee tissue oxygenation; consider left-shifted [[Oxyhemoglobin Dissociation Curve]] (hypothermia, alkalosis), microvascular shunting ([[Vasoplegic Syndrome]], sepsis), histotoxic hypoxia (cyanide toxicity from [[Sodium Nitroprusside]]), left-to-right intracardiac shunts ([[Acyanotic Congenital Heart Defects]]), or **recirculation** during [[VV-ECMO Management and Recirculation]] (which artificially spikes pre-oxygenator $S_{pre}O_2$).
- **Hyperoxia artifact on CPB:** High $P_aO_2$ ($> 250\text{--}300\text{ mmHg}$) increases dissolved $O_2$, which tissues consume first before unloading $O_2$ from hemoglobin—artificially elevating $S_vO_2$ even when [[DO2i]] is marginal.
- **Sensor calibration & optical interference:** Inline venous $S_vO_2$ optical cells (e.g., CDI) require periodic cross-checking against co-oximetry blood gas; severe hemodilution ($\text{Hct} < 18\%$), [[Methylene Blue]] administration (absorbs light at $\sim 660\text{ nm}$), or methemoglobinemia can cause erroneous readings.
- **Regional ischemia despite normal $S_vO_2$:** Because $S_vO_2$ is a global flow-weighted average, focal organ ischemia (e.g., cerebral malperfusion, mesenteric ischemia, or renal medullary hypoxia) can occur with a normal $S_vO_2$; monitor concurrently with [[Cerebral Oximetry]], [[DO2i]], and serial lactates.
