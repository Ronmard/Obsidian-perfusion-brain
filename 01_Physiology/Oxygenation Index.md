---
domain: physiology
tags:
  - perfusion
  - abcp
  - pulmonary-physiology
  - oxygen-transport
  - ecmo
  - pediatric-ecmo
  - ards
status: verified
sources:
  - "ELSO Guidelines for Neonatal Respiratory Failure (Extracorporeal Life Support Organization, 2020)"
  - "ELSO Guidelines for Pediatric Respiratory Failure (Extracorporeal Life Support Organization, 2021)"
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
  - "Emeriaud G, López-Fernández YM, Iyer NP, et al. Executive Summary of the Second International Guidelines for the Diagnosis and Management of Pediatric Acute Respiratory Distress Syndrome (PALICC-2). Pediatr Crit Care Med. 2023;24(2):143-168."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Oxygenation Index

## Overview
- **Oxygenation Index ($\text{OI}$)** is a dimensionless severity metric of **hypoxic respiratory failure** that integrates arterial oxygenation ($\text{PaO}_2$) with both inspired oxygen concentration ($\text{FiO}_2$) and the **ventilatory pressure cost** (mean airway pressure, $\overline{P}_{\text{aw}}$) required to achieve it.
- Unlike the $\text{PaO}_2/\text{FiO}_2$ ratio (see [[Pulmonary Mechanics and Shunt Fraction]]), $\text{OI}$ penalizes escalating airway pressures (PEEP, PIP, I:E ratio, or high-frequency oscillatory ventilation [HFOV] pressure), providing a more complete measure of parenchymal lung disease severity and barotrauma risk.
- **Directionality:** **Higher $\text{OI}$ = worse gas exchange / more severe respiratory failure** (inverse to $\text{PaO}_2/\text{FiO}_2$, where lower is worse).
- Serves as the primary standardized metric for diagnosing and stratifying **Pediatric ARDS (PARDS)** (PALICC-2 guidelines), guiding **[[Inhaled Nitric Oxide]] (iNO)** initiation in neonatal persistent pulmonary hypertension of the newborn (PPHN), and evaluating candidacy for neonatal and pediatric respiratory ECMO ([[Veno-Venous ECMO Circuit]] or [[Veno-Arterial ECMO Circuit]]).
- When an arterial blood gas is unavailable, the non-invasive **Oxygen Saturation Index ($\text{OSI}$)** substitutes pulse oximetry ($\text{SpO}_2$) for $\text{PaO}_2$ (valid only when $\text{SpO}_2 \le 97\%$).

## Clinical Targets & Formulas
- **Oxygenation Index ($\text{OI}$):**
  $$\text{OI} = \frac{\text{FiO}_2\ (\text{decimal}) \times \overline{P}_{\text{aw}}\ (\text{cmH}_2\text{O}) \times 100}{\text{PaO}_2\ (\text{mmHg})} = \frac{\text{FiO}_2\ (\%) \times \overline{P}_{\text{aw}}\ (\text{cmH}_2\text{O})}{\text{PaO}_2\ (\text{mmHg})}$$
  - $\overline{P}_{\text{aw}}$ (also written $\text{MAP}_{\text{aw}}$ or $\text{Paw}$) = mean airway pressure in $\text{cmH}_2\text{O}$; $\text{PaO}_2$ in $\text{mmHg}$.
  - **Algebraic relation to $\text{PaO}_2/\text{FiO}_2$ ratio:**
    $$\text{OI} = \frac{\overline{P}_{\text{aw}} \times 100}{\text{PaO}_2 / \text{FiO}_2}$$
  - **Worked example:** $\text{FiO}_2 = 1.00$ ($100\%$), $\overline{P}_{\text{aw}} = 20\text{ cmH}_2\text{O}$, $\text{PaO}_2 = 50\text{ mmHg} \implies \text{OI} = \frac{1.00 \times 20 \times 100}{50} = 40$.
- **Oxygen Saturation Index ($\text{OSI}$, Non-Invasive Surrogate):**
  $$\text{OSI} = \frac{\text{FiO}_2\ (\text{decimal}) \times \overline{P}_{\text{aw}}\ (\text{cmH}_2\text{O}) \times 100}{\text{SpO}_2\ (\%)}$$
  - **Validity constraint:** Must only be calculated when **$\text{SpO}_2 \le 97\%$** (avoiding the flat upper plateau of the [[Oxyhemoglobin Dissociation Curve]]).
  - Approximate clinical scaling: $\text{OI} \approx 2 \times \text{OSI}$ (e.g., severe PARDS cutoffs: $\text{OI} \ge 16$ vs. $\text{OSI} \ge 12$).
