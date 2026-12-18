---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - protein-synthesis-inhibitors
  - macrolides
status: draft
sources:
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "ESC/EACTS & CDC Guidance: Mycobacterium chimaera Infections Associated with Heater-Cooler Devices"
  - "IDSA/ATS Guidelines: Diagnosis and Treatment of Adults with Community-Acquired Pneumonia"
  - "Brunton et al., Goodman & Gilman's The Pharmacological Basis of Therapeutics, 14th Ed."
---

# Azithromycin

## Overview
- **Azithromycin:** 15-membered azalide (**macrolide**) antibiotic belonging to [[Lincosamides, Oxazolidinones and Macrolides (Protein Synthesis Inhibitors)]], distinguished by **massive tissue accumulation ($t_{1/2} = 68\text{ h}$)**, minimal CYP3A4 drug interactions, and key roles in **atypical ICU pneumonia** and ***Mycobacterium chimaera* heater-cooler prosthetic valve endocarditis (PVE)**.
- **Mechanism of Action:**
  - Binds reversibly to the **50S bacterial ribosomal subunit** (23S rRNA near the peptidyl transferase exit tunnel), **blocking translocation** of peptidyl-tRNA from the A-site to the P-site and obstructing exit of the nascent peptide chain.
  - Primarily **bacteriostatic**, though bactericidal at high tissue concentrations against select susceptible respiratory pathogens (*S. pneumoniae*, *H. influenzae*).
  - Exerts **immunomodulatory/anti-inflammatory** effects in airway epithelium and alveolar macrophages (reducing neutrophil chemotaxis and IL-8).
- **Antimicrobial Spectrum:**
  - **Active:** **Atypical respiratory pathogens** (*Legionella pneumophila*, *Mycoplasma pneumoniae*, *Chlamydophila pneumoniae*), **non-tuberculous mycobacteria (NTM)** including ***Mycobacterium chimaera*** and *Mycobacterium avium* complex (MAC), *Moraxella catarrhalis*, *Haemophilus influenzae*, and macrolide-susceptible *Streptococcus* spp.
  - **Inactive:** MRSA, VRE, *Enterobacterales*, and *Pseudomonas aeruginosa*.
- **Clinical Role in Cardiac Surgery, CPB & ICU:**
  - ***Mycobacterium chimaera* Heater-Cooler PVE ([[Heater-Cooler Leak and Blood-to-Water Contamination]]):** Core cornerstone of the prolonged multidrug regimen (**azithromycin + [[Rifampin]] + ethambutol** ± IV amikacin) for disseminated *M. chimaera* infection acquired via aerosolized bioaerosols from contaminated **[[Heater-Cooler Unit|heater-cooler units]]**.
  - **Empiric ICU Severe Pneumonia:** Combined with an IV $\beta$-lactam (e.g., [[Cephalosporins (Perioperative Prophylaxis and Broad-Spectrum Beta-Lactams)|ceftriaxone]] or [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems|piperacillin-tazobactam]]) to cover *Legionella* and atypical pathogens.
  - **Lung Transplant Immunomodulation:** Low-dose chronic prophylaxis against **bronchiolitis obliterans syndrome (BOS)** after lung or heart-lung transplantation.

## Clinical Targets & Formulas
- **Adult Dosing Regimens:**
  - **Empiric ICU Atypical Pneumonia:** **$500\text{ mg}$ IV or PO q24h** (infuse IV over $\ge 60\text{ min}$ at $\le 2\text{ mg/mL}$ to minimize phlebitis; alternatively $500\text{ mg}$ day 1 → $250\text{ mg}$ q24h for mild disease).
  - ***Mycobacterium chimaera* Heater-Cooler PVE:** **$250\text{--}500\text{ mg}$ PO/IV q24h** (combined with **[[Rifampin]]** + **ethambutol** for $\ge 12\text{ months}$ following prosthetic valve/graft explantation).
  - **Lung Transplant BOS Prophylaxis:** **$250\text{ mg}$ PO 3 times weekly**.
