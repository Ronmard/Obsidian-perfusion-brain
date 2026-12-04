---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - hyperkalemia
  - electrolytes
  - zbuf
  - crisis-management
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "AHA Guidelines for Cardiopulmonary Resuscitation and Emergency Cardiovascular Care — Electrolyte Abnormalities"
  - "AmSECT Standards and Guidelines for Perfusion Practice"
---

# Severe Hyperkalemia on CPB

## Overview
- **Severe Hyperkalemia on CPB** ($\text{K}^+ > 6.0\text{--}6.5\text{ mEq/L}$, or any acute rise with ECG toxicity) is a high-risk electrolyte emergency that depolarizes the resting myocardial membrane potential, impairing conduction and causing **failure to establish sinus rhythm**, ventricular fibrillation, or asystole upon aortic cross-clamp removal and **[[Weaning and Separation from CPB]]**.
- **Common CPB-Specific Etiologies:**
  - **Cardioplegia Overload:** Repeated high-potassium **[[Buckberg Cardioplegia]]** or **[[Microplegia]]** doses draining into the **[[Hard-Shell Venous Reservoir|venous reservoir]]**, or inadvertent **[[Potassium Chloride]]** syringe-pump runaway.
  - **Impaired Excretion:** Pre-existing chronic kidney disease / ESRD or intraoperative oliguria / **[[Acute Kidney Injury on CPB|AKI]]**.
  - **Transfusion of Aged or Irradiated pRBCs:** Supernatant $\text{K}^+$ can reach $40\text{--}70\text{ mEq/L}$ (especially hazardous in **[[Pediatric and Neonatal CPB]]**).
  - **Transcellular Shift & Cellular Lysis:** Severe metabolic/respiratory acidosis, massive **[[Hemolysis on CPB]]**, **[[Transfusion Reaction on CPB|acute hemolytic transfusion reaction]]**, visceral/limb ischemia-reperfusion, or **[[Malignant Hyperthermia on CPB]]**.
- **Stepwise Crisis Management Algorithm:**
  1. **Verify & Eliminate Potassium Sources Immediately:**
     - Confirm on a fresh, non-hemolyzed arterial blood gas and inspect the ECG for hyperkalemic conduction changes.
     - **STOP all $\text{K}^+$-containing IV/pump fluids**, inspect the cardioplegia delivery system for leaks, and divert coronary sinus cardioplegia effluent to **wall suction** or **[[Autotransfusion Cell Saver|cell saver]]** (when bicaval cannulation allows).
  2. **Stabilize the Myocardial Membrane (Immediate — When Heart Is Beating/Reperfused):**
     - Administer **[[Calcium Homeostasis|Calcium Chloride ($\text{CaCl}_2$)]]** ($1\text{ g}$ IV/pump; or Calcium Gluconate $3\text{ g}$) — raises the action potential threshold ($E_{\text{th}}$) within $1\text{--}3\text{ min}$ (duration $30\text{--}60\text{ min}$) without lowering serum $\text{K}^+$.
     - *Timing Caution:* Avoid bolusing calcium immediately prior to or during early aortic cross-clamp release (exacerbates myocardial reperfusion calcium overload).
  3. **Redistribute Potassium Intracellularly (Rapid Bridge — 15–30 min Onset):**
     - **[[Insulin]] + Dextrose:** Regular insulin ($10\text{ units}$ IV/pump) + $\text{D}_{50}\text{W}$ ($25\text{ g}$ if glucose $< 200\text{--}250\text{ mg/dL}$) activates $\text{Na}^+/\text{K}^+$-ATPase (drops $\text{K}^+$ by $0.5\text{--}1.2\text{ mEq/L}$); monitor blood glucose q15–30 min.
     - **[[Sodium Bicarbonate]]:** $50\text{--}100\text{ mEq}$ IV/pump (most effective when concurrent metabolic acidosis is present).
     - **Sweep-Gas Hyperventilation:** Increase **[[Hollow-Fiber Membrane Oxygenator|oxygenator]]** sweep gas to induce mild respiratory alkalosis ($\text{PaCO}_2 \approx 30\text{--}35\text{ mmHg}$).
     - **$\beta_2$-Adrenergic Agonism:** Nebulized albuterol (if ventilated) or low-dose **[[Epinephrine]]** (if post-cross-clamp inotropy is needed).
  4. **Physically Clear Potassium from the Circuit (Definitive on CPB):**
     - **[[Zero-Balance Ultrafiltration|ZBUF]] via [[Hemoconcentrator]] (Gold Standard on CPB):** Infuse **$\text{K}^+$-free replacement fluid** ($0.9\%\text{ NaCl}$ buffered with **[[Sodium Bicarbonate]]**) while removing equal ultrafiltrate volume across the **[[Hemoconcentrator]]** ($\text{K}^+$ sieving coefficient $\approx 1.0$).
     - **Loop Diuretic:** **[[Furosemide]]** $20\text{--}40\text{ mg}$ IV (if residual renal function exists).
     - **Cell Washing:** Wash aged pRBCs or high-$\text{K}^+$ shed blood in the **[[Autotransfusion Cell Saver|cell saver]]** prior to reinfusion.

