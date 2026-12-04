---
domain: hardware
tags:
  - perfusion
  - abcp
  - nirs
  - cerebral-oximetry
  - neuromonitoring
  - cerebral-perfusion
  - hardware
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Denault et al., A Proposed Algorithm for the Intraoperative Use of Brain Near-Infrared Spectroscopy (Semin Cardiothorac Vasc Anesth, 2007)"
  - "Murkin et al., Monitoring Brain Oxygen Saturation During Coronary Bypass Surgery (Anesth Analg, 2007)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Cerebral Oximetry

## Overview
- **Non-invasive, continuous near-infrared spectroscopy (NIRS) monitor** (e.g., Medtronic INVOS, Masimo O3, Edwards ForeSight, Nonin EQUANOX) that measures **regional cerebral oxygen saturation ($\text{rSO}_2$)** in the bilateral frontal cerebral cortex to detect cerebral oxygen supply–demand imbalance during cardiopulmonary bypass, [[Deep Hypothermic Circulatory Arrest|DHCA]], [[Antegrade Cerebral Perfusion|ACP]], and [[VA-ECMO Management and Weaning|VA-ECMO]].
- **Optical Physics & Spatial Resolution:**
  - Near-infrared light (**$700\text{--}1000\text{ nm}$**) penetrates skin, skull, and superficial frontal cortex ($1.5\text{--}2.5\text{ cm}$ depth) where oxyhemoglobin ($\text{HbO}_2$) and deoxyhemoglobin ($\text{HHb}$) exhibit distinct absorption spectra (around the $805\text{ nm}$ isosbestic point).
  - **Dual-Detector Spatial Subtraction:** Adhesive forehead sensors emit NIR light from an LED/laser diode to two photodetectors at different spacings:
    - **Shallow detector ($\approx 30\text{ mm}$):** Samples extracranial tissue (scalp/skull).
    - **Deep detector ($\approx 40\text{ mm}$):** Samples both extracranial tissue and superficial frontal cortex; subtracting the shallow signal isolates cortical $\text{rSO}_2$.
- **Venous-Weighted Vascular Bed:** Unlike pulse oximetry ($\text{SpO}_2$), NIRS does **not** require pulsatile flow—making it ideal for **non-pulsatile CPB** and **[[Deep Hypothermic Circulatory Arrest|DHCA]]**. Because cortical microcirculation is predominantly venous, $\text{rSO}_2$ reflects a **$\approx 70\text{--}75\%$ venous / $25\text{--}30\%$ arterial** hemoglobin saturation weighted average (a regional surrogate for cerebral [[SvO2]] and [[O2ER]]).
- **Clinical Applications:** Real-time detection of **[[Arterial Cannulae|arterial cannula]] malposition** (e.g., innominate/carotid selective flow or obstruction), **[[Aortic Dissection on CPB]]**, **[[Venous Cannulae|SVC venous cannula]] obstruction** (cerebral venous congestion), **unilateral failure of [[Antegrade Cerebral Perfusion]]** (incomplete [[Cerebral Circulation & Circle of Willis|Circle of Willis]]), **[[Differential Hypoxemia Management|Harlequin Syndrome]]** on peripheral VA-ECMO, and somatic/renal or distal-limb perfusion monitoring (when sensors are placed on the flank or calf).

## Clinical Targets & Formulas
- **Modified Beer-Lambert Law (Optical Absorption in Tissue):**
  $$A = \log_{10}\!\left(\frac{I_0}{I}\right) = \varepsilon \cdot c \cdot L \cdot \text{DPF} + G$$
  - $\varepsilon$ = molar extinction coefficient; $c$ = chromophore concentration ($\text{HbO}_2$, $\text{HHb}$); $L$ = optode spacing; $\text{DPF}$ = differential pathlength factor; $G$ = geometry/scattering loss.
- **Regional Cerebral Oxygen Saturation ($\text{rSO}_2$):**
  $$\text{rSO}_2 = \frac{[\text{HbO}_2]}{[\text{HbO}_2] + [\text{HHb}]} \times 100\%$$
  - Physiologically weighted as $\text{rSO}_2 \approx 0.75 \cdot \text{S}_{\text{v,cerebral}}\text{O}_2 + 0.25 \cdot \text{SaO}_2$.
