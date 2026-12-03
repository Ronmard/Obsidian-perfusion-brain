---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - vasoplegia
  - nitric-oxide-inhibitor
  - rescue-therapy
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Levin et al., Methylene Blue for Vasoplegic Syndrome (Ann Thorac Surg, 2004)"
  - "Busse et al., Vasoplegic Syndrome in Cardiac Surgery (Crit Care Med, 2020)"
---

# Methylene Blue

## Overview
- **Methylene Blue (methylthioninium chloride):** Thiazine dye belonging to [[Refractory Vasoplegia Rescue and Nitric Oxide Modulators]], used as a **non-catecholamine rescue therapy** for catecholamine-refractory **[[Vasoplegic Syndrome]]** (and FDA-approved first-line treatment for acquired methemoglobinemia).
- **Mechanism of Action in Vasoplegia:**
  - **Inhibits Soluble Guanylate Cyclase (sGC):** Blocks the **nitric oxide (NO)–cGMP pathway** by directly inhibiting sGC (and competing with NO at its heme binding site), preventing conversion of GTP to cyclic GMP (cGMP) in vascular smooth muscle.
  - **Inhibits Inducible Nitric Oxide Synthase (iNOS):** Attenuates excess inflammatory NO synthesis triggered by **[[Systemic Inflammatory Response Syndrome|SIRS on CPB]]**.
  - **Restores Vascular Smooth Muscle Tone:** Lowering intracellular cGMP prevents smooth muscle relaxation and restores responsiveness to endogenous and exogenous catecholamines ([[Norepinephrine]], [[Epinephrine]], [[Phenylephrine]]) and [[Vasopressin]].
- **Mechanism in Methemoglobinemia:** Reduced by NADPH-methemoglobin reductase (requiring **G6PD**) to **leukomethylene blue**, which donates an electron to reduce ferric hemoglobin ($\text{Fe}^{3+}$) back to functional oxygen-carrying ferrous hemoglobin ($\text{Fe}^{2+}$).
- **Clinical Role in Cardiac Surgery & Perfusion:**
  - **Key rescue agent in the [[Refractory Vasoplegia Algorithm]]** when high-dose [[Norepinephrine]] ($> 0.25\text{--}0.5\text{ mcg/kg/min}$) + [[Vasopressin]] ($0.03\text{--}0.04\text{ U/min}$) fail to maintain **[[Mean Arterial Pressure]]** and **[[Systemic Vascular Resistance]]** (e.g., prolonged CPB, endocarditis, preoperative ACE-inhibitor/ARB use, LVAD/transplant).
  - Most effective when given **early** ("window of opportunity" within the first $8\text{ hours}$ of vasoplegia onset, before sGC is downregulated and NO-independent pathways dominate).

## Clinical Targets & Formulas
- **Adult Vasoplegia Dosing:**
  - **Loading Bolus:** **$1.5\text{--}2\text{ mg/kg}$ IV** infused slowly over **$15\text{--}30\text{ min}$** (often $1.5\text{ mg/kg}$ over $20\text{ min}$ to minimize acute pulmonary vasoconstriction and arrhythmias).
  - **Optional Continuous Infusion (if partial/transient response):** **$0.25\text{--}0.5\text{ mg/kg/hr}$** for **$4\text{--}6\text{ hours}$** (some protocols up to $1\text{ mg/kg/hr}$ for $6\text{--}12\text{ hours}$, or a single repeat bolus of $1\text{ mg/kg}$; strict cumulative ceiling **$\le 7\text{ mg/kg}$**).
  - **Maximum Cumulative Dose:** **$\le 7\text{ mg/kg}$** (doses $> 4\text{--}7\text{ mg/kg}$ paradoxically induce **methemoglobinemia**, hemolysis, and neurotoxicity).
