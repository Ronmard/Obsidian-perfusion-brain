---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - venous-return
  - venous-drainage
  - crisis-management
  - hemodynamics
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Guyton AC. Venous Return and Cardiac Output (Circ Res, 1955)"
---

# Inadequate Venous Return

## Overview
- **Inadequate Venous Return** is the inability of the venous drainage system to deliver sufficient blood volume back to the **[[Hard-Shell Venous Reservoir]]** (or **[[Soft-Shell Venous Reservoir]]**) to sustain target arterial pump flow (**[[Goal-Directed Perfusion|GDP]]** / **[[DO2i]]**), risking **reservoir depletion and [[Massive Air Embolism]]**, **systemic hypoperfusion**, **lactic acidosis**, and **cardiac/organ congestion**.
- **Physiological & Mechanical Differential Diagnosis (Four Core Categories):**
  1. **Mechanical / Circuit Obstruction (High CVP or Normal CVP if IVC-Only):**
     - **[[Malpositioned Venous Cannula]]** (wedged in SVC/innominate/hepatic vein, or cardiac retraction kinking the cavoatrial junction).
     - **[[Venous Line Obstruction or Chattering]]** (kinked tubing under drapes, partially closed venous clamp/occluder, undersized cannula, or thrombus).
     - **[[Venous Air Lock]]** breaking the gravity siphon column.
     - **Insufficient hydrostatic gradient:** OR table too low, dependent tubing loops, or **positive pressure inside a sealed [[Hard-Shell Venous Reservoir]]** (occluded vent port).
  2. **True Intravascular Volume Loss (Low CVP + Low Reservoir Level):**
     - **Occult surgical hemorrhage:** Blood pooling in the **pleural cavity** (left or right chest!), **retroperitoneum** (especially during **[[Peripheral Cannulation Vasculature|femoral cannulation]]**—iliac/femoral vessel injury!), pericardial well, or beneath surgical drapes.
     - **[[Aortic Dissection on CPB]]:** Arterial blood pumping into the aortic false lumen or periadventitial space (paired with high arterial line pressure and low patient MAP).
     - **Circuit blood loss:** Disconnected/leaking purge line, **[[Hemoconcentrator]]** excessive fluid removal, **[[Autotransfusion Cell Saver|cell saver]]** sequestration, or **[[Heater-Cooler Leak and Blood-to-Water Contamination]]**.
     - **Third-spacing / capillary leak:** Prolonged CPB, **[[Systemic Inflammatory Response Syndrome|SIRS]]**, or **[[Protamine Reaction Algorithm|anaphylaxis]]**.
  3. **Expanded Venous Capacitance / Vasodilation (Low CVP + Low MAP):**
     - Acute drop in **mean systemic filling pressure ($P_{\text{msf}}$)** shifting blood from the stressed to unstressed venous compartment: **[[Vasoplegic Syndrome]]**, deep anesthesia (**[[Isoflurane]]**, **[[Propofol]]**), vasodilators (**[[Nitroglycerin]]**, **[[Sodium Nitroprusside]]**), **[[Rewarming Protocol|rapid rewarming]]**, or anaphylaxis.
  4. **Anatomic / Intracardiac Shunting or Sequestration:**
     - **Unvented aortic regurgitation (AI)** or massive **bronchial/aortopulmonary collateral flow** (e.g., **[[Tetralogy of Fallot (TOF) & MAPCAs|MAPCAs]]**) filling the LV/pulmonary bed instead of returning to the venous cannula (presents with **LV distension** and rising **PA/LA pressure**!).
     - **[[Persistent Left Superior Vena Cava (PLSVC)|PLSVC]]** draining into the coronary sinus (bypasses snared right-sided SVC cannula).
