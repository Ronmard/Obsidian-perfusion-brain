---
domain: technique
tags:
  - perfusion
  - abcp
  - ecco2r
  - ecls
  - ards
  - copd
  - hypercapnia
  - technique
status: verified
sources:
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed. (2022)"
  - "McNamee JJ, Gillies MA, Barrett NA, et al. Effect of Lower Tidal Volume Ventilation Facilitated by Extracorporeal Carbon Dioxide Removal vs Standard Care Ventilation on 90-Day Mortality in Patients With Acute Hypoxemic Respiratory Failure (REST Trial, JAMA, 2021)"
  - "Combes A, Fanelli V, Pham T, et al. Feasibility and Safety of Extracorporeal CO2 Removal to Enhance Protective Ventilation in Acute Respiratory Distress Syndrome (SUPERNOVA Study, Intensive Care Med, 2019)"
  - "Combes A, Auzinger G, Capellier G, et al. ECCO2R Therapy in the ICU: Consensus of a European Round Table Meeting (Crit Care, 2020)"
  - "Grasselli G, Calfee CS, Camporota L, et al. ESICM Guidelines on Acute Respiratory Distress Syndrome: Definition, Phenotyping and Respiratory Support Strategies (Intensive Care Med, 2023)"
---

# Extracorporeal Carbon Dioxide Removal (ECCO2R)

## Overview
- **Extracorporeal Carbon Dioxide Removal ($\text{ECCO}_2\text{R}$)** is a **low-flow extracorporeal gas exchange technique** designed primarily to clear $\text{CO}_2$ and reverse **hypercapnic respiratory acidosis**—or to enable **ultra-protective lung ventilation**—while providing **minimal to negligible systemic oxygenation**.
- **Physiological Basis (Why Low Flow Clears $\text{CO}_2$ but Not $\text{O}_2$):**
  - **$\text{CO}_2$ Kinetics:** $\text{CO}_2$ is carried predominantly as dissolved bicarbonate ($\text{HCO}_3^-$) with a **near-linear dissociation curve** and **$\approx 20\times$ higher diffusivity** across membrane fibers than $\text{O}_2$; $1\text{ L}$ of blood holds $\approx 500\text{ mL}$ of total $\text{CO}_2$ at $\text{PaCO}_2\ 40\text{ mmHg}$. Consequently, clearing **$25\text{--}75\%$ of adult [[VCO2i|$\text{VCO}_2$]] ($\approx 200\text{--}250\text{ mL/min}$)** requires blood flows of only **$0.3\text{--}1.5\text{ L/min}$**.
  - **$\text{O}_2$ Limitation:** Because $\text{O}_2$ is hemoglobin-bound on a sigmoidal [[Oxyhemoglobin Dissociation Curve|dissociation curve]] that saturates near $100\%$, $1\text{ L}$ of venous blood ($\text{SvO}_2 \approx 75\%$) can absorb only **$\approx 40\text{--}50\text{ mL}$ of $\text{O}_2$**—making full oxygenation impossible without high blood flows ($3.5\text{--}6.0\text{ L/min}$, as in [[VV-ECMO Management and Recirculation|VV-ECMO]]).
