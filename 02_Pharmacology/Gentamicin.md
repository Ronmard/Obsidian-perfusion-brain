---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - aminoglycosides
  - endocarditis
  - surgical-prophylaxis
status: draft
sources:
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "ESC Guidelines for the Management of Infective Endocarditis"
  - "STS Workforce on Evidence-Based Surgery: Antibiotic Prophylaxis in Cardiac Surgery"
  - "Sanford Guide to Antimicrobial Therapy"
---

# Gentamicin

## Overview
- **Parent Class:** Member of [[Aminoglycosides and Rifamycins (Endocarditis Synergy and Prosthetic Biofilm)]].
- **Mechanism of Action:** Bactericidal aminoglycoside that enters bacterial cells via **oxygen-dependent active transport** (electron transport chain-driven) and **irreversibly binds the 30S ribosomal subunit**, inducing mRNA misreading, premature termination, and defective protein synthesis. Exhibits **concentration-dependent killing** and a prolonged **post-antibiotic effect (PAE)** ($2\text{--}6\text{ h}$).
- **Antimicrobial Spectrum & Endocarditis Synergy:**
  - **Gram-Negative:** Aerobic Gram-negative bacilli (*Enterobacterales*, *Pseudomonas aeruginosa*—though [[Tobramycin]] is more potent against *Pseudomonas*).
  - **Gram-Positive Synergy:** Inactive alone against Gram-positives due to poor cell-wall penetration, but when combined with cell-wall-active agents ($\beta$-lactams or [[Vancomycin]]), disrupted peptidoglycan allows massive intracellular gentamicin influx for **synergistic bactericidal killing** of *Staphylococcus* (PVE), *Enterococcus*, and *Streptococcus*.
  - **Inactive:** Completely inactive against **strict anaerobes** and poorly active in acidic, hypoxic abscesses (requires $\text{O}_2$ for bacterial uptake).
- **Cardiac Surgery, CPB, ECMO & Endocarditis Roles:**
  - **Prosthetic Valve Endocarditis (PVE):** Standard synergy component (with [[Nafcillin]]/[[Cefazolin]] or [[Vancomycin]] + [[Rifampin]]) for staphylococcal PVE during the first $2\text{ weeks}$, and selected streptococcal/enterococcal endocarditis.
  - **STS Surgical Prophylaxis:** Alternative Gram-negative prophylaxis ($5\text{ mg/kg}$ IV $\times 1$) paired with [[Vancomycin]] or [[Clindamycin]] in severe IgE-mediated $\beta$-lactam allergy.
- **Pharmacokinetics & Extracorporeal Effects:**
  - **Distribution & Elimination:** Highly hydrophilic ($V_d \approx 0.25\text{ L/kg}$, extracellular fluid space), **$< 10\%$ protein-bound** ($f_u > 0.90$), excreted **$> 90\%$ unchanged** by glomerular filtration; $t_{1/2} \approx 2\text{--}3\text{ h}$ (normal renal function; **$> 40\text{ h}$** in ESRD).
  - **[[Initiation of Cardiopulmonary Bypass|CPB]], Ultrafiltration & ECMO:** Expanded extracellular fluid volume from CPB prime, ECMO circuit, and post-CPB capillary leak increases $V_d$ and lowers peak concentrations (requiring full weight-based loading + TDM). Because $f_u > 0.90$, **[[Conventional Ultrafiltration|CUF]] / [[Zero-Balance Ultrafiltration|ZBUF]] / [[Modified Ultrafiltration|MUF]] and CRRT cause rapid convective washout** ($S \approx 0.90$); ECMO circuit adsorption is minimal.

## Clinical Targets & Formulas
- **Dosing Weight in Obesity ($\text{TBW} > 120\%\text{ IBW}$):**
  - Because aminoglycosides are hydrophilic and distribute poorly into adipose tissue, dose obese patients using **Adjusted Body Weight (AdjBW)**:
    $$\text{AdjBW} = \text{IBW} + 0.4 \times (\text{TBW} - \text{IBW})$$
    $$\text{IBW}_{\text{male}} = 50 + 2.3 \times (\text{Height}_{\text{in}} - 60), \qquad \text{IBW}_{\text{female}} = 45.5 + 2.3 \times (\text{Height}_{\text{in}} - 60)$$
