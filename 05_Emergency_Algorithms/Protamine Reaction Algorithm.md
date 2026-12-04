---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - protamine
  - anaphylaxis
  - pulmonary-hypertension
  - crisis-management
status: verified
sources:
  - "Horrow JC. Protamine: A Review of Its Toxicity (Anesth Analg, 1985)"
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Protamine Reaction Algorithm

## Overview
- A **Protamine Reaction** is an acute, potentially lethal hemodynamic or respiratory crisis occurring during **[[Post-Bypass Protamine Administration]]** to reverse **[[Unfractionated Heparin]]**, ranging from benign rate-dependent vasodilation to catastrophic pulmonary vasoconstriction and **acute right ventricular (RV) failure**.
- **Horrow Classification of Protamine Reactions (ABCP High-Yield):**
  1. **Type I — Rate-Dependent Hypotension:**
     - *Mechanism:* Non-immunologic mast-cell histamine release and direct systemic arterial/venous vasodilation caused by **rapid infusion**.
     - *Presentation:* Falling **[[Mean Arterial Pressure|MAP]]** and **[[Systemic Vascular Resistance|SVR]]** without bronchospasm or pulmonary hypertension.
  2. **Type II — Anaphylactic / Anaphylactoid Reaction:**
     - *Subtypes:* **Type IIa** (true IgE-mediated anaphylaxis — prior sensitization via **NPH insulin**, prior protamine exposure, or vasectomy); **Type IIb** (immediate non-IgE anaphylactoid complement activation); **Type IIc** (delayed non-cardiogenic pulmonary edema / capillary leak).
     - *Presentation:* Severe distributive shock, **bronchospasm** (sharp rise in peak airway pressures), flushing/urticaria, and angioedema.
  3. **Type III — Catastrophic Pulmonary Vasoconstriction:**
     - *Mechanism:* Heparin–protamine polyionic complexes activate complement (C5a) $\rightarrow$ massive **thromboxane $\text{A}_2$ ($\text{TXA}_2$)** release from pulmonary intravascular macrophages and platelets $\rightarrow$ abrupt, severe **[[Pulmonary Vascular Resistance|PVR]]** surge.
     - *Presentation:* Skyrocketing **mPAP** and **CVP**, acute **RV distension/failure** on TEE/direct visualization, underfilled/empty LV, and precipitous systemic hypotension (typically **without** bronchospasm).
