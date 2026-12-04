---
domain: hardware
tags:
  - perfusion
  - abcp
  - teg
  - viscoelastic-testing
  - coagulation-monitoring
  - transfusion
  - point-of-care
  - hardware
status: verified
sources:
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Haemonetics TEG 5000 / TEG 6s Clinical Reference Guide"
---

# Thromboelastography

## Overview
- **Point-of-care whole-blood viscoelastic hemostatic assay (TEG)** that continuously measures the dynamic mechanical properties of clot initiation, kinetics, maximum strength, and [[Fibrinolysis|fibrinolysis]] from initial fibrin strand formation through clot breakdown.
- **Operating Principles by Generation:**
  - **TEG 5000 (Torsion-Wire Cup-and-Pin):** Whole blood ($360\ \mu\text{L}$) is placed in a heated ($37^\circ\text{C}$) cylindrical cup that **oscillates** through an angle of $4^\circ 45'$ every $10\text{ s}$ around a stationary suspended pin attached to a torsion wire. As fibrin-platelet cross-linking develops, torque is transmitted from the cup to the pin and plotted as a symmetrical "tuning-fork" tracing (amplitude in $\text{mm}$ vs. time in $\text{min}$).
  - **TEG 6s (Resonance-Frequency Microfluidic Cartridge):** Eliminates manual pipetting; blood in a 4-channel cartridge is exposed to fixed vibrational frequencies ($20\text{--}500\text{ Hz}$), and an LED measures meniscus resonance frequency shifts as clot stiffness increases.
- **Core Assay Channels (TEG 6s Global Hemostasis / TEG 5000 Cups):**
  - **CK (Citrated Kaolin):** Intrinsic pathway activation (standard baseline tracing).
  - **CKH (Citrated Kaolin + Heparinase):** Neutralizes [[Unfractionated Heparin]] via heparinase; comparing **CK $R$-time vs. CKH $R$-time** isolates residual heparin effect (can be run **while still on CPB** during rewarming to anticipate post-bypass coagulopathy).
  - **CRT (RapidTEG — Kaolin + Tissue Factor):** Accelerates initiation (ACT-like $R$-time) for rapid trauma/massive hemorrhage assessment.
  - **CFF (Functional Fibrinogen — Tissue Factor + abciximab GPIIb/IIIa inhibitor):** Blocks platelet contribution to isolate pure fibrin clot strength ($\text{MA}_{\text{FF}}$ / $\text{FLEV}$).
  - **PlateletMapping:** Quantifies percent platelet inhibition from ADP ($P2Y_{12}$ inhibitors) and arachidonic acid (aspirin) pathways.
- **Clinical Value:** Goal-directed transfusion algorithms using TEG (or [[Rotational Thromboelastometry]]) carry a **Class I (Level A)** recommendation in STS/SCA/AmSECT/SABM guidelines to reduce allogeneic blood transfusion and re-exploration for bleeding after cardiac surgery.

## Clinical Targets & Formulas
- **Key TEG Parameters, Normal Ranges (Citrated Kaolin), & Targeted Therapy:**
  | Parameter | Physiological Meaning | Normal Range (CK) | Primary Deficit & Targeted Treatment |
  | :--- | :--- | :--- | :--- |
  | **$R$ (Reaction Time)** | Time from test start to $2\text{ mm}$ amplitude (clotting factor initiation) | **$4.6\text{--}9.1\text{ min}$** (TEG 6s) / **$4\text{--}8\text{ min}$** (TEG 5000) | Prolonged ($> 10\text{ min}$): **FFP** or **[[Prothrombin Complex Concentrate]]**; if $\text{CK } R \gg \text{CKH } R$ ($\Delta R > 2\text{--}3\text{ min}$), give **[[Protamine Sulfate]]** for residual heparin |
  | **$K$ (Kinetics Time)** | Time from $2\text{ mm}$ to $20\text{ mm}$ amplitude (fibrin cross-linking rate) | **$0.8\text{--}2.1\text{ min}$** (TEG 6s) / **$1\text{--}3\text{ min}$** (TEG 5000) | Prolonged ($> 3\text{ min}$): **Cryoprecipitate** or **[[Fibrinogen Concentrate]]** |
  | **$\alpha$-Angle** | Tangent slope from $R$ to $K$ (rate of fibrin polymerization) | **$63^\circ\text{--}78^\circ$** (TEG 6s) / **$55^\circ\text{--}78^\circ$** (TEG 5000) | Reduced ($< 53^\circ\text{--}60^\circ$): **Cryoprecipitate** or **[[Fibrinogen Concentrate]]** |
  | **$\text{MA}$ (Maximum Amplitude)** | Peak clot strength ($\approx 80\%$ platelets, $\approx 20\%$ fibrinogen) | **$52\text{--}69\text{ mm}$** (TEG 6s) / **$51\text{--}69\text{ mm}$** (TEG 5000) | Reduced ($< 50\text{ mm}$): **Platelets** (and/or [[Desmopressin]]) if $\text{CFF MA}$ is normal; **Cryoprecipitate / [[Fibrinogen Concentrate]]** if $\text{CFF MA} < 15\text{ mm}$ |
  | **$\text{LY30}$** | Percent amplitude reduction $30\text{ min}$ after $\text{MA}$ (clot lysis) | **$0\text{--}2.6\%$** (TEG 6s) / **$0\text{--}8\%$** (TEG 5000) | Elevated ($> 3\text{--}8\%$): **[[Tranexamic Acid]]** or **[[Aminocaproic Acid]]** (hyperfibrinolysis) |