- **Methemoglobinemia Dosing:** **$1\text{--}2\text{ mg/kg}$ IV** over $5\text{ min}$ (may repeat $1\text{ mg/kg}$ after $30\text{--}60\text{ min}$ if methemoglobin remains $> 30\%$ or symptomatic).
- **Pathway & Hemodynamic Target:**
  $$\text{L-Arginine} \xrightarrow{\text{iNOS}} \text{NO} \xrightarrow{\text{sGC (blocked by Methylene Blue)}} \text{cGMP} \downarrow \implies \text{SVR} \uparrow,\ \text{MAP} \uparrow$$
  - **Clinical Response Target:** Rise in **[[Mean Arterial Pressure]]** ($\ge 65\text{ mmHg}$) and **[[Systemic Vascular Resistance]]** ($> 800\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$) allowing $\ge 20\text{--}50\%$ reduction in [[Norepinephrine]] infusion within **$30\text{--}60\text{ min}$**.
- **Pharmacokinetics:**
  - **Onset:** **$10\text{--}30\text{ min}$** (peak hemodynamic effect $30\text{--}60\text{ min}$); **Duration:** **$2\text{--}6\text{ hours}$**; **Terminal Half-life ($t_{1/2}$):** **$5\text{--}6.5\text{ hours}$**.
  - **Excretion:** Reduced to leukomethylene blue in tissues and excreted primarily in **urine** (and bile), turning urine blue-green.

## Pearls & Pitfalls
- **CONTRAINDICATION — Serotonin Syndrome (MAO-A Inhibition):** Methylene blue is a **potent reversible MAO-A inhibitor**—administering it to patients taking **SSRIs, SNRIs, TCAs, linezolid, meperidine, or other serotonergic drugs** can precipitate life-threatening **serotonin syndrome** (hyperthermia, clonus, agitation, autonomic instability). In these patients, use **[[Hydroxocobalamin]]** instead!
- **CONTRAINDICATION — G6PD Deficiency:** Patients with **glucose-6-phosphate dehydrogenase (G6PD) deficiency** cannot generate NADPH to reduce methylene blue to leukomethylene blue—resulting in **severe hemolytic anemia** and worsening methemoglobinemia. Avoid in known or suspected G6PD deficiency (choose [[Hydroxocobalamin]]).
- **Pulse Oximetry ($\text{SpO}_2$) & [[Cerebral Oximetry|NIRS]] Optical Interference:** Methylene blue absorbs light strongly at **$660\text{ nm}$** (red spectrum), causing an **abrupt, artifactual drop in $\text{SpO}_2$** (often to $65\text{--}85\%$) and **[[Cerebral Oximetry|NIRS]] ($\text{rSO}_2$)** for $15\text{--}60\text{ min}$ without true hypoxemia—always verify oxygenation with **arterial blood gas ($\text{PaO}_2$, co-oximetry $\text{SaO}_2$)** and inline **[[SvO2]]**.
- **Pulmonary Vasoconstriction & Impaired Gas Exchange:** Inhibition of pulmonary endothelial NO–cGMP signaling can acutely raise **[[Pulmonary Vascular Resistance]] (PVR)**, worsen right ventricular afterload, and impair gas exchange via generalized pulmonary vasoconstriction (potentially worsening pulmonary hypertension or right-to-left shunting)—infuse slowly ($15\text{--}30\text{ min}$) and use cautiously in severe pulmonary hypertension or RV failure.
- **No Effect on Non-NO Vasoplegia / Late Shock:** If hemodynamic response is absent within $60\text{ min}$, consider alternative rescue agents (**[[Hydroxocobalamin]]**, **[[Corticosteroids on CPB]]**, angiotensin II) and re-verify that low MAP is not due to occult hypovolemia, low pump flow, or **[[Cardiac Output and Cardiac Index|low cardiac output]]**.
- **Blue-Green Discoloration:** Transiently discolors skin, secretions, urine, and even **[[Hemoconcentrator]]** ultrafiltrate blue-green—warn ICU staff and family that this is benign and expected.