## Clinical Targets & Formulas
- **Nernst Equation for Potassium Equilibrium Potential (see [[Potassium Homeostasis]]):**
  $$E_{\text{K}} = -61.5 \log_{10}\left(\frac{[\text{K}^+]_i}{[\text{K}^+]_o}\right) \approx -90\text{ mV} \quad (\text{at } 37^\circ\text{C})$$
  - Increasing extracellular $[\text{K}^+]_o$ makes $E_m$ less negative (depolarizes toward $-65\text{ mV}$), inactivating fast voltage-gated $\text{Na}^+$ channels $\rightarrow$ slowed depolarization, widened QRS, and depolarized arrest.
- **ZBUF Potassium Clearance Estimate:**
  $$\Delta \text{K}^+_{\text{removed}} \approx V_{\text{UF}} \times [\text{K}^+]_{\text{plasma}} \times S_{\text{K}} \quad (S_{\text{K}} \approx 1.0)$$
  - Because intracellular $\text{K}^+$ continuously equilibrates back into plasma, **$2\text{--}4\text{ L}$ of [[Zero-Balance Ultrafiltration|ZBUF]]** is typically required to reduce serum $\text{K}^+$ by $1.0\text{--}1.5\text{ mEq/L}$.
- **ECG Toxicity Progression:**
  - **$5.5\text{--}6.5\text{ mEq/L}$:** Peaked, narrow-based T waves.
  - **$6.5\text{--}7.5\text{ mEq/L}$:** Prolonged PR interval, flattened/absent P waves.
  - **$7.5\text{--}8.5\text{ mEq/L}$:** Widened QRS complex, intraventricular block.
  - **$> 8.5\text{--}9.0\text{ mEq/L}$:** Sine-wave pattern $\rightarrow$ VF / asystole.
- **Target Pre-Weaning Potassium:** **$4.0\text{--}5.0\text{ mEq/L}$** (strictly **$< 5.5\text{ mEq/L}$** prior to **[[Weaning and Separation from CPB]]**).

## Pearls & Pitfalls
- **Buffer ZBUF Replacement Fluid to Avoid Hyperchloremic Acidosis & Hypocalcemia:** Performing high-volume **[[Zero-Balance Ultrafiltration|ZBUF]]** with unbuffered $0.9\%\text{ NaCl}$ lowers the **[[Strong Ion Difference|SID]]** (worsening acidosis and driving $\text{K}^+$ back out of cells!) and strips ionized $\text{Ca}^{2+}$ and $\text{Mg}^{2+}$ — add **[[Sodium Bicarbonate]]** ($25\text{--}50\text{ mEq/L}$ or titrate to base excess) and recheck ionized $\text{Ca}^{2+}$ / $\text{Mg}^{2+}$.
- **Redistribution Without Clearance Risks Rebound Hyperkalemia:** **[[Insulin]]** and **[[Sodium Bicarbonate]]** only shift $\text{K}^+$ temporarily; always pair them with **[[Zero-Balance Ultrafiltration|ZBUF]]** or diuresis on CPB (or arrange postoperative CRRT/hemodialysis in ESRD) to prevent lethal ICU rebound.
- **Pre-Wash Aged or Irradiated pRBCs for Neonates and ESRD Patients:** Irradiated or $> 14$-day-old pRBC units can exceed $50\text{ mEq/L}$ $\text{K}^+$; washing via **[[Autotransfusion Cell Saver|cell saver]]** or pre-bypass prime ultrafiltration prevents immediate hyperkalemic arrest on **[[Initiation of Cardiopulmonary Bypass]]**.
- **Unrelenting Hyperkalemia Despite ZBUF = Look for Catastrophic Causes:** If $\text{K}^+$ continues climbing despite stopping cardioplegia and running ZBUF, immediately screen for **[[Malignant Hyperthermia on CPB]]**, **[[Transfusion Reaction on CPB|AHTR]]**, or mesenteric/limb ischemia from **[[Aortic Dissection on CPB|malperfusion]]**.
- **Do Not Delay Weaning for Mildly Elevated $\text{K}^+$ Without ECG Changes, But Never Wean into a Widened QRS:** If $\text{K}^+ \ge 6.0\text{ mEq/L}$ with widened QRS or refractory VF, remain on full CPB support while aggressively running **[[Zero-Balance Ultrafiltration|ZBUF]]** until $\text{K}^+ < 5.5\text{ mEq/L}$ and electrical stability returns.
