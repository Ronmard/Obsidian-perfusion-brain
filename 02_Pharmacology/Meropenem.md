---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - antibiotics
  - beta-lactams
  - carbapenems
  - cpb-pharmacokinetics
  - ecmo-pharmacokinetics
status: draft
sources:
  - "Surviving Sepsis Campaign: International Guidelines for Management of Sepsis and Septic Shock"
  - "IDSA Guidance on the Treatment of Antimicrobial Resistant Gram-Negative Infections"
  - "ELSO Red Book (6th Ed.): Antimicrobial Pharmacokinetics and Pharmacodynamics on ECMO"
---

# Meropenem

## Overview
- **Drug Class:** Broad-spectrum parenteral carbapenem belonging to [[Penicillins, Beta-Lactamase Inhibitors and Carbapenems]].
- **Mechanism of Action:** Ultrabroad bactericidal $\beta$-lactam that resists hydrolysis by nearly all serine $\beta$-lactamases (including **ESBL** and **AmpC** cephalosporinases) due to its $6\text{-}\alpha$-hydroxyethyl side chain. Rapidly penetrates Gram-negative outer membrane porins (OprD in *Pseudomonas*) and binds **PBP-2, PBP-3, and PBP-4**, triggering spheroplast formation and rapid lysis with minimal endotoxin release.
- **Antimicrobial Spectrum:**
  - **Active:** **ESBL- and AmpC-producing *Enterobacterales***, ***Pseudomonas aeruginosa***, MSSA, *Streptococcus* species, *Enterococcus faecalis* (modest), and broad **anaerobes** (*Bacteroides fragilis*).
  - **Intrinsic Resistance / Blind Spots:** **MRSA**, ***Enterococcus faecium* (VRE)**, carbapenemase-producing *Enterobacterales* (CRE/KPC/NDM), and ***Stenotrophomonas maltophilia*** (chromosomal L1 metallo-$\beta$-lactamase hydrolyzes all carbapenems).
- **Cardiac Surgery, ECMO & Perfusion Role:**
  - **First-line empiric agent for post-CPB septic shock, [[VA-ECMO Management and Weaning|VA-ECMO]] / [[VV-ECMO Management and Recirculation|VV-ECMO]] sepsis, and nosocomial mediastinitis**—especially when paired with [[Vancomycin]] (avoids the [[Piperacillin-Tazobactam]] + [[Vancomycin]] AKI synergy trap).
  - **Heater-Cooler Contamination Coverage:** Broadly covers waterborne Gram-negative bacilli (*Pseudomonas*, *Burkholderia*, *Enterobacterales*) following a [[Heater-Cooler Leak and Blood-to-Water Contamination]]—**except *Stenotrophomonas maltophilia***.

## Clinical Targets & Formulas
- **Adult IV Dosing & Extended Infusion Protocol:**
  - **Sepsis / Post-CPB Shock / *Pseudomonas*:** **$1\text{ g}$ IV q8h** (escalate to **$2\text{ g}$ IV q8h** for meningitis/CNS infection, deep sternal/prosthetic infection, augmented renal clearance, or high-MIC *Pseudomonas* on ECMO).
  - **3-h Extended Infusion (Preferred in ICU Sepsis & ECMO):** Administer an initial **$1\text{--}2\text{ g}$ IV loading dose over $30\text{ min}$** (independent of renal function) to rapidly fill expanded $V_d$, then infuse **$1\text{--}2\text{ g}$ IV over $3\text{ h}$ q8h**. (Note: meropenem degrades faster at room temperature than piperacillin-tazobactam—verify $3\text{--}4\text{ h}$ room-temperature stability in NS before hanging.)
  - **Renal Adjustment:** $\text{CrCl } 26\text{--}50\text{ mL/min}$: $1\text{ g}$ q12h; $\text{CrCl } 10\text{--}25\text{ mL/min}$: $500\text{ mg}$ q12h; $\text{CrCl } < 10\text{ mL/min}$: $500\text{ mg}$ q24h; **high-effluent CRRT:** $1\text{ g}$ q8h (or q8h $3\text{-h}$ extended infusion with TDM).
