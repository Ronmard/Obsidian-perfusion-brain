---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - fluoroquinolones
  - aortic-safety
  - cpb-pharmacokinetics
status: draft
sources:
  - "FDA Drug Safety Communication: Fluoroquinolones and Increased Risk of Aortic Aneurysm Rupture or Dissection"
  - "AHA/ACC Guideline for the Diagnosis and Management of Aortic Disease"
  - "IDSA/ATS Clinical Practice Guideline: Management of Adults with Hospital-Acquired and Ventilator-Associated Pneumonia"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Levofloxacin

## Overview
- Third-generation **"respiratory fluoroquinolone"** (the active $L$-enantiomer of racemic ofloxacin) belonging to [[Fluoroquinolones and Specialized Gram-Negative or Biofilm Agents]], offering expanded Gram-positive and atypical activity alongside Gram-negative coverage.
- **Mechanism of Action:** Concentration-dependent bactericidal inhibition of bacterial **DNA gyrase (topoisomerase II)** (predominant in Gram-negatives) and **topoisomerase IV** (predominant in Gram-positives), causing lethal double-strand DNA breaks.
- **Antimicrobial Spectrum:**
  - **Gram-positive & Atypicals:** Potent activity against *Streptococcus pneumoniae* (including penicillin-resistant strains), MSSA (unreliable for MRSA), and atypical respiratory pathogens (*Legionella pneumophila*, *Mycoplasma*, *Chlamydophila*).
  - **Gram-negative:** *Enterobacterales*, *Haemophilus*, *Pseudomonas aeruginosa* (requires $750\text{ mg}$ q24h; slightly less potent mg-for-mg against *P. aeruginosa* than [[Ciprofloxacin]]), and **alternative agent for *Stenotrophomonas maltophilia*** (when [[Trimethoprim-Sulfamethoxazole]] cannot be used).
- **Cardiac Surgery, CPB & ICU Role:** Hospital-acquired/ventilator-associated pneumonia (HAP/VAP), $\beta$-lactam-allergic Gram-negative coverage, and second-line therapy for *Stenotrophomonas maltophilia* (e.g., [[Heater-Cooler Leak and Blood-to-Water Contamination]]). **Avoid in patients with aortic aneurysms, [[Aortic Dissection Classifications|aortic dissection]], or connective tissue aortopathy.**

## Clinical Targets & Formulas
- **Standard Adult Dosing:**
  - **High-Dose ICU / Pneumonia / *Pseudomonas* / *Stenotrophomonas*:** **$750\text{ mg}$ IV or PO q24h** (infuse IV over $90\text{ min}$ to prevent hypotension/phlebitis).
  - **Standard-Dose Step-Down:** **$500\text{ mg}$ IV or PO q24h**.
  - **Oral Bioavailability:** **$\sim 100\%$** ($1:1$ IV-to-PO dose equivalence when gut perfusion is intact and cations are spaced).
- **PK/PD Efficacy Targets:**
  $$\frac{\text{AUC}_{24}}{\text{MIC}} \ge 125 \quad (\text{Gram-negative bacilli}) \qquad \text{and} \qquad \frac{\text{AUC}_{24}}{\text{MIC}} \ge 30\text{--}40 \quad (\textit{S. pneumoniae})$$
- **Pharmacokinetics & Renal / Extracorporeal Adjustments:**
  - **Elimination Half-Life ($t_{1/2}$):** **$6\text{--}8\text{ h}$** (markedly prolonged to $27\text{--}35\text{ h}$ in severe [[Acute Kidney Injury on CPB|AKI]] / anuria).
  - **Protein Binding:** **$24\text{--}38\%$**.
  - **Clearance:** Predominantly **renal ($\sim 87\%$ excreted unchanged in urine)** via glomerular filtration and active tubular secretion.
  - **Mandatory Renal Adjustment in [[Acute Kidney Injury on CPB|AKI]] (High-Dose $750\text{ mg}$ Regimen):**
    - $\text{CrCl} \ge 50\text{ mL/min}$: $750\text{ mg}$ q24h.
    - $\text{CrCl}\ 20\text{--}49\text{ mL/min}$: **$750\text{ mg}$ q48h**.
    - $\text{CrCl}\ 10\text{--}19\text{ mL/min}$ or intermittent hemodialysis: **$750\text{ mg}$ loading dose, then $500\text{ mg}$ q48h**.
    - **CRRT:** Typically **$750\text{ mg}$ load, then $500\text{ mg}$ q24–48h** (significant convective clearance due to low protein binding).
  - **CPB & ECMO:** Low-to-moderate protein binding ($24\text{--}38\%$) yields **minimal adsorption onto ECMO circuits** ([[Polymethylpentene Oxygenator|PMP oxygenators]]), whereas [[Initiation of Cardiopulmonary Bypass|CPB]] hemodilution and [[Zero-Balance Ultrafiltration|ZBUF]] modestly lower unbound plasma concentrations ($f_u \approx 0.62\text{--}0.76$).

## Pearls & Pitfalls
- **FDA Black Box Warning — Aortic Aneurysm Rupture & [[Aortic Dissection Classifications|Aortic Dissection]]:** Like [[Ciprofloxacin]], levofloxacin activates vascular **MMP-2 and MMP-9**, degrading medial collagen and elastin; **strictly avoid** in Marfan syndrome, Loeys-Dietz syndrome, bicuspid aortic valve aortopathy, thoracic/abdominal aortic aneurysms, and post-repair [[Aortic Dissection Classifications|aortic dissection]] patients.
- **QTc Prolongation Synergy:** Blocks cardiac $I_{\text{Kr}}$ potassium channels (higher torsadogenic risk than [[Ciprofloxacin]]). Co-administration with **[[Amiodarone]]**, **[[Sotalol]]**, or **[[Ondansetron]]**—especially alongside post-CPB [[Hypokalemia]] or [[Hypomagnesemia]]—precipitates **Torsades de Pointes**; keep $\text{K}^+ > 4.0\text{ mEq/L}$ and $\text{Mg}^{2+} > 2.0\text{ mg/dL}$ and monitor QTc daily.
- **Severe Dysglycemia (Hypo- and Hyperglycemia):** Levofloxacin blocks pancreatic $\beta$-cell ATP-sensitive $\text{K}^+$ channels, provoking **insulin release and refractory hypoglycemia** (particularly in elderly/AKI patients or those on insulin/sulfonylureas) as well as unpredictable hyperglycemia—monitor point-of-care glucose closely in the cardiac ICU.
- **AKI Accumulation Trap Post-CPB:** Because **$87\%$ of levofloxacin is cleared unchanged by the kidneys**, failing to extend the interval to q48h during post-CPB [[Acute Kidney Injury on CPB|AKI]] causes rapid drug accumulation, CNS toxicity (delirium, hallucinations, seizures), and QTc prolongation.
- **PO Cation Chelation & Tendon/Neurological Warnings:** Oral absorption is blocked by **$\text{Ca}^{2+}$, $\text{Mg}^{2+}$, $\text{Fe}^{2+}$, $\text{Al}^{3+}$, sucralfate, and tube feeds** (separate by $\ge 2\text{ h}$ before or $4\text{--}6\text{ h}$ after). Carries the same class Black Box Warnings for **Achilles tendon rupture** (worsened by [[Corticosteroids on CPB|steroids]]), peripheral neuropathy, and myasthenia gravis exacerbation.