- **PK/PD Efficacy Driver & Massive Tissue Partitioning:**
  - **PK/PD Driver:** **$\text{AUC}_{24}/\text{MIC}$** (exposure-dependent intracellular and tissue activity rather than peak serum concentration).
  - **Tissue-to-Serum Accumulation:**
    $$V_d \approx 31\text{ L/kg}, \qquad \frac{C_{\text{tissue / macrophage}}}{C_{\text{serum}}} \approx 10\text{--}100$$
    - Concentrates heavily inside **polymorphonuclear leukocytes, alveolar macrophages, myocardium, and lung parenchyma**, delivering drug directly to sites of intracellular infection (*Legionella*, *M. chimaera*) even while serum concentrations remain low ($< 0.5\text{ mcg/mL}$).
- **Pharmacokinetics & Extracorporeal (CPB / ECMO) Impact:**
  - **Terminal Elimination Half-Life ($t_{1/2}$):** **$68\text{ hours}$** (slow release from deep tissue reservoirs).
  - **Protein Binding:** **$7\text{--}51\%$** (concentration-dependent: $\sim 51\%$ at low serum levels $\le 0.02\text{ mcg/mL}$, dropping to $\sim 7\%$ at peak concentrations $\approx 2\text{ mcg/mL}$).
  - **Clearance:** Predominantly **biliary excretion of unchanged drug** ($> 50\%$) with minor hepatic demethylation and **$< 6\text{--}12\%$ renal excretion** → **no renal dose adjustment** required in [[Acute Kidney Injury on CPB|AKI]], ESRD, or CRRT.
  - **CPB, Ultrafiltration & ECMO Impact:** Because $> 95\%$ of total body azithromycin resides in intracellular/tissue compartments ($V_d \approx 31\text{ L/kg}$), **[[Conventional Ultrafiltration|CUF]] / [[Zero-Balance Ultrafiltration|ZBUF]] removes negligible total body drug** despite low plasma protein binding. On **ECMO**, moderate-to-high lipophilicity causes modest initial tubing/oxygenator adsorption, but the large tissue reservoir buffers steady-state exposure (maintain standard $500\text{ mg}$ q24h dosing).

## Pearls & Pitfalls
- **QTc Prolongation & Torsades de Pointes (TdP):** Azithromycin blocks cardiac **$I_{\text{Kr}}$ (hERG) potassium channels**, delaying Phase 3 ventricular repolarization. Post-CPB risk surges when combined with **[[Amiodarone]]**, **[[Sotalol]]**, **[[Dofetilide]]**, **[[Procainamide]]**, **[[Ondansetron]]**, bradycardia, or electrolyte derangements (**[[Hypokalemia]]**, **[[Hypomagnesemia]]**). Obtain baseline and serial ECGs, keep **$\text{QTc} < 500\text{ ms}$**, and maintain $\text{K}^+ > 4.0\text{ mEq/L}$ and $\text{Mg}^{2+} > 2.0\text{ mg/dL}$.
- **Minimal CYP3A4 Inhibition (Why Azithromycin Beats Clarithromycin/Erythromycin):** Unlike clarithromycin and erythromycin—which are potent **CYP3A4 and P-gp inhibitors** that precipitate toxic accumulation of **[[Amiodarone]]**, **[[Warfarin]]**, **[[Direct Factor Xa Inhibitors (DOACs)|DOACs]]**, statins, and tacrolimus—**azithromycin has minimal CYP3A4 inhibition**. This is why azithromycin is the preferred macrolide in cardiac surgery ICU patients and **[[Rifampin]]**-based *M. chimaera* PVE regimens (note that [[Rifampin]] itself is a potent CYP inducer, still requiring close [[INR]]/immunosuppressant monitoring).
- **Heater-Cooler PVE Delayed Presentation:** *M. chimaera* has an indolent incubation period (**$3\text{ months}$ to $> 5\text{ years}$** post-CPB) presenting with culture-negative prosthetic valve endocarditis, granulomatous hepatitis, splenomegaly, pancytopenia, or choroidoretinitis—always ask about prior CPB and **[[Heater-Cooler Leak and Blood-to-Water Contamination]]**, and send dedicated mycobacterial blood cultures (routine blood cultures miss it).
- **Myasthenia Gravis Exacerbation:** Macrolides impair neuromuscular transmission and can trigger acute myasthenic crisis—avoid in patients with myasthenia gravis when alternatives exist.
- **Avoid Rapid Concentrated IV Infusion:** Infusing azithromycin faster than $60\text{ min}$ or at concentrations $> 2\text{ mg/mL}$ causes severe local pain and thrombophlebitis (administer via central line or dilute $500\text{ mg}$ in $250\text{--}500\text{ mL}$).
