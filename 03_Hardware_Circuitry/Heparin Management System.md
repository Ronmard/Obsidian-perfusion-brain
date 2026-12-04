---
domain: hardware
tags:
  - perfusion
  - abcp
  - hms
  - heparin-management
  - protamine-titration
  - anticoagulation
  - point-of-care
  - hardware
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Despotis et al., Heparin-Protamine Titration and Blood Conservation (Anesthesiology / JTCVS)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Heparin Management System

## Overview
- **Point-of-care individualized anticoagulation and protamine titration analyzer** (most commonly the **Medtronic HMS Plus**) that combines **[[Activated Clotting Time|ACT]]** measurement with **automated heparin-protamine titration** to quantify both patient-specific heparin sensitivity and actual circulating whole-blood [[Unfractionated Heparin]] concentration ($\text{U/mL}$).
- **Three Core Assay Cartridges:**
  - **Heparin Dose Response (HDR) Cartridge (Pre-Bypass):** 6-channel cartridge containing known incremental concentrations of heparin and **kaolin** activator across pairs of wells. Generates an individualized linear **heparin dose-response slope** to calculate the exact loading dose required to reach the target ACT (e.g., $480\text{ s}$) and establishes the patient's **target heparin concentration** ($\text{U/mL}$ or $\text{mg/kg}$).
  - **Heparin Assay Cartridge (HPT — Automated Protamine Titration):** 4- or 6-channel cartridge containing graduated known amounts of **[[Protamine Sulfate]]** plus **thromboplastin** activator (calibrated in **$\text{mg/kg}$** across color-coded ranges: e.g., **Red** low-range $0.0\text{--}0.9\text{ mg/kg}$ and **Yellow** $0.0\text{--}1.5\text{ mg/kg}$ for post-protamine checks; **Gold** $1.5\text{--}4.0\text{ mg/kg}$, **Blue** $2.5\text{--}4.0\text{ mg/kg}$, and **White** $2.5\text{--}5.0\text{ mg/kg}$ for mid-range CPB; **Black** $3.5\text{--}6.0\text{ mg/kg}$ and **Purple** $4.5\text{--}6.0\text{ mg/kg}$ for high-range CPB). The **first channel to clot** represents the exact stoichiometric protamine-to-heparin neutralization point, directly quantifying circulating heparin concentration independent of hemodilution or hypothermia.
  - **Kaolin ACT Cartridge:** Dual-channel high-range ACT measurement using mechanical plunger-drop optical detection.
- **Clinical Rationale:** Unlike standalone [[Activated Clotting Time]]—which is confounded by [[Hypothermia Physiology|hypothermia]], hemodilution, and thrombocytopenia—maintaining a stable **individualized heparin concentration** suppresses subclinical thrombin generation (F1+2, fibrinopeptide A) on CPB and reduces post-bypass **[[Protamine Sulfate]]** overdose, preserving platelet function and reducing postoperative bleeding.

## Clinical Targets & Formulas
- **Estimated Blood Volume (EBV) Input (Nadler / Weight-Based):**
  $$\text{EBV} \approx 65\text{--}75\text{ mL/kg} \quad (\text{or } \text{BSA/height/weight-adjusted via HMS algorithm})$$
- **Individualized Heparin Loading Dose (from HDR Slope):**
  $$\text{Heparin Dose (IU)} = \text{Target Heparin Concentration (U/mL)} \times \text{EBV (mL)}$$
  - Typical target circulating heparin concentration on adult CPB: **$3.0\text{--}4.5\text{ U/mL}$** (commonly **$3.0\text{--}4.0\text{ U/mL}$**; individualized from pre-bypass HDR).
- **Maintenance Heparin Supplementation on CPB:**
  $$\text{Supplemental Heparin (IU)} = (\text{Target Conc.} - \text{Measured Conc.}) \times \left(\text{EBV} + \text{Prime Volume}\right)$$
  - Maintain **both** target circulating heparin concentration **and** $\text{ACT} \ge 480\text{ s}$ throughout CPB.
- **Automated [[Protamine Sulfate]] Reversal Calculation:**
  $$\text{Protamine Dose (mg)} = \text{Measured Circulating Heparin (U/mL)} \times \text{EBV (mL)} \times \frac{\text{Protamine Ratio (mg per 100 IU)}}{100}$$
  - Standard HMS stoichiometric ratio: **$1.0\text{--}1.3\text{ mg}$ protamine per $100\text{ IU}$** of remaining circulating heparin (rather than fixed $1:1$ of total heparin given during the case), often cutting total protamine dose by **$30\text{--}50\%$**.
- **Post-Protamine Residual Heparin Check:**
  - Use a low-range cartridge (**$0.0\text{--}1.0\text{ U/mL}$**) $5\text{--}10\text{ min}$ after protamine; target **$0.0\text{ U/mL}$** circulating heparin and return of ACT to baseline.

## Pearls & Pitfalls
- **Overdose of Protamine Causes Paradoxical Coagulopathy:** Excess [[Protamine Sulfate]] (protamine:heparin ratio $> 1.3\text{--}1.5:1$) directly inhibits platelet aggregation, impairs thrombin generation, and prolongs ACT; HMS titration prevents protamine overdose and reduces postoperative blood loss and transfusion (STS/SCA/AmSECT Class IIa recommendation).
- **Accurate Patient Weight, Height & Prime Volume Are Critical:** Because HMS calculates absolute heparin and protamine doses by multiplying concentration ($\text{U/mL}$) by **EBV** (and circuit prime volume on CPB), entering an inaccurate weight, failing to account for obesity (use lean/adjusted body weight or Nadler formula), or omitting significant fluid shifts/[[Hemoconcentrator|ultrafiltration]] directly skews recommended doses.
- **Recognizing [[Heparin Resistance]] Early on HDR:** A flat HDR curve (very high calculated heparin concentration $> 4.5\text{--}6.0\text{ U/mL}$ required to reach target ACT, or slope $< 80\text{ s/(U/mL)}$) immediately flags **[[Antithrombin III]] deficiency** before CPB initiation—treat with [[Antithrombin III Concentrate]] rather than blindly escalating heparin.
- **Cartridge Range Selection Matters:** If the patient's true heparin concentration lies **above** the highest well or **below** the lowest well of the selected cartridge (e.g., running a Red/Yellow low-range cartridge during full CPB or a Purple/Black high-range cartridge post-protamine), the assay will either "rail" (no clear nadir) or misread—always select the cartridge bracket matching the expected concentration.
- **Detecting Post-Bypass Heparin Rebound:** A normal ACT does not rule out low-level heparin rebound ($0.1\text{--}0.4\text{ U/mL}$) from adipose/endothelial stores or reinfused cell-saver/pump blood; a low-range HMS protamine titration cartridge cleanly detects residual heparin so small targeted protamine doses ($25\text{--}50\text{ mg}$) can be given safely.
