---
domain: technique
tags:
  - perfusion
  - abcp
  - vavd
  - venous-drainage
  - blood-conservation
  - minimally-invasive
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "EACTS/EACTA/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery (Eur J Cardiothorac Surg, 2019)"
  - "Willcox et al., Vacuum-Assisted Venous Drainage and Gaseous Microemboli (Perfusion, 1999)"
---

# Vacuum-Assisted Venous Drainage

## Overview
- Technique that applies **regulated negative pressure (wall vacuum)** to a sealed **[[Hard-Shell Venous Reservoir]]** to augment venous return beyond passive gravity siphon drainage.
- **Mechanical Setup:**
  - Wall vacuum source routed through a dedicated **VAVD regulator** (dual-gauge or calibrated vacuum controller), a **moisture trap/filter**, and a dedicated port on a **sealed [[Hard-Shell Venous Reservoir]]**.
  - Mandatory inline **positive-pressure relief valve** and **negative-pressure relief valve** mounted on the reservoir to protect against over-pressurization or excessive vacuum.
- **Clinical Indications & Advantages:**
  - Enables use of smaller-diameter **[[Venous Cannulae]]** (e.g., peripheral femoral/jugular venous cannulation in **[[Minimally Invasive and Robotic CPB]]** or redo sternotomies) without sacrificing target systemic flow (**[[Cardiac Output and Cardiac Index]]**).
  - Permits elevated reservoir positioning and shorter venous tubing, reducing circuit priming volume and hemodilution (synergistic with **[[Retrograde Autologous Priming]]** and **[[Cardiopulmonary Bypass SIRS & Hemodilution]]**).
- **Contraindications:**
  - **Cannot** be used with a **[[Soft-Shell Venous Reservoir]]** (collapsible bag cannot sustain negative pressure).
  - Avoid when the reservoir lacks verified positive- and negative-pressure relief valves.

## Clinical Targets & Formulas
- **Total Venous Drainage Driving Pressure:**
  $$\Delta P_{\text{venous}} = \text{CVP} + \Delta P_{\text{gravity}} + |P_{\text{VAVD}}|$$
  - Where gravity siphon head is $\Delta P_{\text{gravity}} = \rho g h \approx 0.74\text{ mmHg/cm}$ ($\approx 22\text{ mmHg}$ per $30\text{ cm}$ vertical drop from right atrium to reservoir blood level).
  - Governed by **[[Poiseuille Law and Cannula Pressure Drop]]**: higher $\Delta P_{\text{venous}}$ compensates for the $r^4$ resistance penalty of smaller or longer peripheral venous cannulae.
- **Operating Vacuum Targets & Safety Limits:**
  - **Routine Operating Range:** **$-20\text{ to }-40\text{ mmHg}$** (use the *minimum* vacuum required to achieve target flow and **[[DO2i]]**).
  - **Upper Clinical Limit:** **$-60\text{ mmHg}$** (avoid exceeding $-60\text{ mmHg}$; vacuum $> -60\text{ to }-80\text{ mmHg}$ sharply increases **[[Hemolysis on CPB]]**, gaseous microemboli [GME] transmission, and venous chattering).
- **Mandatory Relief Valve Thresholds:**
  - **Positive-Pressure Relief Valve:** Opens at **$+2\text{ to }+15\text{ mmHg}$** (typically **$+2\text{ to }+10\text{ mmHg}$**, device-dependent) to prevent reservoir pressurization.
  - **Negative-Pressure Relief Valve:** Opens at **$-80\text{ to }-100\text{ mmHg}$** to prevent excessive subatmospheric pressure and reservoir structural failure.
- **Pre-Bypass Integrity Check:**
  - During the **[[Pre-Bypass Safety Checklist]]**, seal the reservoir, apply **$-40\text{ to }-50\text{ mmHg}$**, and confirm vacuum stability and relief valve patency prior to **[[Initiation of Cardiopulmonary Bypass]]**.

## Pearls & Pitfalls
- **Positive-Pressurization Hazard (Catastrophic Retrograde Venous Air):** If the vacuum source is turned off, kinked, or disconnected while the reservoir remains sealed, incoming air from cardiotomy suckers and vents rapidly pressurizes the reservoir ($> 0\text{ mmHg}$), potentially forcing air **retrogradely** up the venous line into the right atrium/IVC. **Always open the reservoir atmospheric vent immediately whenever VAVD is turned off.**
- **Trans-Oxygenator Air Entrainment at Zero/Low Flow:** Never engage VAVD before CPB initiation or leave it active during circulatory arrest or after weaning; with a **[[Centrifugal Pump]]** stopped (or low arterial line pressure), reservoir negative pressure can pull room air **across the microporous fibers** of a **[[Hollow-Fiber Membrane Oxygenator]]** into the arterial blood phase (risking **[[Massive Air Embolism]]**).
- **Increased Gaseous Microemboli (GME) Risk:** Higher vacuum levels reduce venous pressure, promote dissolved-gas outgassing, and accelerate microair transit through the venous reservoir defoamer. Mitigate by keeping vacuum $\le -40\text{ mmHg}$, maintaining adequate reservoir volume above the **[[Level Sensor]]**, and ensuring an active **[[Arterial Line Filter]]** and **[[Bubble Detector]]**.
- **Venous Line Chattering & Paradoxical Flow Drop:** Excess negative pressure collapses the vena cava or right atrium around cannula side holes (**[[Venous Line Obstruction or Chattering]]**), paradoxically *reducing* venous return and increasing red cell shear trauma (**[[Hemolysis on CPB]]**). First step: **reduce vacuum**, verify cannula position (**[[Malpositioned Venous Cannula]]**), or transiently add volume rather than cranking vacuum higher.
- **Compare with [[Kinetic-Assisted Venous Drainage|KAVD]]:** Unlike KAVD (which places a centrifugal pump directly in the venous line), VAVD requires no extra blood pump, keeps the venous line simpler, and is easier to regulate—but still requires strict vigilance over reservoir sealing, relief valves, and GME generation.
