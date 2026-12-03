---
domain: pharmacology
tags:
  - perfusion
  - abcp
  - volatile-anesthetic
  - anesthesia
  - vasodilator
  - myocardial-protection
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Miller's Anesthesia, 9th Ed."
---

# Isoflurane

## Overview
- Halogenated ether volatile anesthetic belonging to [[Volatile Anesthetics (Cardioprotection and CPB Delivery)]] ($\text{CHF}_2\text{--O--CHCl--CF}_3$) routinely administered on cardiopulmonary bypass via a calibrated vaporizer mounted inline with the [[Gas Blender and Vaporizer]] into a microporous polypropylene [[Hollow-Fiber Membrane Oxygenator]] to maintain general anesthesia, control [[Mean Arterial Pressure]] via vasodilation, and provide anesthetic-induced myocardial preconditioning.
- **Mechanism of Action:**
  - **Central Nervous System:** Enhances inhibitory $\text{GABA}_\text{A}$ and glycine receptor currents while inhibiting excitatory NMDA and nicotinic acetylcholine receptors, producing dose-dependent hypnosis, amnesia, and immobility.
  - **Cardiovascular System:** Causes potent, dose-dependent **systemic arteriolar vasodilation** (reducing [[Systemic Vascular Resistance]] and [[Mean Arterial Pressure]]) with minimal direct myocardial depression at clinical concentrations ($< 1.5\text{ MAC}$); mildly blunts baroreceptor reflexes and may cause modest reflex tachycardia off bypass.
  - **Anesthetic Preconditioning (APC):** Opens sarcolemmal and mitochondrial $\text{K}_{\text{ATP}}$ channels, triggers protein kinase C and reactive oxygen species signaling, and inhibits mitochondrial permeability transition pore (mPTP) opening — conferring myocardial protection against ischemia-reperfusion injury.
- **Oxygenator Transfer & Compatibility:** Diffuses rapidly across microporous **polypropylene** hollow fibers, whereas true diffusion-membrane **[[Polymethylpentene Oxygenator]] (PMP)** membranes have **very poor** volatile anesthetic permeability and generally require IV anesthesia (e.g., [[Propofol]]) instead.
- **Contraindications & Cautions:** Contraindicated in known or suspected [[Malignant Hyperthermia on CPB]] susceptibility; avoid relying on volatile delivery across a [[Polymethylpentene Oxygenator]] (poor permeability risks awareness), prevent liquid contact with polycarbonate circuit components (solvent cracking), and use caution in severe hypovolemia or high-dose ($> 1.5\text{ MAC}$) steal-prone coronary anatomy.

## Clinical Targets & Formulas
- **Physical & Pharmacokinetic Properties:**
  - **Minimum Alveolar Concentration (MAC, normothermic adult):** $1.15\%\text{--}1.2\%$ (decreases by approximately **$5\%\text{--}7\%$ per $^\circ\text{C}$** drop in core temperature during [[Hypothermia Physiology]]).
  - **Temperature-Adjusted MAC Approximation:**
    $$\text{MAC}_T \approx \text{MAC}_{37^\circ\text{C}} \times \left[1 - 0.05 \times (37 - T)\right]$$
  - **Blood:Gas Partition Coefficient ($\lambda_{b/g}$ at $37^\circ\text{C}$):** $1.4$ (slower wash-in and wash-out than [[Sevoflurane]] at $0.65$; increases with hypothermia and decreases with hemodilution).
  - **Vapor Pressure ($20^\circ\text{C}$):** $238\text{ mmHg}$; **Metabolism:** $< 0.2\%$ hepatic (CYP2E1), $> 99\%$ eliminated unchanged via lungs or oxygenator exhaust.
- **On-CPB Dosing & Delivery Targets:**
  - **Maintenance Vaporizer Setting:** Typically **$0.5\%\text{--}1.5\%$** dial concentration (adjusted for core temperature, sweep gas flow, and depth of anesthesia monitoring such as BIS $40\text{--}60$).
  - **Hypertension Management on CPB:** Titrate up to **$1.5\%\text{--}2.5\%$** (with adequate sweep gas flow) to lower [[Mean Arterial Pressure]] into the target range ($50\text{--}70\text{ mmHg}$) before escalating to IV vasodilators ([[Nitroglycerin]], [[Nicardipine]], [[Clevidipine]]).
  - **Scavenging:** Active waste anesthetic gas scavenging **must** be connected to the oxygenator exhaust port **without** occluding the exhaust (to prevent over-pressurization and [[Massive Air Embolism]] across the membrane).

## Pearls & Pitfalls
- **[[Malignant Hyperthermia on CPB]] Trigger:** Isoflurane is a **potent trigger** for malignant hyperthermia in susceptible patients (RYR1/CACNA1S mutations); if suspected or known, remove the vaporizer from the [[Gas Blender and Vaporizer]], flush the circuit with $100\%\text{ O}_2$ at high sweep flow, use TIVA ([[Propofol]]), and prepare dantrolene.
- **PMP Oxygenator Incompatibility (ECMO / Long-Term Circuits):** [[Polymethylpentene Oxygenator]] membranes (solid diffusion membrane) block volatile anesthetic transfer; attempting to deliver isoflurane through a PMP oxygenator risks **intraoperative awareness** — switch to IV anesthesia ([[Propofol]]).
- **Polycarbonate Cracking (Liquid Spill Hazard):** Liquid isoflurane is a strong solvent that **crazes and cracks polycarbonate** components ([[Hard-Shell Venous Reservoir]], oxygenator housings, arterial line filters, stopcocks). Never overfill the vaporizer, never tilt it, and always mount it downstream of the blender where liquid cannot drip onto plastic housings.
- **Hypothermia Increases Solubility & Lowers MAC:** Cooling increases blood:gas solubility (requiring more total mass uptake to reach a given partial pressure) while simultaneously reducing MAC; conversely, during [[Rewarming Protocol]], solubility drops and gas is rapidly released from blood, yet MAC rises — monitor BIS/exhaust concentration closely to prevent awareness during rewarming.
- **Coronary Steal (Historical / High-Dose Caution):** In patients with steal-prone collateral-dependent coronary anatomy (occluded vessel fed by collaterals from a stenotic donor artery), high concentrations ($> 1.5\text{ MAC}$) combined with hypotension and tachycardia can theoretically induce coronary steal; maintaining adequate [[Coronary Perfusion Pressure]] and avoiding tachycardia mitigates this risk.
