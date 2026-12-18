---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - beta-lactams
  - penicillins
  - infective-endocarditis
  - cpb-pharmacokinetics
status: draft
sources:
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults — Diagnosis, Antimicrobial Therapy, and Management of Complications"
  - "Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Ampicillin

## Overview
- **Drug Class:** Extended-spectrum aminopenicillin (IV; also co-formulated with $\beta$-lactamase inhibitor sulbactam as **ampicillin-sulbactam**) belonging to [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems]].
- **Mechanism of Action:** Bactericidal $\beta$-lactam that binds **penicillin-binding proteins (PBPs)** to block peptidoglycan cross-linking and trigger cell-wall lysis. Susceptible to hydrolysis by staphylococcal and Gram-negative $\beta$-lactamases unless paired with **sulbactam** (an irreversible $\beta$-lactamase inhibitor that also has intrinsic PBP-2 activity against *Acinetobacter*).
- **Antimicrobial Spectrum:**
  - **Ampicillin Alone:** **First-line activity against *Enterococcus faecalis*** (non-VRE), *Streptococcus* species, *Listeria monocytogenes*, and $\beta$-lactamase-negative *Haemophilus influenzae* / *Proteus mirabilis*. Inactive against MSSA/MRSA (penicillinase-producing), *Enterococcus faecium* (usually ampicillin-resistant), *Pseudomonas*, and anaerobes (*Bacteroides*).
  - **Ampicillin-Sulbactam Variant:** Restores coverage of **MSSA**, $\beta$-lactamase-producing *Enterobacterales* (*E. coli*, *Klebsiella*), oral/GI anaerobes (*Bacteroides fragilis*), and carbapenem-susceptible *Acinetobacter baumannii* (still inactive against MRSA, *Pseudomonas*, ESBL/AmpC).
- **Cardiac Surgery, Endocarditis & Perfusion Role:**
  - **First-line definitive therapy for *Enterococcus faecalis* infective endocarditis** (native and prosthetic valves), delivered as dual $\beta$-lactam synergy with [[Ceftriaxone]] or aminoglycoside synergy with [[Gentamicin]].
  - **Ampicillin-Sulbactam:** Used for polymicrobial aspiration pneumonia, odontogenic/mediastinal source infections, and *Acinetobacter* ICU infections.

## Clinical Targets & Formulas
- **Adult IV Dosing:**
  - ***Enterococcus faecalis* Endocarditis (AHA/IDSA Preferred in AKI / Elderly):** [[Ampicillin]] $2\text{ g}$ IV **q4h** ($12\text{ g/day}$) **PLUS** [[Ceftriaxone]] $2\text{ g}$ IV q12h for $6\text{ weeks}$ (both NVE and PVE; avoids aminoglycoside nephrotoxicity).
  - ***Enterococcus faecalis* Endocarditis (Aminoglycoside Synergy Option):** [[Ampicillin]] $2\text{ g}$ IV **q4h** **PLUS** [[Gentamicin]] $1\text{ mg/kg}$ IV q8h ($4\text{--}6\text{ weeks}$ NVE; $6\text{ weeks}$ PVE; requires intact renal function and gentamicin TDM).
  - **Ampicillin-Sulbactam (2:1 fixed ratio; $3\text{ g}$ = $2\text{ g}$ ampicillin + $1\text{ g}$ sulbactam):** $3\text{ g}$ IV **q6h** (severe *Acinetobacter* ICU regimens may escalate sulbactam up to $6\text{--}9\text{ g/day}$).
  - **Renal Adjustment (Critical to Prevent Neurotoxicity):**
    - $\text{CrCl } > 50\text{ mL/min}$: $2\text{ g}$ IV q4–6h.
    - $\text{CrCl } 10\text{--}50\text{ mL/min}$: Extend interval to **q6–12h** (ampicillin-sulbactam $1.5\text{--}3\text{ g}$ q12h).
    - $\text{CrCl } < 10\text{ mL/min}$: Extend interval to **q12–24h** (ampicillin-sulbactam q24h); during CRRT, dose $2\text{ g}$ IV q6–8h depending on effluent rate.
