---
domain: physiology
tags:
  - perfusion
  - abcp
  - acid-base
  - blood-gas
  - physiology
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "West's Respiratory Physiology: The Essentials, 11th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Henderson-Hasselbalch Equation

## Overview
- **Henderson-Hasselbalch Equation:** Fundamental clinical acid-base equation describing arterial blood $\text{pH}$ as a function of the **bicarbonate–carbonic acid buffer system**, linking the metabolic component ($[\text{HCO}_3^-]$) in the numerator to the respiratory component (dissolved $\text{CO}_2$, proportional to $\text{PaCO}_2$) in the denominator.
- **Buffer Equilibrium (catalyzed by carbonic anhydrase):**
  $$\text{CO}_2 + \text{H}_2\text{O} \rightleftharpoons \text{H}_2\text{CO}_3 \rightleftharpoons \text{H}^+ + \text{HCO}_3^-$$
- **Perfusion Control on CPB:**
  - **Denominator ($\text{PaCO}_2$):** Directly controlled via **sweep gas flow** across the [[Hollow-Fiber Membrane Oxygenator]] using the [[Gas Blender and Vaporizer]] (and optional $\text{CO}_2$ addition during [[Alpha-Stat vs pH-Stat Blood Gas Management|pH-Stat]] cooling).
  - **Numerator ($[\text{HCO}_3^-]$):** Managed via [[Sodium Bicarbonate]] buffering, [[Zero-Balance Ultrafiltration]] (ZBUF), balanced crystalloid priming (avoiding excessive $0.9\%$ NaCl), and maintaining adequate [[DO2i]] to prevent anaerobic [[Lactate Metabolism]].
- **Relationship to Modern Acid-Base Theory:** While Henderson-Hasselbalch is the clinical standard for rapid bedside blood gas interpretation, it does not directly model non-volatile weak acids (albumin, phosphate) or strong electrolyte shifts—which are explained by the Stewart physicochemical model (see [[Strong Ion Difference]]).

## Clinical Targets & Formulas
- **Henderson-Hasselbalch Equation (at $37^\circ\text{C}$):**
  $$\text{pH} = \text{p}K_a + \log_{10}\left(\frac{[\text{HCO}_3^-]}{\alpha \times \text{PaCO}_2}\right) = 6.1 + \log_{10}\left(\frac{[\text{HCO}_3^-]}{0.03 \times \text{PaCO}_2}\right)$$
  - $\text{p}K_a = 6.1$ (dissociation constant of carbonic acid at $37^\circ\text{C}$).
  - $\alpha = 0.03\text{ mmol/L/mmHg}$ ($\text{CO}_2$ solubility coefficient in plasma at $37^\circ\text{C}$).
- **Normal $20:1$ Buffer Ratio:**
  - At $[\text{HCO}_3^-] = 24\text{ mEq/L}$ and $\text{PaCO}_2 = 40\text{ mmHg}$ (dissolved $\text{CO}_2 = 0.03 \times 40 = 1.2\text{ mmol/L}$):
    $$\text{pH} = 6.1 + \log_{10}\left(\frac{24}{1.2}\right) = 6.1 + \log_{10}(20) = 6.1 + 1.30 = 7.40$$
- **Kassirer-Bleich Equation (Non-Logarithmic $[\text{H}^+]$ Check):**
  $$[\text{H}^+] \ (\text{nmol/L}) = 24 \times \frac{\text{PaCO}_2}{[\text{HCO}_3^-]}$$
  - Normal $[\text{H}^+] = 40\text{ nmol/L}$ at $\text{pH} = 7.40$.
- **Normal Arterial Blood Gas Targets (at $37^\circ\text{C}$ / Alpha-Stat):**
  - $\text{pH}$: **$7.35\text{--}7.45$**
  - $\text{PaCO}_2$: **$35\text{--}45\text{ mmHg}$**
  - $[\text{HCO}_3^-]$: **$22\text{--}26\text{ mEq/L}$**
  - Base Excess ($\text{BE}$): **$-2\text{ to }+2\text{ mEq/L}$**
- **Acute Respiratory $\text{pH}$ Shift Rule:**
  - Every **$10\text{ mmHg}$ increase** in $\text{PaCO}_2$ acutely lowers $\text{pH}$ by **$\sim 0.08$** (and raises $[\text{HCO}_3^-]$ by $\sim 1\text{ mEq/L}$).
  - Every **$10\text{ mmHg}$ decrease** in $\text{PaCO}_2$ acutely raises $\text{pH}$ by **$\sim 0.08\text{--}0.10$**.
- **[[Sodium Bicarbonate]] Base Deficit Replacement Formula:**
  $$\text{NaHCO}_3 \ (\text{mEq}) = 0.3 \times \text{Weight (kg)} \times |\text{Base Deficit (mEq/L)}|$$
  - Standard practice: administer **half** the calculated dose initially, then recheck blood gas.
- **Hypothermia Solubility Effect (Rosenthal Factor; see [[Hypothermia Physiology]]):**
  - As blood cools, $\text{CO}_2$ solubility ($\alpha$) rises, decreasing $\text{PaCO}_2$ by **$\sim 4.4\%\text{ per }^\circ\text{C}$** and increasing closed-system blood $\text{pH}$ by **$\sim 0.0147\text{ units per }^\circ\text{C}$** drop.

## Pearls & Pitfalls
- **Blood gas analyzers calculate $[\text{HCO}_3^-]$ — they do not measure it directly:** Standard blood gas machines and [[Inline Blood Gas Monitor]]s measure $\text{pH}$ and $\text{PaCO}_2$ at **$37^\circ\text{C}$** and derive $[\text{HCO}_3^-]$ via the Henderson-Hasselbalch equation; "temperature-corrected" (pH-stat) values are algorithmic conversions.
- **Ratio governs $\text{pH}$, not absolute values:** Maintaining a $20:1$ ratio yields $\text{pH} = 7.40$ even when both $[\text{HCO}_3^-]$ and $\text{PaCO}_2$ are abnormal (e.g., compensated metabolic acidosis or chronic hypercapnia).
- **Avoid reflexive [[Sodium Bicarbonate]] for lactic acidosis:** Buffering $\text{H}^+$ with $\text{HCO}_3^-$ generates $\text{CO}_2$; if oxygenator sweep gas is not increased to eliminate it, $\text{CO}_2$ diffuses into cells and causes **paradoxical intracellular acidosis**, hypernatremia, and a left shift of the [[Oxyhemoglobin Dissociation Curve]]. Always correct low [[DO2i]] first.
- **Pair with Anion Gap and [[Strong Ion Difference]]:** Henderson-Hasselbalch alone cannot separate hyperchloremic (prime-induced) acidosis from lactic acidosis or adjust for CPB hemodilution of albumin. Calculate **Anion Gap** ($\text{AG} = [\text{Na}^+] - ([\text{Cl}^-] + [\text{HCO}_3^-])$, normal $8\text{--}12\text{ mEq/L}$) and correct for hypoalbuminemia:
  $$\text{Corrected AG} = \text{Measured AG} + 2.5 \times (4.0 - \text{Albumin g/dL})$$
- **Over-sweeping $\text{CO}_2$ risks cerebral ischemia:** Driving $\text{PaCO}_2 < 30\text{ mmHg}$ to mask metabolic acidosis induces cerebral vasoconstriction (see [[Cerebral Autoregulation]]) and shifts the [[Oxyhemoglobin Dissociation Curve]] leftward, reducing tissue $\text{O}_2$ offloading.
