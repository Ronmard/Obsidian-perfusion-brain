---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - aminoglycosides
  - gram-negative
  - pseudomonas
status: draft
sources:
  - "IDSA/ATS Clinical Practice Guidelines: Management of Adults with Hospital-Acquired and Ventilator-Associated Pneumonia"
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics on ECMO"
  - "Sanford Guide to Antimicrobial Therapy"
---

# Tobramycin

## Overview
- **Parent Class:** Member of [[Aminoglycosides and Rifamycins (Endocarditis Synergy and Prosthetic Biofilm)]].
- **Mechanism of Action:** Concentration-dependent bactericidal aminoglycoside that requires **oxygen-dependent active transport** across the cytoplasmic membrane and **irreversibly binds the 30S ribosomal subunit**, causing mRNA misreading and defective protein synthesis with a prolonged **post-antibiotic effect (PAE)**.
- **Antimicrobial Spectrum:**
  - **Gram-Negative:** Aerobic Gram-negative bacilli with **superior intrinsic activity against *Pseudomonas aeruginosa*** compared with [[Gentamicin]] (typically $2\text{--}4\times$ lower MICs; retains activity against some gentamicin-resistant *Pseudomonas* strains).
  - **Gram-Positive Exclusion:** **NOT used for *Enterococcus* endocarditis synergy**—*Enterococcus faecium* possesses intrinsic chromosomal *aac(6')-Ii* acetyltransferase that inactivates tobramycin, and it lacks reliable synergy against *E. faecalis*.
  - **Inactive:** Strict anaerobes (no $\text{O}_2$-dependent uptake).
- **Cardiac Surgery, CPB, ECMO & ICU Roles:**
  - **Post-CPB ICU Sepsis & Pneumonia:** Preferred aminoglycoside for double-coverage of suspected or confirmed **multidrug-resistant (MDR) *Pseudomonas aeruginosa*** bacteremia or ventilator-associated pneumonia (VAP) in cardiothoracic ICU/ECMO patients (paired with [[Cefepime]], [[Meropenem]], or [[Piperacillin-Tazobactam]]).
  - **Inhaled ICU VAP Adjunct:** Nebulized tobramycin ($300\text{ mg}$ q12h) achieves high endobronchial concentrations ($> 1{,}000\text{ }\mu\text{g/mL}$) with minimal systemic nephrotoxicity as an adjunct for MDR Gram-negative/pseudomonal VAP.
- **Pharmacokinetics & Extracorporeal Effects:**
  - **Distribution & Elimination:** Hydrophilic ($V_d \approx 0.25\text{ L/kg}$), **$< 10\%$ protein-bound** ($f_u > 0.90$), eliminated **$> 90\%$ unchanged** via glomerular filtration; $t_{1/2} \approx 2\text{--}3\text{ h}$ in normal renal function ($> 40\text{ h}$ in ESRD).
  - **[[Initiation of Cardiopulmonary Bypass|CPB]], Ultrafiltration & ECMO:** Like [[Gentamicin]], CPB prime hemodilution and ECMO circuit volume expand $V_d$ (lowering $C_{\max}$ if underdosed), while low protein binding ($f_u > 0.90$) causes **substantial convective washout during [[Conventional Ultrafiltration|CUF]] / [[Zero-Balance Ultrafiltration|ZBUF]] / [[Modified Ultrafiltration|MUF]] and CRRT** ($S \approx 0.90$). Minimal ECMO PVC/[[Polymethylpentene Oxygenator|PMP oxygenator]] sequestration.

## Clinical Targets & Formulas
- **PK/PD Driver & Target:**
  $$\frac{C_{\max}}{\text{MIC}} \ge 8\text{--}10$$
- **Adult IV Dosing (using IBW or $\text{AdjBW}$ if $\text{TBW} > 120\%\text{ IBW}$):**
  $$\text{AdjBW} = \text{IBW} + 0.4 \times (\text{TBW} - \text{IBW})$$
  - **Extended-Interval (Once-Daily) Dosing (Preferred for Normal/Stable Renal Function):** **$5\text{--}7\text{ mg/kg}$ IV q24h** (over $30\text{--}60\text{ min}$); target peak $15\text{--}20\text{ }\mu\text{g/mL}$, target trough undetectable (**$< 0.5\text{--}1\text{ }\mu\text{g/mL}$**) using Hartford nomogram ($6\text{--}14\text{ h}$ random level) or two-point AUC/elimination-rate TDM.
  - **Traditional Divided Dosing (e.g., severe AKI, pregnancy, ascites, burns):** **$1.5\text{--}2\text{ mg/kg}$ load**, then $1\text{--}1.7\text{ mg/kg}$ IV q8–24h (target peak $6\text{--}10\text{ }\mu\text{g/mL}$, trough $< 1\text{--}2\text{ }\mu\text{g/mL}$).
  - **Inhaled VAP Adjunct:** **$300\text{ mg}$ via vibrating-mesh/jet nebulizer q12h** (often paired with systemic $\beta$-lactam).
- **Poor Pulmonary Penetration (IV Route):**
  - Systemic IV [[Tobramycin]] achieves epithelial lining fluid (ELF) concentrations of only **$\sim 12\text{--}20\%$ of serum**—justifying higher systemic doses ($7\text{ mg/kg}$) or inhaled delivery in *Pseudomonas* pneumonia.

## Pearls & Pitfalls
- **Do NOT Use for Enterococcal Endocarditis:** Always choose **[[Gentamicin]]** (or [[Ampicillin]] + [[Ceftriaxone]])—never [[Tobramycin]]—for enterococcal synergy; *E. faecium* is intrinsically resistant to tobramycin synergy.
- **Slightly Lower Nephrotoxicity Than [[Gentamicin]]:** [[Tobramycin]] has slightly lower affinity for proximal tubular megalin receptors than [[Gentamicin]], yielding modestly lower nephrotoxicity in clinical trials, though **[[Acute Kidney Injury on CPB|AKI]] risk remains significant** post-CPB and requires strict trough monitoring and hydration.
- **Irreversible Ototoxicity:** Causes dose- and duration-dependent cochlear (high-frequency hearing loss) and vestibular toxicity; monitor closely if courses exceed $5\text{--}7\text{ days}$ or with concurrent loop diuretics (furosemide/bumetanide).
- **Potentiates [[Neuromuscular Blocking Agents (NMBAs) and Reversal|NMBAs]]:** Like all aminoglycosides, inhibits presynaptic $\text{Ca}^{2+}$-dependent acetylcholine release, prolonging blockade from [[Rocuronium]], [[Vecuronium]], and [[Cisatracurium]] (contraindicated in myasthenia gravis).
- **In Vitro Beta-Lactam Inactivation:** Never co-infuse in the same IV tubing with antipseudomonal penicillins or cephalosporins (especially [[Piperacillin-Tazobactam]]), which chemically inactivate tobramycin via nucleophilic ring opening.
- **Inhaled Bronchospasm:** Nebulized [[Tobramycin]] can trigger acute bronchospasm in reactive-airway/COPD ICU patients; pre-treat with a $\beta_2$-agonist (albuterol) if needed.
