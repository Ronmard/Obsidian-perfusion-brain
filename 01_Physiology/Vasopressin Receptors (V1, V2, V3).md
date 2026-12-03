---
domain: physiology
tags:
  - perfusion
  - abcp
  - receptors
  - vasopressin
  - hemodynamics
  - vasoplegia
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Goodman & Gilman's: The Pharmacological Basis of Therapeutics, 14th Ed."
  - "Holmes CL, Patel BM, Russell JA, Walley KR. Physiology of vasopressin relevant to management of septic shock. Chest. 2001;120(3):989-1002."
---

# Vasopressin Receptors (V1, V2, V3)

## Overview
- **Arginine Vasopressin (AVP / Antidiuretic Hormone, ADH):** Nonapeptide synthesized in the hypothalamic **supraoptic and paraventricular nuclei**, transported down axons to the **posterior pituitary (neurohypophysis)**, and released in response to hyperosmolality (osmoreceptors) or hypotension/hypovolemia (atrial and arterial baroreceptors).
- **Three G-Protein-Coupled Receptor (GPCR) Subtypes:**
  - **$\text{V}_1$ ($\text{V}_{1\text{a}}$) Receptor ($G_q$-coupled):**
    - **Location:** Systemic vascular smooth muscle, platelets, hepatocytes, and myometrium.
    - **Signaling:** $G_q \rightarrow$ activates **phospholipase C (PLC)** $\rightarrow$ $\text{IP}_3$/DAG $\rightarrow$ sarcoplasmic reticulum $\text{Ca}^{2+}$ release $\rightarrow$ **myosin light-chain kinase (MLCK)** activation $\rightarrow$ potent systemic arterial vasoconstriction (increases [[Systemic Vascular Resistance]] and [[Mean Arterial Pressure]]).
    - **Vasoplegia Rescue Mechanisms:** Beyond direct $\text{V}_1$ vasoconstriction, AVP **inhibits vascular smooth muscle $\text{K}_{\text{ATP}}$ channels**, **attenuates iNOS-mediated $\text{NO}$/cGMP accumulation** (see [[Nitric Oxide, cGMP & Vasoplegic Signaling Pathways]]), and restores $\alpha_1$-adrenergic catecholamine responsiveness (see [[Adrenergic Receptors (Alpha-1, Alpha-2, Beta-1, Beta-2)]]).
    - **Pulmonary Vascular Sparing:** Unlike $\alpha_1$ agonists, low-to-moderate dose [[Vasopressin]] causes minimal increase in [[Pulmonary Vascular Resistance]] (PVR) and may induce **pulmonary vasodilation** via endothelial $\text{V}_1$-mediated **eNOS / $\text{NO}$** release.
  - **$\text{V}_2$ Receptor ($G_s$-coupled):**
    - **Location:** Basolateral membrane of **renal collecting duct principal cells** and **vascular endothelial cells**.
    - **Signaling:** $G_s \rightarrow$ activates **adenylyl cyclase** $\rightarrow$ increases **cAMP** $\rightarrow$ activates **PKA**:
      1. **Renal Antidiuresis:** Drives trafficking and insertion of **aquaporin-2 (AQP2)** water channels into the apical membrane $\rightarrow$ increases free water reabsorption and urine concentration (see [[Renal Microanatomy & Nephron Physiology]]).
      2. **Hemostatic Effect:** Triggers exocytosis of endothelial **Weibel-Palade bodies**, releasing **von Willebrand factor (vWF)** multimers and **Factor VIII** (the primary mechanism of selective $\text{V}_2$ agonist [[Desmopressin]] / DDAVP to reverse uremic or CPB-induced [[Platelet Physiology and Dysfunction]]).
  - **$\text{V}_3$ ($\text{V}_{1\text{b}}$) Receptor ($G_q$-coupled):**
    - **Location:** **Anterior pituitary corticotrophs** (and central nervous system).
    - **Signaling:** $G_q \rightarrow$ PLC/$\text{IP}_3$/$\text{Ca}^{2+}$ $\rightarrow$ stimulates **adrenocorticotropic hormone (ACTH)** secretion $\rightarrow$ increases endogenous adrenal **cortisol** release (synergistic with CRH during surgical stress and CPB).
