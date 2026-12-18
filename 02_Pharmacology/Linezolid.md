---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - protein-synthesis-inhibitors
  - oxazolidinones
status: draft
sources:
  - "FDA Drug Safety Communication: Serious CNS Reactions (Serotonin Syndrome) with Linezolid and Methylene Blue"
  - "AHA/IDSA Scientific Statement: Infective Endocarditis in Adults"
  - "IDSA/ATS Guidelines: Management of Adults with Hospital-Acquired and Ventilator-Associated Pneumonia"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Linezolid

## Overview
- **Linezolid:** Synthetic **oxazolidinone** antibiotic belonging to [[Lincosamides, Oxazolidinones and Macrolides (Protein Synthesis Inhibitors)]], reserved for resistant Gram-positive infections (**MRSA and VRE**) in cardiac surgery and critical care—carrying a **critical contraindication with [[Methylene Blue]]** during post-CPB [[Vasoplegic Syndrome]].
- **Mechanism of Action:**
  - Binds selectively to **domain V of the 23S rRNA on the 50S ribosomal subunit** near the 30S interface, preventing binding of fMet-tRNA and blocking assembly of the **70S ribosomal initiation complex**.
  - Because it inhibits **initiation** (rather than elongation), linezolid displays **minimal cross-resistance** with macrolides, lincosamides, or streptogramins.
  - Generally **bacteriostatic** against *Staphylococcus* and *Enterococcus* (bactericidal against some streptococci) and suppresses bacterial **exotoxin production** (PVL, TSST-1).
- **Antimicrobial Spectrum:**
  - **Active:** **MRSA**, MSSA, **vancomycin-resistant *Enterococcus* (VRE: *E. faecium* and *E. faecalis*)**, penicillin-resistant *Streptococcus pneumoniae*, *Nocardia* spp., and select non-tuberculous mycobacteria.
  - **Inactive:** **Zero aerobic Gram-negative activity** (excluded by Gram-negative outer membrane and efflux pumps).
- **Clinical Role in Cardiac Surgery, CPB & ICU:**
  - **MRSA Pneumonia (HAP/VAP):** Achieves **superior lung epithelial lining fluid (ELF) penetration** compared with [[Vancomycin]], with markedly lower nephrotoxicity (avoiding the [[Vancomycin]] + [[Piperacillin-Tazobactam]] AKI synergy).
  - **Mediastinitis & Deep Sternal Wound Infection (DSWI):** High mediastinal, bone, and soft-tissue penetration plus **$100\%$ oral bioavailability** make it ideal for MRSA/VRE DSWI and outpatient step-down.
  - **VRE & Salvage MRSA Endocarditis:** Primary agent for VRE infective endocarditis and salvage therapy for persistent MRSA bacteremia/PVE when [[Vancomycin]] or [[Daptomycin]] fail or are contraindicated.

## Clinical Targets & Formulas
- **Adult Dosing & Bioavailability:**
  - **Standard Dose:** **$600\text{ mg}$ IV or PO q12h** (infuse IV over $30\text{--}120\text{ min}$).
  - **Oral Bioavailability:** **$100\%$** ($1:1$ IV-to-PO conversion; no dose change required when transitioning from IV to enteral therapy).
  - **Renal / Hepatic Adjustment:** **No routine dose adjustment** in [[Acute Kidney Injury on CPB|AKI]], CKD, or mild-to-moderate hepatic impairment (administer scheduled dose after intermittent hemodialysis, as $\sim 30\%$ is dialyzed).
- **PK/PD Efficacy Targets & Lung Penetration:**
  - **PK/PD Drivers:** **$\text{AUC}_{24}/\text{MIC} \ge 80\text{--}100$** and **$fT_{>\text{MIC}} \ge 85\%$**.
  - **Pulmonary ELF-to-Plasma Ratio:**
    $$\frac{C_{\text{ELF}}}{C_{\text{plasma}}} \approx 3\text{--}4 \quad (\text{vs. } \approx 0.15\text{--}0.20 \text{ for [[Vancomycin]]})$$
  - **Therapeutic Drug Monitoring (TDM) Target (ECMO / CRRT / Prolonged Therapy):** Trough ($C_{\min}$) **$2\text{--}7\text{ mcg/mL}$** (troughs **$> 7\text{--}8\text{ mcg/mL}$** sharply increase thrombocytopenia and mitochondrial toxicity).
