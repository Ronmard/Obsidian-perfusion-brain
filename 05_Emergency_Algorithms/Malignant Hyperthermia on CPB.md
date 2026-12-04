---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - malignant-hyperthermia
  - dantrolene
  - hypermetabolism
  - crisis-management
status: verified
sources:
  - "MHAUS (Malignant Hyperthermia Association of the United States) — Acute MH Crisis Management Protocol"
  - "Metterlein T et al. Malignant Hyperthermia During Cardiopulmonary Bypass (J Cardiothorac Vasc Anesth, 2011)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Malignant Hyperthermia on CPB

## Overview
- **Malignant Hyperthermia (MH)** is a rare, life-threatening autosomal-dominant pharmacogenetic hypermetabolic crisis of skeletal muscle (mutations in the **ryanodine receptor `RYR1`** or **dihydropyridine receptor `CACNA1S`**) causing uncontrolled sarcoplasmic reticulum $\text{Ca}^{2+}$ release, sustained muscle contraction, massive ATP depletion, rhabdomyolysis, and severe acidosis.
- **Triggering vs. Safe Agents:**
  - *Triggers:* All **volatile halogenated anesthetics** (**[[Isoflurane]]**, **[[Sevoflurane]]**, desflurane, halothane — including delivery via the **[[Gas Blender and Vaporizer|CPB vaporizer]]**) and **succinylcholine**.
  - *Safe (Non-Triggering):* **[[Propofol]]**, opioids, benzodiazepines, dexmedetomidine, ketamine, etomidate, nitrous oxide, non-depolarizing NMBAs, and local anesthetics.
- **Why MH on CPB Is Uniquely Deceptive:**
  - Active cooling by the **[[Heater-Cooler Unit]]** masks hyperthermia until **[[Rewarming Protocol|rewarming]]**, and capnography ($\text{EtCO}_2$) is absent while the lungs are unventilated.
  - **Earliest CPB Warning Signs:** Unexplained, rapidly escalating **$\text{PaCO}_2$ / [[VCO2i]]** (oxygenator exhaust $\text{CO}_2$ surges despite high sweep gas), precipitous drop in **[[SvO2]]** (surging **[[VO2i]]** despite adequate flow/Hgb), severe mixed respiratory + **[[Lactate Metabolism|lactic acidosis]]**, rapidly rising **[[Severe Hyperkalemia on CPB|$\text{K}^+$]]**, cola-colored urine (**myoglobinuria**), and core temperature rising faster than the heater-cooler set point.
- **Immediate Crisis Management Algorithm (MHAUS / CPB-Adapted):**
  1. **STOP All Triggering Agents & Call for Help / MH Cart:**
     - Turn **OFF** and **physically disconnect** the **[[Gas Blender and Vaporizer|CPB vaporizer]]** (and anesthesia vaporizer); replace the gas delivery line to the **[[Hollow-Fiber Membrane Oxygenator|oxygenator]]** (place activated charcoal filters on the anesthesia machine if ventilating).
     - Transition immediately to **Total Intravenous Anesthesia (TIVA)** (**[[Propofol]]**, opioids, midazolam).
     - Call the **MHAUS Hotline ($1\text{-}800\text{-}644\text{-}9737$)** and dedicate personnel to reconstitute **Dantrolene**.
  2. **Maximize Oxygen Delivery & $\text{CO}_2$ Clearance:**
     - Set **$\text{FiO}_2 = 1.0$** and increase **sweep gas flow** ($\ge 10\text{ L/min}$ on the oxygenator; hyperventilate $\ge 10\text{ L/min}$ on the ventilator if off-CPB).
     - Increase **CPB arterial pump flow** to meet extreme **[[VO2i]]** demand and restore **[[SvO2]]** $\ge 65\text{--}70\%$.
  3. **Administer Dantrolene Sodium Immediately (Definitive Antidote):**
     - *Mechanism:* Directly inhibits **RYR1** $\text{Ca}^{2+}$-release channels in skeletal muscle sarcoplasmic reticulum.
     - *Loading:* **$2.5\text{ mg/kg}$ IV/pump rapid bolus**; repeat $2.5\text{ mg/kg}$ every $5\text{--}10\text{ min}$ until hypercarbia, acidosis, rigidity, and hyperthermia resolve (typically up to $10\text{ mg/kg}$, or higher if symptoms persist).
     - *Maintenance:* **$1\text{ mg/kg}$ IV q4–6h** (or $0.25\text{ mg/kg/hr}$ infusion) for at least **$24\text{--}48\text{ hours}$** to prevent recrudescence ($20\text{--}25\%$ risk).
  4. **Active Cooling via [[Heater-Cooler Unit]]:**
     - Leverage the CPB **[[Heater-Cooler Unit]]** for rapid core cooling (plus cold IV saline and surface cooling if off-CPB).
     - **Halt active cooling at $38.0^\circ\text{C}$** core temperature to avoid overshoot hypothermia.
  5. **Treat Hyperkalemia, Acidosis, Rhabdomyolysis & Arrhythmias:**
     - **[[Severe Hyperkalemia on CPB]]:** **[[Insulin]] + dextrose**, **[[Sodium Bicarbonate]]**, and **[[Zero-Balance Ultrafiltration|ZBUF]]** via the **[[Hemoconcentrator]]**; use **[[Calcium Homeostasis|$\text{CaCl}_2$]]** only for life-threatening hyperkalemic arrhythmia.
     - **Myoglobinuria / [[Acute Kidney Injury on CPB|AKI]] Prevention:** Forced alkaline diuresis (crystalloids + **[[Furosemide]]** / **[[Mannitol]]** + **[[Sodium Bicarbonate]]**).
     - **Arrhythmias:** Correct acidosis/$\text{K}^+$ first; use **amiodarone** or **[[Lidocaine]]**. **NEVER administer calcium channel blockers** with dantrolene!