- **Immediate Crisis Management Algorithm:**
  1. **STOP Protamine Infusion Immediately & Announce:** Alert surgeon, anesthesiologist, and perfusionist (*"Protamine reaction — protamine OFF!"*). Keep cardiotomy suckers **OFF**.
  2. **Rapidly Classify & Stabilize Airway/Oxygenation:**
     - Switch to **$\text{FiO}_2 = 1.0$** and mild hyperventilation (avoid hypoxia, hypercapnia, and acidosis, which exacerbate PVR).
     - Inspect peak airway pressures, PAP/CVP, and TEE/surgical field to distinguish **Type I** (isolated low SVR), **Type II** (bronchospasm + vasoplegia), and **Type III** (high PAP + distended RV + empty LV).
  3. **Targeted Pharmacologic Resuscitation:**
     - **Type I (Mild/Moderate):** Pause protamine, give IV volume + $\alpha_1$-agonist (**[[Phenylephrine]]** or **[[Norepinephrine]]**), then resume protamine slowly once hemodynamically stable.
     - **Type II (Anaphylaxis / Anaphylactoid):**
       - **[[Epinephrine]]** first-line ($10\text{--}100\text{ }\mu\text{g}$ IV boluses, escalating to $0.5\text{--}1\text{ mg}$ for cardiac arrest, plus infusion).
       - Aggressive crystalloid/colloid resuscitation, $\text{H}_1$/$\text{H}_2$ antagonists (diphenhydramine, famotidine), **[[Corticosteroids on CPB|hydrocortisone/methylprednisolone]]**, inhaled $\beta_2$-agonist (albuterol) for bronchospasm, and **[[Vasopressin]]** / **[[Methylene Blue]]** for refractory **[[Vasoplegic Syndrome|vasoplegia]]**.
     - **Type III (Catastrophic Pulmonary Vasoconstriction / RV Failure):**
       - **Selective pulmonary vasodilators:** **[[Inhaled Nitric Oxide]]** ($20\text{--}40\text{ ppm}$) and/or inhaled **[[Epoprostenol]]**; consider **[[Milrinone]]** (inhaled or IV if MAP permits) and **[[Nitroglycerin]]**.
       - **Maintain RV coronary perfusion:** **[[Norepinephrine]]** and/or **[[Vasopressin]]** (preserves SVR with minimal PVR increase) plus **[[Epinephrine]]** for RV inotropy; **avoid excessive fluid loading** of an already overdistended RV!
  4. **Re-Heparinize & Re-Initiate CPB Immediately If Refractory:**
     - If cardiovascular collapse or severe RV failure does not respond immediately, prepare to **crash back onto CPB**.
     - **MANDATORY:** Administer a full re-heparinization bolus (**[[Unfractionated Heparin]]** $300\text{--}400\text{ U/kg}$ IV) and confirm **[[Activated Clotting Time|ACT]]** $\ge 480\text{ s}$ **BEFORE** resuming CPB or turning cardiotomy suckers back on (prevents instantaneous **[[Clotted Circuit or Oxygenator Thrombosis]]**).
  5. **Post-Stabilization Heparin Management:**
     - After a severe Type II or Type III reaction, **do not re-challenge with protamine**; allow **spontaneous heparin clearance** ($t_{1/2} \approx 60\text{--}90\text{ min}$), optimize hemostasis with **[[Tranexamic Acid]]** / **[[Aminocaproic Acid]]** and **[[Thromboelastography|TEG]]**/**[[Rotational Thromboelastometry|ROTEM]]**-guided blood products.

## Clinical Targets & Formulas
- **Standard Reversal Ratio & Safe Infusion Rate:**
  $$\text{Protamine Dose (mg)} \approx 1.0\text{ mg per } 100\text{ U of active residual heparin}$$
  - Prefer **[[Heparin Management System|HMS]]** protamine titration to avoid excess free protamine.
  - Administer a **$5\text{--}25\text{ mg}$ test dose** first (typically $10\text{--}25\text{ mg}$ slowly, or $5\text{--}10\text{ mg}$ in high-risk/sensitized patients), then infuse slowly over **$10\text{--}15\text{ min}$** ($\le 50\text{ mg}$ per $10\text{ min}$).
- **Pulmonary Vascular Resistance ([[Pulmonary Vascular Resistance|PVR]]):**
  $$\text{PVR} = \frac{\text{mPAP} - \text{PCWP}}{\text{CO}} \times 80 \quad (\text{normal: } 50\text{--}150\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5})$$
- **RV Coronary Perfusion Pressure ([[Coronary Perfusion Pressure]]):**
  $$\text{CPP}_{\text{RV}} = \text{MAP} - \text{RVEDP}$$
  - **Target:** Keep **$\text{MAP} > \text{mPAP}$** (ideally $\text{MAP} \ge 65\text{--}75\text{ mmHg}$) to prevent RV subendocardial ischemia during acute Type III pulmonary hypertension.
- **Emergency Drug Dosing:**
  - **[[Epinephrine]]:** $10\text{--}100\text{ }\mu\text{g}$ IV bolus (escalate to $0.5\text{--}1\text{ mg}$ in arrest); infusion $0.02\text{--}0.2\text{ }\mu\text{g/kg/min}$.
  - **[[Inhaled Nitric Oxide]]:** $20\text{--}40\text{ ppm}$ into ventilator inspiratory limb.
  - **Re-heparinization for crash return to CPB:** **$300\text{--}400\text{ U/kg}$** **[[Unfractionated Heparin]]** IV (target **[[Activated Clotting Time|ACT]]** $\ge 480\text{ s}$).

## Pearls & Pitfalls
- **NEVER Crash Back Onto CPB Without Full Re-Heparinization:** Returning to CPB after protamine has been infused—without giving a full $300\text{--}400\text{ U/kg}$ heparin bolus first—will cause rapid, fatal **[[Clotted Circuit or Oxygenator Thrombosis]]**.
- **Keep the Aortic Cannula In Until Protamine Tolerance Is Proven:** Leaving the **[[Arterial Cannulae|arterial cannula]]** in place until at least $30\text{--}50\%$ of the protamine dose is safely infused allows rapid re-initiation of CPB if catastrophic Type III RV collapse strikes.
- **NPH Insulin Is the #1 Classic Risk Factor for Type II Anaphylaxis:** NPH (Neutral Protamine Hagedorn) insulin contains protamine; patients on NPH insulin have a **$10\text{--}30\times$ higher risk** of severe anaphylactic reactions (also screen for prior protamine exposure and vasectomy).
- **Avoid Protamine Overdose (Paradoxical Anticoagulation):** Excess unbound protamine ($> 1.3\text{:}1$ protamine-to-heparin ratio) inhibits thrombin, impairs platelet function, activates fibrinolysis, and paradoxically **increases postoperative bleeding**.
- **Paradoxical Benefit of Re-Heparinization in Type III Reactions:** Giving heparin when crashing back onto CPB not only anticoagulates the circuit, it also alters the heparin-protamine stoichiometric ratio and can rapidly attenuate complement/$\text{TXA}_2$-mediated pulmonary vasoconstriction.
