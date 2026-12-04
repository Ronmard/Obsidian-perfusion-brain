---
domain: technique
tags:
  - perfusion
  - abcp
  - cuf
  - ultrafiltration
  - hemoconcentration
  - blood-conservation
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (Ann Thorac Surg, 2021)"
  - "EACTS/EACTA/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery (Eur J Cardiothorac Surg, 2019)"
  - "Paugh et al., Impact of Ultrafiltration During Cardiopulmonary Bypass on Acute Kidney Injury (Ann Thorac Surg, 2015)"
---

# Conventional Ultrafiltration

## Overview
- Intraoperative hemoconcentration technique performed **during cardiopulmonary bypass** using a hollow-fiber **[[Hemoconcentrator]]** (typically polysulfone or polyethersulfone membrane, molecular weight cutoff $20\text{--}65\text{ kDa}$) to remove **net excess plasma water and low-molecular-weight solutes** via convective hydrostatic filtration without simultaneous crystalloid replacement.
- **Circuit Configuration:**
  - Blood is diverted from a high-pressure post-oxygenator port (or driven by a dedicated roller pump) through the **[[Hemoconcentrator]]** and returned to the **[[Hard-Shell Venous Reservoir]]** (creating an internal arteriovenous shunt).
  - Ultrafiltrate (effluent) drains passively by gravity or under mild regulated suction ($-50\text{ to }-150\text{ mmHg}$) into a graduated collection canister.
- **Physiological Objectives & Indications:**
  - Reverses dilutional anemia from circuit prime and high-volume crystalloid cardioplegia (e.g., **[[HTK Custodiol Cardioplegia]]**, **[[Del Nido Cardioplegia]]**), raising hematocrit, **[[DO2i]]**, colloid oncotic pressure (retaining albumin $\approx 66\text{ kDa}$), platelets, and coagulation factors.
  - Reduces total body water, interstitial edema, and excess reservoir volume prior to **[[Weaning and Separation from CPB]]** (especially in CHF, renal insufficiency, or fluid-overloaded patients).
  - Per 2021 STS/SCA/AmSECT/SABM guidelines, CUF is a reasonable adjunct for volume management and hemoconcentration, though less effective than **[[Retrograde Autologous Priming]]** as a standalone adult blood-conservation strategy and less effective than **[[Modified Ultrafiltration|MUF]]** in pediatric CPB.

## Clinical Targets & Formulas
- **Transmembrane Pressure (TMP):**
  $$\text{TMP} = \frac{P_{\text{in}} + P_{\text{out}}}{2} - P_{\text{filtrate}}$$
  - **Target Operating TMP:** **$100\text{--}300\text{ mmHg}$**.
  - **Maximum Safe TMP:** **$\le 500\text{ mmHg}$** (strictly observe manufacturer limit to prevent hollow-fiber rupture, protein leakage, or **[[Hemolysis on CPB]]**).
- **Ultrafiltration Rate ($Q_{\text{UF}}$):**
  $$Q_{\text{UF}} = K_{\text{UF}} \times \text{TMP}$$
  - **Hemoconcentrator Blood Flow:** **$200\text{--}500\text{ mL/min}$**.
  - **Typical Effluent Rate:** **$30\text{--}100\text{ mL/min}$** (falls as hematocrit and plasma oncotic pressure rise).
- **Estimated Ultrafiltrate Volume Required to Reach Target Hematocrit:**
  $$V_{\text{UF}} = V_{\text{total}} \left(1 - \frac{\text{Hct}_{\text{initial}}}{\text{Hct}_{\text{target}}}\right)$$
  - Where $V_{\text{total}} = \text{EBV} + V_{\text{circuit}}$ (total circulating patient + CPB circuit blood volume).
- **Solute Sieving Profile:**
  - **Cleared (Sieving Coefficient $\approx 1.0$):** Water, $\text{Na}^+$, $\text{K}^+$, $\text{Cl}^-$, $\text{HCO}_3^-$, glucose, BUN, creatinine, lactate, and small-to-medium inflammatory mediators ($< 20\text{--}50\text{ kDa}$).
  - **Retained:** Erythrocytes, leukocytes, platelets, albumin ($\approx 66\text{ kDa}$), fibrinogen ($\approx 340\text{ kDa}$), and clotting factors.

## Pearls & Pitfalls
- **Account for Arteriovenous Shunt Flow (Arterial Steal):** Feeding the **[[Hemoconcentrator]]** from the post-oxygenator manifold and returning to the venous reservoir shunts **$200\text{--}500\text{ mL/min}$** away from the patient. Always increase total pump flow by the shunt rate—or monitor true patient arterial flow with an ultrasonic flow probe *distal* to the hemoconcentrator takeoff—to protect systemic **[[DO2i]]** and **[[Goal-Directed Perfusion]]**.
- **Strictly Limited by Reservoir Volume:** Unlike **[[Modified Ultrafiltration|MUF]]**, CUF can only remove volume available above the safe minimum level of the **[[Hard-Shell Venous Reservoir]]** (and **[[Level Sensor]]**). Never over-drain the reservoir during CUF, as low reservoir volume risks **[[Massive Air Embolism]]**.
- **Does Not Lower Plasma $[\text{K}^+]$ Alone:** Because CUF removes plasma water and $\text{K}^+$ in equal proportion (isosmolar filtrate), net *total body* $\text{K}^+$ decreases, but serum $[\text{K}^+]$ remains essentially unchanged. To actively lower **[[Severe Hyperkalemia on CPB]]**, pair ultrafiltration with $\text{K}^+$-free balanced crystalloid replacement (**[[Zero-Balance Ultrafiltration|ZBUF]]**).
- **Anticoagulation & Drug Monitoring:** Although **[[Unfractionated Heparin]]** has a molecular weight of $3\text{--}30\text{ kDa}$, its strong negative charge and high plasma protein binding (e.g., to [[Antithrombin III]], $58\text{ kDa}$) yield an effective sieving coefficient **$S \approx 0$** (clinically negligible direct clearance in ultrafiltrate; pure CUF actually concentrates circulating heparin/proteins as plasma water is removed). Continue routine **[[Activated Clotting Time|ACT]]** monitoring to account for time-dependent heparin metabolism and volume shifts, and recognize that small unbound water-soluble drugs (e.g., [[Tranexamic Acid]], antibiotics) *are* cleared.
- **Inspect Effluent Continuously & Avoid Over-Filtration:** Pink or red-tinged effluent indicates **fiber rupture** (blood leak) or severe **[[Hemolysis on CPB]]**—clamp and isolate the hemoconcentrator immediately. Excessive CUF volume ($> 30\text{--}40\text{ mL/kg}$ or aggressive volume depletion) has been linked to higher rates of postoperative **[[Acute Kidney Injury on CPB]]**; titrate conservatively to clinical volume status and target hematocrit.