- **Pharmacokinetics & Extracorporeal (CPB / ECMO) Impact:**
  - **Terminal Half-Life ($t_{1/2}$):** **$5\text{--}7\text{ h}$**; **Volume of Distribution ($V_d$):** **$40\text{--}50\text{ L}$** ($\approx 0.6\text{--}0.7\text{ L/kg}$, total body water).
  - **Protein Binding:** **$31\%$** (unbound fraction $f_u \approx 0.69$).
  - **Clearance:** Predominantly **non-enzymatic chemical oxidation** ($\sim 65\%$, CYP450-independent) to two inactive carboxylic acid metabolites, plus **$\sim 30\%$ unchanged renal excretion**.
  - **CPB & ECMO PK Variability:**
    - On **CPB**, low protein binding ($f_u \approx 0.69$) permits significant **convective washout** during high-volume [[Zero-Balance Ultrafiltration|ZBUF]] ($\text{Removed}_{\text{UF}} \approx 0.69 \times C_{\text{plasma}} \times V_{\text{UF}}$).
    - On **ECMO** ([[VA-ECMO Management and Weaning|VA-ECMO]] / [[VV-ECMO Management and Recirculation|VV-ECMO]]), linezolid exhibits **highly variable/erratic plasma levels** driven by expanded $V_d$, moderate lipophilicity with variable circuit adsorption, augmented renal clearance or AKI/CRRT, and inactive metabolite accumulation—making **TDM** valuable when treating pathogens with $\text{MIC} = 2\text{ mcg/mL}$.
- **Vasoplegia Rescue Contraindication Rule:**
  $$\text{Active [[Linezolid]] (or stopped } \le 14\text{ days)} \implies \textbf{CONTRAINDICATED: [[Methylene Blue]]} \implies \text{Give } \text{[[Hydroxocobalamin]] } (5\text{ g IV})$$

## Pearls & Pitfalls
- **LETHAL Serotonin Syndrome with [[Methylene Blue]]:** Linezolid is a **reversible, non-selective monoamine oxidase (MAO) inhibitor** and [[Methylene Blue]] is a **potent reversible MAO-A inhibitor**. Administering [[Methylene Blue]] for post-CPB **[[Vasoplegic Syndrome]]** in any patient on [[Linezolid]] (or within $14\text{ days}$ of discontinuation) can precipitate fatal **serotonin syndrome** (hyperthermia, autonomic instability, hyperreflexia, clonus, rigidity). **Always use [[Hydroxocobalamin]]** per the **[[Refractory Vasoplegia Algorithm]]**, and also avoid meperidine, tramadol, and unmonitored SSRIs/SNRIs or high-dose [[Ephedrine]]/[[Dopamine]].
- **Myelosuppression & Thrombocytopenia ($> 14\text{ Days}$):** Reversible bone marrow suppression—especially **thrombocytopenia**—frequently develops after **$> 14\text{ days}$** of therapy (risk accelerated by AKI/CRRT accumulation of drug/metabolites). Monitor weekly CBC (**[[Platelet Count]]**); in cardiac surgery patients, distinguish linezolid-induced thrombocytopenia from post-CPB **[[Platelet Physiology and Dysfunction|platelet dysfunction]]** and **[[Heparin-Induced Thrombocytopenia|HIT]]**.
- **Mitochondrial Type B Lactic Acidosis (Malperfusion Mimic):** Linezolid inhibits human **mitochondrial 55S ribosomes** (homologous to bacterial 50S), impairing electron transport chain complexes I/IV and precipitating **Type B [[Lactate Metabolism|lactic acidosis]]** and **[[Metabolic Acidosis]]** during prolonged courses. **Board Pitfall:** Unexplained hyperlactatemia despite normal **[[DO2i]]**, **[[SvO2]]**, and **[[Cardiac Output and Cardiac Index|cardiac output]]** may be linezolid mitochondrial toxicity rather than low-flow CPB/ECMO malperfusion or mesenteric ischemia!
- **Optic & Peripheral Neuropathy:** Courses extending beyond **$28\text{ days}$** risk irreversible peripheral neuropathy and **optic neuritis** (visual acuity/color vision loss)—monitor vision closely during prolonged mediastinitis/endocarditis treatment.
- **No Renal Adjustment ≠ No Renal Toxicity Risk:** Although the dosing interval remains $600\text{ mg}$ q12h in CKD/CRRT, reduced clearance of parent drug and metabolites increases systemic exposure ($\text{AUC}$), doubling the risk of thrombocytopenia and lactic acidosis.
