---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - protein-synthesis-inhibitors
  - lincosamides
status: draft
sources:
  - "STS Workforce on Evidence-Based Surgery: Antibiotic Prophylaxis in Cardiac Surgery (Part I & II)"
  - "Brunton et al., Goodman & Gilman's The Pharmacological Basis of Therapeutics, 14th Ed."
  - "Mandell, Douglas, and Bennett's Principles and Practice of Infectious Diseases, 9th Ed."
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Clindamycin

## Overview
- **Clindamycin:** Semisynthetic **lincosamide** antibiotic belonging to [[Lincosamides, Oxazolidinones and Macrolides (Protein Synthesis Inhibitors)]], utilized in cardiac surgery primarily as an **STS-approved alternative surgical prophylaxis** for severe IgE-mediated $\beta$-lactam allergy and as an **exotoxin-suppressing adjunct** in necrotizing soft-tissue infections.
- **Mechanism of Action:**
  - Binds reversibly to the **50S bacterial ribosomal subunit** (23S rRNA at the peptidyl transferase center, overlapping the macrolide/chloramphenicol binding site), blocking **peptide bond formation and translocation** to halt bacterial protein elongation.
  - Generally **bacteriostatic** (bactericidal at high concentrations against select *Streptococcus* and anaerobic isolates).
  - **Exotoxin Suppression:** Inhibits ribosomal synthesis of bacterial exotoxins (e.g., Panton-Valentine leukocidin [PVL], toxic shock syndrome toxin-1 [TSST-1], and streptococcal pyrogenic exotoxins) independent of bacterial growth phase, overcoming the stationary-phase failure ("Eagle effect") of $\beta$-lactams.
- **Antimicrobial Spectrum:**
  - **Active:** Methicillin-susceptible *Staphylococcus aureus* (MSSA), *Streptococcus* spp., community-acquired MRSA (variable; requires D-test), and **Gram-positive/Gram-negative anaerobes** (above-diaphragm oral anaerobes, *Peptostreptococcus*, *Prevotella*, *Clostridium perfringens*; rising resistance in *Bacteroides fragilis*).
  - **Inactive (Zero Coverage):** **Aerobic Gram-negative bacilli** (*Enterobacterales*, *Pseudomonas*), ***Enterococcus* spp.**, and *Clostridioides difficile*.
- **Clinical Role in Cardiac Surgery, CPB & ICU:**
  - **STS Alternative Surgical Prophylaxis (Severe $\beta$-Lactam Allergy):** In patients with anaphylaxis, angioedema, or Stevens-Johnson syndrome to penicillins/cephalosporins (and when [[Vancomycin]] is contraindicated or unavailable), [[Clindamycin]] provides Gram-positive prophylaxis and **must be paired with [[Aztreonam]] or [[Gentamicin]]** for Gram-negative coverage.
  - **Necrotizing Sternal Wound / Soft-Tissue Infection (NSTI) & Toxic Shock:** Paired with broad-spectrum bactericidal therapy ([[Vancomycin]] or [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems|beta-lactam/carbapenem]]) to shut down toxin production.
  - **Endocarditis Caveat:** Generally **avoided for definitive infective endocarditis** monotherapy due to bacteriostatic activity and higher relapse rates compared with bactericidal agents.

## Clinical Targets & Formulas
- **Adult Dosing & Administration:**
  - **STS Alternative Cardiac Prophylaxis:** **$900\text{ mg}$ IV** infused over $20\text{--}30\text{ min}$ within **$60\text{ min}$ prior to skin incision**; redose **$900\text{ mg}$ IV q6h** intraoperatively (or earlier if estimated blood loss **$> 1{,}500\text{ mL}$**); discontinue within **$24\text{--}48\text{ h}$** postoperatively.
    - *Mandatory Gram-Negative Partner:* Combine with **[[Aztreonam]] $2\text{ g}$ IV** (redose q4h) or **[[Gentamicin]] $5\text{ mg/kg}$ IV** (single preoperative dose).
  - **Therapeutic Dosing (NSTI / Aspiration / Anaerobic Sepsis):** **$600\text{--}900\text{ mg}$ IV q8h** (or **$300\text{--}450\text{ mg}$ PO q6h**; $\approx 90\%$ oral bioavailability).
  - **Strict IV Infusion Rate Ceiling:** **$\le 30\text{ mg/min}$** (infuse $600\text{ mg}$ over $\ge 20\text{ min}$; $900\text{ mg}$ over $\ge 30\text{ min}$; single dose ceiling **$1{,}200\text{ mg}$ over $1\text{ h}$**).