- **Relative Vasopressin Deficiency on CPB:**
  - Early CPB hypotension and non-pulsatile flow trigger an initial surge in endogenous AVP; during prolonged CPB or sepsis, posterior pituitary stores become **depleted**, leaving inappropriately low circulating AVP levels that directly drive [[Vasoplegic Syndrome]].

## Clinical Targets & Formulas
- **Osmotic vs. Baroreceptor Release Thresholds:**
  $$\text{Plasma Osmolality (calculated)} = 2[\text{Na}^+] + \frac{\text{Glucose}}{18} + \frac{\text{BUN}}{2.8} \quad (\text{mOsm/kg})$$
  - **Osmotic threshold for AVP release:** $\sim 280\text{--}285\text{ mOsm/kg}$ (linear rise in AVP with increasing osmolality; maximal antidiuresis at $\sim 295\text{ mOsm/kg}$).
  - **Baroreceptor threshold:** An acute drop in effective arterial blood volume or [[Mean Arterial Pressure]] of **$\ge 10\%$** overrides osmotic control and triggers exponential AVP release.
- **Circulating AVP Levels & Pharmacologic Dosing:**
  - **Normal basal plasma AVP:** $\sim 1\text{--}5\text{ pg/mL}$ (physiologic stress/early shock: $50\text{--}200\text{ pg/mL}$; depleted vasoplegic shock: often $< 3\text{--}10\text{ pg/mL}$).
  - **[[Vasopressin]] (non-selective $\text{V}_1/\text{V}_2/\text{V}_3$ agonist):**
    - Standard vasoplegia / catecholamine-sparing infusion: **$0.01\text{--}0.04\text{ units/min}$** (fixed dose, not weight-based; occasionally up to **$0.06\text{ units/min}$** in refractory shock; see [[Refractory Vasoplegia Algorithm]]).
    - Plasma half-life: **$10\text{--}20\text{ min}$** (metabolized by hepatic/renal vasopressinases).
  - **[[Desmopressin]] (DDAVP, selective $\text{V}_2$ agonist):**
    - Hemostatic dosing for platelet dysfunction / vWF deficiency: **$0.3\ \mu\text{g/kg}$ IV** infused slowly over **$15\text{--}30\text{ min}$** (increases plasma vWF and Factor VIII $2\text{--}4\times$ within $30\text{--}60\text{ min}$).
- **Hemodynamic Selectivity Ratio:**
  - [[Vasopressin]] increases the **$\text{SVR}/\text{PVR}$ ratio**, preserving right ventricular perfusion ([[Coronary Perfusion Pressure]]) without worsening RV afterload.

## Pearls & Pitfalls
- **First-Line Vasopressor in RV Failure & Pulmonary Hypertension:** Because $\text{V}_1$ stimulation raises [[Systemic Vascular Resistance]] while sparing [[Pulmonary Vascular Resistance]], [[Vasopressin]] is preferred over [[Phenylephrine]] or high-dose [[Norepinephrine]] when supporting [[Mean Arterial Pressure]] during [[Weaning and Separation from CPB]] in patients with pulmonary hypertension or right ventricular dysfunction.
- **Preserved Efficacy in Acidemia:** Unlike $\alpha_1$-adrenergic catecholamines whose receptor affinity drops sharply at $\text{pH} < 7.20$, $\text{V}_1$-receptor-mediated vasoconstriction remains effective during severe metabolic acidosis.
- **Ischemic Ceiling at High Doses:** Exceeding **$0.04\text{--}0.06\text{ units/min}$** of [[Vasopressin]] sharply increases the risk of **mesenteric/splanchnic ischemia**, **coronary vasoconstriction**, **digital necrosis**, and decreased [[Cardiac Output and Cardiac Index]] (from excessive afterload without $\beta_1$ inotropy).
- **[[Desmopressin]] Pitfalls on CPB:**
  - Rapid IV infusion of DDAVP can cause **$\text{V}_2$-mediated systemic vasodilation, flushing, and hypotension** — always infuse over $15\text{--}30\text{ min}$.
  - Repeated doses exhibit **tachyphylaxis** (exhaustion of endothelial Weibel-Palade body vWF stores) and risk **dilutional hyponatremia** from prolonged AQP2-mediated free water retention.
- **No Direct Inotropy:** [[Vasopressin]] has no $\beta_1$ activity; in low-output cardiogenic shock, unopposed afterload elevation can reduce stroke volume unless paired with an inotrope (e.g., [[Epinephrine]], [[Dobutamine]], [[Milrinone]]).
