---
domain: technique
tags:
  - perfusion
  - abcp
  - vv-ecmo
  - ecmo
  - recirculation
  - ards
  - weaning
  - technique
status: verified
sources:
  - "ELSO Guidelines for Adult Respiratory Failure (Extracorporeal Life Support Organization, 2021)"
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
  - "Combes A, Hajage D, Capellier G, et al. Extracorporeal Membrane Oxygenation for Severe Acute Respiratory Distress Syndrome (EOLIA Trial, NEJM, 2018)"
  - "Abrams D, Bacchetta M, Brodie D. Recirculation in Venovenous Extracorporeal Membrane Oxygenation (ASAIO J, 2015)"
---

# VV-ECMO Management and Recirculation

## Overview
- **Veno-Venous Extracorporeal Membrane Oxygenation (VV-ECMO)** provides **isolated respiratory support** (oxygenation and $\text{CO}_2$ clearance) by draining deoxygenated venous blood, pumping it through a **[[Polymethylpentene Oxygenator|PMP membrane oxygenator]]**, and returning oxygenated blood into the **right atrium / venous circulation** in **series** with the native heart and lungs.
- **Hemodynamic Role:** Provides **no direct systemic circulatory support**—systemic perfusion depends entirely on **native [[Cardiac Output and Cardiac Index|cardiac output]]** (though reversing hypoxemia, hypercapnia, and high ventilator pressures indirectly lowers **[[Pulmonary Vascular Resistance|PVR]]** and unloads the right ventricle).
- **Primary Clinical Indications (EOLIA Criteria):**
  - Severe refractory ARDS: $\text{PaO}_2/\text{FiO}_2 < 50\text{ mmHg}$ for $> 3\text{ hours}$, or $\text{PaO}_2/\text{FiO}_2 < 80\text{ mmHg}$ for $> 6\text{ hours}$ despite lung-protective ventilation, high PEEP, neuromuscular blockade, and prone positioning.
  - Severe uncompensated hypercapnic respiratory acidosis: $\text{pH} < 7.25$ with $\text{PaCO}_2 \ge 60\text{ mmHg}$ for $> 6\text{ hours}$ at $P_{\text{plat}} \le 32\text{ cmH}_2\text{O}$.
  - Refractory status asthmaticus, massive bronchopleural fistula / air leak, or bridge to lung transplantation.
- **Cannulation Configurations:**
  - **Femoral-Internal Jugular (Fem-IJ):** Drainage from lower IVC (femoral vein), return into RA via right IJ (lowest recirculation when tips are separated by $\ge 10\text{--}15\text{ cm}$).
  - **Femoral-Femoral (Fem-Fem):** Drainage in lower IVC, return into RA/SVC junction via long contralateral femoral cannula (higher recirculation risk if tips lie too close).
  - **Single-Site Dual-Lumen Cannula (Right IJ, e.g., Avalon/Crescent):** Drains from both SVC and IVC while directing a return jet across the **tricuspid valve** (requires TEE/fluoroscopy verification; enables ambulation).
- **Recirculation:** A **VV-ECMO-specific inefficiency** where freshly oxygenated blood exiting the return cannula is immediately aspirated back into the drainage cannula *before* traversing the pulmonary and systemic circulations—wasting pump flow and reducing effective oxygen delivery.

## Clinical Targets & Formulas
- **Recirculation Fraction ($R_f$) & Effective ECMO Flow ($Q_{\text{eff}}$):**
  $$R_f\ (\%) = \frac{S_{\text{pre}} - S_{\text{vO}_2}}{S_{\text{post}} - S_{\text{vO}_2}} \times 100$$
  $$Q_{\text{eff}} = Q_{\text{ECMO}} \times \left(1 - \frac{R_f}{100}\right)$$
  - Where $S_{\text{pre}}$ = pre-oxygenator (drainage) $\text{O}_2$ saturation, $S_{\text{post}}$ = post-oxygenator (return) $\text{O}_2$ saturation ($\approx 100\%$), and $S_{\text{vO}_2}$ = true mixed venous saturation (estimated via upper-body central venous line or measured directly by ultrasound dilution [Transonic]).
  - **Acceptable Recirculation:** **$< 10\text{--}20\%$**; clinically significant when **$> 20\text{--}30\%$** with refractory hypoxemia.
- **Blood Flow & Oxygenation Targets ($Q_{\text{ECMO}} / \text{CO}$ Ratio):**
  - Because VV-ECMO blood mixes with native venous return in the right atrium, systemic arterial saturation ($\text{SaO}_2$) is governed by the ratio of **effective ECMO flow to native Cardiac Output**:
    - Target **$Q_{\text{ECMO}} / \text{CO} \ge 60\%$** (typically **$3.5\text{--}5.5\text{ L/min}$** or $60\text{--}80\text{ mL/kg/min}$).
  - **Systemic Oxygenation Targets:** **$\text{SpO}_2 \ge 85\text{--}88\%$** ($\text{PaO}_2\ 55\text{--}70\text{ mmHg}$); **$\text{SpO}_2\ 80\text{--}85\%$** is acceptable if **[[DO2i]] : [[VO2i]] $\ge 3:1$** (critical anaerobic threshold $\le 2:1$) and **[[Lactate Metabolism|serum lactate]]** remains normal ($< 2.0\text{ mmol/L}$).