- **Clinical Severity & Intervention Thresholds:**
  - **Normal / minimal support:** $\text{OI} < 4\text{--}5$.
  - **PALICC-2 (2023) Pediatric ARDS (PARDS) Severity (on invasive mechanical ventilation, stratified $\ge 4\text{ h}$ after diagnosis):**
    - **Diagnostic cutoff:** **$\text{OI} \ge 4$** or **$\text{OSI} \ge 5$**.
    - **Mild / Moderate PARDS:** **$\text{OI } 4\text{--}<16$** or **$\text{OSI } 5\text{--}<12$**.
    - **Severe PARDS:** **$\text{OI} \ge 16$** or **$\text{OSI} \ge 12$**.
  - **Neonatal [[Inhaled Nitric Oxide]] (iNO) Initiation (term/near-term $\ge 34\text{ wk}$ with PPHN / hypoxic respiratory failure):** Typically considered at **$\text{OI} \ge 15\text{--}25$** (classic RCT entry threshold $\text{OI} \ge 25$).
  - **ELSO Neonatal Respiratory ECMO Thresholds (reversible disease after failing optimal medical therapy—surfactant, iNO, lung-protective ventilation/HFOV):**
    - **Classic criterion:** **$\text{OI} > 40$ for $\ge 4\text{ hours}$** on conventional ventilation (historically corresponding to $\ge 80\%$ predicted mortality without ECLS).
    - **Subacute / refractory criterion:** **$\text{OI} > 20$** failing to improve after $24\text{ hours}$ of maximal medical therapy, or acute decompensation ($\text{PaO}_2 < 40\text{ mmHg}$, refractory acidosis $\text{pH} < 7.15$, or severe barotrauma/air leak).
  - **ELSO Pediatric Respiratory ECMO Thresholds:**
    - Persistent **$\text{OI} \ge 40$** (typically $> 4\text{--}6\text{ hours}$) or rapidly worsening trajectory (**$\text{OI} > 25\text{--}30$**) with escalating ventilator pressures/barotrauma despite lung-protective ventilation, prone positioning, and neuromuscular blockade.
  - **Adult ARDS / [[VV-ECMO Management and Recirculation|VV-ECMO]]:** Adult guidelines (EOLIA / ELSO Adult Respiratory) primarily use $\text{PaO}_2/\text{FiO}_2$ ($< 80\text{ mmHg}$ for $> 6\text{ h}$ or $< 50\text{ mmHg}$ for $> 3\text{ h}$), though **adult $\text{OI} > 30\text{--}40$** similarly correlates with severe refractory hypoxemia and high mortality.

## Pearls & Pitfalls
- **$\text{FiO}_2$ Decimal vs. Percentage Calculation Trap:** The #1 ABCP board exam arithmetic error is multiplying by $100$ when $\text{FiO}_2$ is already entered as a percentage (e.g., $100 \times 20 \times 100 / 50 = 4000$ instead of $40$); sanity-check that clinical $\text{OI}$ almost always falls between **$2$ and $60$**.
- **Pre-Ductal vs. Post-Ductal ABG in Neonates (PPHN / CDH):** In neonates with right-to-left shunting across a patent ductus arteriosus ([[Fetal Circulation & Transitional Physiology]], [[Patent Ductus Arteriosus (PDA), Coarctation & Interrupted Aortic Arch]]), **post-ductal $\text{PaO}_2$** (umbilical arterial catheter) is significantly lower than **pre-ductal $\text{PaO}_2$** (right radial artery), yielding a higher $\text{OI}$. Classic ELSO neonatal criteria used post-ductal blood gases; always specify sampling site and check pre-/post-ductal $\text{SpO}_2$ differential ($> 5\text{--}10\%$ confirms ductal shunting).
- **HFOV Inflates $\overline{P}_{\text{aw}}$ and $\text{OI}$:** High-frequency oscillatory ventilation intentionally operates at higher mean airway pressures than conventional ventilation to maintain lung volume; an isolated $\text{OI} > 40$ immediately after switching to HFOV may reflect higher $\overline{P}_{\text{aw}}$ rather than worsening shunt—prioritize **serial $\text{OI}$ trend** and overall trajectory over a single snapshot.
- **Why $\text{OI}$ Outperforms $\text{PaO}_2/\text{FiO}_2$ Under Escalating PEEP:** Two patients can have an identical $\text{PaO}_2/\text{FiO}_2 = 100\text{ mmHg}$, yet the patient requiring $\overline{P}_{\text{aw}} = 28\text{ cmH}_2\text{O}$ ($\text{OI} = 28$) has markedly worse compliance, higher [[Pulmonary Vascular Resistance|PVR]]/RV afterload, and greater risk of ventilator-induced lung injury than the patient at $\overline{P}_{\text{aw}} = 10\text{ cmH}_2\text{O}$ ($\text{OI} = 10$).
- **[[Cyanotic Congenital Heart Defects]] Confounder:** Standard $\text{OI}$ thresholds do **not** apply to patients with baseline intracardiac right-to-left mixing lesions (e.g., unrepaired single ventricle or TOF), where low $\text{PaO}_2$ reflects anatomy rather than parenchymal lung failure; per PALICC-2, evaluate acute deterioration relative to baseline oxygenation.
- **Never Compute $\text{OSI}$ at $\text{SpO}_2 > 97\%$:** On the flat upper plateau of the [[Oxyhemoglobin Dissociation Curve]], $\text{SpO}_2 = 99\text{--}100\%$ can mask massive swings in $\text{PaO}_2$ ($100\text{ vs. } 450\text{ mmHg}$), rendering $\text{OSI}$ invalid; obtain an ABG for $\text{OI}$ or wean $\text{FiO}_2$ until $\text{SpO}_2 \le 97\%$.
- **Perfusion & Post-CPB Utility:** Trending $\text{OI}$ serially after [[Weaning and Separation from CPB]] quantifies pulmonary recovery following [[Modified Ultrafiltration]] (MUF), alveolar recruitment, or [[Inhaled Nitric Oxide]], and provides objective early warning for [[Veno-Venous ECMO Circuit]] or [[Veno-Arterial ECMO Circuit]] escalation.
