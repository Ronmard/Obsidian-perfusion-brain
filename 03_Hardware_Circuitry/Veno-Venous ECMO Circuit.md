---
domain: hardware
tags:
  - perfusion
  - abcp
  - ecmo
  - vv-ecmo
  - ecls
  - ards
  - hardware
status: verified
sources:
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed. (2022)"
  - "Tonna et al., Management of Adult Patients Supported with Venovenous Extracorporeal Membrane Oxygenation (VV ECMO): Guideline from ELSO (ASAIO J, 2021)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Abrams et al., Recirculation in Venovenous Extracorporeal Membrane Oxygenation (ASAIO J, 2015)"
---

# Veno-Venous ECMO Circuit

## Overview
- **Closed-loop extracorporeal respiratory support circuit** configured in **series** with the native heart and lungs: drains deoxygenated systemic venous blood, exchanges $\text{O}_2$ and $\text{CO}_2$ across a membrane lung, and returns oxygenated blood directly into the **central venous circulation (right atrium)**.
- **Pure Pulmonary Support:** Provides **zero direct cardiac output augmentation**—systemic perfusion depends entirely on intact native right and left ventricular function (see [[VV-ECMO Management and Recirculation]]).
- **Cannulation Hardware Configurations:**
  1. **Dual-Site Femoral–Internal Jugular (Fem–IJ — Standard Adult Configuration):** Multi-stage $23\text{--}29\text{ Fr}$ femoral venous drainage cannula in the **infrahepatic IVC** + single-stage $17\text{--}23\text{ Fr}$ right internal jugular (RIJ) return cannula terminating at the **SVC–RA junction** directed toward the tricuspid valve (see [[Venous Cannulae]] and [[Peripheral Cannulation Vasculature]]).
  2. **Dual-Site Femoral–Femoral (Fem–Fem):** Drainage cannula in the distal IVC + long return cannula advanced into the right atrium; simpler access during emergencies but carries a higher risk of **recirculation** if tip separation is insufficient.
  3. **Single-Site Dual-Lumen Cannula (e.g., Getinge Avalon Elite, Medtronic Crescent, LivaNova ProtekDuo):** Wire-reinforced $27\text{--}31\text{ Fr}$ RIJ catheter with separate SVC/IVC drainage ports and a dedicated reinfusion jet directed across the **tricuspid valve**, enabling awake ambulation (ProtekDuo extends into the main pulmonary artery to add **RVAD** support).
- **Core Circuit Architecture:** Shares the minimalist, reservoir-free platform of the [[Veno-Arterial ECMO Circuit]]—$3/8''$ tubing with **[[Biocompatible Circuit Coatings]]**, magnetically levitated or low-friction **[[Centrifugal Pump]]**, **[[Polymethylpentene Oxygenator]] (PMP)** with integrated heat exchanger, **[[Heater-Cooler Unit]]**, **[[Gas Blender and Vaporizer|gas blender]]**, ultrasonic flow probe, pre-pump / pre-oxy / post-oxy pressure transducers, and inline pre-oxygenator saturation ($S_{\text{pre}}\text{O}_2$)/Hct monitoring.

## Clinical Targets & Formulas
- **Recirculation Fraction ($R$):**
  $$R = \frac{S_{\text{pre}}\text{O}_2 - \text{SvO}_2}{S_{\text{post}}\text{O}_2 - \text{SvO}_2} \times 100\%$$
  - $S_{\text{pre}}\text{O}_2$ = pre-oxygenator (drainage line) saturation; $S_{\text{post}}\text{O}_2$ = post-oxygenator (return line) saturation ($\approx 100\%$); $\text{SvO}_2$ = true patient mixed venous saturation.
  - **Target:** **$R < 10\text{--}20\%$** ($R > 30\%$ indicates clinically significant recirculation requiring intervention).
- **Effective ECMO Blood Flow ($Q_{\text{effective}}$) & Capture Ratio:**
  $$Q_{\text{effective}} = Q_{\text{ECMO}} \times (1 - R)$$
  - To maintain patient $\text{SaO}_2 \ge 85\text{--}90\%$ in severe ARDS with minimal native lung gas exchange, target **$Q_{\text{effective}} / \text{CO}_{\text{native}} \ge 0.60\text{--}0.80$** (typically **$60\text{--}80\text{ mL/kg/min}$**, or **$4.0\text{--}6.0\text{ L/min}$** in adults).
