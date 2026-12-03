---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - pulmonary-vasodilator
  - vasodilator
  - rv-failure
  - methemoglobinemia
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "ELSO Red Book, 6th Ed. — Extracorporeal Life Support"
  - "Lei C, et al. Nitric Oxide Decreases Acute Kidney Injury and Stage 3 Chronic Kidney Disease after Cardiac Surgery (Am J Respir Crit Care Med, 2018)"
---

# Inhaled Nitric Oxide

## Overview
- **Inhaled Nitric Oxide (iNO; INOmax):** A **selective pulmonary vasodilator** gas belonging to [[Selective Pulmonary Vasodilators (RV Failure and Pulmonary Hypertension)]], delivered via the inspiratory limb of the ventilator circuit that lowers **[[Pulmonary Vascular Resistance]] (PVR)** and improves V/Q matching **without causing systemic hypotension** (preserves **[[Systemic Vascular Resistance]] (SVR)** and **[[Mean Arterial Pressure]] (MAP)**).
- **Mechanism of Action:**
  - Diffuses across the alveolar-capillary membrane into vascular smooth muscle of **ventilated alveoli**, activating **soluble guanylyl cyclase (sGC)** $\to$ $\uparrow$ **cGMP** $\to$ $\downarrow$ intracellular $\text{Ca}^{2+}$ $\to$ **pulmonary arteriolar smooth muscle relaxation**.
  - **Pulmonary Selectivity:** Upon entering the pulmonary capillary blood, NO is **instantly scavenged and inactivated by oxyhemoglobin** ($t_{1/2} < 5\text{ sec}$), forming **methemoglobin (MetHb)** and **nitrate ($\text{NO}_3^-$)**—preventing systemic arterial vasodilation.
  - **Improved V/Q Matching:** Because iNO reaches only ventilated lung units, it selectively dilates vessels in ventilated zones and redirects flow away from unventilated/atelectatic regions, **reducing [[Pulmonary Mechanics and Shunt Fraction|intrapulmonary shunt ($\dot{Q}_s/\dot{Q}_t$)]]** and improving $\text{PaO}_2/\text{FiO}_2$ (opposite of IV vasodilators like **[[Nitroglycerin]]** or **[[Sodium Nitroprusside]]**, which abolish hypoxic pulmonary vasoconstriction).
- **Clinical Role in Cardiac Surgery & Perfusion:**
  - **Acute right ventricular (RV) failure & pulmonary hypertension** during **[[Weaning and Separation from CPB]]** (mitral/tricuspid valve surgery, heart/lung transplantation, **[[Durable LVAD]]** implantation, and **[[Pediatric and Neonatal CPB]]** for reactive pulmonary hypertension).
  - **Persistent pulmonary hypertension of the newborn (PPHN)** and severe refractory hypoxemia (often as a bridge to or adjunct with **[[Veno-Venous ECMO Circuit|VV-ECMO]]**).
  - **Sweep-Gas Delivery on CPB (Investigational / Emerging):** Administration of iNO ($20\text{--}40\text{ ppm}$) into the **[[Hollow-Fiber Membrane Oxygenator]]** sweep gas during CPB to oxidize plasma-free hemoglobin (from **[[Hemolysis on CPB]]**), attenuate **[[Systemic Inflammatory Response Syndrome]] (SIRS)**, and potentially reduce **[[Acute Kidney Injury on CPB]]**.
- **Contraindications & Cautions:** Contraindicated in neonates with right-to-left shunting dependent on a patent ductus arteriosus (e.g., critical LV outflow obstruction) and congenital methemoglobin reductase deficiency; use caution in severe LV dysfunction (acute PVR reduction can precipitate pulmonary edema) and never discontinue abruptly (risk of rebound pulmonary hypertension and acute RV failure).

## Clinical Targets & Formulas
- **Standard Inhaled Dosing (Adult & Pediatric):**
  - **Starting / Typical Dose:** **$20\text{ ppm}$** (effective range **$5\text{--}40\text{ ppm}$**).
  - **Maximum Dose:** **$40\text{ ppm}$** in routine practice (FDA max $80\text{ ppm}$, but doses $> 40\text{ ppm}$ rarely improve PVR further and markedly increase **MetHb** and **$\text{NO}_2$** toxicity).
