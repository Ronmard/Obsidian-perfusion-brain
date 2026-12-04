---
domain: hardware
tags:
  - perfusion
  - abcp
  - hemoconcentrator
  - ultrafiltration
  - cuf
  - zbuf
  - muf
  - blood-conservation
  - hardware
  - circuitry
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Hemoconcentrator

## Overview
- **Hollow-fiber ultrafiltration (hemofiltration) device** integrated into the CPB circuit to selectively remove **excess plasma water and low-molecular-weight solutes** via **convective transport** while retaining erythrocytes, platelets, albumin, fibrinogen, and coagulation factors.
- **Membrane Architecture & Sieving Profile:**
  - Composed of thousands of parallel synthetic semipermeable hollow fibers (typically **polysulfone** or **polyethersulfone**) potted in polyurethane inside a rigid polycarbonate housing.
  - **Molecular Weight Cutoff (MWCO):** **$\approx 30\text{--}65\text{ kDa}$** (device-dependent).
    - **Retained:** RBCs, platelets, albumin ($\approx 66\text{ kDa}$), fibrinogen ($\approx 340\text{ kDa}$), immunoglobulins, and clotting factors.
    - **Filtered:** Plasma water, electrolytes ($\text{Na}^+$, $\text{K}^+$, $\text{Cl}^-$, $\text{HCO}_3^-$), glucose, urea, creatinine, and low-molecular-weight inflammatory mediators (C3a, C5a, IL-1, IL-6, TNF-$\alpha$).
- **Circuit Configuration & Clinical Modalities:**
  - Typically shunted from a high-pressure post-oxygenator arterial manifold port (inlet) back to the [[Hard-Shell Venous Reservoir]] (outlet), or driven by a dedicated [[Roller Pump]] during post-bypass filtration.
  - Enables three primary perfusion techniques: [[Conventional Ultrafiltration]] (CUF), [[Zero-Balance Ultrafiltration]] (ZBUF), and [[Modified Ultrafiltration]] (MUF).

## Clinical Targets & Formulas
- **Transmembrane Pressure ($\text{TMP}$):**
  $$\text{TMP} = \frac{P_{\text{in}} + P_{\text{out}}}{2} - P_{\text{effluent}} - \pi_{\text{oncotic}}$$
  - $P_{\text{in}}$, $P_{\text{out}}$ = blood-side inlet and outlet pressures ($\text{mmHg}$); $P_{\text{effluent}}$ = filtrate-side pressure (negative when gentle suction is applied); $\pi_{\text{oncotic}}$ = plasma colloid oncotic pressure ($\approx 12\text{--}18\text{ mmHg}$ on hemodiluted CPB; $\approx 20\text{--}25\text{ mmHg}$ normal).
- **Ultrafiltration Rate ($Q_{\text{UF}}$):**
  $$Q_{\text{UF}} = K_{\text{UF}} \cdot \text{TMP} = L_p \cdot A \cdot \text{TMP}$$
  - $K_{\text{UF}}$ = ultrafiltration coefficient ($\text{mL/(hr}\cdot\text{mmHg)}$); $L_p$ = membrane hydraulic permeability; $A$ = fiber surface area ($0.3\text{--}1.3\text{ m}^2$).
- **Sieving Coefficient ($S_c$):**
  $$S_c = \frac{C_{\text{filtrate}}}{C_{\text{plasma}}}$$
  - $S_c \approx 1.0$ for water and small electrolytes ($\text{K}^+$, $\text{Na}^+$, $\text{HCO}_3^-$); $S_c \approx 0$ for albumin and coagulation proteins.
- **Filtration Fraction ($\text{FF}$):**
  $$\text{FF} = \frac{Q_{\text{UF}}}{Q_{\text{plasma}}} = \frac{Q_{\text{UF}}}{Q_b \cdot (1 - \text{Hct})}$$
  - Keep **$\text{FF} < 20\text{--}25\%$** to prevent distal-fiber hemoconcentration, protein polarization, and fiber thrombosis.
- **Standard Operating Targets & Limits:**
  - **Blood Flow ($Q_b$):** Adult **$200\text{--}500\text{ mL/min}$**; pediatric **$50\text{--}150\text{ mL/min}$**.
  - **Operating $\text{TMP}$:** Target **$100\text{--}300\text{ mmHg}$**; **never exceed manufacturer max TMP** (typically **$400\text{--}500\text{ mmHg}$**).
  - **Effluent Suction:** Optional regulated vacuum **$-50$ to $-200\text{ mmHg}$** to augment $\text{TMP}$ without over-pressurizing the blood side.
  - **Typical Adult $Q_{\text{UF}}$:** **$40\text{--}120\text{ mL/min}$** (varies with $A$, $Q_b$, Hct, and $\text{TMP}$).

## Pearls & Pitfalls
- **Arterial Shunt Flow Steal:** When fed passively from the post-oxygenator manifold, the **$200\text{--}500\text{ mL/min}$** flowing through the hemoconcentrator is **diverted away from the patient**. Compensate by increasing arterial pump flow (or monitoring a distal ultrasonic flow probe) to maintain target [[DO2i]] and [[Mean Arterial Pressure]].
- **CUF Does Not Lower Serum Potassium—ZBUF Does:** Because $S_c \approx 1.0$ for $\text{K}^+$, [[Conventional Ultrafiltration]] removes water and $\text{K}^+$ in equal concentration, leaving serum $[\text{K}^+]$ unchanged. To treat [[Severe Hyperkalemia on CPB]], perform [[Zero-Balance Ultrafiltration]] with $\text{K}^+$-free replacement fluid.
- **Pink or Red Effluent — Rupture vs. Hemolysis:** Normal ultrafiltrate is clear, pale yellow. Pink/red effluent signals either **hollow-fiber membrane rupture** (from excessive TMP—immediately clamp and remove the device) or severe preexisting [[Hemolysis on CPB]] (dissociated hemoglobin dimers $\approx 32\text{ kDa}$ can pass intact fibers); distinguish by centrifuging effluent or checking for intact RBCs.
- **Anticoagulant & Drug Clearance:** [[Unfractionated Heparin]] (mean MW $\approx 15\text{ kDa}$), [[Bivalirudin]], [[Tranexamic Acid]], and unbound antibiotics are partially cleared during high-volume ultrafiltration. Recheck [[Activated Clotting Time]] frequently during [[Zero-Balance Ultrafiltration]] and [[Modified Ultrafiltration]] and redose anticoagulation/prophylactic drugs as indicated.
- **Hyperchloremic Acidosis During ZBUF:** High-volume [[Zero-Balance Ultrafiltration]] using $\text{HCO}_3^-$-free $0.9\%$ NaCl strips plasma $\text{HCO}_3^-$ ($S_c \approx 1.0$) and lowers [[Strong Ion Difference]]; use balanced buffered crystalloid (e.g., Plasma-Lyte) or supplement [[Sodium Bicarbonate]] while tracking [[Inline Blood Gas Monitor]] trends.