- **Immediate Crisis Management Algorithm:**
  1. **Immediately Match Arterial Pump Flow to Venous Return:** Reduce arterial flow to stabilize the **[[Hard-Shell Venous Reservoir]]** level above the **[[Level Sensor]]** minimum—**NEVER pump the reservoir dry!**
  2. **Communicate Immediately:** Announce to surgeon and anesthesiologist (*"Inadequate venous return — dropping flow to $X\text{ L/min}$, reservoir level falling"*).
  3. **Rapidly Classify via CVP, MAP, and Line Pressure (10-Second Triage):**
     - **High CVP ($> 10\text{ mmHg}$) $\rightarrow$ Mechanical / Cannula / Air Lock:** Inspect venous line for kinks, clamps, **[[Venous Air Lock]]**, reservoir vent patency, and table height; ask surgeon to inspect/reposition **[[Venous Cannulae|venous cannula]]** (**[[Malpositioned Venous Cannula]]**) and release cardiac retraction.
     - **Low CVP ($0\text{--}2\text{ mmHg}$) + Low MAP $\rightarrow$ Hypovolemia / Hemorrhage / Vasodilation:**
       - Ask surgeon to check **both pleural spaces**, pericardium, and **retroperitoneum** (if femoral cannulation!) for occult blood loss; return field blood via cardiotomy suckers.
       - Check **arterial line pressure** (if suddenly high $\rightarrow$ rule out **[[Aortic Dissection on CPB]]** immediately!).
       - Check **[[Left Ventricular Vent|LV vent]]** / TEE for **LV distension** (unrecognized aortic insufficiency or large collaterals).
       - Administer **volume** (balanced crystalloid, albumin, or PRBCs based on Hct / **[[DO2i]]**) and/or **vasopressor** (**[[Phenylephrine]]**, **[[Norepinephrine]]**, **[[Vasopressin]]**) to restore $P_{\text{msf}}$ and recruit unstressed venous volume.
  4. **Optimize Venous Drainage Safely (If Mechanical Obstruction & Hypovolemia Excluded):**
     - Raise OR table to maximize gravity siphon ($\Delta h = 40\text{--}60\text{ cm}$).
     - Initiate or gently titrate **[[Vacuum-Assisted Venous Drainage|VAVD]]** ($-20\text{ to }-40\text{ mmHg}$; **never $< -60\text{ mmHg}$**) or **[[Kinetic-Assisted Venous Drainage|KAVD]]**—avoiding **[[Venous Line Obstruction or Chattering|venous chattering]]**.
     - Consider adding a **second venous cannula** (or upsizing cannula) if patient BSA / flow demand exceeds single-cannula capacity.
  5. **Protect End-Organ Perfusion While Troubleshooting:**
     - If reduced flow is prolonged, **cool the patient** (to lower **[[VO2i]]** via the **[[Q10 Temperature Coefficient]]**), increase $\text{FiO}_2$, and monitor **[[SvO2]]**, **[[Cerebral Oximetry|NIRS]]**, and **[[Lactate Metabolism|lactate]]**.

## Clinical Targets & Formulas
- **Guyton Venous Return Equation:**
  $$Q_{\text{VR}} = \frac{P_{\text{msf}} - P_{\text{RA}}}{R_{\text{VR}}}$$
  - On CPB, $P_{\text{RA}}$ is replaced by the **effective venous drainage pressure** ($P_{\text{drain}}$, governed by gravity siphon $\Delta h / 1.36$ plus VAVD/KAVD).
  - **Clinical implication:** Venous return fails when **$P_{\text{msf}}$ falls** (hypovolemia, hemorrhage, vasoplegia), **$R_{\text{VR}}$ rises** (kinked line, malpositioned/small cannula, caval compression), or **$P_{\text{drain}}$ rises** (low table, air lock, pressurized reservoir).
- **Gravity Siphon Driving Pressure:**
  $$\Delta P_{\text{siphon}}\ (\text{mmHg}) = \frac{\Delta h\ (\text{cm H}_2\text{O})}{1.36}$$
- **Minimum Safe Reservoir & Perfusion Thresholds:**
  - **[[Hard-Shell Venous Reservoir]] dynamic operating level:** Maintain **$\ge 300\text{--}500\text{ mL}$** above minimum operating volume (and well above the **[[Level Sensor]]** alarm/shutoff threshold).
  - **Target Venous Return / Flow:** Sustain **$\text{CI} \ge 2.2\text{--}2.4\text{ L/min/m}^2$** and **[[DO2i]] $> 270\text{--}280\text{ mL/min/m}^2$** with **[[SvO2]] $> 70\text{--}75\%$**.
  - **[[Vacuum-Assisted Venous Drainage|VAVD]] safe window:** **$-20\text{ to }-40\text{ mmHg}$** (hard ceiling **$-60\text{ mmHg}$**).

## Pearls & Pitfalls
- **Always Look in the Pleural Spaces & Retroperitoneum for "Mystery" Volume Loss:** When the reservoir keeps dropping despite repeated liters of crystalloid and normal arterial line pressure, the blood is going *somewhere*—frequently into an opened **pleural cavity** (from IMA harvesting), a **retroperitoneal hematoma** (from femoral cannulation), or **distending the left ventricle** (from occult aortic insufficiency).
- **Vasopressors Restore Venous Return in Vasoplegia:** Administering an $\alpha_1$-agonist (**[[Phenylephrine]]**, **[[Norepinephrine]]**) constricts splanchnic venous capacitance vessels, shifting unstressed volume into stressed volume, raising $P_{\text{msf}}$, and **immediately increasing reservoir level** without excessive hemodilution.
- **Avoid Reflexively Dumping Crystalloid:** Blindly adding liters of crystalloid to a falling reservoir without diagnosing the cause leads to severe **hemodilution** (crashing **[[DO2i]]** and precipitating **[[Acute Kidney Injury on CPB|AKI]]**) if the actual problem is a **[[Malpositioned Venous Cannula]]**, **[[Vasoplegic Syndrome]]**, or **occult hemorrhage**.
- **Watch for Retroperitoneal Hemorrhage in Femoral Cannulation:** During **[[Minimally Invasive and Robotic CPB]]** or redo sternotomy with femoral cannulation, sudden unexplained loss of reservoir volume + falling hematocrit may be the *only* early sign of iliac/IVC perforation—inspect the abdomen/flank and check TEE immediately.
- **Keep the Reservoir Vent Open on Gravity Drainage:** A forgotten clamp or cap on the **[[Hard-Shell Venous Reservoir]]** vent port traps air, pressurizes the reservoir as blood enters, and progressively halts venous return—always check the vent port during any unexplained drainage drop.