- **Independent Control of Oxygenation vs. $\text{CO}_2$ Removal:**
  - **Oxygenation ($\text{SaO}_2$):** Primarily determined by **$Q_{\text{effective}} / \text{CO}_{\text{native}}$**, hemoglobin concentration, and PMP membrane integrity (sweep $\text{FiO}_2$ typically $1.0$). Target patient **$\text{SpO}_2 \ge 85\text{--}88\%$** (acceptable if [[DO2i]] and [[Lactate Metabolism|lactate]] are normal).
  - **Ventilation ($\text{PaCO}_2$):** Primarily determined by **sweep gas flow** ($1\text{--}8\text{ L/min}$), since $\text{CO}_2$ diffuses $\approx 20\times$ more readily than $\text{O}_2$ across PMP fibers.
- **Circuit Pressure & Positioning Targets:**
  - **Dual-Site Cannula Tip Separation:** Maintain **$\ge 10\text{--}15\text{ cm}$** between drainage and return cannula tips on CXR/fluoroscopy.
  - **Pre-pump (venous inlet) pressure:** Maintain **$> -60\text{ to } -80\text{ mmHg}$** (avoid $< -100\text{ mmHg}$ to prevent cavitation, **[[Hemolysis on CPB|hemolysis]]**, and **[[Venous Line Obstruction or Chattering|chattering]]**).
  - **Transmembrane Gradient ($\Delta P = P_{\text{pre}} - P_{\text{post}}$):** Normal **$10\text{--}40\text{ mmHg}$**; rising $\Delta P > 50\text{--}60\text{ mmHg}$ with falling post-oxy $\text{PaO}_2$ signals **[[Clotted Circuit or Oxygenator Thrombosis]]**.
  - **Return (post-oxy) line pressure:** Typically **$100\text{--}250\text{ mmHg}$** (lower than VA-ECMO because reinfusion is into the low-pressure venous atrium; maintain $< 300\text{ mmHg}$).

## Pearls & Pitfalls
- **The Recirculation Paradox:** Increasing pump RPM when cannulae are too close or the patient is hypovolemic intensifies negative suction at the drainage ports, pulling freshly oxygenated return blood directly back into the drainage cannula—turning the drainage tubing **bright red** (high $S_{\text{pre}}\text{O}_2 > 75\text{--}80\%$) while **worsening patient hypoxemia**. Manage by reducing RPM slightly, restoring volume, or repositioning cannulae (see [[VV-ECMO Management and Recirculation]]).
- **Rapid $\text{PaCO}_2$ Correction Causes Intracranial Hemorrhage (ICH):** In patients with severe pre-ECMO hypercapnia, an abrupt $\text{PaCO}_2$ drop (**$> 50\%$ decrease within 24 hours**) induces cerebral vasoconstriction and reperfusion injury, strongly linked to **ICH**—initiate sweep gas cautiously ($1\text{--}2\text{ L/min}$) and titrate $\text{PaCO}_2$ downward gradually.
- **Dual-Lumen Cannula Placement Hazards:** Avalon/Crescent cannulae **must** be placed under **fluoroscopic and/or TEE guidance** to confirm the guidewire remains in the IVC (preventing right ventricular or hepatic vein perforation) and that the reinfusion jet is aimed directly across the **tricuspid valve** rather than against the interatrial septum.
- **Hyperdynamic Sepsis / High Cardiac Output Shunt:** When native [[Cardiac Output and Cardiac Index|cardiac output]] is very high ($8\text{--}12\text{ L/min}$), a large fraction of systemic venous return bypasses the ECMO circuit unoxygenated; optimize $Q_{\text{ECMO}}$, maintain $\text{Hb} \ge 8\text{--}10\text{ g/dL}$, minimize $\text{VO}_2$ (sedation, temperature control), or consider adding a second venous drainage cannula (V-V-V configuration).
- **Watch for Secondary RV Failure / Hemodynamic Collapse:** Because VV-ECMO provides no arterial flow, severe pulmonary hypertension or refractory shock requires prompt escalation to **V-AV** (veno-arteriovenous), **[[Veno-Arterial ECMO Circuit|VA-ECMO]]**, or a **ProtekDuo RVAD-ECMO** configuration.