- **PK/PD Efficacy Target (Time-Dependent Killing):**
  $$fT_{>\text{MIC}} \ge 40\% \quad (\text{critically ill / septic shock / ECMO target: } 100\%\, fT_{> 1\text{--}4 \times \text{MIC}})$$
- **Pharmacokinetics & Extracorporeal Clearance:**
  - **Elimination Half-Life ($t_{1/2}$):** $1.0\text{ h}$ (extends to $6\text{--}10\text{ h}$ in anuria).
  - **Clearance:** **Renal ($\sim 70\%$ excreted unchanged)** via glomerular filtration and tubular secretion; stable against renal dehydropeptidase-I (DHP-I), so **no cilastatin** is required.
  - **Protein Binding & Massive ZBUF/CUF/CRRT Washout:**
    $$\text{Protein Binding} \approx 2\% \implies S \approx f_u = 0.98 \implies \text{Drug Removed}_{\text{UF}} \approx 0.98 \times C_{\text{plasma}} \times V_{\text{UF}}$$
    - Because $98\%$ of plasma meropenem is unbound and hydrophilic, it undergoes **nearly $1:1$ convective clearance** during [[Zero-Balance Ultrafiltration|ZBUF]], [[Conventional Ultrafiltration|CUF]], [[Modified Ultrafiltration|MUF]], and CRRT. On [[VA-ECMO Management and Weaning|ECMO]], circuit tubing/oxygenator adsorption is low, but expanded $V_d$ + CRRT frequently cause subtherapeutic trough concentrations unless full loading doses and **3-h extended infusions** are used.
- **Sodium Load Calculation ($3.92\text{ mEq/g}$):**
  $$\text{High-Dose Regimen (6 g/day):} \quad 3.92\text{ mEq/g} \times 6\text{ g/day} = 23.5\text{ mEq Na}^+\text{/day} \approx 541\text{ mg Na}^+\text{/day}$$

## Pearls & Pitfalls
- **Virtually Unbound ($2\%$ PB) = Extreme Ultrafiltration Washout:** Among all $\beta$-lactams, [[Meropenem]] ($f_u \approx 0.98$) suffers the greatest fractional washout during high-volume [[Zero-Balance Ultrafiltration|ZBUF]] ($> 2\text{--}3\text{ L}$) on CPB and CRRT in the ICU. Re-dose intraoperatively after major ZBUF or $> 1{,}500\text{ mL}$ blood loss, and avoid conservative "renal-failure dosing" during active CRRT.
- ***Stenotrophomonas maltophilia* Blind Spot:** *S. maltophilia*—a hallmark opportunistic waterborne pathogen in [[Heater-Cooler Leak and Blood-to-Water Contamination]] and prolonged ECMO—is **intrinsically resistant to [[Meropenem]]** (L1 metallo-$\beta$-lactamase). If *S. maltophilia* is suspected or isolated, add [[Trimethoprim-Sulfamethoxazole]] (first-line) or [[Levofloxacin]].
- **Crashes Valproic Acid Levels:** Carbapenems irreversibly inhibit hepatic acylpeptide hydrolase, blocking hydrolysis of valproate-glucuronide back to active valproic acid and **dropping serum valproate concentrations by $60\text{--}90\%$ within $24\text{ h}$**, precipitating breakthrough seizures or status epilepticus. Avoid co-administration—switch either the antiepileptic (e.g., to levetiracetam) or the antibiotic.
- **Lower Seizure Risk Than Imipenem (Still Adjust in AKI):** Unlike imipenem-cilastatin, [[Meropenem]] has weak GABA-A receptor affinity and a **substantially lower seizure incidence** (safe for CNS/meningitis dosing at $2\text{ g}$ q8h), though unadjusted accumulation in severe [[Acute Kidney Injury on CPB|AKI]] can still trigger neurotoxicity.
- **Cross-Reactivity in Penicillin Anaphylaxis:** Modern data show **$< 1\%$ IgE cross-reactivity** between [[Meropenem]] and penicillins; however, for patients with severe delayed T-cell reactions (SJS/TEN/DRESS) or unresolved anaphylaxis concerns where an alternative is preferred, [[Aztreonam]] + [[Vancomycin]] avoids all bicyclic $\beta$-lactam rings.