- **Normal Baseline & Clinical Action Thresholds:**
  - **Normal Awake Room-Air Baseline:** **$60\text{--}75\%$** (typically lower in elderly, anemic, or heart-failure patients; **always establish awake pre-induction baseline**).
  - **Desaturation Intervention Threshold (Denault / Murkin Criteria):**
    - **Relative drop $\ge 20\%$ below baseline**, **OR**
    - **Absolute $\text{rSO}_2 < 50\%$** (critical ischemia threshold **$< 40\%$** or $> 25\%$ drop from baseline).
  - **Inter-Hemispheric Asymmetry Alert:** Side-to-side difference **$> 10\text{--}15\%$** warrants immediate evaluation for cannula malposition, carotid stenosis/dissection, or incomplete [[Cerebral Circulation & Circle of Willis|Circle of Willis]] during unilateral [[Antegrade Cerebral Perfusion]].
- **Stepwise Rescue Algorithm for $\text{rSO}_2$ Desaturation on CPB (Denault Protocol):**
  1. **Check Head/Neck Position & Cannulae:** Verify no SVC/venous outflow obstruction (high CVP), kinked carotid, or malpositioned arterial cannula; rule out [[Aortic Dissection on CPB]].
  2. **Optimize [[Mean Arterial Pressure|MAP]] & Pump Flow:** Increase CPB flow (check [[DO2i]]) and raise MAP above lower limit of [[Cerebral Autoregulation]] (e.g., $\ge 65\text{--}75\text{ mmHg}$).
  3. **Optimize $\text{PaCO}_2$ & $\text{PaO}_2$:** Raise $\text{PaCO}_2$ to **$40\text{--}45\text{ mmHg}$** (reverses hypocapnic cerebral vasoconstriction; check [[Alpha-Stat vs pH-Stat Blood Gas Management]]) and verify $\text{FiO}_2$ / $\text{PaO}_2$.
  4. **Correct Hemodilution / Anemia:** Increase $\text{Hb}$ (e.g., [[Hemoconcentrator|ultrafiltration]] or PRBC transfusion if $\text{Hb} < 7\text{--}8\text{ g/dL}$).
  5. **Reduce Cerebral Metabolic Rate ($\text{CMRO}_2$):** Deepen anesthesia (propofol/volatile), rule out light anesthesia or seizure, and cool if indicated ([[Hypothermia Physiology]]).

## Pearls & Pitfalls
- **Trend Monitor Over Absolute Number:** Different NIRS manufacturers use proprietary arterial:venous weighting ratios ($70:30$ vs. $75:25$) and calibration algorithms, producing absolute readings that vary by **$5\text{--}10\%$** across brands—always trend against the patient's **awake pre-induction room-air baseline**.
- **Unilateral Drop During [[Antegrade Cerebral Perfusion|ACP]] = Incomplete [[Cerebral Circulation & Circle of Willis|Circle of Willis]]:** During right axillary unilateral ACP, an abrupt drop in **left** $\text{rSO}_2$ ($> 15\text{--}20\%$ below baseline or asymmetry $> 15\%$) signals inadequate collateral flow across the anterior/posterior communicating arteries—immediately notify the surgeon to convert to **bilateral ACP**.
- **Chromophore & Pigment Interference:** **[[Methylene Blue]]**, **[[Hydroxocobalamin]]**, indocyanine green, **hyperbilirubinemia** (jaundice $\text{bilirubin} > 10\text{ mg/dL}$), **methemoglobinemia**, and **carboxyhemoglobinemia** alter NIR light absorption and cause sudden, artifactual $\text{rSO}_2$ drops or false elevations.
- **Regional Blind Spot (Frontal Cortex Only):** Forehead sensors interrogate only a small superficial volume of the **anterior/middle cerebral artery watershed** ($\approx 2\text{ cm}$ deep); normal bilateral $\text{rSO}_2$ does **not** exclude posterior circulation (vertebrobasilar), deep subcortical, or focal embolic strokes.
- **Somatic / Distal Limb NIRS on Peripheral VA-ECMO:** Placing an additional NIRS sensor on the **cannulated femoral limb** (calf) provides continuous early warning of distal limb ischemia (trigger: limb $\text{rSO}_2 < 50\%$ or $> 15\text{--}20\%$ lower than the contralateral leg), prompting placement or flow check of a **distal perfusion cannula (DPC)**.