- **Clot Shear Elastic Modulus ($G$, $\text{dynes/cm}^2$):**
  $$G = \frac{5000 \times \text{MA}}{100 - \text{MA}}$$
  - Normal $G \approx 5{,}300\text{--}12{,}400\text{ dynes/cm}^2$; because $G$ is hyperbolic in $\text{MA}$, small drops in $\text{MA}$ represent large losses in true mechanical clot strength.
- **Coagulation Index ($\text{CI}$):** Composite global score combining $R$, $K$, $\alpha$-angle, and $\text{MA}$; normal **$-3.0\text{ to }+3.0$** ($< -3.0$ = hypocoagulable; $> +3.0$ = hypercoagulable).

## Pearls & Pitfalls
- **On-Bypass Heparinase TEG (CKH) During Rewarming:** Running a heparinase TEG during rewarming (before separation from CPB) predicts post-protamine platelet and fibrinogen deficits $15\text{--}20\text{ min}$ early so blood products can be ordered without delay—however, remember heparinase may be overwhelmed if circulating heparin exceeds **$\approx 6\text{ U/mL}$**.
- **Differentiating Residual Heparin vs. Factor Deficiency:** If **CK $R$ is markedly prolonged** while **CKH (heparinase) $R$ is normal**, the culprit is **residual [[Unfractionated Heparin]] / heparin rebound** (treat with small-dose [[Protamine Sulfate]], NOT FFP). If **both CK $R$ and CKH $R$ are prolonged**, treat coagulation factor deficiency (FFP or [[Prothrombin Complex Concentrate]]).
- **Standard TEG Runs at $37^\circ\text{C}$ (Masks Hypothermic Coagulopathy):** Because the analyzer warms the sample to $37^\circ\text{C}$, a patient with core temperature $< 35^\circ\text{C}$ may bleed clinically despite a normal TEG—always correct hypothermia, hypocalcemia ($\text{iCa}^{2+} > 1.1\text{ mmol/L}$), and acidosis ($\text{pH} > 7.20$) concurrently.
- **Insensitive to Antiplatelet Drugs & vWF Deficiency on Standard CK:** Routine kaolin TEG generates massive thrombin that bypasses aspirin and $P2Y_{12}$ blockade, so **normal $\text{MA}$ does not exclude [[Platelet Physiology and Dysfunction|antiplatelet drug effect]]** or von Willebrand disease (use **PlateletMapping** for specific receptor inhibition).
- **TEG vs. [[Rotational Thromboelastometry|ROTEM]] Mechanical Difference:** In classic **TEG 5000**, the **cup rotates** around a stationary pin; in **[[Rotational Thromboelastometry|ROTEM]]**, the **pin rotates** inside a stationary cup (making ROTEM less sensitive to vibration). Parameters are conceptually analogous ($R \leftrightarrow \text{CT}$, $K \leftrightarrow \text{CFT}$, $\text{MA} \leftrightarrow \text{MCF}$, $\text{LY30} \leftrightarrow \text{LI30}$), but numeric reference ranges are **not** interchangeable.