- **Circuit Configurations:**
  - **Pumped Veno-Venous ($\text{VV-ECCO}_2\text{R}$ — Preferred):** Single dual-lumen venous cannula (**$13\text{--}19\text{ Fr}$**, right internal jugular or femoral vein) connected to a rotary/centrifugal or roller pump and a small **[[Polymethylpentene Oxygenator|PMP membrane lung]]** ($0.3\text{--}1.3\text{ m}^2$).
    - *Ultra-Low-Flow / CRRT-Integrated Systems:* $Q_b\ 300\text{--}500\text{ mL/min}$ via $13\text{--}15.5\text{ Fr}$ dialysis-style catheters (often in series with a CRRT hemofilter); lower $\text{CO}_2$ extraction ($\approx 40\text{--}80\text{ mL/min}$).
    - *Low-to-Intermediate-Flow Dedicated Systems:* $Q_b\ 0.5\text{--}1.5\text{ L/min}$ via $15.5\text{--}19\text{ Fr}$ dual-lumen cannulae; higher $\text{CO}_2$ extraction ($\approx 80\text{--}150+\text{ mL/min}$).
  - **Pumpless Arteriovenous ($\text{AV-ECCO}_2\text{R}$, e.g., iLA):** Driven purely by the native arteriovenous pressure gradient ($\text{MAP} - \text{CVP}$) via femoral artery ($13\text{--}15\text{ Fr}$) to contralateral femoral vein ($15\text{--}17\text{ Fr}$) across an ultra-low-resistance PMP membrane ($Q_b\ 0.8\text{--}1.5\text{ L/min}$). Largely supplanted by pumped $\text{VV-ECCO}_2\text{R}$ due to arterial cannulation and limb-ischemia risks.
- **Primary Clinical Indications & Evidence Context:**
  - **Acute Exacerbation of COPD (AECOPD):** Refractory hypercapnic acidosis ($\text{pH} < 7.25\text{--}7.30$) failing non-invasive ventilation (NIV) to avoid endotracheal intubation, or to facilitate weaning/extubation from invasive mechanical ventilation.
  - **ARDS (Ultra-Protective Ventilation):** Enables tidal volume reduction ($V_T$ from $6$ down to **$3\text{--}4\text{ mL/kg}$ IBW**) and driving pressure reduction ($\Delta P < 14\text{--}15\text{ cmH}_2\text{O}$). However, following the **REST trial (2021)**—which showed **no 90-day mortality benefit**, fewer ventilator-free days, and **increased serious bleeding/ICH**—current guidelines (ESICM 2023) recommend **against routine $\text{ECCO}_2\text{R}$ use in ARDS outside clinical trials**.
  - **Other Niche Uses:** Refractory status asthmaticus with severe dynamic hyperinflation/auto-PEEP, bridge to lung transplantation in isolated hypercapnic failure, or massive bronchopleural fistula.

## Clinical Targets & Formulas
- **Membrane Lung $\text{CO}_2$ Clearance ($\dot{V}\text{CO}_{2,\text{ML}}$):**
  $$\dot{V}\text{CO}_{2,\text{ML}} = Q_b \times \left(C_{\text{pre}}\text{CO}_2 - C_{\text{post}}\text{CO}_2\right)$$
  - Driven by **blood flow ($Q_b$)**, **sweep gas flow ($Q_g$)**, **inlet $\text{PCO}_2$** (higher patient $\text{PaCO}_2$ creates a steeper transmembrane gradient), and **membrane surface area**.
  - At **ultra-low flows ($< 500\text{ mL/min}$)**, $\text{CO}_2$ removal is predominantly **blood-flow limited** (increasing sweep gas beyond $\approx 4\text{--}6\text{ L/min}$ yields minimal additional clearance). At **$0.8\text{--}1.5\text{ L/min}$**, both $Q_b$ and $Q_g$ meaningfully modulate clearance.
- **Standard Operating Targets:**
  - **Blood Flow ($Q_b$):** **$0.3\text{--}1.5\text{ L/min}$** ($\approx 5\text{--}25\%$ of native [[Cardiac Output and Cardiac Index|cardiac output]]).
  - **Sweep Gas Flow ($Q_g$):** **$2\text{--}10\text{ L/min}$** (high $Q_g : Q_b$ ratio, commonly $5:1$ to $10:1$, typically $\text{FiO}_2\ 0.21\text{--}1.0$).
  - **Pumpless AV Driving Pressure:** Requires **$\text{MAP} \ge 60\text{--}70\text{ mmHg}$** (and $\text{MAP} - \text{CVP} \ge 60\text{ mmHg}$) to sustain adequate flow.
  - **Acid-Base & Safe $\text{CO}_2$ Reduction:** Target **$\text{pH} \ge 7.30\text{--}7.35$**; avoid reducing $\text{PaCO}_2$ by **$> 50\%$ within the first $24\text{ hours}$** to prevent acute [[Cerebral Autoregulation|cerebral vasoconstriction]] and intracranial hemorrhage.
  - **Ultra-Protective Ventilator Targets (when used for ARDS):** $V_T\ 3\text{--}4\text{ mL/kg}$ IBW, $P_{\text{plat}} \le 24\text{--}25\text{ cmH}_2\text{O}$, driving pressure **$\Delta P < 14\text{--}15\text{ cmH}_2\text{O}$**, reduced respiratory rate ($10\text{--}18\text{ breaths/min}$).
