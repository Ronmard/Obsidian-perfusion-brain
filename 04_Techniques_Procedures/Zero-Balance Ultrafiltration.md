---
domain: technique
tags:
  - perfusion
  - abcp
  - zbuf
  - ultrafiltration
  - hyperkalemia
  - sirs
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Journois et al., High-Volume, Zero-Balanced Hemofiltration to Reduce Delayed Inflammatory Response to Cardiopulmonary Bypass in Children (Anesthesiology, 1996)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "EACTS/EACTA/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery (Eur J Cardiothorac Surg, 2019)"
---

# Zero-Balance Ultrafiltration

## Overview
- Intraoperative convective blood-washing technique performed **during CPB** in which plasma water and low-to-middle-molecular-weight solutes are continuously removed across a **[[Hemoconcentrator]]** while simultaneously infusing an **equal volume ($1:1$)** of sterile crystalloid replacement solution into the **[[Hard-Shell Venous Reservoir]]**, maintaining **zero net fluid balance**.
- **Primary Clinical Indications:**
  - **Rapid Treatment of [[Severe Hyperkalemia on CPB]]:** Using $\text{K}^+$-free replacement fluid rapidly clears excess extracellular $\text{K}^+$ (e.g., after high-potassium cardioplegia, ESRD/dialysis-dependent patients, or massive banked-RBC transfusion) without depleting venous reservoir volume.
  - **Correction of Acid-Base & Metabolic Derangements:** Clears lactate, uremic toxins (BUN, creatinine), and excess chloride while replenishing physiological bicarbonate (**[[Strong Ion Difference]]**, **[[Potassium Homeostasis]]**).
  - **Attenuation of [[Systemic Inflammatory Response Syndrome|SIRS on CPB]]:** Convectively clears circulating pro-inflammatory mediators below the membrane molecular weight cutoff ($\approx 20\text{--}65\text{ kDa}$, including TNF-$\alpha$, IL-1$\beta$, IL-6, IL-8, C3a, and C5a), improving post-CPB pulmonary compliance and oxygenation—particularly effective in **[[Pediatric and Neonatal CPB]]** and prolonged adult bypass runs.
- **Key Advantage Over [[Conventional Ultrafiltration|CUF]]:**
  - Because every milliliter filtered is replaced $1:1$, ZBUF is **not limited by excess venous reservoir volume** and can be performed safely even when reservoir volume is near the **[[Level Sensor]]** floor.

## Clinical Targets & Formulas
- **Zero-Balance Mass Conservation:**
  $$V_{\text{replacement}} = V_{\text{ultrafiltrate}} \implies \Delta V_{\text{net}} = 0$$
- **First-Order Solute Washout Approximation (for freely filtered solutes, Sieving Coefficient $S \approx 1$):**
  $$C(t) = C_0 \, e^{-\frac{V_{\text{UF}}}{V_{\text{total}}}}$$
  - Exchanging **1 full circulating volume** ($V_{\text{UF}} = V_{\text{total}}$) with solute-free replacement fluid reduces plasma concentration of a freely filtered solute by **$\approx 63\%$** ($1 - e^{-1}$), though intracellular $\text{K}^+$ equilibration blunts the observed drop in serum $[\text{K}^+]$.
- **Operating Parameters & Exchange Volumes:**
  - **Adults:** **$1\text{--}3\text{ L}$** total exchange (typically **$30\text{--}60\text{ mL/kg}$**; up to $4\text{--}6\text{ L}$ in ESRD or refractory hyperkalemia) at **$50\text{--}100\text{ mL/min}$** ultrafiltrate rate.
  - **Pediatrics:** **$50\text{--}100\text{ mL/kg}$** (often $1\text{--}2$ blood volumes), commonly initiated during the **[[Rewarming Protocol]]** and followed by **[[Modified Ultrafiltration|MUF]]**.
  - **Hemoconcentrator Blood Flow & TMP:** Blood flow **$200\text{--}500\text{ mL/min}$**; target **$\text{TMP} = 100\text{--}300\text{ mmHg}$** (strict maximum **$\le 500\text{ mmHg}$**).
- **Replacement Fluid Selection:**
  - **For Hyperkalemia ($\text{K}^+$-Free):** Commercial $\text{K}^+$-free CRRT/hemofiltration solution (physiologic $\text{Na}^+$, $\text{HCO}_3^-$, $\text{Ca}^{2+}$, $\text{Mg}^{2+}$) **or** $0.9\%\text{ NaCl}$ buffered with **$25\text{--}50\text{ mEq/L}$ [[Sodium Bicarbonate]]**.
  - **For Normokalemic Cytokine Washout:** Balanced physiological crystalloid (e.g., Plasma-Lyte A or balanced salt solution with $[\text{K}^+] \approx 4\text{--}5\text{ mEq/L}$) to prevent iatrogenic hypokalemia.

## Pearls & Pitfalls
- **Prevent Hyperchloremic Acidosis & Ionized Electrolyte Depletion:** High-volume ZBUF using *unbuffered* $0.9\%\text{ NaCl}$ ($[\text{Cl}^-] = 154\text{ mEq/L}$, $\text{SID} = 0$) induces severe hyperchloremic metabolic acidosis (**[[Strong Ion Difference]]**) and strips ionized **[[Calcium Homeostasis|Ca$^{2+}$]]** and **[[Magnesium Sulfate|Mg$^{2+}$]]** from plasma. Always buffer saline with **[[Sodium Bicarbonate]]** (or use balanced hemofiltration fluid) and replace $\text{Ca}^{2+}$/$\text{Mg}^{2+}$ per serial blood gases.
- **Anticoagulation & Drug Washout:** High-volume ZBUF ($> 2\text{--}3\text{ L}$) convectively clears small, unbound water-soluble agents (e.g., **[[Tranexamic Acid]]**, antibiotics, anesthetic adjuncts). By contrast, **[[Unfractionated Heparin]]** (strongly negatively charged and bound to [[Antithrombin III]]/plasma proteins) has a sieving coefficient **$S \approx 0$** with clinically negligible direct ultrafiltrate loss—still recheck **[[Activated Clotting Time|ACT]]** routinely during and after ZBUF to track time-dependent heparin metabolism and volume shifts.
- **Compensate for Internal Arteriovenous Shunt Flow:** When fed from the post-oxygenator arterial manifold and returning to the reservoir, the **[[Hemoconcentrator]]** diverts **$200\text{--}500\text{ mL/min}$** away from the patient—increase total arterial pump flow accordingly (or verify distal patient flow) to protect **[[DO2i]]**.
- **Anticipate Post-ZBUF Potassium Rebound:** Because $98\%$ of total body $\text{K}^+$ is intracellular, serum $[\text{K}^+]$ commonly rebounds by **$0.3\text{--}0.8\text{ mEq/L}$** shortly after ZBUF ends; aim for a post-ZBUF $[\text{K}^+]$ of **$4.0\text{--}4.5\text{ mEq/L}$** and confirm on a repeat ABG before **[[Weaning and Separation from CPB]]**.
- **No Net Hemoconcentration Alone:** Pure $1:1$ ZBUF does **not** raise hematocrit; if hemoconcentration is also required, transition to net-negative **[[Conventional Ultrafiltration|CUF]]** (when reservoir volume allows) or post-CPB **[[Modified Ultrafiltration|MUF]]**.
