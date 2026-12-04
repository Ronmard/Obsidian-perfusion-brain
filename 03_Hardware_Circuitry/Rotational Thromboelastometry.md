---
domain: hardware
tags:
  - perfusion
  - abcp
  - rotem
  - viscoelastic-testing
  - coagulation-monitoring
  - transfusion
  - point-of-care
  - hardware
status: verified
sources:
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Görlinger et al., ROTEM-Guided Hemostatic Management in Cardiac Surgery (Anesthesiology / JCVA)"
  - "Werfen ROTEM delta / ROTEM sigma Reference Manual"
---

# Rotational Thromboelastometry

## Overview
- **Point-of-care whole-blood viscoelastic hemostatic analyzer (ROTEM)** that evaluates clot initiation, fibrin polymerization kinetics, maximum clot firmness, and [[Fibrinolysis|fibrinolysis]] across four simultaneous, pathway-specific channels to guide targeted blood-product and factor therapy in cardiac surgery.
- **Mechanical & Optical Operating Principle:**
  - Unlike classic [[Thromboelastography|TEG 5000]] (where the cup rotates), in **ROTEM** (delta & automated cartridge-based **ROTEM sigma**), the **cup remains stationary** at $37^\circ\text{C}$ and a **ball-bearing-stabilized pin oscillates** through $4.75^\circ$ every $6\text{ s}$ ($10\text{ cycles/min}$).
  - As fibrin-platelet strands form between the pin and cup wall, mechanical impedance restricts pin rotation; an **optical LED/mirror detector** converts this angular restriction into a real-time **temogram** (amplitude in $\text{mm}$ vs. time in $\text{s}/\text{min}$). Ball-bearing pin stabilization makes ROTEM highly resistant to benchtop vibration.
- **Five Standard ROTEM Assays (Multi-Channel Differential Diagnosis):**
  - **EXTEM:** Activated by **recombinant tissue factor** (extrinsic pathway); contains polybrene to neutralize heparin up to $\approx 5\text{ U/mL}$. Rapidly assesses extrinsic factors, platelets, fibrinogen, and lysis.
  - **INTEM:** Activated by **ellagic acid + phospholipids** (intrinsic pathway); sensitive to [[Unfractionated Heparin]] and intrinsic factors (XII, XI, IX, VIII).
  - **HEPTEM:** Identical to INTEM **plus lyophilized heparinase**; comparing **INTEM CT vs. HEPTEM CT** specifically isolates residual [[Unfractionated Heparin]] / heparin rebound (and permits on-CPB testing during rewarming).
  - **FIBTEM:** EXTEM tissue factor **plus cytochalasin D** (inhibits platelet actin polymerization) to isolate **pure fibrin/fibrinogen clot firmness** ($\text{A5}_{\text{FIBTEM}}$, $\text{A10}_{\text{FIBTEM}}$, $\text{MCF}_{\text{FIBTEM}}$).
  - **APTEM:** EXTEM tissue factor **plus aprotinin / tranexamic acid**; confirms **hyperfibrinolysis** when clot lysis seen on EXTEM disappears on APTEM.

## Clinical Targets & Formulas
- **Key ROTEM Parameters, Normal Reference Ranges, & Cardiac Surgery Transfusion Triggers:**
  | Parameter | Physiological Meaning | Normal Range | Cardiac Surgery Intervention Threshold |
  | :--- | :--- | :--- | :--- |
  | **$\text{CT}$ (Clotting Time)** | Time from start to $2\text{ mm}$ amplitude (clotting factor initiation; analogous to TEG $R$) | **EXTEM:** $38\text{--}79\text{ s}$<br>**INTEM:** $100\text{--}240\text{ s}$ | **EXTEM $\text{CT} > 80\text{--}100\text{ s}$** (with normal FIBTEM): **FFP** or **[[Prothrombin Complex Concentrate]]**.<br>**INTEM $\text{CT} > 240\text{ s}$ & $\text{INTEM CT} / \text{HEPTEM CT} > 1.25$**: **[[Protamine Sulfate]]** (residual heparin). |
  | **$\text{CFT}$ (Clot Formation Time)** | Time from $2\text{ mm}$ to $20\text{ mm}$ amplitude (fibrin kinetics; analogous to TEG $K$) | **EXTEM:** $34\text{--}159\text{ s}$<br>**INTEM:** $30\text{--}110\text{ s}$ | Prolonged $\text{CFT}$ reflects fibrinogen or platelet deficit; cross-check **FIBTEM** first. |
  | **$\alpha$-Angle** | Tangent angle at $2\text{ mm}$ amplitude (fibrin polymerization rate) | **EXTEM:** $63^\circ\text{--}83^\circ$<br>**INTEM:** $70^\circ\text{--}83^\circ$ | Reduced $\alpha$-angle: evaluate **FIBTEM** for hypofibrinogenemia. |
  | **$\text{A5} / \text{A10}$** | Clot amplitude at **$5\text{ min}$** or **$10\text{ min}$** after $\text{CT}$ (validated early predictor of $\text{MCF}$) | **FIBTEM A10:** $7\text{--}23\text{ mm}$<br>**EXTEM A10:** $43\text{--}65\text{ mm}$ | **FIBTEM $\text{A10} < 8\text{--}10\text{ mm}$** (or $\text{A5} < 6\text{--}8\text{ mm}$): **Cryoprecipitate** or **[[Fibrinogen Concentrate]]**.<br>**EXTEM $\text{A10} < 40\text{ mm}$** with **normal FIBTEM**: **Platelets**. |
  | **$\text{MCF}$ (Maximum Clot Firmness)** | Peak clot strength ($\text{mm}$; analogous to TEG $\text{MA}$) | **EXTEM:** $50\text{--}72\text{ mm}$<br>**FIBTEM:** $9\text{--}25\text{ mm}$ | **FIBTEM $\text{MCF} < 8\text{--}10\text{ mm}$** $\rightarrow$ fibrinogen; **EXTEM $\text{MCF} < 50\text{ mm}$** with normal FIBTEM $\rightarrow$ platelets. |
  | **$\text{LI30} / \text{ML}$** | Lysis Index at $30\text{ min}$ (% of $\text{MCF}$ remaining) / Maximum Lysis (% reduction from $\text{MCF}$) | **$\text{LI30} > 94\%$**<br>**$\text{ML} < 15\%$** | **$\text{ML} > 15\%$** (or $\text{LI30} < 85\%$) improved on APTEM: **[[Tranexamic Acid]]** or **[[Aminocaproic Acid]]**. |
