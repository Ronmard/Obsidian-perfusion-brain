---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - anticoagulation
  - dti
  - hit
  - ecmo
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "ELSO Anticoagulation Guideline (2021)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Argatroban

## Overview
- Synthetic, small-molecule, univalent **Direct Thrombin Inhibitor (DTI)** derived from L-arginine that reversibly binds selectively to the **catalytic (active) site** of thrombin (Factor IIa).
- **[[Antithrombin III]]-independent:** Directly inhibits both circulating (free) thrombin and **fibrin/clot-bound thrombin**, preventing fibrin formation, activation of Factors V, VIII, and XIII, and thrombin-induced platelet aggregation (see [[Coagulation Cascade]]).
- **Metabolism & Clearance:** Predominantly **hepatic metabolism** (CYP3A4/5 hydroxylation and aromatization) with **biliary/fecal excretion**; **minimal renal clearance** (makes it preferred over [[Bivalirudin]] in patients with severe renal failure or dialysis dependence outside CPB, especially on [[ECMO Anticoagulation Management]]).
- **Clinical Role in Perfusion:**
  - Primary FDA-approved alternative anticoagulant for non-CPB management and [[ECMO Anticoagulation Management]] in patients with [[Heparin-Induced Thrombocytopenia]] (HIT).
  - **Not preferred for routine CPB** (unlike [[Bivalirudin]]) due to its longer half-life, hepatic-dependent clearance (impaired during hypothermia/CPB), lack of a reversal agent, and high risk of severe post-CPB hemorrhage; reserved for rare CPB cases only when [[Bivalirudin]] is unavailable or contraindicated (see [[HIT Management on CPB]]).

## Clinical Targets & Formulas
- **Pharmacokinetics:**
  - **Elimination Half-Life ($t_{1/2}$):**
    - Normal hepatic function: **$t_{1/2} \approx 39\text{--}51\text{ min}$** (longer than [[Bivalirudin]]'s $\sim 25\text{ min}$).
    - Moderate-to-severe hepatic impairment (Child-Pugh $> 6$): **$t_{1/2} \ge 150\text{--}180\text{ min}$** (up to $3\text{--}4\times$ prolongation).
  - **Steady-state anticoagulation:** Achieved in **$1\text{--}3\text{ h}$** after starting continuous infusion.
  - **Dialyzability:** Minimally dialyzable (~20% cleared by hemodialysis; cannot rely on [[Modified Ultrafiltration]]/hemofiltration for rapid clearance).
- **Standard Systemic / HIT & [[ECMO Anticoagulation Management]] Dosing:**
  - **Standard Adult HIT Infusion:** $2\text{ mcg/kg/min}$ IV (no bolus needed for non-emergent therapy).
  - **Critically Ill / Cardiac Surgery ICU / ECMO Starting Dose:** **$0.2\text{--}0.5\text{ mcg/kg/min}$** IV (markedly lower than standard $2\text{ mcg/kg/min}$ due to hepatic congestion, low cardiac output, and critical illness!).
  - **Moderate Hepatic Impairment:** Start at $\le 0.5\text{ mcg/kg/min}$ (titrate cautiously).
  - **Monitoring Targets (HIT / ECMO):**
    - **aPTT:** $1.5\text{--}3.0 \times \text{baseline}$ (typically **$50\text{--}75\text{ s}$** for ECMO; avoid $> 100\text{ s}$).
    - **Diluted Thrombin Time (dTT) / Ecarin Clotting Time (ECT):** More linear correlation than aPTT at high plasma concentrations.
- **Off-Label CPB Dosing (When [[Bivalirudin]] Is Unavailable — High Bleeding Risk):**
  - **Initial Bolus:** $0.1\text{--}0.3\text{ mg/kg}$ ($100\text{--}300\text{ mcg/kg}$) IV.
  - **Maintenance Infusion:** $5\text{--}10\text{ mcg/kg/min}$ IV (adjusted by [[Activated Clotting Time]]).
  - **Target [[Activated Clotting Time]] (ACT):** $\ge 400\text{--}500\text{ s}$ (or $> 2.5 \times \text{baseline}$).
- **Comparison of IV Direct Thrombin Inhibitors (DTIs):**

| Feature | [[Bivalirudin]] | **Argatroban** |
| :--- | :--- | :--- |
| **Binding** | Bivalent (active site + exosite-1) | Univalent (active site only) |
| **Primary Clearance** | ~80% plasma thrombin proteolysis, ~20% renal | **Hepatic (CYP3A4/5) / biliary** |
| **Normal $t_{1/2}$** | $\sim 25\text{ min}$ | $\sim 39\text{--}51\text{ min}$ |
| **Preferred Organ Failure** | Hepatic dysfunction | **Renal failure / ESRD** |
| **CPB Suitability (HIT)** | **Preferred DTI for CPB** | Generally avoided on CPB (high bleeding risk) |
| **Specific Reversal** | None | **None** |

## Pearls & Pitfalls
- **No specific reversal agent exists:** Unlike [[Unfractionated Heparin]] (reversed by [[Protamine Sulfate]]), argatroban has **no antidote**; post-CPB hemostasis relies on drug clearance, which can take hours if hepatic perfusion was reduced during CPB or [[Hypothermia Physiology]].
- **Dramatically prolongs INR/PT (major warfarin transition pitfall):** Argatroban elevates INR much more strongly than [[Bivalirudin]] due to high molar plasma concentrations; when transitioning from argatroban to warfarin, an INR of $4.0$ on combined therapy often corresponds to a true therapeutic warfarin INR of $2.0\text{--}3.0$ (recheck INR $4\text{--}6\text{ h}$ after stopping argatroban).
- **Critically ill and ECMO patients require vastly reduced doses:** Hepatic congestion from RV failure, cardiogenic shock, or post-cardiotomy low output states impairs CYP-mediated clearance—starting at the package-insert dose ($2\text{ mcg/kg/min}$) frequently causes catastrophic supratherapeutic anticoagulation and hemorrhage; start at **$0.2\text{--}0.5\text{ mcg/kg/min}$**.
- **aPTT exhibits a "ceiling effect" at high drug levels:** At high argatroban concentrations (such as CPB levels), aPTT flattens out and underestimates true anticoagulation intensity; use **[[Activated Clotting Time]] (ACT)**, **ECT**, or **dTT** when high-level anticoagulation is required.
- **Avoid heparin-coated circuits if strict HIT protocol applies (institutional nuance):** While covalently bonded heparin coatings (see [[Biocompatible Circuit Coatings]]) do not leach significant free heparin, many institutions avoid heparin-coated circuits and flush solutions entirely in active [[Heparin-Induced Thrombocytopenia]], using non-heparin coatings (e.g., phosphorylcholine) and citrate in the [[Autotransfusion Cell Saver]].
- **Refractory bleeding management:** If severe post-bypass bleeding occurs with residual argatroban effect, discontinue infusion immediately, correct hypothermia/acidosis/hypocalcemia, and consider [[Prothrombin Complex Concentrate]] (PCC) or [[Recombinant Factor VIIa]] alongside [[Thromboelastography]] (TEG)-guided blood product resuscitation.
