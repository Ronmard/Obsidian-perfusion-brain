---
domain: technique
tags:
  - perfusion
  - abcp
  - goal-directed-perfusion
  - gdp
  - do2i
  - aki-prevention
  - cpb-conduct
  - technique
status: verified
sources:
  - "Ranucci M, et al. Goal-directed perfusion to reduce acute kidney injury: A randomized trial (GIFT). J Thorac Cardiovasc Surg. 2018;156(5):1918-1927."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (Ann Thorac Surg, 2021)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Goal-Directed Perfusion

## Overview
- Proactive, real-time CPB conduct protocol that continuously titrates **pump flow ($Q$)**, **hematocrit/hemoglobin**, **oxygenation**, and **metabolic demand** to maintain **indexed oxygen delivery ([[DO2i]])** above the critical anaerobic threshold throughout bypass (Class I, Level of Evidence A recommendation in the 2024 EACTS/EACTAIC/EBCP guidelines to reduce **[[Acute Kidney Injury on CPB]]**; see [[Goal-Directed Perfusion (DO2i)]] for underlying physiology).
- Replaces static BSA-derived pump flow ($2.2\text{--}2.4\text{ L/min/m}^2$) with dynamic, individualized perfusion targeting end-organ aerobic metabolism—particularly protecting the hypoxia-sensitive renal medulla, gut, and brain.
- **Required Monitoring & Hardware Integration:**
  - Continuous **[[Inline Blood Gas Monitor]]** (e.g., CDI 550 / Spectrum M4) providing live Hb/Hct, $S_aO_2$, $P_aO_2$, and **[[SvO2]]**, linked directly to the arterial pump flowmeter and patient BSA to display live **$DO_2i$** and **$DO_2i / VCO_2i$**.
  - Oxygenator exhaust **capnography** to calculate continuous **[[VCO2i]]** (carbon dioxide production) for early detection of anaerobic metabolism.
  - Adjunct perfusion monitors: **[[Cerebral Oximetry|NIRS]]**, serial arterial **[[Lactate Metabolism|lactate]]**, and urine output.
- **Stepwise Clinical Execution Algorithm (Defending $DO_2i$):**
  1. **Pre-CPB Optimization (Minimize Hemodilution):** Use miniaturized circuits, **[[Retrograde Autologous Priming|RAP]]**, **[[Venous Antegrade Priming|VAP]]**, and **[[Acute Normovolemic Hemodilution|ANH]]** (when baseline Hb permits) to preserve on-bypass Hb/Hct.
  2. **First-Line Intervention — Increase Pump Flow ($Q$):** Dynamically raise arterial pump flow (often to $\text{CI} = 2.5\text{--}3.0\text{ L/min/m}^2$) within safe [[Arterial Cannulae]] pressure limits ($< 250\text{ mmHg}$) whenever hemodilution reduces $C_aO_2$. Optimize venous drainage (adjust table height, cannula position, or engage **[[Vacuum-Assisted Venous Drainage|VAVD]]**).
  3. **Second-Line Intervention — Concentrate Blood Volume:** Initiate **[[Conventional Ultrafiltration|CUF]]** via [[Hemoconcentrator]] when reservoir volume allows, and minimize unnecessary crystalloid additions/cardioplegia dilution.
  4. **Third-Line Intervention — Reduce Metabolic Demand ([[VO2i]]):** Deepen anesthesia/neuromuscular blockade, verify normothermia (avoid hyperthermia), or apply mild hypothermia ($32\text{--}34^\circ\text{C}$) if clinically appropriate ([[Hypothermia Physiology]]).
  5. **Fourth-Line Intervention — PRBC Transfusion:** Transfuse packed red blood cells **only** when maximal safe pump flow and hemoconcentration cannot maintain $DO_2i \ge 270\text{--}280\text{ mL/min/m}^2$ (or if $\text{Hb} < 7.0\text{--}7.5\text{ g/dL}$ with declining $S_vO_2$ / rising lactate).

