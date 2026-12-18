---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - beta-lactams
  - penicillins
  - infective-endocarditis
  - cyp2c9-inducer
status: draft
sources:
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults — Diagnosis, Antimicrobial Therapy, and Management of Complications"
  - "Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock"
  - "STS Workforce on Evidence-Based Surgery: Antibiotic Prophylaxis in Cardiac Surgery"
---

# Nafcillin

## Overview
- **Drug Class:** Anti-staphylococcal, penicillinase-resistant narrow-spectrum penicillin (IV) belonging to [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems]].
- **Mechanism of Action:** Bactericidal $\beta$-lactam that covalently acylates bacterial **penicillin-binding proteins (PBPs)**, inhibiting terminal peptidoglycan cross-linking (transpeptidation) and inducing autolysin-mediated osmotic cell lysis. A bulky isoxazolyl side chain sterically shields the $\beta$-lactam ring from hydrolysis by staphylococcal $\beta$-lactamase (penicillinase).
- **Antimicrobial Spectrum:**
  - **Active:** **Methicillin-susceptible *Staphylococcus aureus* (MSSA)**, coagulase-negative staphylococci (methicillin-susceptible), and $\beta$-hemolytic *Streptococcus* species.
  - **Intrinsic Resistance / Gaps:** **Zero activity** against **MRSA** (altered PBP2a), ***Enterococcus* species**, Gram-negative bacilli, and anaerobes.
- **Cardiac Surgery, Endocarditis & Perfusion Role:**
  - **Gold-standard definitive therapy for MSSA infective endocarditis** (both native valve and prosthetic valve endocarditis), demonstrating superior clinical cure rates and lower mortality compared with [[Vancomycin]].
  - **Prosthetic Valve Endocarditis (PVE) & Intracardiac Devices:** Combined with [[Rifampin]] (biofilm penetration) and [[Gentamicin]] (initial 2-week synergy) for MSSA PVE, [[Mechanical Heart Valves]], or [[Durable LVAD]] driveline/pocket infections.
  - Not used for routine surgical prophylaxis ([[Cefazolin]] is preferred due to Gram-negative coverage, longer $t_{1/2}$, and lower phlebitis/electrolyte burden).

## Clinical Targets & Formulas
- **Adult IV Dosing (Infective Endocarditis / Bacteremia):**
  - **Native Valve MSSA Endocarditis:** $2\text{ g}$ IV **q4h** ($12\text{ g/day}$) for $6\text{ weeks}$ (infuse over $30\text{--}60\text{ min}$; continuous infusion $12\text{ g/24 h}$ may be used for OPAT).
  - **Prosthetic Valve MSSA Endocarditis:** $2\text{ g}$ IV **q4h** ($\ge 6\text{ weeks}$) + [[Rifampin]] $300\text{ mg}$ PO/IV q8h ($\ge 6\text{ weeks}$) + [[Gentamicin]] $1\text{ mg/kg}$ IV q8h (first $2\text{ weeks}$).
  - **Renal Adjustment:** **None required** in [[Acute Kidney Injury on CPB|AKI]], ESRD, or CRRT (hepatic/biliary elimination).
- **PK/PD Efficacy Target (Time-Dependent Killing):**
  $$fT_{>\text{MIC}} \ge 50\% \quad (\text{critically ill / endocarditis / ECMO target: } 100\%\, fT_{> 1\text{--}4 \times \text{MIC}})$$
- **Pharmacokinetics & Extracorporeal Clearance:**
  - **Elimination Half-Life ($t_{1/2}$):** $0.5\text{--}1.5\text{ h}$ (prolonged in severe hepatic dysfunction).
  - **Clearance:** Primarily **hepatic metabolism and biliary excretion** ($\sim 70\text{--}80\%$); only $\sim 20\text{--}30\%$ renal.
  - **Protein Binding & CPB/ZBUF Impact:** **$\sim 90\%$ protein-bound** ($f_u \approx 0.10$), yielding a low [[Hemoconcentrator]] / CRRT sieving coefficient ($S \approx 0.10$) and minimal convective washout during [[Zero-Balance Ultrafiltration|ZBUF]] or [[Conventional Ultrafiltration|CUF]]. However, [[Cardiopulmonary Bypass SIRS & Hemodilution|CPB hemodilution]] and postoperative hypoalbuminemia transiently increase $f_u$ and apparent $V_d$; maintain strict q4h dosing during prolonged surgery/[[VA-ECMO Management and Weaning|VA-ECMO]].
- **Daily Sodium Load Calculation ($12\text{ g/day}$ regimen):**
  $$\text{Na}^+ \text{ Load} = 2.9\text{ mEq/g} \times 12\text{ g/day} = 34.8\text{ mEq/day} \approx 800\text{ mg Na}^+\text{/day}$$
  - Significant iatrogenic sodium load in post-CPB heart failure, volume overload, and oliguric [[Acute Kidney Injury on CPB|AKI]].

## Pearls & Pitfalls
- **Potent CYP2C9 Induction Crashing [[Warfarin]] [[INR]]:** [[Nafcillin]] strongly induces hepatic **CYP2C9** (and CYP3A4), markedly accelerating S-warfarin metabolism and causing precipitous drops in [[INR]] within days—putting [[Mechanical Heart Valves]] and [[Durable LVAD]] patients at high risk for **valve or pump thrombosis**. Escalate warfarin aggressively (often $2\text{--}3\times$ baseline) with close INR/[[Unfractionated Heparin]] bridging, and **proactively cut the warfarin dose immediately upon nafcillin discontinuation** as enzyme induction wanes over $1\text{--}2\text{ weeks}$ to prevent catastrophic rebound hemorrhage.
- **Refractory [[Hypokalemia]]:** Nafcillin acts as a non-reabsorbable anion in the distal renal tubule, increasing lumen-negative electrical potential and driving urinary $\text{K}^+$ wasting—frequently causing severe [[Hypokalemia]] that lowers the threshold for post-CPB atrial fibrillation and ventricular arrhythmias (monitor [[Potassium Homeostasis]] closely).
- **Extravasation Tissue Necrosis & Phlebitis:** Highly irritating to peripheral veins; extravasation causes severe chemical soft-tissue necrosis (antidote: local subcutaneous hyaluronidase + warm compresses). Administer via **central venous access** or PICC whenever prolonged endocarditis therapy is planned.
- **Immune-Mediated Renal & Hematologic Toxicity:** Causes **acute interstitial nephritis (AIN)** (fever, eosinophiluria, sterile pyuria, rising creatinine—often masked post-CPB as ischemic ATN) and dose/duration-dependent **neutropenia** (monitor weekly CBC).
- **Never Substitute [[Vancomycin]] for MSSA:** Switching [[Nafcillin]] (or [[Cefazolin]]) to [[Vancomycin]] in MSSA bacteremia or endocarditis without a true severe allergy is associated with slower clearance of bacteremia and higher mortality.
