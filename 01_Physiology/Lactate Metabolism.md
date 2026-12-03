---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - metabolism
  - acid-base
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Ranucci M, et al. Hyperlactatemia during cardiopulmonary bypass: determinants and impact on postoperative outcome. Crit Care. 2006."
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Lactate Metabolism

## Overview
- End-product of **anaerobic glycolysis**, formed when pyruvate is reduced to lactate by **lactate dehydrogenase (LDH)** in the cytosol to regenerate $\text{NAD}^+$ from $\text{NADH}$, permitting continued ATP generation ($2\text{ ATP}$ per glucose vs. $36\text{--}38\text{ ATP}$ via aerobic oxidative phosphorylation).
- **Primary metabolic clearance:** ~70% hepatic via the **Cori cycle** (gluconeogenesis from lactate back to glucose) and ~20–30% renal cortex and myocardium (myocytes utilize lactate as a preferred aerobic substrate when perfused).
- **Classification of Hyperlactatemia (Cohen & Woods):**
  - **Type A (Hypoxic / Dysoxic):** Tissue hypoperfusion or inadequate oxygen delivery ([[DO2i]] falling below the critical threshold $DO_{2\text{crit}}$, low [[Cardiac Output and Cardiac Index]], severe hemodilution, [[Vasoplegic Syndrome]], microcirculatory shunting, or [[Venous Line Obstruction or Chattering]]).
  - **Type B (Non-Hypoxic):** Impaired cellular utilization, accelerated aerobic glycolysis, or decreased clearance despite adequate [[DO2i]]—commonly driven on CPB by **$\beta_2$-adrenergic stimulation** ([[Epinephrine]] infusion activating $\text{Na}^+/\text{K}^+$-ATPase and glycogenolysis), **hyperglycemia**, **hepatic dysfunction/congestion**, **thiamine deficiency**, or **mitochondrial uncoupling** (e.g., cyanide toxicity from [[Sodium Nitroprusside]]).
- **CPB Clinical Role:** Serial arterial lactate is a core biomarker of **occult tissue hypoperfusion** during [[Goal-Directed Perfusion]] and [[VA-ECMO Management and Weaning]]; hyperlactatemia on CPB is an independent predictor of [[Acute Kidney Injury on CPB]], prolonged mechanical ventilation, and postoperative mortality.

## Clinical Targets & Formulas
- **Lactate Dehydrogenase (LDH) Equilibrium:**
  $$\text{Pyruvate} + \text{NADH} + H^+ \xleftrightarrow{\text{LDH}} \text{Lactate} + \text{NAD}^+$$
- **Normal Lactate-to-Pyruvate ($L/P$) Ratio:**
  $$\frac{[\text{Lactate}]}{[\text{Pyruvate}]} \approx 10:1$$
  - **$L/P > 20:1$:** Indicates true cellular hypoxia / elevated cytosolic $\text{NADH}/\text{NAD}^+$ ratio (**Type A**).
  - **$L/P \approx 10:1$ with elevated lactate:** Indicates accelerated glycolysis or reduced clearance without dysoxia (**Type B**).
- **Clinical Thresholds:**
  - **Normal arterial lactate:** $0.5\text{--}1.6\text{ mmol/L}$ ($4.5\text{--}14.4\text{ mg/dL}$).
  - **Hyperlactatemia:** $> 2.0\text{ mmol/L}$.
  - **Significant CPB hyperlactatemia (risk threshold for AKI & morbidity):** $> 3.0\text{--}4.0\text{ mmol/L}$ (peak CPB lactate $> 3\text{ mmol/L}$ strongly correlates with nadir [[DO2i]] $< 260\text{--}280\text{ mL/min/m}^2$).
  - **Lactic acidosis:** Lactate $> 4.0\text{--}5.0\text{ mmol/L}$ accompanied by arterial $\text{pH} < 7.35$ and elevated anion gap.
- **Lactate Clearance Rate (Resuscitation / ECMO Metric):**
  $$\text{Lactate Clearance (\%)} = \frac{\text{Lactate}_{\text{initial}} - \text{Lactate}_{\text{follow-up}}}{\text{Lactate}_{\text{initial}}} \times 100$$
  - Target $> 10\text{--}20\%$ clearance every $2\text{--}4\text{ hours}$ after initiating [[VA-ECMO Management and Weaning]] or correcting low [[DO2i]].

## Pearls & Pitfalls
- **Lactate is a lagging indicator:** Unlike [[DO2i]], [[SvO2]], [[O2ER]], and [[VCO2i]] (which respond within seconds to minutes), serum lactate rises **15–30 minutes after** an episode of tissue hypoperfusion and peaks during [[Rewarming Protocol]] ("washout" from previously vasoconstricted or hypoperfused capillary beds).
- **High [[SvO2]] does not rule out lactic acidosis:** Microcirculatory shunting, [[Vasoplegic Syndrome]], hypothermia-induced left shift of the [[Oxyhemoglobin Dissociation Curve]], or [[Sodium Nitroprusside]] cyanide toxicity can produce normal/high [[SvO2]] alongside rapidly rising lactate.
- **Epinephrine-induced Type B hyperlactatemia:** High-dose [[Epinephrine]] during [[Weaning and Separation from CPB]] frequently causes a transient lactate spike ($3\text{--}6\text{ mmol/L}$) with hyperglycemia via $\beta_2$-mediated aerobic glycolysis; evaluate alongside [[DO2i]], [[SvO2]], urine output, and base excess rather than reflexively escalating inotropes.
- **Exogenous lactate sources:** Large volumes of **Lactated Ringer's** in the prime (see [[Circuit Priming and Debubbling]]) or older stored **PRBCs** (which accumulate $15\text{--}30\text{ mmol/L}$ of lactate during storage) can mildly elevate baseline lactate, though sustained rises $> 3\text{ mmol/L}$ still warrant evaluation for hypoperfusion or hepatic impairment.
- **Correct the cause, not the number:** Treating Type A lactic acidosis with [[Sodium Bicarbonate]] buffers pH temporarily but generates $CO_2$ (worsening intracellular acidosis unless sweep gas is increased) and does not restore cellular $O_2$ delivery; prioritize raising pump flow, optimizing Hct, or correcting [[Malpositioned Venous Cannula]] / regional ischemia.
