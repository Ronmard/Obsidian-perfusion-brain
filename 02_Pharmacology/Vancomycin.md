---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - glycopeptides
  - mrsa
  - surgical-prophylaxis
  - endocarditis
status: draft
sources:
  - "STS Workforce on Evidence-Based Surgery: Antibiotic Prophylaxis in Cardiac Surgery (Part I & II)"
  - "ASHP/IDSA/PIDS/SIDP Consensus Guideline: Therapeutic Monitoring of Vancomycin for Serious MRSA Infections"
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics on ECMO"
---

# Vancomycin

## Overview
- **Parent Class:** Member of [[Glycopeptides and Lipopeptides (MRSA and Gram-Positive Coverage)]].
- **Mechanism of Action:** Large, hydrophilic tricyclic glycopeptide that binds with high affinity to the **D-alanyl-D-alanine (D-Ala-D-Ala)** terminus of nascent cell wall pentapeptide precursors (lipid II), sterically inhibiting both **transglycosylation** and **transpeptidation** (cross-linking) to arrest peptidoglycan synthesis.
- **Antimicrobial Spectrum:**
  - **Active:** Methicillin-resistant *Staphylococcus aureus* (**MRSA**), methicillin-susceptible *S. aureus* (MSSA — slower bactericidal killing than $\beta$-lactams), coagulase-negative *Staphylococci* (CoNS, e.g., *S. epidermidis*), *Streptococcus* spp., *Enterococcus* spp. (non-VRE), and *Clostridioides difficile* (oral non-absorbed therapy only).
  - **Inactive:** Gram-negative bacilli (too large to cross outer membrane porins), vancomycin-resistant *Enterococcus* (VRE via *vanA*/*vanB* D-Ala-D-Lac substitution).
- **Cardiac Surgery, CPB, ECMO & Endocarditis Roles:**
  - **STS Surgical Prophylaxis:** Indicated as an **adjunct** to [[Cefazolin]] (or [[Cefuroxime]]) in patients with MRSA colonization, high institutional MRSA prevalence, prosthetic heart valve/vascular graft/[[Durable LVAD]] implantation, or as an **alternative** Gram-positive agent in true severe IgE-mediated $\beta$-lactam allergy (paired with [[Aztreonam]] or [[Gentamicin]]).
  - **Definitive Therapy:** First-line agent for MRSA native/prosthetic valve infective endocarditis (PVE), deep sternal wound infection/mediastinitis, and LVAD driveline infections.
- **Pharmacokinetics & Extracorporeal Effects:**
  - **Distribution & Elimination:** Hydrophilic ($V_d \approx 0.4\text{--}1.0\text{ L/kg}$), **$\sim 50\text{--}55\%$ protein-bound**, eliminated **$> 80\text{--}90\%$ unchanged** by glomerular filtration; $t_{1/2} \approx 4\text{--}6\text{ h}$ in normal renal function (prolonged up to **$5\text{--}7\text{ days}$** in ESRD/anuria).
  - **[[Initiation of Cardiopulmonary Bypass|CPB]] & Ultrafiltration:** Prime hemodilution abruptly expands $V_d$ by $25\text{--}35\%$, dropping serum concentrations; hypothermia reduces GFR. Because the unbound fraction is substantial ($f_u \approx 0.45\text{--}0.50$), high-volume [[Conventional Ultrafiltration|CUF]], [[Zero-Balance Ultrafiltration|ZBUF]], or [[Modified Ultrafiltration|MUF]] produces **moderate convective washout** (check levels or redose during prolonged CPB or massive blood loss).
  - **ECMO:** Minimal circuit adsorption/sequestration in PVC tubing or [[Polymethylpentene Oxygenator|PMP oxygenators]] due to hydrophilicity, though ECMO prime and third-spacing increase $V_d$ and require therapeutic drug monitoring (TDM).

## Clinical Targets & Formulas
- **PK/PD Therapeutic Exposure Target (ASHP/IDSA Consensus):**
  $$\frac{\text{AUC}_{24}}{\text{MIC}} = 400\text{--}600\text{ mg}\cdot\text{h/L} \quad (\text{assuming } \text{MIC} \le 1\text{ mg/L})$$
  - $\text{AUC}_{24}/\text{MIC} > 600\text{ mg}\cdot\text{h/L}$ markedly elevates the risk of **[[Acute Kidney Injury on CPB|acute kidney injury (AKI)]]** without improving microbiological clearance.
  - Bayesian AUC-guided monitoring (or two-level peak/trough $\text{AUC}$ calculation) has replaced legacy trough-only targets ($15\text{--}20\text{ }\mu\text{g/mL}$) for serious MRSA infections.
- **STS Pre-Incision Prophylaxis Dosing & Timing:**
  - **Dose:** **$15\text{ mg/kg}$ IV** (typically $1\text{--}1.5\text{ g}$, max $2\text{ g}$ per dose based on total body weight), initiated **$60\text{--}120\text{ min}$ before skin incision** so infusion finishes prior to incision/tourniquet/CPB.
  - **Maximum Infusion Rate:** **$\le 10\text{--}15\text{ mg/min}$** (minimum $60\text{ min}$ for $1\text{ g}$; $90\text{--}120\text{ min}$ for $1.5\text{--}2\text{ g}$) to prevent histamine-mediated hypotension.
  - **Intraoperative Redosing:** Every $6\text{--}12\text{ h}$ (or after CPB/EBL $> 1{,}500\text{ mL}$ if prolonged surgery); discontinue within **$24\text{--}48\text{ h}$** postoperatively.
- **Treatment Dosing (Bacteremia / Endocarditis):**
  - **Loading Dose:** **$25\text{--}30\text{ mg/kg}$ IV** (actual body weight, max $3\text{ g}$) infused at $\le 10\text{--}15\text{ mg/min}$ to rapidly achieve target $\text{AUC}$ in expanded-volume cardiac/ECMO patients.
  - **Maintenance:** **$15\text{--}20\text{ mg/kg}$ IV q8–12h** (adjusted by $\text{CrCl}$ and Bayesian $\text{AUC}_{24}$ TDM).
- **Convective Ultrafiltration Loss Estimate ([[Zero-Balance Ultrafiltration|ZBUF]] / [[Conventional Ultrafiltration|CUF]]):**
  $$\text{Drug Removed}_{\text{UF}} \approx S \times C_{\text{plasma}} \times V_{\text{UF}}, \qquad S \approx f_u \approx 0.45\text{--}0.50$$

## Pearls & Pitfalls
- **Vancomycin Infusion Reaction ("Red Man Syndrome"):** Rapid IV administration ($> 15\text{ mg/min}$) triggers **direct, non-IgE mast cell degranulation** and histamine release, causing upper-body erythematous flushing, pruritus, and acute vasodilatory hypotension that closely mimics true [[Anaphylaxis]] or a [[Protamine Reaction Algorithm|protamine reaction]].
  - *Management:* **Immediately pause/slow the infusion**, support [[Mean Arterial Pressure|MAP]] with [[Phenylephrine]] or [[Norepinephrine]] and volume, administer diphenhydramine ($\text{H}_1$) $\pm$ famotidine ($\text{H}_2$), and resume at **$50\%$ of the prior rate** over $\ge 2\text{ h}$ once hemodynamically stable.
- **Nephrotoxicity Synergy with [[Piperacillin-Tazobactam]]:** Combining [[Vancomycin]] with [[Piperacillin-Tazobactam]] increases **[[Acute Kidney Injury on CPB|AKI]] incidence $2\text{--}3\times$** compared with [[Vancomycin]] + [[Cefepime]] or [[Meropenem]]. In post-CPB ICU patients with borderline renal perfusion, pair vancomycin with [[Cefepime]] or [[Meropenem]] for empiric Gram-negative coverage.
- **Never Monotherapy When [[Cefazolin]] Is Tolerated:** Using [[Vancomycin]] alone in patients with mild/non-anaphylactic penicillin allergy histories increases postoperative sternal surgical site infections because vancomycin exhibits **slower bactericidal activity against MSSA** and **zero Gram-negative coverage**. Always co-administer with [[Cefazolin]] when tolerated (or add [[Aztreonam]] / [[Gentamicin]] in true IgE anaphylaxis).
- **MIC Creep & Treatment Failure:** If MRSA $\text{MIC} \ge 2\text{ }\mu\text{g/mL}$ (or persistent bacteremia $> 3\text{--}5\text{ days}$), achieving $\text{AUC}_{24}/\text{MIC} \ge 400$ carries prohibitive nephrotoxicity—switch promptly to high-dose **[[Daptomycin]]** ($\pm$ [[Ceftaroline]]).