- **Endocarditis Synergy Dosing & TDM Targets:**
  - **Dose:** **$1\text{ mg/kg}$ IV q8h** (or **$3\text{ mg/kg}$ IV q24h** for selected *Streptococcus*/*Enterococcus* regimens per AHA/IDSA).
  - **Peak Target ($30\text{ min}$ post-infusion):** **$3\text{--}4\text{ }\mu\text{g/mL}$** (synergy requires much lower peaks than Gram-negative monotherapy).
  - **Trough Target (immediately pre-dose):** **$< 1\text{ }\mu\text{g/mL}$** (troughs $\ge 1\text{--}2\text{ }\mu\text{g/mL}$ indicate renal cortical accumulation and impending nephrotoxicity).
- **Gram-Negative Extended-Interval & Surgical Prophylaxis Dosing:**
  - **PK/PD Target:**
    $$\frac{C_{\max}}{\text{MIC}} \ge 8\text{--}10$$
  - **STS Prophylaxis (Severe $\beta$-Lactam Allergy):** **$5\text{ mg/kg}$ AdjBW IV $\times 1$** within $60\text{ min}$ pre-incision (single dose; no routine postoperative redosing).
  - **Extended-Interval Gram-Negative Therapy:** **$5\text{--}7\text{ mg/kg}$ AdjBW IV q24h** (target peak $15\text{--}20\text{ }\mu\text{g/mL}$, undetectable trough $< 0.5\text{ }\mu\text{g/mL}$).

## Pearls & Pitfalls
- **Neuromuscular Blockade Potentiation (Board Pearl):** [[Gentamicin]] inhibits **presynaptic voltage-gated $\text{Ca}^{2+}$ influx** at the motor nerve terminal, reducing acetylcholine release and **prolonging paralysis** from [[Neuromuscular Blocking Agents (NMBAs) and Reversal|non-depolarizing NMBAs]] ([[Rocuronium]], [[Vecuronium]], [[Cisatracurium]]). Strictly avoid in **myasthenia gravis**; reversal with [[Calcium Chloride]] or neostigmine may be partially effective.
- **Nephrotoxicity & Irreversible Ototoxicity:**
  - **Nephrotoxicity:** Accumulates in **proximal renal tubular epithelial cells** via megalin-mediated endocytosis, causing non-oliguric acute tubular necrosis (ATN) after $5\text{--}7\text{ days}$—avoid routine gentamicin when post-CPB [[Acute Kidney Injury on CPB|AKI]] is present or with concurrent [[Vancomycin]] / loop diuretics.
  - **Ototoxicity:** Irreversible **vestibular** (ataxia, oscillopsia; more common with gentamicin) and cochlear hair-cell damage; monitor closely during prolonged PVE therapy.
- **In Vitro Beta-Lactam Inactivation:** Never infuse [[Gentamicin]] through the same IV lumen or Y-site as penicillins or cephalosporins (especially **[[Piperacillin-Tazobactam]]**)—nucleophilic attack by the aminoglycoside amino group opens the $\beta$-lactam ring, **chemically inactivating both drugs** (particularly problematic in ESRD where prolonged co-circulation occurs in vivo).
- **Enterococcal Endocarditis Paradigm Shift:** For *Enterococcus faecalis* native or prosthetic endocarditis—especially in elderly patients or post-CPB [[Acute Kidney Injury on CPB|AKI]]—dual $\beta$-lactam therapy (**[[Ampicillin]] + [[Ceftriaxone]]**) achieves equivalent cure rates to [[Ampicillin]] + [[Gentamicin]] with **dramatically lower nephrotoxicity**.
- **Verify *E. faecalis* High-Level Aminoglycoside Resistance (HLAR):** Never give [[Gentamicin]] for enterococcal synergy if HLAR testing is positive ($\text{MIC} > 500\text{ }\mu\text{g/mL}$)—it adds pure toxicity with zero synergy.