- **Platelet Contribution to Clot Elasticity ($\text{MCE}_{\text{platelet}}$):**
  $$\text{MCE} = \frac{100 \times \text{MCF}}{100 - \text{MCF}}$$
  $$\text{MCE}_{\text{platelet}} = \text{MCE}_{\text{EXTEM}} - \text{MCE}_{\text{FIBTEM}}$$
  - Isolates true platelet mechanical contribution independent of plasma fibrinogen concentration.
- **FIBTEM-Guided [[Fibrinogen Concentrate]] Dosing Formula:**
  $$\text{Fibrinogen Dose (g)} = \frac{\text{Target FIBTEM MCF (mm)} - \text{Measured FIBTEM MCF (mm)}}{140} \times \text{Weight (kg)}$$
  - Rule of thumb: roughly **$0.5\text{ g}$ fibrinogen in a $70\text{ kg}$ adult ($\approx 6\text{--}7\text{ mg/kg}$)** raises FIBTEM $\text{MCF}$ by **$\approx 1\text{ mm}$** (so **$25\text{--}50\text{ mg/kg}$** raises FIBTEM $\text{MCF}$ by $\approx 4\text{--}8\text{ mm}$).

## Pearls & Pitfalls
- **Treat Fibrinogen Before Platelets or Factors (A5/A10 Speed Advantage):** Severe hypofibrinogenemia ($\text{FIBTEM A10} < 6\text{ mm}$) artificially prolongs **EXTEM $\text{CT}$** and lowers **EXTEM $\text{A10/MCF}$** even when clotting factors and platelets are adequate—always check **FIBTEM $\text{A5/A10}$** first (available within $5\text{--}10\text{ min}$) before ordering FFP or platelets.
- **HEPTEM vs. INTEM for Residual Heparin & Protamine Overdose:**
  - **$\text{INTEM CT} \gg \text{HEPTEM CT}$** ($\text{ratio} > 1.25$) = **residual [[Unfractionated Heparin]]** $\rightarrow$ give targeted **[[Protamine Sulfate]]**.
  - **Both $\text{INTEM CT}$ AND $\text{HEPTEM CT}$ prolonged** (especially after high protamine doses) = **[[Protamine Sulfate]] overdose** or intrinsic factor deficiency $\rightarrow$ do **NOT** give more protamine!
- **On-Bypass Predictive Testing (A5/A10 During Rewarming):** Drawing a ROTEM panel (FIBTEM + EXTEM + HEPTEM) during rewarming on CPB (after $\ge 35^\circ\text{C}$) provides actionable fibrinogen and platelet targets before separation, shortening post-bypass hemostasis time (note: polybrene in EXTEM/FIBTEM neutralizes up to $\approx 5\text{ U/mL}$ heparin, so very high heparin levels may still prolong EXTEM CT on CPB).
- **Same Blind Spots as [[Thromboelastography|TEG]]:** ROTEM operates at **$37^\circ\text{C}$** (masks hypothermic coagulopathy), recalcifies citrated blood (masks in-vivo hypocalcemia), and is **insensitive to aspirin, $P2Y_{12}$ inhibitors, and von Willebrand disease** (unless paired with impedance aggregometry such as Multiplate or ROTEM platelet).
- **Never Treat a Tracing Without Clinical Bleeding:** Per STS/SCA/AmSECT/SABM guidelines, ROTEM-guided transfusion algorithms should only be triggered in the presence of **active microvascular bleeding**—abnormal lab values in a clinically dry surgical field do not warrant prophylactic blood product transfusion.