- **$\text{CO}_2$ Clearance (Sweep Gas) & Ultra-Protective ("Lung Rest") Ventilation:**
  - **Sweep Gas Flow:** Governs $\text{PaCO}_2$ independently of blood flow; target **$\text{PaCO}_2\ 35\text{--}45\text{ mmHg}$** and $\text{pH}\ 7.35\text{--}7.45$.
  - **Safe $\text{CO}_2$ Reduction Limit:** Avoid dropping $\text{PaCO}_2$ by **$> 50\%$ or $> 20\text{ mmHg}$ within the first $24\text{ hours}$** to prevent acute cerebral vasoconstriction and intracranial hemorrhage.
  - **Ventilator Rest Settings (EOLIA):** $V_T \le 4\text{ mL/kg}$ IBW, driving pressure ($\Delta P = P_{\text{plat}} - \text{PEEP}$) **$< 15\text{ cmH}_2\text{O}$**, $P_{\text{plat}} \le 24\text{--}25\text{ cmH}_2\text{O}$, PEEP $10\text{--}12\text{ cmH}_2\text{O}$, RR $8\text{--}10\text{ breaths/min}$, $\text{FiO}_2\ 0.30\text{--}0.50$.
- **VV-ECMO Weaning (Sweep-Off Trial):**
  - **Method:** Keep **ECMO blood flow constant ($3.0\text{--}4.0\text{ L/min}$)** (never turn blood flow $< 2.0\text{ L/min}$ due to circuit clotting risk) and **turn sweep gas flow to $0\text{ L/min}$** (disconnect/cap gas inlet) while placing the ventilator on acceptable lung-protective settings ($\text{FiO}_2 \le 0.50\text{--}0.60$, PEEP $\le 10\text{ cmH}_2\text{O}$, $V_T\ 6\text{ mL/kg}$, $P_{\text{plat}} < 28\text{--}30\text{ cmH}_2\text{O}$).
  - **Passing Criteria (sustained $2\text{--}24\text{ hours}$ at sweep $= 0$):** **$\text{SpO}_2 \ge 90\text{--}92\%$** ($\text{PaO}_2 > 60\text{--}70\text{ mmHg}$), **$\text{pH} \ge 7.30\text{--}7.35$**, stable $\text{PaCO}_2$ without tachypnea ($\text{RR} < 25\text{--}30$) or excessive work of breathing, and stable hemodynamics.

## Pearls & Pitfalls
- **Classic Bedside Triad of High Recirculation:**
  1. **Bright red blood in the venous drainage cannula** (nearly identical color to the return cannula).
  2. **Paradoxically high $S_{\text{pre}}$ ($> 75\text{--}80\%$)** alongside **low patient $\text{SaO}_2$ ($< 85\%$)** ($S_{\text{pre}}$ approaches or exceeds $\text{SaO}_2$).
  3. **Increasing pump RPM/flow fails to raise (or even lowers) patient $\text{SpO}_2$** because greater drainage suction pulls more return jet blood straight back into the drainage cannula.
- **Troubleshooting High Recirculation:**
  - **Reposition cannulae:** Separate Fem-IJ or Fem-Fem tips to **$\ge 10\text{--}15\text{ cm}$**; under TEE, rotate/reposition dual-lumen cannula so the return jet aims directly into the tricuspid valve.
  - **Slightly reduce pump RPM** (paradoxically improves $Q_{\text{eff}}$ if excessive negative pressure is pulling return blood backward).
  - **Treat hypovolemia** (collapsed IVC/RA brings cannula tips functionally closer and worsens recirculation) and verify **[[Venous Line Obstruction or Chattering|venous inlet pressure]]** is not excessively negative ($> -80\text{ to }-100\text{ mmHg}$).
  - **Reconfigure cannulation:** Convert Fem-Fem to Fem-IJ or add a second venous drainage cannula (**V-VV ECMO**).
- **Refractory Hypoxemia with Hyperdynamic Cardiac Output:** If native $\text{CO}$ is $10\text{ L/min}$ (sepsis, fever, agitation) and $Q_{\text{ECMO}}$ is $4.5\text{ L/min}$, $> 55\%$ of venous return bypasses the oxygenator! Manage by: (1) reducing $\text{VO}_2$ and $\text{CO}$ (sedation, neuromuscular blockade, antipyretics/cooling, or cautious short-acting beta-blockade [esmolol]); (2) raising **Hb to $9\text{--}10\text{ g/dL}$** to boost **[[DO2i]]**; (3) verifying post-oxygenator $\text{PaO}_2 > 250\text{ mmHg}$ (rule out **[[Oxygenator Failure and Changeout|oxygenator failure]]**); and (4) adding a second drainage cannula to achieve higher flow.
- **Never Wean VV-ECMO by Turning Down Blood Flow:** Unlike **[[VA-ECMO Management and Weaning|VA-ECMO]]**, weaning VV-ECMO is performed solely by **turning sweep gas to zero** while maintaining safe blood flow ($3\text{--}4\text{ L/min}$) to prevent **[[Clotted Circuit or Oxygenator Thrombosis|circuit thrombosis]]**.
- **Beware Rapid $\text{CO}_2$ Clearance in Severe Hypercapnia:** Patients starting VV-ECMO with $\text{PaCO}_2 > 80\text{--}100\text{ mmHg}$ have maximally dilated cerebral vessels; an abrupt drop in $\text{PaCO}_2$ causes severe **[[Cerebral Autoregulation|cerebral vasoconstriction]]** and is strongly linked to **intracranial hemorrhage**—start sweep gas low ($1\text{--}2\text{ L/min}$) and titrate down slowly over $24\text{ hours}$.
