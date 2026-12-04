---
domain: hardware
tags:
  - perfusion
  - abcp
  - inline-blood-gas
  - cdi
  - blood-gas-monitoring
  - svo2
  - goal-directed-perfusion
  - hardware
  - circuitry
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Inline Blood Gas Monitor

## Overview
- **Continuous, real-time optical blood-parameter monitoring system** (e.g., Terumo CDI 500/550, LivaNova B-Capta) integrated into the CPB arterial and venous lines to provide beat-to-beat visibility of $\text{pH}$, $\text{PaCO}_2$, $\text{PaO}_2$, $\text{K}^+$, temperature, [[SvO2]], $\text{Hct}$/$\text{Hb}$, and derived [[Goal-Directed Perfusion]] indices ([[DO2i]], [[VO2i]], [[O2ER]]).
- **Dual-Sensor Optical Architecture:**
  - **Arterial Shunt Sensor (Fluorescence Optodes):** A disposable micro-cuvette placed on a small post-oxygenator shunt line returning to the [[Hard-Shell Venous Reservoir]]:
    - **$\text{PO}_2$:** Measured via **oxygen fluorescence quenching** (higher $\text{PO}_2$ reduces fluorophore luminescence).
    - **$\text{pH}$ & $\text{PCO}_2$:** Measured via $[\text{H}^+]$-sensitive fluorescent dyes ($\text{PCO}_2$ diffuses across a gas-permeable membrane into an isolated buffered dye matrix).
    - **$\text{K}^+$:** Measured via an ion-selective chromoionophore optical sensor.
    - **Temperature:** Integrated thermistor enables real-time [[Alpha-Stat vs pH-Stat Blood Gas Management]] temperature correction.
  - **Venous Line Sensor (Optical Reflectance Spectrophotometry):** Non-invasive cuvette spliced directly into the main venous line using multi-wavelength LED reflectance (Beer-Lambert principle) to measure continuous **[[SvO2]]**, **$\text{Hct}$**, and estimated **$\text{Hb}$**.
- **Clinical Value:** Enables immediate titration of [[Gas Blender and Vaporizer]] sweep gas and $\text{FiO}_2$, real-time [[DO2i]] management to prevent [[Acute Kidney Injury on CPB]], and rapid early detection of [[Oxygenator Gas Supply Failure]] or [[Severe Hyperkalemia on CPB]].

## Clinical Targets & Formulas
- **Stern-Volmer Equation (Optical $\text{PO}_2$ Fluorescence Quenching):**
  $$\frac{I_0}{I} = 1 + K_{\text{SV}} \cdot \text{PO}_2$$
  - $I_0$ = fluorescence intensity in anoxic medium; $I$ = measured intensity; $K_{\text{SV}}$ = Stern-Volmer quenching constant.
- **Continuous Derived [[Goal-Directed Perfusion]] Equations:**
  $$\text{DO}_2\text{i} = \text{CI} \times \left(1.34 \times \text{Hb} \times \text{SaO}_2 + 0.0031 \times \text{PaO}_2\right) \times 10$$
  $$\text{VO}_2\text{i} = \text{CI} \times \left(1.34 \times \text{Hb} \times (\text{SaO}_2 - \text{SvO}_2)\right) \times 10$$
- **Standard CPB Targets Monitored Inline:**
  - **$\text{PaO}_2$:** **$150\text{--}250\text{ mmHg}$** (avoid severe hyperoxia $> 300\text{ mmHg}$ and hypoxia $< 100\text{ mmHg}$).
  - **$\text{PaCO}_2$:** **$35\text{--}45\text{ mmHg}$** (aligned with [[Alpha-Stat vs pH-Stat Blood Gas Management]]).
  - **Arterial $\text{pH}$:** **$7.35\text{--}7.45$**.
  - **Mixed Venous [[SvO2]]:** **$\ge 70\text{--}75\%$** (minimum $\ge 65\%$ normothermic; $> 80\text{--}85\%$ during deep hypothermia).
  - **Critical [[DO2i]]:** Maintain **$> 270\text{--}280\text{ mL/min/m}^2$** during normothermic adult CPB.
  - **Arterial Shunt Flow:** Requires **$\approx 35\text{--}100\text{ mL/min}$** continuous flow through the shunt sensor for accurate response time.
- **Calibration Protocol:**
  - **Pre-Bypass:** Two-point **dry gas calibration** of the arterial shunt optode prior to wetting/priming.
  - **In-Vivo Recalibration:** Perform a 1-point **"store/recall" calibration** against a benchtop arterial/venous blood gas analyzer within **$5\text{--}15\text{ min}$** of [[Initiation of Cardiopulmonary Bypass]], and re-verify every **$30\text{--}60\text{ min}$** or after major $\text{Hct}$/temperature shifts.

## Pearls & Pitfalls
- **Benchtop Verification Is Mandatory (Optical Drift):** Optodes drift due to photobleaching, fibrin/protein coating, and temperature swings. Never execute major sweep-gas, [[Potassium Homeostasis|potassium]], or transfusion interventions based on an unexpected inline outlier without confirming via benchtop blood gas analysis.
- **Dye & Ambient-Light Interference on [[SvO2]] / $\text{Hct}$:** Administering **[[Methylene Blue]]** (strong $660\text{ nm}$ red-light absorbance), **[[Hydroxocobalamin]]**, or indocyanine green—or exposing an unshielded venous cuvette to intense OR lights—produces sudden, false drops in displayed [[SvO2]] and erroneous $\text{Hct}$ readings.
- **Stagnant or Clotted Arterial Shunt Line:** If the arterial shunt stopcock is accidentally left closed, kinked, or thrombosed, blood stagnates in the sensor cuvette and displayed $\text{pH}/\text{PaO}_2/\text{PaCO}_2$ either freezes or drifts progressively acidotic/hypoxic while actual patient blood gas is normal—always verify visible flow through the shunt line.
- **Temperature-Correction Mode Mismatch:** Confirm the console is set to the intended mode ([[Alpha-Stat vs pH-Stat Blood Gas Management]]). Reading a temperature-corrected $\text{pH}$ during $28^\circ\text{C}$ hypothermia as if it were uncorrected leads to inappropriate sweep-gas changes and iatrogenic acid-base derangement.
- **Fastest Alarm for [[Oxygenator Gas Supply Failure]]:** An abrupt decline in inline $\text{PaO}_2$ (e.g., $220 \rightarrow < 80\text{ mmHg}$ in $< 60\text{ s}$) paired with rising $\text{PaCO}_2$ is the earliest indicator of a disconnected sweep line, empty $\text{O}_2$ source, or failing [[Hollow-Fiber Membrane Oxygenator]]—immediately inspect the [[Gas Blender and Vaporizer]] and gas tubing.
