---
domain: physiology
tags:
  - perfusion
  - abcp
  - coagulation
  - hemostasis
  - diagnostics
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Shore-Lesserson L, et al. STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass. Ann Thorac Surg. 2018;105(2):650-662."
---

# Intrinsic and Extrinsic Pathways

## Overview
- The **Intrinsic and Extrinsic Pathways** are the two classical initiation arms of the [[Coagulation Cascade]] that converge on Factor X activation (the **Common Pathway**: Factors X, V, II, I, and XIII) to generate thrombin and fibrin.
- **Intrinsic (Contact Activation) Pathway — Factors XII, XI, IX, VIII (+ Prekallikrein, HMWK):**
  - Triggered when blood contacts negatively charged artificial surfaces (CPB tubing, [[Hollow-Fiber Membrane Oxygenator]], [[Hard-Shell Venous Reservoir]]) or laboratory activators (kaolin, celite, glass).
  - Factor XII $\to$ XIIa (with prekallikrein/HMWK) activates Factor XI $\to$ XIa, which activates Factor IX $\to$ IXa; IXa complexes with cofactor VIIIa, $Ca^{2+}$, and platelet phospholipid (intrinsic tenase) to activate Factor X $\to$ Xa.
  - Contact activation also cleaves HMWK to bradykinin and activates complement/neutrophils, directly linking CPB circuitry to [[Systemic Inflammatory Response Syndrome]] and [[Vasoplegic Syndrome]].
  - Monitored by **aPTT**, **[[Activated Clotting Time]] (ACT)**, and **INTEM** ([[Rotational Thromboelastometry]]).
- **Extrinsic (Tissue Factor) Pathway — Tissue Factor (Factor III) & Factor VII:**
  - Triggered by vascular/pericardial surgical trauma exposing membrane-bound **Tissue Factor (TF)** to circulating Factor VII/VIIa, forming the **TF–VIIa–$Ca^{2+}$** (extrinsic tenase) complex that rapidly activates Factor X $\to$ Xa (and Factor IX $\to$ IXa via the Josso loop).
  - Recognized as the dominant physiological trigger of in vivo hemostasis and the major source of thrombin generation in **cardiotomy suction blood** returned from the surgical field.
  - Monitored by **PT / INR** and **EXTEM** ([[Rotational Thromboelastometry]]).

## Clinical Targets & Formulas
- **Sequential Pathway Maps:**
  - **Intrinsic Pathway:**
    $$\text{Surface Contact} \xrightarrow{\text{PK, HMWK}} XIIa \to XIa \xrightarrow{Ca^{2+}} IXa \xrightarrow{+ VIIIa + Ca^{2+} + \text{PL}} Xa$$
  - **Extrinsic Pathway:**
    $$\text{Tissue Factor (III)} + VIIa \xrightarrow{Ca^{2+}} Xa \quad (\text{and } IX \to IXa)$$
  - **Common Pathway Convergence:**
    $$Xa + Va + Ca^{2+} + \text{PL} \to IIa\text{ (Thrombin)} \to \text{Fibrinogen (I)} \to \text{Fibrin} \xrightarrow{XIIIa} \text{Cross-Linked Clot}$$
- **INR Calculation (Extrinsic Pathway Standardization):**
  $$\text{INR} = \left(\frac{\text{PT}_{\text{patient}}}{\text{PT}_{\text{mean normal}}}\right)^{\text{ISI}}$$
  - Where $\text{ISI}$ is the International Sensitivity Index of the thromboplastin reagent.
- **Reference Ranges & Perfusion Thresholds:**
  - **aPTT (Intrinsic + Common):** Normal $25\text{--}35\text{ s}$; [[VA-ECMO Management and Weaning]] / [[ECMO Anticoagulation Management]] heparin target typically $50\text{--}70\text{ s}$ ($1.5\text{--}2.0\times$ baseline) depending on institutional protocol.
  - **[[Activated Clotting Time]] (ACT — Intrinsic + Common):** Normal $80\text{--}120\text{ s}$; full CPB target $\ge 480\text{ s}$; [[Unfractionated Heparin]] inhibits intrinsic/common proteases (IIa, Xa, IXa, XIa, XIIa) via [[Antithrombin III]].
  - **PT / INR (Extrinsic + Common):** Normal PT $11\text{--}13.5\text{ s}$, INR $0.8\text{--}1.2$; post-CPB coagulopathy threshold INR $> 1.5$ with active bleeding warrants FFP or [[Prothrombin Complex Concentrate]].
  - **ROTEM Pathway Discrimination:**
    - **INTEM CT** (normal $100\text{--}240\text{ s}$): Intrinsic pathway + heparin sensitivity; compare against **HEPTEM CT** to isolate residual heparin vs. intrinsic factor deficiency.
    - **EXTEM CT** (normal $38\text{--}79\text{ s}$): Extrinsic pathway; insensitive to therapeutic heparin concentrations up to $\sim 4\text{--}5\text{ U/mL}$ due to polybrene in reagent.

## Pearls & Pitfalls
- **Why cardiotomy suction drives massive thrombin generation:** Shed pericardial and mediastinal blood is rich in **Tissue Factor (extrinsic pathway)**, fibrin degradation products, and activated leukocytes; returning unwashed cardiotomy blood bypasses contact-pathway inhibition and fuels consumptive coagulopathy—use [[Autotransfusion Cell Saver]] when feasible, though excessive cell washing strips plasma clotting factors and platelets.
- **Heparin vs. Warfarin pathway effects:** [[Unfractionated Heparin]] predominantly prolongs **aPTT and ACT** (intrinsic/common via [[Antithrombin III]]-mediated IIa/Xa/IXa inhibition), whereas warfarin depletes Vitamin K-dependent factors (II, VII, IX, X) and prolongs **PT/INR** first because Factor VII (extrinsic) has the shortest half-life ($3\text{--}6\text{ h}$).
- **Direct Thrombin Inhibitors ([[Bivalirudin]], [[Argatroban]]):** Act directly on thrombin (IIa) in the **common pathway** independent of [[Antithrombin III]]; they prolong ACT, aPTT, and PT/INR, and show a flattening (non-linear) ACT dose-response at high concentrations.
- **Contact factor (XII, PK, HMWK) deficiency:** Prolongs intrinsic assays (aPTT, ACT) dramatically **without** increasing surgical bleeding risk, because in vivo hemostasis is initiated by the extrinsic TF–VIIa pathway.
- **Protamine overdose paradox:** Excess [[Protamine Sulfate]] (ratios $> 1.3\text{--}1.5\text{ mg}$ per $100\text{ U}$ heparin) acts as an anticoagulant by inhibiting Factor V activation and platelet aggregation, paradoxically re-prolonging ACT and aPTT.