- **PK/PD Efficacy Driver & Extracorporeal Pharmacokinetics:**
  - **PK/PD Driver:** Time-dependent free concentration above MIC (**$fT_{>\text{MIC}}$**) and $\text{AUC}_{24}/\text{MIC}$; post-antibiotic effect ($1\text{--}4\text{ h}$) allows **q6h** intraoperative prophylaxis redosing (longer than [[Cefazolin]]).
  - **Pharmacokinetic Parameters:**
    - **Terminal Half-Life ($t_{1/2}$):** **$2.4\text{--}3\text{ h}$** (prolonged to $4\text{--}6\text{ h}$ in severe hepatic failure; minimal change in ESRD).
    - **Protein Binding:** **$> 90\%$** ($92\text{--}94\%$, predominantly bound to **$\alpha_1$-acid glycoprotein [AAG]**).
    - **Volume of Distribution ($V_d$):** **$0.6\text{--}1.2\text{ L/kg}$** (excellent bone, sternal tissue, and abscess penetration; **poor CSF penetration**).
    - **Clearance:** **Hepatic metabolism** via CYP3A4/CYP3A5 oxidation (forming active N-demethyl and sulfoxide metabolites) with **biliary/fecal excretion** and **$< 10\%$ unchanged renal excretion** (**no renal dose adjustment** in [[Acute Kidney Injury on CPB|AKI]] or CRRT).
- **CPB, Ultrafiltration & ECMO PK Equations:**
  - **Convective Ultrafiltration Loss ([[Conventional Ultrafiltration|CUF]] / [[Zero-Balance Ultrafiltration|ZBUF]]):**
    $$\text{Drug Removed}_{\text{UF}} \approx S \times C_{\text{plasma}} \times V_{\text{UF}}, \qquad S \approx f_u = 1 - \text{Protein Binding} < 0.10$$
    - High protein binding ($> 90\%$) limits convective washout during [[Zero-Balance Ultrafiltration|ZBUF]]/CRRT, though CPB prime hemodilution and massive blood loss ($> 1{,}500\text{ mL}$) still mandate strict **q6h** intraoperative redosing.
  - **Acute-Phase AAG Shift & ECMO Impact:** Post-CPB [[Systemic Inflammatory Response Syndrome|SIRS]] elevates $\alpha_1$-acid glycoprotein, decreasing the unbound fraction ($f_u = C_{\text{unbound}} / C_{\text{total}}$) while moderate lipophilicity and high protein binding cause **modest circuit sequestration** onto PVC tubing and [[Polymethylpentene Oxygenator|PMP oxygenators]] during ECMO.

## Pearls & Pitfalls
- **Rapid IV Push Causes Hypotension & Cardiac Arrest:** **NEVER administer [[Clindamycin]] as a rapid IV bolus** (exceeding **$30\text{ mg/min}$**)—rapid infusion triggers acute peripheral vasodilation, profound hypotension, ventricular arrhythmias, and cardiopulmonary arrest.
- **Potentiation of [[Neuromuscular Blocking Agents (NMBAs) and Reversal|NMBAs]]:** Like aminoglycosides, [[Clindamycin]] inhibits presynaptic acetylcholine release and stabilizes the postsynaptic neuromuscular junction, **prolonging non-depolarizing blockade** from [[Rocuronium]] or [[Vecuronium]] (which may respond incompletely to [[Neostigmine]]).
- **Highest *Clostridioides difficile* Infection (CDI) Risk:** Broad disruption of colonic anaerobic flora makes [[Clindamycin]] the classic precipitant of pseudomembranous colitis and toxic megacolon—maintain high vigilance for post-op diarrhea, unexplained leukocytosis, or ileus in the cardiac ICU.
- **Inducible $\text{MLS}_B$ Resistance (D-Test Trap):** *S. aureus* isolates carrying inducible *erm* genes appear erythromycin-resistant and clindamycin-susceptible on routine testing, yet rapidly develop clindamycin resistance on therapy. Always verify a negative **D-test** before treating MSSA/MRSA with clindamycin.
- **Zero Gram-Negative Coverage:** Using [[Clindamycin]] alone for $\beta$-lactam-allergic cardiac surgical prophylaxis leaves the patient completely unprotected against Gram-negative sternal/mediastinal pathogens—always co-administer **[[Aztreonam]]** or **[[Gentamicin]]**.
