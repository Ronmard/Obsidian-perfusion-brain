---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - lipopeptides
  - mrsa
  - vre
  - endocarditis
  - ecmo-pharmacokinetics
status: draft
sources:
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "IDSA Clinical Practice Guidelines for the Treatment of MRSA Infections"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
  - "FDA Prescribing Information: Cubicin (Daptomycin)"
---

# Daptomycin

## Overview
- **Parent Class:** Member of [[Glycopeptides and Lipopeptides (MRSA and Gram-Positive Coverage)]].
- **Mechanism of Action:** Cyclic lipopeptide that binds bacterial membranes in a **strictly calcium-dependent** manner ($\ge 50\text{ mg/L}$ ionized $\text{Ca}^{2+}$ required), inserting its lipophilic tail into the Gram-positive cytoplasmic membrane to form oligomeric pores. This causes **rapid $\text{K}^+$ efflux and membrane depolarization**, halting DNA, RNA, and protein synthesis with **rapid concentration-dependent bactericidal** killing without cell lysis (minimizing inflammatory cell-wall debris).
- **Antimicrobial Spectrum:**
  - **Active:** MRSA, MSSA, CoNS, **vancomycin-resistant *Enterococcus* (VRE: *E. faecium* and *E. faecalis*)**, and *Streptococcus* spp. (including vancomycin-tolerant/MIC-creep MRSA).
  - **Inactive:** All Gram-negative bacteria (unable to penetrate outer membrane).
- **Cardiac Surgery, CPB, ECMO & Endocarditis Roles:**
  - **Endocarditis & Bacteremia:** First-line or salvage therapy for MRSA and VRE bacteremia, right- and left-sided infective endocarditis, prosthetic valve endocarditis (PVE), CIED lead endocarditis, and [[Durable LVAD]] / vascular graft infections. Often combined with [[Ceftaroline]] or [[Nafcillin]] for "seesaw" synergy in refractory MRSA bacteremia.
  - **Contraindication in Pneumonia:** **Completely inactivated by pulmonary surfactant**—**NEVER** use [[Daptomycin]] for ventilator-associated pneumonia (VAP) or post-CPB pulmonary infections.
- **Pharmacokinetics & Extracorporeal Effects:**
  - **Distribution & Elimination:** Small $V_d \approx 0.1\text{ L/kg}$, **$90\text{--}93\%$ protein-bound** (primarily albumin), linear PK, eliminated **$\sim 78\%$ renally** ($\sim 50\%$ unchanged); $t_{1/2} \approx 8\text{--}9\text{ h}$ (prolonged to $\sim 28\text{ h}$ when $\text{CrCl} < 30\text{ mL/min}$, requiring q48h dosing).
  - **ECMO Circuit Sequestration:** Because [[Daptomycin]] is **$> 90\%$ protein-bound** and amphiphilic, it undergoes **moderate-to-significant adsorption/sequestration** in [[Polymethylpentene Oxygenator|PMP oxygenators]] and PVC tubing during [[VA-ECMO Management and Weaning|VA-ECMO]] and [[VV-ECMO Management and Recirculation|VV-ECMO]]—avoid underdosing by using high-dose regimens ($8\text{--}10\text{ mg/kg}$ q24h) and TDM where available.
  - **CPB & Ultrafiltration:** Minimal convective washout during [[Conventional Ultrafiltration|CUF]] / [[Zero-Balance Ultrafiltration|ZBUF]] / [[Modified Ultrafiltration|MUF]] due to very low unbound fraction ($f_u \approx 0.07\text{--}0.10$), though hypoalbuminemia post-CPB increases $f_u$ and clearance.

## Clinical Targets & Formulas
- **PK/PD Driver:** Concentration-dependent killing governed by **$C_{\max}/\text{MIC}$** and **$\text{AUC}_{24}/\text{MIC}$**:
  $$\text{Target: } \frac{\text{AUC}_{24}}{\text{MIC}} \ge 666 \quad (\text{bactericidal}) \quad \text{and} \quad \frac{C_{\max}}{\text{MIC}} \ge 12\text{--}100$$
- **Standard Adult IV Dosing (Total Body Weight, infused over $30\text{ min}$ or $2\text{ min}$ bolus):**
  - **Complicated Skin/Soft Tissue (e.g., sternal wound):** $4\text{--}6\text{ mg/kg}$ IV q24h.
  - **MRSA Bacteremia / Infective Endocarditis (AHA/IDSA):** **$8\text{--}10\text{ mg/kg}$ IV q24h** (high-dose regimen strongly recommended over label $6\text{ mg/kg}$ to prevent treatment-emergent resistance).
  - **Serious VRE Bacteremia / Endocarditis:** **$10\text{--}12\text{ mg/kg}$ IV q24h** (often paired with [[Ampicillin]] or [[Ceftaroline]]).
  - **Renal Impairment ($\text{CrCl} < 30\text{ mL/min}$ or hemodialysis):** Extend interval to **q48h** (post-HD on dialysis days); **CRRT:** Typically $6\text{--}10\text{ mg/kg}$ q24h–q48h depending on effluent rate.
- **Safety Monitoring Thresholds:**
  - **Baseline & Weekly CPK:** Discontinue if symptomatic myopathy with **$\text{CPK} > 1{,}000\text{ U/L}$ ($\sim 5\times\text{ ULN}$)** or asymptomatic **$\text{CPK} > 2{,}000\text{ U/L}$ ($\ge 10\times\text{ ULN}$)**.

## Pearls & Pitfalls
- **Pulmonary Surfactant Inactivation (Absolute Clinical Trap):** Pulmonary surfactant binds daptomycin's lipophilic tail in a $\text{Ca}^{2+}$-dependent manner and **completely neutralizes antibacterial activity**. Never prescribe [[Daptomycin]] for MRSA pneumonia or empiric post-CPB VAP—use [[Vancomycin]] or [[Linezolid]].
- **Spurious [[INR]] / PT Elevation:** High peak plasma concentrations of [[Daptomycin]] interfere with certain **recombinant thromboplastin reagents**, producing a **false elevation of [[INR]] and PT** without true coagulopathy. Always draw PT/INR at the **trough** (immediately prior to the next daptomycin dose) in patients on [[Warfarin]] or post-CPB anticoagulation to avoid inappropriate [[Warfarin]] holds or [[4-Factor PCC]] administration.
- **ECMO Sequestration & Hypoalbuminemia:** In critically ill [[VA-ECMO Management and Weaning|VA-ECMO]] patients with high circuit surface area and post-CPB hypoalbuminemia, monitor clinical clearance closely—both oxygenator/PVC binding and increased $f_u$ can alter drug exposure.
- **Myopathy & Statin Co-Administration:** Cardiac surgery patients frequently take high-intensity statins; monitor CPK weekly (twice weekly in renal dysfunction or concurrent statins) and temporarily hold statins if CPK rises.
- **Acute Eosinophilic Pneumonia:** Rare, idiosyncratic hypersensitivity (fever, dyspnea, hypoxemia, diffuse pulmonary infiltrates, BAL eosinophils $> 25\%$) typically $2\text{--}4\text{ weeks}$ into therapy—**discontinue [[Daptomycin]] permanently** and initiate systemic corticosteroids (do not rechallenge).
- **Calcium & Dextrose Incompatibility:** Requires physiologic $\text{Ca}^{2+}$ in vivo (monitor hypocalcemia on CPB/citrate), **incompatible with dextrose-containing solutions** in IV lines (dilute only in $0.9\%$ NaCl or Ringer's).
