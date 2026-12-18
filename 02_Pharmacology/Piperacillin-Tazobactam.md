---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - beta-lactams
  - penicillins
  - beta-lactamase-inhibitors
  - cpb-pharmacokinetics
  - aki
status: draft
sources:
  - "Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock"
  - "IDSA Guidance on the Treatment of Antimicrobial Resistant Gram-Negative Infections"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Piperacillin-Tazobactam

## Overview
- **Drug Class:** Antipseudomonal ureidopenicillin paired with an irreversible $\beta$-lactamase inhibitor in an $8:1$ fixed ratio ($4.5\text{ g}$ vial $= 4\text{ g}$ piperacillin $+ 0.5\text{ g}$ tazobactam), belonging to [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems]].
- **Mechanism of Action:** Piperacillin inhibits cell-wall synthesis by binding **PBP-3** (and PBP-1a/1b) in Gram-negative bacilli and Gram-positive cocci; **tazobactam** irreversibly inhibits Ambler class A $\beta$-lactamases (including staphylococcal penicillinase and plasmid-mediated TEM/SHV enzymes), protecting piperacillin from enzymatic hydrolysis.
- **Antimicrobial Spectrum:**
  - **Active:** ***Pseudomonas aeruginosa***, non-ESBL/non-AmpC *Enterobacterales*, **MSSA**, *Streptococcus* species, *Enterococcus faecalis*, and broad **anaerobes** (including *Bacteroides fragilis*).
  - **Intrinsic Resistance / Gaps:** **Inactive against MRSA, VRE, *Stenotrophomonas maltophilia***, and unreliable against **ESBL- or AmpC-producing** *Enterobacterales* (MERINO trial demonstrated inferiority vs [[Meropenem]] for ESBL bacteremia).
- **Cardiac Surgery, ICU & Perfusion Role:**
  - Empiric broad-spectrum therapy for **ICU septic shock, post-CPB ventilator-associated pneumonia (VAP), polymicrobial deep sternal wound infection / mediastinitis**, and mesenteric ischemia / intra-abdominal sepsis after CPB.
  - **Critical Post-CPB Caveat:** Avoid pairing with [[Vancomycin]] in cardiac surgery patients at risk for [[Acute Kidney Injury on CPB|AKI]]—prefer [[Cefepime]] or [[Meropenem]] with [[Vancomycin]] instead.

## Clinical Targets & Formulas
- **Adult IV Dosing & Extended Infusion Protocol:**
  - **Standard Intermittent Dosing (Sepsis / *Pseudomonas*):** $4.5\text{ g}$ IV **q6h** ($18\text{ g/day}$) over $30\text{ min}$.
  - **Extended Infusion (Preferred in ICU Sepsis / ECMO / ARC):** Give an initial **$4.5\text{ g}$ IV loading dose over $30\text{ min}$** to rapidly saturate expanded $V_d$, then transition immediately to **$4.5\text{ g}$ IV infused over $4\text{ h}$ q8h** ($13.5\text{ g/day}$; or $3.375\text{ g}$ over $4\text{ h}$ q8h for non-pseudomonal infections).
  - **Renal Adjustment:** For $\text{CrCl } 20\text{--}40\text{ mL/min}$, reduce to $3.375\text{ g}$ q6h (or $4.5\text{ g}$ q8h); for $\text{CrCl } < 20\text{ mL/min}$, $2.25\text{ g}$ q6h (or $3.375\text{ g}$ q8h); on CRRT, $3.375\text{--}4.5\text{ g}$ q6–8h (extended infusion recommended).
- **PK/PD Efficacy Target (Time-Dependent Killing):**
  $$fT_{>\text{MIC}} \ge 50\% \quad (\text{critically ill / ECMO / *Pseudomonas* target: } 100\%\, fT_{> 1\text{--}4 \times \text{MIC}})$$
  - A **4-h extended infusion q8h** achieves $fT_{>\text{MIC}} \ge 50\%$ even at the *Pseudomonas* susceptibility breakpoint ($\text{MIC} = 16\text{ mcg/mL}$) while reducing total daily dose and sodium load compared with $4.5\text{ g}$ q6h.
