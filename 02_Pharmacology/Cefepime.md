---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - beta-lactams
  - cephalosporins
  - fourth-generation-cephalosporin
  - icu-sepsis
  - neurotoxicity
status: draft
sources:
  - "IDSA/ATS Hospital-Acquired and Ventilator-Associated Pneumonia Guidelines"
  - "IDSA Guidance on the Treatment of Antimicrobial Resistant Gram-Negative Infections (AmpC)"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
  - "FDA Prescribing Information: Cefepime Hydrochloride (Neurotoxicity Warning)"
---

# Cefepime

## Overview
- Intravenous **fourth-generation zwitterionic cephalosporin** belonging to [[Cephalosporins (Perioperative Prophylaxis and Broad-Spectrum Beta-Lactams)]] (see also [[Perioperative Antibiotics and CPB-ECMO Antimicrobial Reference]]).
- **Mechanism of Action:** Bactericidal $\beta$-lactam whose **zwitterionic structure** enables rapid penetration through Gram-negative outer membrane porins (OmpF/OmpC) and tight covalent binding to **PBP2 and PBP3**, combined with **low affinity for inducible chromosomal AmpC $\beta$-lactamases**.
- **Antimicrobial Spectrum:**
  - **Gram-Negative (Key Strength):** ***Pseudomonas aeruginosa***, AmpC-producing *Enterobacterales* (*Enterobacter cloacae*, *Klebsiella aerogenes*, *Citrobacter freundii*, *Serratia marcescens*, *Morganella morganii*), *E. coli*, *Klebsiella*, *Proteus*, and *H. influenzae*.
  - **Gram-Positive:** MSSA and *Streptococcus* spp. (retained 1st-gen-like activity).
  - **Notable Gaps:** **No activity** against **MRSA**, *Enterococcus* spp., *Bacteroides fragilis* (requires adding [[Metronidazole]] for intra-abdominal/mediastinal anaerobes), ESBL-producing *Enterobacterales*, or carbapenemase producers.
- **Cardiac Surgery & ECMO Role:**
  - **Empiric ICU / ECMO Sepsis Workhorse:** First-line antipseudomonal $\beta$-lactam (typically paired with [[Vancomycin]]) for post-CPB septic shock, ventilator-associated pneumonia on [[VA-ECMO Management and Weaning|VA-ECMO]] / [[VV-ECMO Management and Recirculation|VV-ECMO]], and post-sternotomy Gram-negative mediastinitis—preferred over [[Piperacillin-Tazobactam]] when combined with [[Vancomycin]] because cefepime does **not** trigger synergistic vancomycin-associated [[Acute Kidney Injury on CPB|AKI]].

## Clinical Targets & Formulas
- **PK/PD Efficacy Driver:** Time-dependent killing; critically ill post-CPB and ECMO patients require aggressive unbound targets:
  $$\text{Standard: } fT_{>\text{MIC}} \ge 60\text{--}70\% \qquad \text{ICU / ECMO Sepsis: } 100\%\, fT_{> 1\text{--}4 \times \text{MIC}}$$
- **Adult ICU / Sepsis / ECMO Dosing:**
  - **Severe Sepsis / *Pseudomonas* / VAP / Mediastinitis:** **$2\text{ g}$ IV q8h** (give first dose as a $30\text{ min}$ loading bolus, then administer subsequent doses as an **extended infusion over $3\text{--}4\text{ h}$** to maximize $fT_{>\text{MIC}}$).
  - **Moderate Non-Pseudomonal Infection:** $1\text{--}2\text{ g}$ IV q12h.
  - **Renal Dose Adjustment (Mandatory to Prevent Neurotoxicity):**
    - $\text{CrCl } 30\text{--}60\text{ mL/min}$: **$2\text{ g}$ IV q12h**.
    - $\text{CrCl } 11\text{--}29\text{ mL/min}$: **$2\text{ g}$ IV q24h**.
    - $\text{CrCl } < 11\text{ mL/min}$ / Intermittent HD: **$1\text{ g}$ IV q24h** (dose after dialysis).
    - **CRRT (CVVH/CVVHDF):** Typically **$2\text{ g}$ IV q8–12h** (depending on effluent flow rate; monitor trough levels if available).