- **PK/PD Efficacy Target (Time-Dependent Killing):**
  $$fT_{>\text{MIC}} \ge 50\% \quad (\text{critically ill / endocarditis / ECMO target: } 100\%\, fT_{> 1\text{--}4 \times \text{MIC}})$$
- **Pharmacokinetics & Extracorporeal Clearance:**
  - **Elimination Half-Life ($t_{1/2}$):** $1.0\text{--}1.5\text{ h}$ (extends to $12\text{--}20\text{ h}$ in anuric [[Acute Kidney Injury on CPB|AKI]]).
  - **Clearance:** **Renal ($75\text{--}85\%$ unchanged)** via glomerular filtration and tubular secretion.
  - **Protein Binding & CPB/ZBUF/CRRT Washout:** Low protein binding (**$15\text{--}20\%$**, $f_u \approx 0.80\text{--}0.85$) produces a high sieving coefficient:
    $$S \approx f_u = 0.80\text{--}0.85 \implies \text{Drug Removed}_{\text{UF}} \approx 0.82 \times C_{\text{plasma}} \times V_{\text{UF}}$$
    - Hydrophilic and minimally bound → **rapidly cleared during CPB [[Zero-Balance Ultrafiltration|ZBUF]], [[Conventional Ultrafiltration|CUF]], and CRRT**, with minimal circuit adsorption on [[VA-ECMO Management and Weaning|ECMO]].
- **Sodium Load Calculation:**
  $$\text{Ampicillin } 12\text{ g/day}: \quad 2.9\text{--}3.0\text{ mEq/g} \times 12\text{ g/day} \approx 35\text{--}36\text{ mEq Na}^+\text{/day}$$
  $$\text{Ampicillin-Sulbactam } 3\text{ g q6h } (12\text{ g/day}): \quad \approx 5.0\text{ mEq/3 g vial} \times 4 = 20\text{ mEq Na}^+\text{/day}$$

## Pearls & Pitfalls
- **[[Ampicillin]] + [[Ceftriaxone]] Synergy (Preferred in Cardiac Surgery AKI):** *E. faecalis* is intrinsically resistant to cephalosporins alone, but combining [[Ampicillin]] (saturates PBP-4/5) with [[Ceftriaxone]] (saturates PBP-2/3) achieves **total PBP saturation and bactericidal synergy** equivalent to [[Gentamicin]] without aminoglycoside-induced nephrotoxicity or ototoxicity—making it the regimen of choice after [[Acute Kidney Injury on CPB]]. (Caution: avoid [[Ceftriaxone]] co-infusion with [[Calcium Chloride]] in neonates due to fatal intravascular precipitates.)
- **Rapid ZBUF & CRRT Clearance:** Because $80\text{--}85\%$ of plasma ampicillin is unbound, aggressive [[Zero-Balance Ultrafiltration|ZBUF]] ($> 2\text{--}3\text{ L}$) on CPB or high-effluent CRRT washes out therapeutic levels rapidly—administer a supplemental intraoperative dose on CPB/post-ZBUF and avoid underdosing during continuous dialysis.
- **High-Dose Seizure & Neurotoxicity Trap in AKI:** Failure to reduce [[Ampicillin]] dosing in oliguric post-CPB renal failure leads to CNS accumulation and **GABA-A receptor antagonism**, precipitating myoclonus, encephalopathy, and **generalized seizures**.
- **Non-IgE Maculopapular Rash:** Causes a delayed, non-allergic morbilliform rash in $5\text{--}10\%$ of patients (and up to $70\text{--}90\%$ with concurrent Epstein-Barr virus or allopurinol), which must be distinguished from true IgE-mediated [[Anaphylaxis]] before permanently labeling a patient as penicillin-anaphylactic.
- **Prophylaxis Note:** [[Ampicillin]]-sulbactam is generally inferior to [[Cefazolin]] for routine cardiac surgical prophylaxis due to shorter $t_{1/2}$ (requiring q2h intraoperative redosing) and occasional $\beta$-lactamase resistance, though sulbactam variants may be used when anaerobic coverage is specifically needed.
