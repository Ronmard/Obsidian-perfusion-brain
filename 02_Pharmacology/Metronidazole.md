---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - nitroimidazoles
  - cpb-pharmacokinetics
status: draft
sources:
  - "IDSA/SHEA Clinical Practice Guidelines for Clostridium difficile Infection & Intra-Abdominal Infection"
  - "Lexicomp / AHFS Drug Information: Metronidazole"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Metronidazole

## Overview
- First-line **nitroimidazole** antimicrobial belonging to [[Fluoroquinolones and Specialized Gram-Negative or Biofilm Agents]], providing gold-standard bactericidal coverage against **strict anaerobic bacteria**.
- **Mechanism of Action:** Administered as an inactive prodrug that enters cells via passive diffusion; in strictly anaerobic environments, microbial **nitroreductases** (e.g., pyruvate-ferredoxin oxidoreductase) reduce the $5$-nitro group to short-lived, cytotoxic **nitroso and hydroxylamine free radicals** that bind and fragment microbial DNA (**concentration-dependent** bactericidal activity). Aerobic bacteria lack these low-redox-potential electron-transport enzymes and are intrinsically resistant.
- **Antimicrobial Spectrum:**
  - **Strict Anaerobes:** *Bacteroides fragilis* (including $\beta$-lactamase-producing strains), *Prevotella*, *Fusobacterium*, *Porphyromonas*, *Clostridium perfringens*, and *Peptostreptococcus*.
  - **Protozoa & Adjunct *C. difficile*:** *Giardia*, *Trichomonas*, *Entamoeba histolytica*; used IV as an **adjunct to oral/rectal vancomycin** in fulminant *Clostridioides difficile* colitis with ileus (note: oral vancomycin or fidaxomicin are preferred over metronidazole monotherapy for initial *C. difficile*).
- **Cardiac Surgery, CPB & ICU Role:** Anaerobic coverage in **polymicrobial deep sternal wound infection / mediastinitis** (oral/GI flora), **post-CPB non-occlusive mesenteric ischemia (NOMI) / ischemic bowel**, **aspiration pneumonia / lung abscess**, and intra-abdominal sepsis (paired with an anti-aerobic $\beta$-lactam or fluoroquinolone).

## Clinical Targets & Formulas
- **Standard Adult Dosing:**
  - **IV or PO:** **$500\text{ mg}$ IV or PO q8h** (or $500\text{ mg}$ q12h in selected uncomplicated anaerobic regimens).
  - **Oral Bioavailability:** **$\sim 100\%$** (rapid, complete GI absorption; identical plasma AUC between $500\text{ mg}$ IV and $500\text{ mg}$ PO — switch to PO as soon as enteral access is reliable).
- **PK/PD Efficacy Target (Concentration-Dependent Killing):**
  $$\frac{\text{AUC}_{24}}{\text{MIC}} \ge 70 \qquad \text{or} \qquad \frac{C_{\max}}{\text{MIC}} \ge 10$$
- **Pharmacokinetics & Hepatic / Extracorporeal Adjustments:**
  - **Elimination Half-Life ($t_{1/2}$):** **$\sim 8\text{ h}$** (prolonged to **$18\text{--}24\text{ h}$** in severe cirrhosis/hepatic congestion).
  - **Protein Binding:** **$< 20\%$** (very low, yielding excellent tissue, CNS, abscess, and bone penetration).
  - **Clearance:** Predominantly **hepatic metabolism** (CYP-mediated oxidation to an active $2$-hydroxymethyl metabolite + glucuronidation), followed by renal excretion of metabolites ($60\text{--}80\%$) and fecal elimination ($6\text{--}15\%$).
  - **Hepatic Adjustment (Critical Post-CPB):** Reduce dose by **$50\%$** (e.g., **$500\text{ mg}$ q12h** or **$250\text{ mg}$ q8–12h**) in **severe cirrhosis (Child-Pugh C)** or **severe post-CPB right-heart failure / hepatic congestion** to prevent parent drug and neurotoxic metabolite accumulation.
  - **Renal Adjustment & Extracorporeal Clearance:** No routine reduction in mild-to-moderate [[Acute Kidney Injury on CPB|AKI]]; in ESRD/anuria ($\text{CrCl} < 10\text{ mL/min}$ without RRT), consider reducing to $500\text{ mg}$ q12h due to active metabolite retention. Because protein binding is **$< 20\%$**, metronidazole is **minimally sequestered on ECMO circuits** ([[Polymethylpentene Oxygenator|PMP oxygenators]]) but is **readily cleared by CRRT and high-volume [[Zero-Balance Ultrafiltration|ZBUF]]** (maintain standard $500\text{ mg}$ q8h on CRRT).

## Pearls & Pitfalls
- **Severe [[Warfarin]] Potentiation (CYP2C9 Inhibition):** Metronidazole strongly inhibits hepatic **CYP2C9**, blocking clearance of the active $S$-enantiomer of [[Warfarin]] and precipitating supratherapeutic **[[INR]] spikes and life-threatening bleeding** in [[Mechanical Heart Valves]] and [[Durable LVAD]] patients—preemptively reduce warfarin dose by **$25\text{--}50\%$** and monitor INR within $3\text{--}5\text{ days}$.
- **Neurotoxicity (Peripheral Neuropathy & Cerebellar Syndrome):** Prolonged therapy ($> 14\text{--}28\text{ days}$, e.g., chronic mediastinitis/abscess) or impaired hepatic clearance causes **sensory peripheral neuropathy** and reversible **metronidazole-induced cerebellar encephalopathy** (ataxia, dysarthria, confusion, characteristic bilateral dentate nucleus T2 hyperintensity on brain MRI)—discontinue immediately if neurological signs appear.
- **Disulfiram-Like Reaction:** Inhibits aldehyde dehydrogenase; co-ingestion of **ethanol** (including alcohol-containing oral elixirs or IV excipients) triggers severe flushing, nausea/vomiting, tachycardia, and hypotension—counsel patients to avoid alcohol during and for **$48\text{--}72\text{ h}$** after therapy.
- **No Aerobic Activity (Never Monotherapy for Mixed Sepsis):** Metronidazole has **zero activity against aerobic Gram-positives or Gram-negatives**; in post-CPB ischemic bowel or polymicrobial mediastinitis, always pair with broad-spectrum aerobic coverage (e.g., [[Cefepime]] or [[Ceftriaxone]]; note that [[Piperacillin-Tazobactam]] and [[Meropenem]] already cover anaerobes, making double anaerobic coverage with metronidazole redundant unless treating *C. difficile*).
- **Benign Side Effects & Drug Interactions:** Commonly causes **metallic taste**, nausea, and harmless **dark reddish-brown urine** (azo metabolite); also inhibits clearance of **lithium** and **busulfan**, increasing systemic toxicity.
