---
domain: technique
tags:
  - perfusion
  - abcp
  - anticoagulation
  - act
  - heparin
  - hms
  - cpb-conduct
  - technique
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (Ann Thorac Surg, 2018)"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Anticoagulation Monitoring Protocol

## Overview
- Systematic perioperative protocol for dosing, monitoring, maintaining, and reversing systemic anticoagulation during CPB to prevent catastrophic **[[Clotted Circuit or Oxygenator Thrombosis]]** and subclinical thrombin generation while minimizing postoperative coagulopathy and bleeding.
- **Two Primary Monitoring Paradigms (2018 STS/SCA/AmSECT Guidelines):**
  1. **Functional Whole-Blood Clotting Time ([[Activated Clotting Time|ACT]]):** Standard point-of-care assay measuring intrinsic contact-pathway inhibition (using kaolin or celite activators); required before cannulation, before [[Initiation of Cardiopulmonary Bypass]], and serially throughout CPB.
  2. **Individualized Heparin-Concentration Monitoring ([[Heparin Management System|HMS]] / Heparin Dose-Response [HDR]):** Automated protamine-titration assay that determines patient-specific heparin sensitivity pre-CPB and directly measures whole-blood **heparin concentration ($\text{U/mL}$)** during CPB—preventing under-anticoagulation from **hemodilution/hypothermia-prolonged ACT** and reducing **[[Protamine Sulfate]]** overdose (Class IIa recommendation in STS/SCA/AmSECT guidelines).
- **Protocol Phases:**
  1. **Baseline:** Draw baseline [[Activated Clotting Time|ACT]] (and HDR if using [[Heparin Management System|HMS]]) prior to heparinization; review history for [[Heparin-Induced Thrombocytopenia|HIT]] (use [[Bivalirudin]] or [[Argatroban]] per [[HIT Management on CPB]]) or risk factors for **[[Heparin Resistance]]** (preoperative UFH infusion, [[Antithrombin III]] deficiency, thrombocytosis, sepsis, endocarditis).
  2. **Loading & Pre-Initiation Gate:** Administer systemic **[[Unfractionated Heparin]]** via central venous line (confirming blood return), wait $3\text{--}5\text{ minutes}$, and verify therapeutic ACT (and target heparin concentration if using HMS) **before** arterial cannulation, cardiotomy suction activation, or CPB initiation. Add heparin to the CPB prime.
  3. **On-Bypass Surveillance:** Repeat ACT (and heparin level if using HMS) **every $30\text{ minutes}$** (or more frequently during prolonged normothermia, high urine output, [[Conventional Ultrafiltration|CUF]], or [[Zero-Balance Ultrafiltration|ZBUF]]), redosing [[Unfractionated Heparin]] to stay above target thresholds.
  4. **Post-Bypass Reversal & Confirmation:** After [[Weaning and Separation from CPB]] (and [[Modified Ultrafiltration|MUF]], if performed), reverse with [[Protamine Sulfate]] per [[Post-Bypass Protamine Administration]] and verify return of ACT to within **$10\%$ of baseline** (and zero residual heparin on HMS/heparinase-TEG).

## Clinical Targets & Formulas
- **Standard [[Unfractionated Heparin]] Dosing:**
  - **Initial Loading Dose:** **$300\text{--}400\text{ U/kg}$** IV via central line (or individualized via HMS HDR slope).
  - **CPB Prime Heparin:** **$5000\text{--}10000\text{ U}$** (adult; typically $3\text{--}5\text{ U/mL}$ of prime volume, or $1000\text{--}2000\text{ U}$ in pediatric circuits).
  - **On-Bypass Redosing:** **$50\text{--}100\text{ U/kg}$** (or **$5000\text{--}10000\text{ U}$** adult bolus) whenever ACT approaches or falls below target (or HMS-calculated dose to restore target heparin concentration).