- **Anticoagulation Targets (Mandatory):**
  - Systemic **[[Unfractionated Heparin]]** (or **[[Bivalirudin]]** / **[[Argatroban]]** in [[Heparin-Induced Thrombocytopenia|HIT]]): target **[[aPTT]] $1.5\text{--}2.0\times$ baseline ($50\text{--}70\text{ s}$)**, **anti-Xa $0.3\text{--}0.5\text{ IU/mL}$**, or **[[Activated Clotting Time|ACT]] $160\text{--}200\text{ s}$** (see [[ECMO Anticoagulation Management]]).
- **Weaning (Sweep-Off Trial):**
  - Reduce **sweep gas flow to $0\text{ L/min}$** while maintaining blood flow and anticoagulation; confirm **$\text{pH} \ge 7.30\text{--}7.35$**, stable $\text{PaCO}_2$, $\text{RR} < 25\text{--}30\text{ breaths/min}$, and comfortable work of breathing on acceptable ventilator/NIV settings over **$2\text{--}24\text{ hours}$** prior to decannulation.

## Pearls & Pitfalls
- **$\text{ECCO}_2\text{R}$ Cannot Rescue Severe Hypoxemia (and Can Worsen It):** At $0.5\text{--}1.0\text{ L/min}$, $\text{O}_2$ transfer is only $\approx 20\text{--}50\text{ mL/min}$. Worse, removing $\text{CO}_2$ extracorporeally reduces the native lung **respiratory quotient** and minute ventilation—lowering alveolar $\text{PAO}_2$ and promoting **absorption atelectasis** if PEEP is not maintained. Patients with $\text{PaO}_2/\text{FiO}_2 < 80\text{--}100\text{ mmHg}$ require **[[VV-ECMO Management and Recirculation|VV-ECMO]]**, not $\text{ECCO}_2\text{R}$.
- **Higher Thrombosis & Hemolysis Risk Than Full-Flow ECMO:** Low blood flows ($< 1\text{ L/min}$) increase blood residence time and stasis inside the membrane lung (**[[Clotted Circuit or Oxygenator Thrombosis|membrane thrombosis]]**), while narrow dual-lumen catheters ($13\text{--}15.5\text{ Fr}$) generate high shear stress causing **[[Hemolysis on CPB|hemolysis]]** (monitor plasma-free hemoglobin, LDH, and transmembrane $\Delta P$).
- **Not a "Benign Mini-ECMO" (REST Trial Lesson):** Smaller cannulae reduce cannulation trauma, but full systemic anticoagulation is still required—causing significant **hemorrhagic complications (including ICH)** that outweighed ultra-protective ventilation benefits in the REST trial.
- **Avoid Pumpless $\text{AV-ECCO}_2\text{R}$ in Shock or Peripheral Arterial Disease:** Pumpless AV circuits fail in hypotension ($\text{MAP} < 60\text{ mmHg}$), create a left-to-right arteriovenous shunt that can strain a failing heart, and carry high rates of **distal limb ischemia**—monitor distal pulses/[[Cerebral Oximetry|NIRS]] continuously.
- **CRRT-Integrated Circuit Order:** When combining $\text{ECCO}_2\text{R}$ with CRRT in series, placing the **membrane lung *upstream* of the hemofilter** generally lowers clotting risk inside the gas exchanger (avoiding post-filter hemoconcentrated blood), though exact sequence must follow the specific device IFU.