## Clinical Targets & Formulas
- **Live $DO_2i$ & Required Flow Index ($Q_i$):**
  $$DO_2i = Q_i \times \left[(1.34 \times \text{Hb} \times S_aO_2) + (0.0031 \times P_aO_2)\right] \times 10$$
  $$Q_i\ (\text{L/min/m}^2) = \frac{DO_2i_{\text{target}}}{\left[(1.34 \times \text{Hb} \times S_aO_2) + (0.0031 \times P_aO_2)\right] \times 10}$$
- **Indexed $CO_2$ Production ([[VCO2i]] from Oxygenator Exhaust):**
  $$VCO_2i\ (\text{mL/min/m}^2) = \frac{\text{Sweep Gas Flow (mL/min)} \times F_eCO_2}{\text{BSA (m}^2\text{)}}$$
- **Operational GDP Targets (Normothermic / Mild Hypothermic Adult CPB):**
  - **Target $DO_2i$:** **$\ge 280\text{--}300\text{ mL/min/m}^2$** (strictly avoid nadir / cumulative time below critical threshold **$DO_2i_{\text{crit}} = 262\text{--}272\text{ mL/min/m}^2$**).
  - **$DO_2i / VCO_2i$ Ratio:** **$> 5.0$** (values $< 5.0$ indicate anaerobic buffering of lactic acid and impending hyperlactatemia).
  - **$VCO_2i$:** **$< 60\text{ mL/min/m}^2$** (spikes during rewarming or inadequate anesthesia demand immediate flow increase).
  - **[[SvO2]] & [[O2ER]]:** $S_vO_2 \ge 70\text{--}75\%$ and $O_2ER < 30\%$.
  - **[[Mean Arterial Pressure|MAP]]:** **$50\text{--}80\text{ mmHg}$** (higher target $65\text{--}75\text{ mmHg}$ in chronic hypertension or renal/cerebrovascular disease, achieved *after* confirming adequate $DO_2i$).
  - **Pediatric GDP Thresholds:** Higher metabolic demand requires **$DO_2i \ge 340\text{--}360\text{ mL/min/m}^2$** (neonates/infants often $\ge 350\text{--}400\text{ mL/min/m}^2$ at normothermia).

## Pearls & Pitfalls
- **Area Under the Curve (AUC) Matters Most:** Postoperative AKI correlates not just with the lowest single $DO_2i$ nadir, but with the **cumulative duration and depth** spent below $270\text{ mL/min/m}^2$—respond immediately to downward trends rather than waiting for lactate to rise.
- **Rewarming Is the Highest-Risk GDP Window:** During [[Rewarming Protocol]], $VO_2i$ and $VCO_2i$ surge rapidly via the [[Q10 Temperature Coefficient]] while hematocrit is often at its nadir—proactively increase pump flow and verify $DO_2i \ge 300\text{ mL/min/m}^2$ *before* reaching normothermia.
- **Avoid "Pressure-Only" Thinking:** Raising [[Mean Arterial Pressure|MAP]] with [[Phenylephrine]] or [[Norepinephrine]] while $DO_2i < 270\text{ mL/min/m}^2$ masks hypoperfusion and can worsen renal medullary ischemia. Always fix **flow and $DO_2i$ first**, then titrate vascular tone.
- **Verify Inline Sensor Calibration:** Optical Hb/Hct sensors drift after acute prime dilution, cardioplegia boluses, or temperature shifts; cross-check against laboratory blood gas whenever $DO_2i$ approaches the $280\text{ mL/min/m}^2$ decision threshold.
- **Troubleshoot Venous Return Early:** When pump flow cannot be increased to defend $DO_2i$, the root cause is usually [[Inadequate Venous Return]] or a [[Malpositioned Venous Cannula]]—communicate with the surgeon to optimize venous drainage before resorting to PRBC transfusion.
