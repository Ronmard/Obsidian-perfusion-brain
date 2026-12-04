---
domain: hardware
tags:
  - perfusion
  - abcp
  - act
  - anticoagulation
  - coagulation-monitoring
  - point-of-care
  - heparin
  - hardware
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Activated Clotting Time

## Overview
- **Point-of-care whole-blood functional coagulation assay** (introduced by Hattersley in 1966) used as the primary bedside monitor of systemic anticoagulation with [[Unfractionated Heparin]] (and direct thrombin inhibitors such as [[Bivalirudin]]) during cardiopulmonary bypass and [[ECMO Anticoagulation Management]].
- **Mechanism of Measurement:** Whole blood is added to a warmed ($37^\circ\text{C}$) tube or cartridge containing a **contact activator** that initiates the **intrinsic pathway** (Factor XII $\rightarrow$ XI $\rightarrow$ IX $\rightarrow$ X $\rightarrow$ thrombin $\rightarrow$ fibrin clot) of the [[Coagulation Cascade]]:
  - **Celite (Diatomaceous Earth):** Classic activator (e.g., Hemochron FTCA510); sensitive to aprotinin (causes artificial prolongation).
  - **Kaolin (Aluminum Silicate):** Commonly used in [[Heparin Management System]] (HMS Plus) and Hemochron cartridges; less affected by aprotinin, binds slightly more heparin than celite.
  - **Silica / Glass Beads + Phospholipids:** Used in micro-sample cartridge analyzers (e.g., Hemochron Signature Elite ACT+, i-STAT kaolin/celite ACT) requiring only $15\text{--}50\ \mu\text{L}$ of blood.
- **Clot Detection Technologies:**
  - **Mechanical Magnet-Switch (Hemochron Response):** Rotating tube with a small magnet; fibrin formation lifts the magnet away from a magnetic detector.
  - **Mechanical Plunger/Flag (Medtronic ACT Plus / HMS Plus):** A plunger rises and falls through blood; clot formation slows plunger descent, triggering optical detection.
  - **Optical Capillary Flow (Hemochron Signature Elite):** Blood is oscillated back and forth in a narrow microchannel; clot formation slows meniscus velocity past optical sensors.
  - **Electrochemical / Amperometric (Abbott i-STAT):** Measures thrombin cleavage of an electroactive peptide substrate rather than physical fibrin formation.

## Clinical Targets & Formulas
- **Normal Baseline ACT (Unanticoagulated):** **$80\text{--}130\text{ s}$** (device- and activator-dependent; typically $100\text{--}120\text{ s}$).
- **Standard Adult CPB Anticoagulation Targets:**
  - **Minimum Safe Threshold to Initiate CPB:** **$\ge 400\text{--}480\text{ s}$** (STS/SCA/AmSECT guidelines endorse **$\ge 480\text{ s}$** for standard non-coated circuits; **$\ge 400\text{ s}$** is used in select institutions with [[Biocompatible Circuit Coatings]] and verified heparin levels, though $\ge 480\text{ s}$ remains the board standard).
  - **Target During [[Bivalirudin]] CPB:** **$> 2.5 \times \text{baseline}$** (typically **$350\text{--}450\text{ s}$**).
  - **ECMO / ECLS Anticoagulation Target:** **$180\text{--}220\text{ s}$** (though increasingly supplemented by anti-Xa and aPTT).
  - **Post-[[Protamine Sulfate]] Reversal Target:** Return to within **$\pm 10\%$ of baseline** (typically **$< 130\text{--}140\text{ s}$**).
- **Testing Cadence ([[Anticoagulation Monitoring Protocol]]):**
  - Baseline pre-heparin $\rightarrow$ **$3\text{--}5\text{ min}$** post-heparin bolus $\rightarrow$ every **$20\text{--}30\text{ min}$** on CPB $\rightarrow$ **$3\text{--}5\text{ min}$** post-[[Protamine Sulfate]].
- **Linearity & Sensitivity Limit:**
  - ACT exhibits an approximately linear dose-response to [[Unfractionated Heparin]] between **$1.0\text{--}5.0\text{ U/mL}$**, but loses linearity at very high heparin levels ($> 5\text{ U/mL}$) and becomes insensitive to residual low-dose heparin ($< 0.5\text{ U/mL}$) after protamine reversal.
- **Heparin Sensitivity Index (HSI) for Detecting [[Heparin Resistance]]:**
  $$\text{HSI} = \frac{\text{ACT}_{\text{post-heparin}} - \text{ACT}_{\text{baseline}}}{\text{Heparin Dose (IU/kg)}}$$
  - **Normal HSI:** **$> 1.3\text{ s/(IU/kg)}$**.
  - **[[Heparin Resistance]]:** **$\text{HSI} < 1.0\text{--}1.3\text{ s/(IU/kg)}$** or failing to achieve $\text{ACT} \ge 480\text{ s}$ after **$\ge 500\text{ IU/kg}$** (commonly $500\text{--}600\text{ IU/kg}$ cumulative; suspected early if failing after $400\text{--}500\text{ IU/kg}$).

## Pearls & Pitfalls
- **ACT Is NOT a Direct Measure of Heparin Concentration:** ACT is a functional whole-blood clotting time prolonged by **[[Hypothermia Physiology|hypothermia]]**, **hemodilution** (especially fibrinogen $< 100\text{ mg/dL}$ or factor deficiency), **severe thrombocytopenia** ($< 50{,}000/\mu\text{L}$), **[[Platelet Physiology and Dysfunction|platelet dysfunction]]** (GPIIb/IIIa inhibitors), and **lupus anticoagulant**—all of which can falsely reassure the perfusionist that heparin is adequate when true plasma heparin concentration is subtherapeutic and thrombin generation is ongoing.
- **Device & Activator Non-Interchangeability:** Different platforms (e.g., Hemochron Signature Elite vs. Medtronic ACT Plus vs. i-STAT) can differ by **$50\text{--}100+\text{ s}$** on the exact same blood sample; never mix devices within a single case or apply one device's target range to another without institutional validation.
- **Subtherapeutic ACT Despite Escalating Heparin ([[Heparin Resistance]]):** Most commonly driven by **[[Antithrombin III]] deficiency** ($< 60\text{--}70\%$ activity, often from preoperative heparin infusion) or elevated Factor VIII/platelet factor 4; treat with **[[Antithrombin III Concentrate]]** (or FFP) per the [[Heparin Resistance Management Algorithm]].
- **Post-Protamine "Heparin Rebound" & Insensitivity:** Because ACT is relatively insensitive to low heparin levels ($0.1\text{--}0.4\text{ U/mL}$), a normal post-protamine ACT does not exclude residual circulating heparin—confirm with [[Heparin Management System]] protamine titration or [[Thromboelastography]] (heparinase cup) if bleeding persists.
- **Pre-Analytical Errors:** Inadequate mixing of blood with activator, delayed insertion into the warmer, air bubbles in micro-cartridges, or drawing from a heparinized arterial line without adequate waste volume will produce spuriously short or prolonged ACTs—always draw from a clean sample port and repeat unexpected outliers immediately.