- **Pediatric Dosing:**
  - **Severe Sepsis / *Pseudomonas* / Febrile Neutropenia:** **$50\text{ mg/kg}$ IV q8h** (max $2\text{ g/dose}$); moderate infections **$50\text{ mg/kg}$ IV q12h**.
- **Pharmacokinetics & Extracorporeal Clearance:**
  - **Half-Life ($t_{1/2}$):** **$2.0\text{ h}$** (extends to **$> 13\text{ h}$** in anuric [[Acute Kidney Injury on CPB|AKI]]).
  - **Protein Binding & $V_d$:** **$< 20\%$** ($f_u > 0.80$); hydrophilic with $V_d \approx 0.25\text{ L/kg}$.
  - **Elimination:** **$\sim 85\%$ excreted unchanged in urine** via glomerular filtration.
  - **CPB / [[Zero-Balance Ultrafiltration|ZBUF]] / CRRT / ECMO Impact:** Because protein binding is $< 20\%$, cefepime has a **high sieving coefficient ($S \approx 0.8\text{--}0.9$)** across [[Hemoconcentrator]] and CRRT membranes—high-volume [[Zero-Balance Ultrafiltration|ZBUF]], [[Conventional Ultrafiltration|CUF]], and CRRT produce **heavy convective washout**. On [[VA-ECMO Management and Weaning|ECMO]], lipophilic circuit adsorption is minimal, but expanded $V_d$ necessitates a full $2\text{ g}$ loading dose followed by **extended $3\text{--}4\text{ h}$ infusions**.

## Pearls & Pitfalls
- **Cefepime-Induced Neurotoxicity ([[Stroke]] & Delayed-Emergence Mimic):** Accumulation of cefepime in unadjusted [[Acute Kidney Injury on CPB|AKI]] (or high CNS penetration across an inflamed blood-brain barrier) antagonizes **$\text{GABA}_\text{A}$ receptors**, precipitating **encephalopathy, asterixis, myoclonus, aphasia, seizures, and non-convulsive status epilepticus (NCSE)**. In any post-CPB patient with renal dysfunction who fails to awaken or develops unexplained confusion/twitching, obtain a **stat EEG**, audit cefepime dosing/CrCl, stop cefepime immediately, and consider emergent hemodialysis/CRRT for rapid clearance.
- **Safer Nephrotoxicity Profile with [[Vancomycin]]:** Unlike [[Vancomycin]] + [[Piperacillin-Tazobactam]] (which synergistically increases acute tubular injury), **[[Vancomycin]] + cefepime** provides equivalent MRSA + antipseudomonal coverage with **significantly lower [[Acute Kidney Injury on CPB|AKI]] risk**—making it the preferred empiric post-cardiotomy sepsis regimen.
- **ZBUF / CRRT Under-Dosing Trap:** While unadjusted dosing in oliguric AKI causes neurotoxicity, conversely **over-adjusting to renal failure doses in a patient on high-effluent CRRT or heavy [[Zero-Balance Ultrafiltration|ZBUF]]** leads to subtherapeutic troughs and *Pseudomonas* treatment failure ($S \approx 0.8\text{--}0.9$).
- **Extended Infusion ($3\text{--}4\text{ h}$) Advantage:** Because cefepime is time-dependent with $t_{1/2} \approx 2\text{ h}$, infusing $2\text{ g}$ over $3\text{--}4\text{ h}$ q8h dramatically increases the probability of achieving $100\%\, fT_{> 4\times\text{MIC}}$ against high-MIC *Pseudomonas* on [[VA-ECMO Management and Weaning|ECMO]].
- **ESBL Vulnerability ("Inoculum Effect"):** Even when in vitro MICs appear borderline susceptible, cefepime fails clinically against **ESBL-producing** *E. coli* or *Klebsiella* in high-inoculum infections (endocarditis, mediastinitis, abscess)—escalate to [[Meropenem]] if an ESBL producer is identified.
