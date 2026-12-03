---
domain: physiology
tags:
  - perfusion
  - abcp
  - hemodynamics
  - autoregulation
  - organ-protection
status: verified
sources:
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Autoregulation of Organ Blood Flow

## Overview
- **Autoregulation of Organ Blood Flow:** Intrinsic ability of a vascular bed (especially **brain, heart, and kidneys**) to maintain relatively constant blood flow ($Q$) across a wide range of arterial perfusion pressures ([[Mean Arterial Pressure]]) by actively adjusting arteriolar radius ($r$) and local vascular resistance.
- **Core Mechanisms:**
  - **Myogenic (Bayliss) Response:** Increased transmural pressure stretches vascular smooth muscle, opening stretch-activated cation channels and triggering vasoconstriction; decreased pressure causes vasodilation.
  - **Metabolic Regulation:** Accumulation of local vasodilator metabolites ($\text{CO}_2$, $\text{H}^+$, $\text{K}^+$, adenosine, lactate) or hypoxia relaxes precapillary sphincters to match flow to metabolic demand ([[VO2i]]).
  - **Endothelial / Flow-Mediated Regulation:** Shear stress stimulates endothelial release of **nitric oxide ($\text{NO}$)** and prostacyclin ($\text{PGI}_2$, vasodilation) balanced against endothelin-1 (vasoconstriction).
  - **Tubuloglomerular Feedback (Kidney):** Macula densa sensing of distal tubular $\text{NaCl}$ delivery modulates afferent arteriolar tone to stabilize glomerular filtration rate ($GFR$) and renal blood flow.
- **Hierarchy of Organ Autoregulation:**
  - **Strong autoregulation:** Brain (see [[Cerebral Autoregulation]]), myocardium (see [[Coronary Perfusion Pressure]]), and kidneys (see [[Acute Kidney Injury on CPB]]).
  - **Weak / minimal autoregulation:** Splanchnic/GI tract, liver (hepatic artery buffers portal flow), skeletal muscle at rest, and skin—these beds are heavily governed by sympathetic tone and are **first to suffer hypoperfusion** during low flow or aggressive vasopressor use on CPB.
- **CPB-Specific Modulators:**
  - **Blood gas strategy:** [[Alpha-Stat vs pH-Stat Blood Gas Management]] directly alters cerebral autoregulation—**alpha-stat** preserves flow-metabolism coupling and autoregulation, whereas **pH-stat** induces hypercapnic cerebral vasodilation ("luxury perfusion") and abolishes pressure autoregulation.
  - **Hypothermia:** Reduces metabolic demand (see [[Hypothermia Physiology]]) and widens/lowers the effective cerebral autoregulatory plateau under alpha-stat management.
  - **Non-pulsatile flow & [[Systemic Inflammatory Response Syndrome]]:** Prolonged CPB, volatile anesthetics ($> 1\text{ MAC}$ [[Isoflurane]]/[[Sevoflurane]]), and inflammatory endothelial dysfunction blunt autoregulatory responsiveness.

## Clinical Targets & Formulas
- **Hydraulic Resistance & Flow (Ohm's / Poiseuille Relationship):**
  $$Q = \frac{\Delta P}{R} = \frac{P_{\text{in}} - P_{\text{out}}}{\frac{8 \eta L}{\pi r^4}}$$
  - Within the autoregulatory plateau, changes in $\Delta P$ are offset by proportional changes in $R$ (via small changes in $r^4$) to hold $Q$ constant.
  - Outside the lower limit of autoregulation ($LLA$) or upper limit of autoregulation ($ULA$), vessels are maximally dilated or constricted and **flow becomes strictly pressure-passive** ($Q \propto \Delta P$).
- **Organ-Specific Autoregulatory Plateaus & Resting Perfusion:**

| Organ | Normal Autoregulatory $MAP$ Range | Resting Blood Flow (% of $CO$) | Primary Governing Mechanism |
| :--- | :--- | :--- | :--- |
| **Brain** | **$50\text{--}150\text{ mmHg}$** (often $60\text{--}150$ in adults) | $\sim 750\text{ mL/min}$ ($\sim 15\%$) | Metabolic ($\text{PaCO}_2$) + myogenic |
| **Myocardium** | **$50\text{--}120\text{ mmHg}$** ($CoPP$) | $\sim 250\text{ mL/min}$ ($\sim 5\%$) | Metabolic (adenosine, $\text{O}_2$ demand) |
| **Kidney** | **$70\text{--}180\text{ mmHg}$** ($80\text{--}180$ classic) | $\sim 1100\text{ mL/min}$ ($\sim 20\text{--}25\%$) | Myogenic + tubuloglomerular feedback |
| **Splanchnic / GI** | Weak / pressure- & sympathetic-dependent | $\sim 1350\text{ mL/min}$ ($\sim 25\%$) | Sympathetic $\alpha_1$ vasoconstriction |

- **Cerebral $\text{CO}_2$ Reactivity:**
  - Cerebral blood flow changes by **$\sim 2\text{--}4\%$ (or $1\text{--}2\text{ mL/100 g/min}$) per $1\text{ mmHg}$ change in $\text{PaCO}_2$** between $\text{PaCO}_2$ $20\text{--}80\text{ mmHg}$.
- **Clinical Monitoring Thresholds on CPB:**
  - **Individualized $LLA$ Monitoring:** Real-time [[Cerebral Oximetry]] (NIRS) correlation with $MAP$ (COx index $> 0.3$ indicates pressure-passive flow below the $LLA$).
  - **Renal Protection:** Maintain $MAP \ge 65\text{--}75\text{ mmHg}$ in hypertensive/CKD patients and sustain [[Goal-Directed Perfusion]] ([[DO2i]] $> 280\text{ mL/min/m}^2$).

## Pearls & Pitfalls
- **Chronic hypertension shifts the autoregulation curve to the RIGHT:** Hypertrophied arteriolar walls raise both the $LLA$ (e.g., from $50\text{--}60\text{ mmHg}$ up to **$75\text{--}90\text{ mmHg}$**) and $ULA$. Running a chronically hypertensive patient at a "standard" CPB $MAP$ of $50\text{--}55\text{ mmHg}$ places them on the pressure-passive ischemic slope, risking watershed stroke and [[Acute Kidney Injury on CPB]].
- **Renal medulla lives on the brink of hypoxia:** Although the kidneys receive $\sim 20\text{--}25\%$ of $CO$, over $90\%$ goes to the cortex while the metabolically active **outer medulla** operates at low $PO_2$ ($10\text{--}20\text{ mmHg}$). Because the renal $LLA$ ($70\text{--}80\text{ mmHg}$) sits higher than the cerebral $LLA$, renal injury often occurs at $MAP$ levels that still look acceptable on [[Cerebral Oximetry]].
- **Individual $LLA$ is unpredictable on CPB:** Prospective NIRS studies demonstrate that the cerebral $LLA$ during CPB varies widely between patients (**$40\text{--}90\text{ mmHg}$**); do not assume $50\text{ mmHg}$ is universally safe.
- **Beware of exceeding the $ULA$ during rewarming or post-endarterectomy:** Sustained $MAP$ above the $ULA$ causes breakthrough hyperperfusion, blood-brain barrier disruption, vasogenic cerebral edema, and intracranial hemorrhage.
- **Splanchnic ischemia with pure $\alpha_1$-agonists:** Aggressive [[Phenylephrine]] dosing during low pump flow can preserve $MAP$ for cerebral/coronary beds while severely constricting splanchnic and renal vasculature, driving rising lactate (see [[Lactate Metabolism]]).
