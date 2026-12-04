---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - heparin-resistance
  - anticoagulation
  - antithrombin-iii
  - crisis-management
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Levy JH, Connors JM. Heparin Resistance — Clinical Perspectives and Management Strategies (NEJM, 2021)"
---

# Heparin Resistance Management Algorithm

## Overview
- **[[Heparin Resistance]]** is the inability to achieve a target **[[Activated Clotting Time|ACT]]** ($\ge 480\text{ s}$, or $\ge 400\text{ s}$ per institutional protocol) despite **$\ge 500\text{ U/kg}$** (commonly **$500\text{--}600\text{ U/kg}$** cumulative; suspected early if failing after $400\text{--}500\text{ U/kg}$) of **[[Unfractionated Heparin]]**, placing the patient at immediate risk for **[[Clotted Circuit or Oxygenator Thrombosis]]** if **[[Initiation of Cardiopulmonary Bypass|CPB]]** is initiated prematurely.
- **Step-by-Step Crisis Management Algorithm (STS/SCA/AmSECT 2018):**
  1. **Verify Drug Delivery & Measurement Integrity First (Immediate 60-Second Check):**
     - Confirm central venous line patency (rule out infiltrated peripheral IV, turned stopcock, or heparin trapped in dead space) — administer heparin via a confirmed **central venous line** or directly into the right atrium by the surgeon.
     - Verify vial concentration ($1{,}000\text{ U/mL}$ vs. $10{,}000\text{ U/mL}$), lot/expiration, and weight-based dosing.
     - Repeat **[[Activated Clotting Time|ACT]]** on a second channel/cartridge using a clean blood sample; measure whole-blood heparin concentration via **[[Heparin Management System|HMS]]** if available.
  2. **Administer Supplemental [[Unfractionated Heparin]]:**
     - Give an additional **$100\text{--}200\text{ U/kg}$** IV bolus (typical ceiling **$500\text{--}600\text{ U/kg}$** cumulative) and recheck ACT after $3\text{--}5\text{ min}$ of circulation.
     - *Do not blindly escalate heparin indefinitely:* Beyond $500\text{--}600\text{ U/kg}$, **[[Antithrombin III]]** depletion creates a flat dose-response plateau while dramatically increasing post-CPB **heparin rebound**.
  3. **Replete [[Antithrombin III]] (First-Line Definitive Therapy):**
     - **Preferred (STS/SCA/AmSECT Class I):** Administer **[[Antithrombin III Concentrate]]** (**$500\text{--}1000\text{ IU}$** IV empiric bolus, or weight-based dosing) to restore AT-III activity to **$80\text{--}120\%$**.
     - **Alternative (Class IIa if concentrate unavailable):** Administer **Fresh Frozen Plasma (FFP)** **$2\text{--}4\text{ units}$** ($10\text{--}15\text{ mL/kg}$; each unit supplies $\sim 200\text{--}250\text{ IU}$ AT-III).
     - Recheck **[[Activated Clotting Time|ACT]]** $3\text{--}5\text{ min}$ post-infusion; initiate CPB only after target ACT is confirmed.
  4. **Evaluate for AT-Independent Resistance & Refractory Cases:**
     - If ACT remains subtherapeutic despite adequate heparin + AT-III repletion, evaluate **AT-independent mechanisms**: severe thrombocytosis (excess PF4 neutralizing heparin), endocarditis/sepsis/**[[Systemic Inflammatory Response Syndrome|SIRS]]** (high acute-phase heparin-binding proteins, Factor VIII, fibrinogen), high-dose **[[Nitroglycerin]]**, or occult **[[Heparin-Induced Thrombocytopenia|HIT]]** (check platelet count trend!).
     - If refractory (or if **[[HIT Management on CPB|HIT]]** is suspected), transition to a **direct thrombin inhibitor** (**[[Bivalirudin]]**) if surgically feasible, or manage with escalated heparin guided by **[[Heparin Management System|HMS]]** heparin concentration / anti-Xa levels per institutional protocol.
  5. **Intra-CPB & Post-CPB Surveillance:**
     - Check **[[Activated Clotting Time|ACT]]** every **$20\text{--}30\text{ min}$** on CPB and monitor oxygenator **transmembrane pressure gradient ($\Delta P$)** closely for early **[[Clotted Circuit or Oxygenator Thrombosis]]**.
     - Post-CPB, dose **[[Protamine Sulfate]]** using **[[Heparin Management System|HMS]]** titration (avoid fixed-ratio protamine overdose) and monitor for delayed **heparin rebound** $1\text{--}6\text{ hours}$ post-reversal.

## Clinical Targets & Formulas
- **Heparin Sensitivity Index (HSI):**
  $$\text{HSI} = \frac{\text{ACT}_{\text{post}} - \text{ACT}_{\text{baseline}}}{\text{Heparin Dose (U/kg)}}$$
  - **Normal:** $\text{HSI} \ge 1.3\text{ s/(U/kg)}$.
  - **[[Heparin Resistance]]:** **$\text{HSI} < 1.0\text{--}1.3\text{ s/(U/kg)}$** or failure to achieve $\text{ACT} \ge 480\text{ s}$ after **$\ge 500\text{ U/kg}$** (commonly $500\text{--}600\text{ U/kg}$ cumulative; suspected early if failing after $400\text{--}500\text{ U/kg}$).
- **Plasma-Derived [[Antithrombin III Concentrate]] Dosing Formula:**
  $$\text{AT-III Dose (IU)} = \frac{(\text{Target AT\%} - \text{Baseline AT\%}) \times \text{Weight (kg)}}{1.4}$$
  - **Normal AT-III activity:** $80\text{--}120\%$ (resistance frequently occurs at **$< 60\text{--}80\%$**).
  - **Empiric OR rescue dose:** **$500\text{--}1000\text{ IU}$** IV (recombinant AT-III uses a different weight/baseline formula per package insert).
- **Safe CPB Initiation Thresholds:**
  - **[[Activated Clotting Time|ACT]]:** **$\ge 480\text{ s}$** (or $\ge 400\text{ s}$ with biocompatible coated circuits per institutional standard).
  - **Whole-blood heparin concentration ([[Heparin Management System|HMS]]):** **$\ge 3.0\text{--}4.0\text{ U/mL}$**.

## Pearls & Pitfalls
- **NEVER Go on Bypass with a Subtherapeutic ACT:** Proceeding onto CPB before resolving heparin resistance risks catastrophic **[[Clotted Circuit or Oxygenator Thrombosis]]** and consumptive coagulopathy.
- **AT-III Concentrate Is Superior to FFP (STS/SCA/AmSECT Class I):** **[[Antithrombin III Concentrate]]** rapidly restores heparin sensitivity in a tiny volume without the hemodilution (which lowers **[[DO2i]]**), volume overload, or TRALI/TACO/infection risks of FFP.
- **Preoperative IV Heparin Is the #1 Cause of Acquired AT-III Deficiency:** Patients coming from the ICU/cath lab on continuous **[[Unfractionated Heparin]]** (e.g., ACS, **[[Intra-Aortic Balloon Pump|IABP]]**, **[[Impella]]**, **[[Veno-Arterial ECMO Circuit|ECMO]]**) routinely have depleted AT-III — anticipate resistance and keep **[[Antithrombin III Concentrate]]** immediately available.
- **Excessive Heparin Loading Causes Post-CPB Heparin Rebound:** Dumping $700\text{--}1{,}000\text{ U/kg}$ of heparin without addressing AT-III deficiency saturates endothelial/tissue binding sites, leading to delayed heparin release and postoperative bleeding hours after **[[Post-Bypass Protamine Administration]]**.
- **Always Screen for HIT When Resistance Coexists with Thrombocytopenia:** A patient on preoperative heparin with both **heparin resistance** and a **$> 50\%$ fall in platelets** may have **[[Heparin-Induced Thrombocytopenia|HIT]]** — do not continue escalating heparin blindly; pivot to **[[HIT Management on CPB]]**.
