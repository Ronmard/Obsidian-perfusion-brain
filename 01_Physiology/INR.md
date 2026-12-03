---
domain: physiology
tags:
  - perfusion
  - abcp
  - coagulation
  - warfarin
  - diagnostics
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
---

# INR

## Overview
- **International Normalized Ratio (INR):** Standardized dimensionless ratio derived from the **Prothrombin Time (PT)** to eliminate inter-laboratory variability caused by differing commercial thromboplastin reagents.
- **Pathways Assessed:** Evaluates the **Extrinsic Pathway (Factor VII)** and **Common Pathway (Factors X, V, Prothrombin/II, and [[Fibrinogen]])** of the [[Coagulation Cascade]] (see [[Intrinsic and Extrinsic Pathways]]).
- **Primary Clinical Roles in Cardiovascular Perfusion:**
  - Gold-standard monitoring assay for [[Vitamin K Antagonists (VKA)]] ([[Warfarin]]), particularly in patients with mechanical heart valves, [[Durable LVAD]] support, or [[Veno-Arterial ECMO Circuit]] transitioning to oral anticoagulation.
  - Preoperative screen for hepatic synthetic dysfunction (Factors II, VII, IX, X, V) and vitamin K deficiency prior to [[Initiation of Cardiopulmonary Bypass]].

## Clinical Targets & Formulas
- **INR Calculation Formula:**
  $$\text{INR} = \left(\frac{\text{PT}_{\text{patient}}}{\text{PT}_{\text{mean normal control}}}\right)^{\text{ISI}}$$
  - **$\text{PT}_{\text{patient}}$ / $\text{PT}_{\text{control}}$:** Time (seconds) to fibrin clot formation after adding tissue factor (thromboplastin) and $Ca^{2+}$ to citrated plasma.
  - **$\text{ISI}$ (International Sensitivity Index):** Reagent-specific exponent calibrating the thromboplastin reagent against the WHO international reference preparation (sensitive human recombinant reagents have $\text{ISI} \approx 1.0\text{--}1.4$).
- **Reference Ranges & Perioperative Cardiac Targets:**
  - **Normal Adult Baseline (Off Anticoagulation):** $\text{PT} = 11\text{--}13.5\text{ s}$; **$\text{INR} = 0.8\text{--}1.2$**.
  - **Preoperative Elective Sternotomy Threshold:** **$\text{INR} \le 1.5$** (hold [[Warfarin]] $\sim 5\text{ days}$ pre-op; bridge high-risk mechanical valve patients with [[Unfractionated Heparin]] or [[Low-Molecular-Weight Heparins (LMWH)]]).
  - **Therapeutic Anticoagulation Targets:**
    - **Mechanical Aortic Valve:** **$\text{INR} = 2.0\text{--}3.0$**.
    - **Mechanical Mitral Valve / High Thromboembolic Risk:** **$\text{INR} = 2.5\text{--}3.5$**.
    - **[[Durable LVAD]] (e.g., HeartMate 3):** **$\text{INR} = 2.0\text{--}3.0$**.
- **Urgent / Emergent [[Warfarin]] Reversal (Pre-CPB / Active Hemorrhage):**
  - **[[4-Factor PCC]]:** **$25\text{--}50\text{ U/kg}$ IV** tiered by INR ($25\text{ U/kg}$ if INR $2\text{--}4$; $35\text{ U/kg}$ if INR $4\text{--}6$; $50\text{ U/kg}$ if INR $> 6$) + **[[Vitamin K1 (Phytonadione)]] $5\text{--}10\text{ mg}$ slow IV** (prevents rebound INR elevation at $6\text{--}12\text{ h}$ as exogenous Factor VII clears).
  - **Plasma Alternative (if PCC unavailable):** $15\text{--}30\text{ mL/kg}$ plasma (slower, high volume overload risk).

## Pearls & Pitfalls
- **Factor VII Drives Early INR Changes, Not Factor II:** Because Factor VII has the shortest half-life ($3\text{--}6\text{ h}$), INR rises within $24\text{--}48\text{ h}$ of starting [[Warfarin]] while Prothrombin (Factor II, [[Thrombin]] precursor, $t_{1/2} \approx 60\text{--}72\text{ h}$) remains active and Protein C ($t_{1/2} \approx 6\text{--}8\text{ h}$) drops—creating a transient hypercoagulable window that mandates parenteral bridging.
- **Normal INR Does NOT Exclude DOACs or Direct Thrombin Inhibitors:** [[Apixaban]], [[Rivaroxaban]], [[Edoxaban]], and [[Dabigatran]] variably and unreliably prolong PT/INR depending on the reagent; a normal INR cannot rule out clinically significant DOAC anticoagulation before cardiac surgery.
- **Poor Predictor of Post-CPB Microvascular Bleeding:** Mild post-bypass INR elevation ($1.3\text{--}1.6$) frequently reflects hemodilution rather than critical factor depletion; guide post-[[Protamine Sulfate]] factor or [[Prothrombin Complex Concentrate]] dosing with clinical bleeding plus [[Thromboelastography]] / [[Rotational Thromboelastometry]] rather than isolated INR.
- **Elevated INR in Liver Failure Does NOT Protect Against Circuit Thrombosis:** Cirrhotic patients have parallel decreases in [[Antithrombin III]] and Protein C/S alongside elevated Factor VIII/vWF, so high baseline INR does not prevent [[Clotted Circuit or Oxygenator Thrombosis]] or reduce CPB heparin requirements.
- **Pre-Analytical Artifacts:** Underfilled sodium citrate tubes (excess anticoagulant-to-plasma ratio), severe polycythemia, or sample contamination with heparinized arterial lines artificially prolongs PT/INR.
