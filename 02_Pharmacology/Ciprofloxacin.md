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
  - "IDSA Guidance on the Treatment of Antimicrobial Resistant Gram-Negative Infections"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Ciprofloxacin

## Overview
- Second-generation **fluoroquinolone** antibiotic belonging to [[Fluoroquinolones and Specialized Gram-Negative or Biofilm Agents]], serving as a high-potency systemic **antipseudomonal and Gram-negative** agent.
- **Mechanism of Action:** Concentration-dependent bactericidal inhibition of bacterial **DNA gyrase (topoisomerase II)** (primary target in Gram-negative organisms) and **topoisomerase IV**, stabilizing the DNA-enzyme cleavage complex and inducing lethal double-strand DNA breaks.
- **Antimicrobial Spectrum:**
  - **Strong activity:** *Pseudomonas aeruginosa* (most potent fluoroquinolone against *P. aeruginosa*), *Enterobacterales* (*E. coli*, *Klebsiella*, *Enterobacter*, *Serratia*, *Proteus*), *Haemophilus*, and atypical respiratory pathogens (*Legionella*).
  - **Poor / unreliable activity:** *Streptococcus pneumoniae*, enterococci, **MRSA**, and strict anaerobes (do **not** use as monotherapy for Gram-positive or polymicrobial sternal prophylaxis).
- **Cardiac Surgery, CPB & ICU Role:** Targeted Gram-negative ICU/ECMO sepsis therapy, *Pseudomonas* deep sternal wound infection / sternal osteomyelitis / mediastinitis, and Gram-negative coverage in severe $\beta$-lactam allergy **only when thoracic/abdominal aortic pathology is excluded**.
- **Absolute / High-Priority Contraindications in Cardiac Surgery:** **FDA Black Box Warning** for **aortic aneurysm rupture and [[Aortic Dissection Classifications|aortic dissection]]**; avoid in patients with thoracic or abdominal aortic aneurysms, [[Aortic Dissection Classifications|aortic dissection]], Marfan syndrome, Loeys-Dietz syndrome, bicuspid aortic valve aortopathy, or elderly patients with uncontrolled hypertension unless no alternative exists.

## Clinical Targets & Formulas
- **Standard Adult Dosing:**
  - **IV (Severe / ICU / *Pseudomonas* Sepsis):** **$400\text{ mg}$ IV q8–12h** (use **q8h** for *P. aeruginosa* or critical illness; infuse over $60\text{ min}$ to minimize local venous irritation).
  - **PO (Step-Down / Mild-to-Moderate):** **$500\text{--}750\text{ mg}$ PO q12h** (**$\sim 70\text{--}80\%$ oral bioavailability**; $750\text{ mg}$ PO q12h for *Pseudomonas* osteomyelitis).
- **PK/PD Efficacy Target (Concentration-Dependent Killing):**
  $$\frac{\text{AUC}_{24}}{\text{MIC}} \ge 125 \qquad \text{and} \qquad \frac{C_{\max}}{\text{MIC}} \ge 8\text{--}10 \quad (\text{Gram-negative bacilli})$$
- **Pharmacokinetics & Extracorporeal Adjustments:**
  - **Elimination Half-Life ($t_{1/2}$):** **$3.5\text{--}5\text{ h}$** (prolonged to $6\text{--}10\text{ h}$ in severe [[Acute Kidney Injury on CPB|AKI]]).
  - **Protein Binding:** **$20\text{--}40\%$** (low-to-moderate).
  - **Clearance:** **Dual renal (glomerular filtration + tubular secretion, $\sim 40\text{--}60\%$ unchanged) and hepatic/biliary/transintestinal excretion**.
  - **Renal Adjustment ([[Acute Kidney Injury on CPB|AKI]]):** Reduce to **$400\text{ mg}$ IV q12h** (or $250\text{--}500\text{ mg}$ PO q12h) for $\text{CrCl}\ 30\text{--}50\text{ mL/min}$, and **$400\text{ mg}$ IV q18–24h** for $\text{CrCl} < 30\text{ mL/min}$ or intermittent hemodialysis; during CRRT, **$400\text{ mg}$ IV q12h** is typically required because low protein binding permits convective clearance.
  - **CPB & ECMO ([[VA-ECMO Management and Weaning|VA-ECMO]] / [[VV-ECMO Management and Recirculation|VV-ECMO]]):** Moderate lipophilicity and $20\text{--}40\%$ protein binding result in **minimal circuit sequestration** on [[Polymethylpentene Oxygenator|PMP oxygenators]] and PVC tubing compared with highly lipophilic agents, though [[Initiation of Cardiopulmonary Bypass|CPB]] hemodilution expands $V_d$ and high-volume [[Zero-Balance Ultrafiltration|ZBUF]] removes unbound drug ($f_u \approx 0.60\text{--}0.80$).

## Pearls & Pitfalls
- **MMP-2 / MMP-9 Aortic Wall Collagen Degradation (Premier Board Pearl):** Fluoroquinolones upregulate **matrix metalloproteinases (MMP-2 and MMP-9)** and accelerate apoptosis of vascular smooth muscle cells, degrading type I and III collagen in the aortic media and roughly **doubling the risk of aortic aneurysm rupture and [[Aortic Dissection Classifications|aortic dissection]]**—never order empirically in aortic surgery, BAV, Marfan, or Loeys-Dietz patients when [[Cefepime]], [[Meropenem]], or [[Aztreonam]] can be used.
- **QTc Prolongation & Torsades de Pointes:** Blocks cardiac $I_{\text{Kr}}$ potassium channels (less potent than moxifloxacin or [[Levofloxacin]], yet clinically significant when stacked with [[Amiodarone]], [[Sotalol]], [[Ondansetron]], [[Hypokalemia]], or [[Hypomagnesemia]]).
- **CYP1A2 Inhibition Toxicity:** Potently inhibits hepatic **CYP1A2**, dramatically raising plasma concentrations of **theophylline** (seizures, arrhythmias), **tizanidine** (contraindicated—profound hypotension and sedation), **ropinirole**, and **caffeine**; also modestly elevates [[Warfarin]] [[INR]] via protein-binding displacement and gut-flora vitamin K depletion.
- **Divalent & Trivalent Cation Chelation (PO Failure):** Oral ciprofloxacin chelates with **$\text{Ca}^{2+}$, $\text{Mg}^{2+}$, $\text{Al}^{3+}$, $\text{Fe}^{2+}$, $\text{Zn}^{2+}$**, sucralfate, and continuous enteral tube feeds, slashing absorption by up to $90\%$—administer PO doses **$\ge 2\text{ h}$ before or $4\text{--}6\text{ h}$ after** cation-containing supplements or antacids.
- **Tendinopathy, Neuropathy & Myasthenia Gravis:** Carries FDA Black Box Warnings for **Achilles tendinitis/rupture** (risk magnified by concurrent [[Corticosteroids on CPB|corticosteroids]], advanced age, and renal transplant), irreversible **peripheral neuropathy**, CNS excitability/delirium, and fatal **myasthenia gravis exacerbation**.
