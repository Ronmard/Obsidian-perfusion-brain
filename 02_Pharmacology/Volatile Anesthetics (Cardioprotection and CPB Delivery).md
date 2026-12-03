---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - cardiac-anesthesia
  - volatile-anesthetics
  - myocardial-protection
  - ischemic-preconditioning
  - cpb-kinetics
status: verified
sources:
  - "Cardiac Anesthesia Pharmacology Compendium: Induction, Volatile Cardioprotection, Opioids, NMBAs, CPB Kinetics & ERAS Cardiac"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Volatile Anesthetics (Cardioprotection and CPB Delivery)

## Overview
- **Perioperative Cardiac Anesthesia Role:** Halogenated ethers remain the mainstay of maintenance anesthesia before, during (via an inline CPB oxygenator [[Gas Blender and Vaporizer]]), and after cardiopulmonary bypass, offering rapidly titratable anesthetic depth, systemic afterload control during aortic cannulation/cross-clamping, and **pharmacologic anesthetic ischemic preconditioning (APC)**.
- **Cardioprotective Mechanism:** Volatile anesthetics potentiate inhibitory $\text{GABA}_\text{A}$ and glycine receptors for hypnosis/amnesia while activating **mitochondrial $\text{K}_{\text{ATP}}$ ($\text{mitoK}_{\text{ATP}}$) channels**, protein kinase C (PKC), and pro-survival signaling pathways that attenuate myocardial ischemia-reperfusion injury.
- **CPB Oxygenator Delivery Caveat:** Volatile anesthetics diffuse readily across microporous polypropylene [[Hollow-Fiber Membrane Oxygenator]] membranes, whereas solid diffusion **[[Polymethylpentene Oxygenator]] (PMP)** membranes (commonly used in [[Veno-Arterial ECMO Circuit]], [[Veno-Venous ECMO Circuit]], and some long-run CPB circuits) severely restrict volatile transfer—requiring intravenous TIVA ([[Propofol]]/opioid) to guarantee amnesia.
- **Included Agents:**
  - **[[Sevoflurane]]** (Halogenated ether, inhaled): Most widely used cardioprotective volatile in cardiac surgery; low blood:gas solubility, non-pungent, and preserves heart rate stability.
  - **[[Isoflurane]]** (Halogenated ether, inhaled): Cost-effective workhorse for on-pump maintenance and afterload reduction; potent arteriolar dilator.
  - **[[Desflurane]]** (Halogenated ether, inhaled): Ultra-rapid emergence but generally avoided in severe CAD/AS due to sympathetic tachycardia/hypertension on rapid titration and need for a specialized heated vaporizer.

| Drug / Agent | Mechanism of Action (MOA) | Hemodynamic Profile | MAC & Kinetics | Adverse Effects & Risks | Cardiac Anesthesia & CPB Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[[Sevoflurane]]** *(Halogenated ether)* | Enhances $\text{GABA}_\text{A}$/glycine inhibition; activates $\text{mitoK}_{\text{ATP}}$ channels & PKC pathways (ischemic preconditioning) | $\text{SVR} \downarrow\downarrow$, $\text{Inotropy} \downarrow$, $\text{HR} \leftrightarrow$ (no tachycardia); mild QTc prolongation | $\text{MAC} \approx 2.0\%$ ($0.7\text{--}1.0\text{ MAC}$ typical); blood:gas $\lambda_{b/g} = 0.65$ (rapid titration/offset) | Dose-dependent hypotension, [[Malignant Hyperthermia on CPB]] trigger, theoretical Compound A (minimal relevance at modern flows) | Most widely used cardiac volatile; seamless CPB sweep-gas delivery (verify polypropylene vs PMP); preserves HR stability in CAD & AS |
| **[[Isoflurane]]** *(Halogenated ether)* | $\text{GABA}_\text{A}$ potentiation, tandem-pore $\text{K}^+$ channel activation, $\text{mitoK}_{\text{ATP}}$-mediated preconditioning; potent arteriolar dilator | $\text{SVR} \downarrow\downarrow\downarrow$, $\text{HR} \uparrow$ (mild reflex), $\text{Inotropy} \downarrow$; maintains CO better than high-dose [[Propofol]] | $\text{MAC} \approx 1.15\%$; blood:gas $\lambda_{b/g} = 1.4$ (slower emergence than sevoflurane) | Mild tachycardia at $> 1\text{ MAC}$, airway pungency, MH trigger, theoretical coronary steal (negligible if MAP/HR controlled) | Cost-effective CPB workhorse; lowers afterload during aortic cannulation/cross-clamping; switch to [[Propofol]]/[[Dexmedetomidine]] before chest closure |
| **[[Desflurane]]** *(Halogenated ether)* | $\text{GABA}_\text{A}$/glycine modulation with extremely low blood solubility for ultra-rapid wash-in/wash-out | $\text{SVR} \downarrow\downarrow$, $\text{HR} \uparrow\uparrow$ (sympathetic surge on rapid concentration $\uparrow$) | $\text{MAC} \approx 6.0\%$; blood:gas $\lambda_{b/g} = 0.42$ (fastest offset) | Airway irritation/bronchospasm, abrupt sympathetic tachycardia/HTN on rapid titration, high greenhouse gas footprint, MH trigger | Avoid or use cautiously in severe CAD and AS; requires specialized heated vaporizer (rarely mounted on CPB circuits) |

