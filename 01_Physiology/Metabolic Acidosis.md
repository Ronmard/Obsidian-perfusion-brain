---
domain: physiology
tags:
  - perfusion
  - abcp
  - acid-base
  - lactate
  - goal-directed-perfusion
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
---

# Metabolic Acidosis

## Overview
- **Metabolic Acidosis:** Primary acid-base disorder characterized by reduced arterial $\text{pH}$ ($< 7.35$) driven by decreased plasma $[\text{HCO}_3^-]$ ($< 22\text{ mEq/L}$), negative base excess ($\text{BE} < -2\text{ mEq/L}$), or reduced [[Strong Ion Difference]] (SID).
- **Two Major Mechanisms on CPB (Differentiated by Anion Gap):**
  - **High Anion Gap (Lactic Acidosis — Type A vs. Type B):**
    - *Type A (Hypoxic / Inadequate $\text{DO}_2$):* Anaerobic glycolysis when [[DO2i]] falls below the critical threshold ($\text{DO}_{2\text{crit}}$), regional malperfusion (mesenteric ischemia, aortic dissection, cannula malposition), or severe anemia/low pump flow (see [[Lactate Metabolism]]).
    - *Type B (Non-Hypoxic):* Epinephrine-induced $\beta_2$ aerobic glycolysis, hepatic clearance failure, or [[Cardiopulmonary Bypass SIRS & Hemodilution]].
  - **Normal Anion Gap (Hyperchloremic Metabolic Acidosis):**
    - Driven by high-chloride crystalloid primes ($0.9\%$ saline: $[\text{Cl}^-] = 154\text{ mEq/L}$, $\text{SID} = 0$), which narrows plasma [[Strong Ion Difference]] and increases free $\text{H}^+$ dissociation.
- **Physiologic Consequences:** Impaired myocardial contractility (acidemia decreases myofilament $\text{Ca}^{2+}$ sensitivity), catecholamine receptor downregulation (worsening [[Vasoplegic Syndrome]]), elevated [[Pulmonary Vascular Resistance]] (PVR), right-shifted oxyhemoglobin curve, and hyperkalemia shift in mineral acidosis (see [[Potassium Homeostasis]]).

## Clinical Targets & Formulas
- **[[Henderson-Hasselbalch Equation]]:**
  $$\text{pH} = 6.1 + \log_{10}\left(\frac{[\text{HCO}_3^-]}{0.03 \times P_a\text{CO}_2}\right)$$
- **Serum Anion Gap (AG) & Albumin Correction:**
  $$\text{AG} = [\text{Na}^+] - ([\text{Cl}^-] + [\text{HCO}_3^-]) \quad (\text{Normal: } 8\text{--}12\text{ mEq/L})$$
  $$\text{AG}_{\text{corrected}} = \text{AG}_{\text{observed}} + 2.5 \times (4.0 - \text{Albumin}_{\text{g/dL}})$$
  - Essential on CPB because hemodilution drops serum albumin ($\sim 2.0\text{ g/dL}$), masking a $5\text{ mEq/L}$ rise in unmeasured anions (lactate).
- **Winter's Formula (Expected Respiratory Compensation off CPB):**
  $$\text{Expected } P_a\text{CO}_2 = (1.5 \times [\text{HCO}_3^-]) + 8 \pm 2 \quad (\text{mmHg})$$
  - On CPB, sweep gas flow directly controls $P_a\text{CO}_2$ (see [[Alpha-Stat vs pH-Stat Blood Gas Management]]).
- **CPB [[Goal-Directed Perfusion (DO2i)]] Thresholds to Prevent Lactic Acidosis:**
  - **[[DO2i]]:** Maintain **$\ge 280\text{--}300\text{ mL/min/m}^2$** (critical $\text{DO}_{2i}$ threshold $\sim 260\text{--}272\text{ mL/min/m}^2$ below which [[Lactate Metabolism|lactate]] rises and [[Acute Kidney Injury on CPB]] risk spikes).
  - **[[SvO2]]:** Maintain **$\ge 70\text{--}75\%$** and **[[O2ER]] $< 25\text{--}30\%$**.
  - **Lactate:** Target **$< 2.0\text{ mmol/L}$** (intervention/investigation triggered if rising $> 2.5\text{--}3.0\text{ mmol/L}$).
- **[[Sodium Bicarbonate]] Correction (When Indicated):**
  - Target severe acidemia (**$\text{pH} < 7.15\text{--}7.20$** or $\text{BE} < -6\text{ to }-8\text{ mEq/L}$):
    $$\text{HCO}_3^- \text{ Deficit (mEq)} = 0.3 \times \text{Weight}_{\text{kg}} \times |\text{Base Excess}|$$
  - Give **half** ($50\%$) of calculated dose (typically $50\text{ mEq}$ bolus) and recheck arterial blood gas.

## Pearls & Pitfalls
- **Treat the Cause of Lactic Acidosis, Not the Number With Bicarbonate:** Rising lactate on CPB signals **inadequate tissue $\text{O}_2$ delivery** (low [[DO2i]], cannula malposition, occult dissection, or splanchnic ischemia)—first increase pump flow, raise hemoglobin/$\text{Hct}$, check venous saturation ([[SvO2]]), and inspect cannulae before reaching for [[Sodium Bicarbonate]].
- **[[Sodium Bicarbonate]] Generates $\text{CO}_2$ on the Oxygenator:** $\text{HCO}_3^- + \text{H}^+ \rightarrow \text{H}_2\text{CO}_3 \rightarrow \text{H}_2\text{O} + \text{CO}_2$; on CPB, temporarily increase oxygenator **sweep gas flow** to clear the $\text{CO}_2$ load, otherwise paradoxical intracellular respiratory acidosis occurs.
- **Avoid Normal Saline ($0.9\%\text{ NaCl}$) Priming:** Balanced crystalloids (e.g., Plasma-Lyte A, Normosol-R, Lactated Ringer's) have physiologic $[\text{Cl}^-]$ ($98\text{--}109\text{ mEq/L}$) and higher $\text{SID}$, preventing iatrogenic hyperchloremic metabolic acidosis and renal vasoconstriction.
- **Check Lactate + $\text{Cl}^-$ Together:** Hyperchloremic acidosis ($\text{AG} \le 12$, elevated $[\text{Cl}^-]$) is benignly dilutional/crystalloid-driven and responds well to [[Zero-Balance Ultrafiltration]] (ZBUF) with balanced bicarbonate-buffered replacement or cautious [[Sodium Bicarbonate]], whereas rising lactate demands immediate perfusion optimization.
- **Post-Rewarming "Washout" Acidosis:** During [[Rewarming Protocol]], reopening of previously vasoconstricted peripheral/splanchnic beds flushes accumulated lactate and $\text{H}^+$ into the central circulation—anticipate a transient drop in $\text{pH}$ and [[SvO2]] requiring increased pump flow and sweep gas adjustment.