## Clinical Targets & Formulas
- **Dantrolene Dosing & Reconstitution:**
  $$\text{Initial Bolus} = 2.5\text{ mg/kg IV/pump} \quad (\text{repeat q}5\text{--}10\text{ min up to } 10\text{ mg/kg+ until controlled})$$
  - **Ryanodex** ($250\text{ mg}$ vial + $5\text{ mL}$ sterile water $\rightarrow$ $50\text{ mg/mL}$; $1\text{ vial}$ covers a $70\text{--}100\text{ kg}$ adult; contains only $125\text{ mg}$ mannitol/vial).
  - **Dantrium / Revonto** ($20\text{ mg}$ vial + $60\text{ mL}$ sterile water $\rightarrow$ $0.33\text{ mg/mL}$; a $70\text{ kg}$ adult needs **9 vials** = $540\text{ mL}$ + $27\text{ g}$ mannitol).
  - **Maintenance:** $1\text{ mg/kg}$ IV q4–6h for $\ge 24\text{--}48\text{ h}$.
- **Thermal & Metabolic Targets:**
  - **Cooling Stop Point:** Core temperature **$38.0^\circ\text{C}$**.
  - **Perfusion / Gas Exchange:** $\text{FiO}_2 = 1.0$, sweep gas $\ge 10\text{ L/min}$ (titrate to $\text{PaCO}_2\text{ }35\text{--}40\text{ mmHg}$), **[[SvO2]]** $\ge 65\text{--}70\%$, **[[DO2i]]** maximized.
  - **Renal Protection (Rhabdomyolysis):** Urine output **$\ge 1.0\text{--}2.0\text{ mL/kg/hr}$**; urine $\text{pH} > 6.5$.
- **Diagnostic & Monitoring Labs:** Serial ABGs, **[[Lactate Metabolism|lactate]]**, $\text{K}^+$, **creatine kinase (CK)** (peaks at $12\text{--}24\text{ h}$), urine myoglobin, and DIC panel (**[[Thromboelastography|TEG]]**/**[[Rotational Thromboelastometry|ROTEM]]**, fibrinogen, platelets, D-dimer).

## Pearls & Pitfalls
- **NEVER Give Calcium Channel Blockers with Dantrolene (Classic Board Trap):** Co-administration of dantrolene with verapamil, diltiazem, **[[Nicardipine]]**, or **[[Clevidipine]]** can trigger **severe hyperkalemia and fatal myocardial collapse**.
- **Pre-Bypass Preparation for Known MH-Susceptible Patients:** **Physically remove** all volatile vaporizers from the **[[Gas Blender and Vaporizer|CPB gas line]]**, use a brand-new oxygenator and gas tubing, flush the anesthesia machine per manufacturer/MHAUS guidelines with activated charcoal filters, and run strict TIVA (**[[Propofol]]** + opioids).
- **Rewarming Often Unmasks MH on CPB:** Moderate hypothermia suppresses skeletal muscle metabolism; sudden unexplained spikes in **[[VCO2i]]**, **[[Lactate Metabolism|lactate]]**, and **[[Potassium Homeostasis|$\text{K}^+$]]** with plunging **[[SvO2]]** during **[[Rewarming Protocol|rewarming]]** should immediately raise suspicion for MH.
- **Avoid Extra Mannitol If Using Dantrium/Revonto:** Each $20\text{ mg}$ vial of Dantrium/Revonto contains **$3\text{ g}$ of [[Mannitol]]** (9 vials = $27\text{ g}$); track cumulative osmolarity and avoid redundant mannitol boluses, whereas **Ryanodex** contains minimal mannitol ($125\text{ mg}$/vial) so supplemental diuretics may be needed for myoglobinuria.
- **Do Not Wean from CPB Until Hypermetabolism Is Controlled:** Stay on CPB while loading dantrolene, cooling via the **[[Heater-Cooler Unit]]**, and clearing potassium/acidosis with **[[Zero-Balance Ultrafiltration|ZBUF]]** — attempting to wean into active hyperkalemic acidosis and extreme **[[VO2i]]** leads to refractory arrest.