- **Mandatory Safety & Toxicity Monitoring Thresholds (HIGH-YIELD BOARD NUMBERS):**
  - **Methemoglobin (MetHb):** Monitor via **co-oximetry** every $4\text{--}12\text{ hr}$; maintain **$< 2\%$** (reduce iNO if **$> 5\%$**; treat symptomatic MetHb $> 20\text{--}30\%$ with **[[Methylene Blue]]** $1\text{--}2\text{ mg/kg}$ IV).
  - **Nitrogen Dioxide ($\text{NO}_2$):** Continuously monitored inline; maintain **$< 1\text{--}2\text{ ppm}$** (alarm at **$2\text{--}3\text{ ppm}$**; toxic pulmonary edema and epithelial injury at $> 5\text{ ppm}$).
- **Key Physiological & Chemical Equations:**
  $$\text{PVR (dyn}\cdot\text{s/cm}^5\text{)} = \frac{\text{mPAP} - \text{PCWP}}{\text{CO}} \times 80 \qquad \left(\text{Normal: } 50\text{--}150\text{ dyn}\cdot\text{s/cm}^5 \text{ or } < 2\text{ Wood units}\right)$$
  $$\text{NO} + \text{OxyHb (Fe}^{2+}\text{)} \longrightarrow \text{MetHb (Fe}^{3+}\text{)} + \text{NO}_3^- \quad (\text{intravascular inactivation})$$
  $$2\text{NO} + \text{O}_2 \longrightarrow 2\text{NO}_2 \quad (\text{rate proportional to } [\text{NO}]^2 \times [\text{O}_2] \times \text{transit time})$$
- **Pharmacokinetics:**
  - **Onset:** **$1\text{--}3\text{ min}$** (immediate pulmonary vasodilation).
  - **Half-Life ($t_{1/2}$):** **$< 5\text{ seconds}$** in blood; renal excretion of $\text{NO}_3^-$ ($> 70\%$ within $48\text{ hr}$).

## Pearls & Pitfalls
- **Rebound Pulmonary Hypertension (CRITICAL BOARD PEARL):** Exogenous iNO suppresses endogenous **endothelial nitric oxide synthase (eNOS)**. **NEVER stop iNO abruptly**—doing so triggers severe rebound pulmonary vasoconstriction, acute RV collapse, and profound hypoxemia. Wean slowly in stepwise increments (e.g., $20 \to 10 \to 5 \to 2 \to 1\text{ ppm}$), and consider bridging with a PDE-5 inhibitor (**[[Sildenafil]]**) or inhaled **[[Epoprostenol]]**.
- **Left Ventricular Failure / Pulmonary Venous Obstruction Pitfall:** In patients with severe LV systolic/diastolic dysfunction, mitral stenosis, or pulmonary veno-occlusive disease, unloading the RV increases pulmonary venous return to a non-compliant left heart $\to$ **acute cardiogenic pulmonary edema** and rising PCWP.
- **Methemoglobinemia & Pulse Oximetry:** MetHb shifts the **[[Oxyhemoglobin Dissociation Curve]]** to the **left** (impairing tissue $\text{O}_2$ unloading) and causes standard $\text{SpO}_2$ probes to plateau around **$85\%$** regardless of true $\text{PaO}_2$—always confirm with **co-oximetry**.
- **Minimizing $\text{NO}_2$ Formation:** Because $\text{NO}_2$ generation scales with $[\text{NO}]^2 \times \text{FiO}_2 \times \text{contact time}$, inject iNO **close to the patient Y-piece** (short transit time) and use the lowest effective iNO dose and $\text{FiO}_2$.
- **Platelet Function & Cost:** iNO increases platelet cGMP, causing mild, reversible inhibition of **[[Platelet Physiology and Dysfunction|platelet aggregation]]** (rarely causes major bleeding at $\le 40\text{ ppm}$). Because iNO is substantially more expensive than inhaled **[[Epoprostenol]]**, many cardiac surgical centers use inhaled [[Epoprostenol]] as a first-line, cost-effective alternative with comparable PVR reduction and no MetHb/$\text{NO}_2$ risk.
