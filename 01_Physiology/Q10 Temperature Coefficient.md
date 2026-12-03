---
domain: physiology
tags:
  - perfusion
  - abcp
  - hypothermia
  - metabolism
  - dhca
  - neuroprotection
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Michenfelder JD, Milde JH. The relationship among canine brain temperature, metabolism, and function during hypothermia. Anesthesiology. 1991;75(1):130-136."
  - "McCullough JN, et al. Cerebral metabolic suppression during hypothermic circulatory arrest in humans. Ann Thorac Surg. 1999;67(6):1895-1899."
---

# Q10 Temperature Coefficient

## Overview
- The **$Q_{10}$ Temperature Coefficient** is a dimensionless thermodynamic ratio describing the factor by which a biological or enzymatic metabolic rate (such as whole-body [[VO2i]] or cerebral metabolic rate of oxygen, $CMRO_2$) changes for every $10^\circ\text{C}$ change in temperature.
- Provides the quantitative physiological foundation for [[Hypothermia Physiology]] and safe ischemic time estimation during [[Deep Hypothermic Circulatory Arrest]] (DHCA).
- **Organ- and age-specific differences:**
  - Cerebral $Q_{10}$ is higher than whole-body $Q_{10}$, meaning the brain's metabolic demand drops proportionally faster than somatic tissue during cooling—especially in neonates and infants undergoing [[Pediatric and Neonatal CPB]].
  - **Dual component of $CMRO_2$:** Basal cellular homeostasis ($\sim 40\%$ of normothermic $CMRO_2$) and synaptic/electrical activity ($\sim 60\%$ of normothermic $CMRO_2$). As temperature falls below $\sim 28^\circ\text{C}$ toward EEG isoelectricity ($\sim 18\text{--}20^\circ\text{C}$), synaptic activity ceases and $Q_{10}$ increases steeply before flattening at profound hypothermia.
- **Clinical application on CPB:** Guides target pump flow reduction at lower temperatures (balancing reduced [[VO2i]] against [[Goal-Directed Perfusion]] and [[DO2i]] safety margins) and determines when adjunctive [[Antegrade Cerebral Perfusion]] (ACP) or [[Retrograde Cerebral Perfusion]] (RCP) is required during circulatory arrest.

## Clinical Targets & Formulas
- **Core $Q_{10}$ Equations:**
  $$Q_{10} = \left(\frac{R_2}{R_1}\right)^{\frac{10}{T_2 - T_1}}$$
  $$R_2 = R_1 \cdot Q_{10}^{\frac{T_2 - T_1}{10}}$$
  - Where $R_1, R_2$ are metabolic rates ($VO_2$ or $CMRO_2$) at temperatures $T_1, T_2$ ($^\circ\text{C}$).
  - Equivalently, in logarithmic form:
    $$\log_{10}(Q_{10}) = \frac{10}{T_2 - T_1} \cdot \log_{10}\left(\frac{R_2}{R_1}\right)$$
- **Reference $Q_{10}$ Values:**
  - **Whole-body (adult):** $Q_{10} \approx 2.0\text{--}2.3$ ($\sim 7\%$ decrease in [[VO2i]] per $1^\circ\text{C}$ drop; halves every $10^\circ\text{C}$).
  - **Adult brain ($CMRO_2$):** $Q_{10} \approx 2.2\text{--}2.7$ (classic human McCullough data: $Q_{10} \approx 2.3$).
  - **Neonatal / infant brain ($CMRO_2$):** $Q_{10} \approx 3.0\text{--}3.6$ (steeper metabolic suppression during cooling).
- **Predicted Adult Cerebral $CMRO_2$ & Safe DHCA Duration (McCullough et al., $Q_{10} \approx 2.3$):**
  - **$37^\circ\text{C}$:** $100\%$ of baseline $CMRO_2$ (safe arrest $\sim 4\text{--}5\text{ min}$).
  - **$30^\circ\text{C}$:** $\sim 56\%$ of baseline $CMRO_2$ (safe arrest $\sim 9\text{ min}$).
  - **$25^\circ\text{C}$:** $\sim 37\%$ of baseline $CMRO_2$ (safe arrest $\sim 14\text{ min}$).
  - **$20^\circ\text{C}$:** $\sim 24\%$ of baseline $CMRO_2$ (safe arrest $\sim 21\text{ min}$).
  - **$18^\circ\text{C}$:** $\sim 21\%$ of baseline $CMRO_2$ (model-predicted safe arrest $\sim 24\text{--}25\text{ min}$; clinical threshold $\sim 30\text{ min}$ without adjuncts, with neurologic injury risk rising sharply $> 40\text{--}45\text{ min}$).
  - **$15^\circ\text{C}$:** $\sim 16\%$ of baseline $CMRO_2$ (safe arrest $\sim 31\text{ min}$).

## Pearls & Pitfalls
- **Hyperthermia asymmetry:** Because the $Q_{10}$ relationship is exponential, warming above $37^\circ\text{C}$ (e.g., $39^\circ\text{C}$) increases $CMRO_2$ by $\sim 15\text{--}20\%$ while simultaneously impairing [[Cerebral Autoregulation]]—strictly enforce arterial outlet $\le 37.0^\circ\text{C}$ per the [[Rewarming Protocol]].
- **Non-constant $Q_{10}$ across temperatures:** In practice, cerebral $Q_{10}$ is not strictly constant; it spikes around $20\text{--}28^\circ\text{C}$ as synaptic electrical activity extinguishes (EEG silence), then drops closer to $\sim 1.5\text{--}2.0$ below $18^\circ\text{C}$ where only basal membrane integrity metabolism remains.
- **EEG silence does not equal zero metabolism:** Even at $18^\circ\text{C}$ with electrocerebral silence on EEG, $\sim 15\text{--}20\%$ of baseline $CMRO_2$ persists—prolonged [[Deep Hypothermic Circulatory Arrest]] ($> 30\text{--}40\text{ min}$) still causes progressive ATP depletion and neuronal injury unless [[Antegrade Cerebral Perfusion]] is used.
- **High-yield ABCP calculation shortcut:** If $Q_{10} = 2.0$ and temperature drops by $10^\circ\text{C}$ ($37^\circ\text{C} \to 27^\circ\text{C}$), $VO_2$ drops to $50\%$; if it drops by $20^\circ\text{C}$ ($37^\circ\text{C} \to 17^\circ\text{C}$), $VO_2$ drops to $25\%$ ($0.5^2$).
- **Volatile anesthetics & barbiturates:** Agents like [[Isoflurane]], [[Sevoflurane]], and [[Propofol]] further suppress the synaptic component of $CMRO_2$ at normothermia and mild hypothermia, but offer minimal additional $CMRO_2$ reduction once deep hypothermia has already achieved EEG isoelectricity.