- **Contraindications & Cautions:** Strictly contraindicated in known or suspected **[[Malignant Hyperthermia on CPB|malignant hyperthermia]]** susceptibility; avoid [[Desflurane]] in severe CAD/AS or airway hyperreactivity, avoid relying on volatile delivery across **[[Polymethylpentene Oxygenator]] (PMP)** membranes (poor diffusion—use TIVA), and ensure unobstructed waste-gas scavenging to prevent oxygenator over-pressurization.

## Clinical Targets & Formulas
- **Temperature-Adjusted MAC on CPB ([[Hypothermia Physiology]]):**
  $$\text{MAC}_T \approx \text{MAC}_{37^\circ\text{C}} \times \left[1 - 0.05 \times (37 - T)\right]$$
  Normothermic MAC drops by approximately $5\%\text{--}7\%$ per $^\circ\text{C}$ of cooling, while blood:gas solubility increases during cooling and falls rapidly during [[Rewarming Protocol]].
- **Normothermic MAC & Solubility Reference:**
  - **[[Sevoflurane]]:** $\text{MAC} \approx 2.0\%$ (typical target $0.7\text{--}1.0\text{ MAC}$); $\lambda_{b/g} = 0.65$.
  - **[[Isoflurane]]:** $\text{MAC} \approx 1.15\%$; $\lambda_{b/g} = 1.4$.
  - **[[Desflurane]]:** $\text{MAC} \approx 6.0\%$; $\lambda_{b/g} = 0.42$.
- **CPB Delivery & Monitoring:**
  - Deliver via calibrated vaporizer inline with the [[Gas Blender and Vaporizer]] into a compatible microporous polypropylene oxygenator.
  - Monitor oxygenator exhaust anesthetic gas concentration and processed EEG (BIS $40\text{--}60$), and maintain unobstructed active waste-gas scavenging to prevent membrane over-pressurization and [[Massive Air Embolism]].

## Pearls & Pitfalls
- **PMP Oxygenator Incompatibility (Critical Awareness Trap):** Solid diffusion **[[Polymethylpentene Oxygenator]] (PMP)** membranes block volatile anesthetic transfer—never rely on [[Sevoflurane]] or [[Isoflurane]] through a PMP oxygenator; switch to IV TIVA ([[Propofol]] + opioid) to guarantee amnesia.
- **[[Malignant Hyperthermia on CPB]] Trigger:** All halogenated ethers ([[Sevoflurane]], [[Isoflurane]], [[Desflurane]]) are potent MH triggers. In MH-susceptible patients, remove/bypass the vaporizer, flush the circuit, and use non-triggering TIVA ([[Propofol]]).
- **[[Desflurane]] Sympathetic Surge & CPB Hardware Limits:** Rapidly increasing [[Desflurane]] concentration provokes abrupt sympathetic tachycardia and hypertension (dangerous in severe CAD or aortic stenosis), and its specialized heated vaporizer is rarely mounted on CPB consoles.
- **Transition for Fast-Track Awakening:** Because [[Isoflurane]] has a higher blood:gas solubility ($\lambda_{b/g} = 1.4$) and slower wash-out than [[Sevoflurane]], transition to [[Propofol]] or [[Dexmedetomidine]] before chest closure to expedite ICU awakening and extubation.
- **Coronary Steal & Compound A Context:** Theoretical coronary steal with [[Isoflurane]] is clinically negligible when [[Mean Arterial Pressure]] and heart rate are controlled; theoretical Compound A from [[Sevoflurane]] has minimal clinical relevance at modern fresh-gas flows and does not form on CPB open-circuit sweep gas (no $\text{CO}_2$ absorbent).