- **Pharmacokinetics & Extracorporeal Clearance:**
  - **Elimination Half-Life ($t_{1/2}$):** $0.7\text{--}1.2\text{ h}$ (prolongs to $3\text{--}5\text{ h}$ in anuria).
  - **Clearance:** Predominantly **renal** (glomerular filtration + active tubular secretion; $\sim 68\%$ piperacillin and $\sim 80\%$ tazobactam unchanged).
  - **Protein Binding & CPB/ZBUF/CRRT Washout:** **$\sim 30\%$ protein-bound** ($f_u \approx 0.70$). Hydrophilic with substantial convective washout across [[Hemoconcentrator]] and CRRT filters ($S \approx 0.70$); minimal adsorption to [[Polymethylpentene Oxygenator|PMP oxygenator]] or PVC tubing on [[VA-ECMO Management and Weaning|ECMO]], though expanded $V_d$ requires the full $4.5\text{ g}$ loading dose.
- **Sodium Load Calculation ($2.79\text{ mEq/g}$):**
  $$\text{Standard Regimen (18 g/day):} \quad 2.79\text{ mEq/g} \times 18\text{ g/day} = 50.2\text{ mEq Na}^+\text{/day} \approx 1{,}155\text{ mg Na}^+\text{/day}$$
  $$\text{Extended Infusion (13.5 g/day):} \quad 2.79\text{ mEq/g} \times 13.5\text{ g/day} = 37.7\text{ mEq Na}^+\text{/day}$$
  *(Note: Formulations express $2.79\text{ mEq/g}$ relative to the piperacillin component [$11.16\text{ mEq}$ per $4.5\text{ g}$ vial, or $44.6\text{ mEq/day}$ at q6h]; either calculation represents a heavy sodium burden in post-CPB heart failure.)*

## Pearls & Pitfalls
- **Synergistic Nephrotoxicity with [[Vancomycin]]:** Co-administering [[Piperacillin-Tazobactam]] + [[Vancomycin]] increases the risk of acute kidney injury **$2\text{--}3$-fold** compared with [[Cefepime]] + [[Vancomycin]] or [[Meropenem]] + [[Vancomycin]] (proposed mechanism: combined tubular toxicity / inhibition of organic anion transporter creatinine handling). **Avoid this combination after CPB**, where baseline [[Acute Kidney Injury on CPB]] risk is already high.
- **Y-Site Incompatibility During 4-h Extended Infusions:** [[Piperacillin-Tazobactam]] is **physically and chemically incompatible** in the same IV line with [[Vancomycin]] (immediate precipitation) and aminoglycosides ([[Gentamicin]], [[Tobramycin]] — chemical inactivation of the aminoglycoside). Always dedicate an independent central lumen for the 4-h extended infusion.
- **Platelet Dysfunction & Coagulopathy in [[Acute Kidney Injury on CPB|AKI]]:** High plasma piperacillin concentrations in unadjusted renal failure bind platelet surface glycoproteins and impair **ADP- and collagen-induced platelet aggregation** (see [[Platelet Physiology and Dysfunction]]), exacerbating post-CPB microvascular bleeding and prolonged bleeding time.
- **Avoid in Documented ESBL Infections:** Despite in-vitro susceptibility on some panels, [[Piperacillin-Tazobactam]] is inferior to [[Meropenem]] for ESBL bloodstream infections (MERINO trial); escalate to a carbapenem when ESBL or AmpC organisms are isolated.
- **High Sodium & Hypokalemia Burden:** Factor the $38\text{--}50\text{ mEq/day}$ sodium load into fluid-restricted postoperative cardiogenic shock management, and monitor for distal tubular [[Hypokalemia]].