- **Mandatory Target Thresholds:**
  - **Baseline ACT:** **$80\text{--}130\text{ s}$**.
  - **Pre-Cannulation / Cardiotomy Suction Threshold:** **$\text{ACT} \ge 300\text{ s}$** (minimum for aortic cannulation/suckers; full CPB requires target below).
  - **Therapeutic CPB Target ACT:** **$\ge 480\text{ s}$** (uncoated circuits / celite or kaolin standard; **$\ge 400\text{--}480\text{ s}$** acceptable with modern **[[Biocompatible Circuit Coatings]]** per device IFU and institutional protocol, though STS/SCA/AmSECT recommends **$\ge 480\text{ s}$** for maximal safety).
  - **Target Whole-Blood Heparin Concentration (HMS):** **$3.0\text{--}4.0\text{ U/mL}$** (minimum $\ge 2.5\text{--}3.0\text{ U/mL}$).
  - **Testing Interval:** Every **$30\text{ minutes}$** on CPB (and $3\text{--}5\text{ min}$ after any heparin bolus or protamine completion).
- **Heparin Sensitivity Index (HSI):**
  $$\text{HSI} = \frac{\text{ACT}_{\text{post-heparin}} - \text{ACT}_{\text{baseline}}}{\text{Heparin Loading Dose (U/kg)}}$$
  - **Normal HSI:** **$1.0\text{--}1.3\text{ s/(U/kg)}$**.
  - **[[Heparin Resistance]]:** **$\text{HSI} < 1.0\text{ s/(U/kg)}$** (or failure to achieve $\text{ACT} \ge 480\text{ s}$ after $\ge 500\text{--}600\text{ U/kg}$ UFH) → treat with **[[Antithrombin III Concentrate]]** ($500\text{--}1000\text{ IU}$ or $15\text{--}25\text{ U/kg}$; Class I recommendation) or FFP per [[Heparin Resistance Management Algorithm]].
- **[[Bivalirudin]] Alternative Monitoring ([[HIT Management on CPB]]):**
  - Target **$\text{ACT} > 2.5 \times \text{baseline}$** (typically **$\ge 400\text{--}450\text{ s}$**; note ACT plateaus at high DTI levels—ecarin clotting time [ECT] is more linear where available).

## Pearls & Pitfalls
- **False ACT Prolongation (Silent Thrombin Generation Hazard):** **Hypothermia**, **severe hemodilution**, **thrombocytopenia**, **hypofibrinogenemia**, and **aprotinin** (with celite activator—always use **kaolin** with aprotinin) all artificially prolong ACT even when actual heparin concentration has fallen below $2.0\text{ U/mL}$. Relying on ACT alone during prolonged hypothermic CPB risks silent fibrin deposition; pairing ACT with **[[Heparin Management System|HMS]]** avoids this trap.
- **Heparin Administration Route Verification:** Always administer loading heparin via a verified central venous catheter (or directly into the right atrium by the surgeon)—subcutaneous extravasation or a clamped/infiltrated peripheral IV causes apparent "heparin resistance" with zero anticoagulation.
- **Never Activate Cardiotomy Suckers Without Confirmed ACT:** Suctioning shed blood into the [[Hard-Shell Venous Reservoir]] prior to therapeutic heparinization exposes tissue factor to the circuit and can rapidly trigger **[[Clotted Circuit or Oxygenator Thrombosis]]**.
- **Heparin Rebound Post-Reversal:** $1\text{--}6\text{ hours}$ after [[Post-Bypass Protamine Administration]], tissue-bound/protein-bound heparin can re-enter circulation after shorter-acting protamine is cleared, prolonging ACT and causing mediastinal bleeding—confirm with **[[Thromboelastography|TEG]] (CK vs. CKH heparinase R-time)** or **[[Rotational Thromboelastometry|ROTEM]] (INTEM vs. HEPTEM)** and treat with small incremental protamine doses ($25\text{--}50\text{ mg}$).
- **Avoid Stagnant Blood with [[Bivalirudin]]:** Unlike heparin, bivalirudin is cleaved proteolytically by thrombin within stagnant blood ($t_{1/2} \approx 25\text{ min}$)—keep all circuit limbs, reservoirs, and cardioplegia lines continuously circulating or flushed to prevent localized clotting.
