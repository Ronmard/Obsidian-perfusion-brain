---
domain: physiology
tags:
  - perfusion
  - abcp
  - coagulation
  - hemostasis
  - anticoagulation
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hoffman M, Monroe DM. A cell-based model of hemostasis. Thromb Haemost. 2001;85(6):958-965."
  - "Shore-Lesserson L, et al. STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass. Ann Thorac Surg. 2018;105(2):650-662."
---

# Coagulation Cascade

## Overview
- The **Coagulation Cascade** is the sequential proteolytic activation of plasma serine protease zymogens culminating in thrombin (Factor IIa) generation and cross-linked fibrin clot formation (secondary hemostasis).
- **Classic Waterfall Model vs. Modern Cell-Based Model:**
  - **Classic Waterfall Model:** Separates activation into the [[Intrinsic and Extrinsic Pathways]] converging on the **Common Pathway** (Factor X $\to$ Xa, prothrombin II $\to$ thrombin IIa, fibrinogen I $\to$ fibrin Ia, cross-linked by Factor XIIIa). Useful for interpreting in vitro clotting assays (aPTT, PT/INR, [[Activated Clotting Time]]).
  - **Cell-Based Model (Hoffman & Monroe):** Describes in vivo hemostasis in three overlapping phases occurring on cell surfaces:
    1. **Initiation:** Vascular injury exposes tissue factor (TF) on subendothelial cells, binding Factor VIIa to generate small amounts of Xa and thrombin (IIa).
    2. **Amplification:** Trace thrombin activates platelets ([[Platelet Physiology and Dysfunction]]) and cofactors V, VIII, and XI on the platelet surface.
    3. **Propagation:** Tenase complex ($IXa\text{--}VIIIa\text{--}Ca^{2+}$) and prothrombinase complex ($Xa\text{--}Va\text{--}Ca^{2+}$) assemble on activated platelet phospholipid membranes, triggering a massive "thrombin burst" that converts fibrinogen to a stable fibrin mesh.
- **Natural Anticoagulant Regulation:**
  - **[[Antithrombin III]] (ATIII):** Primary endogenous serine protease inhibitor neutralizing thrombin (IIa) and Xa (potentiated $1000\text{--}4000\times$ by [[Unfractionated Heparin]]).
  - **Protein C / Protein S / Thrombomodulin:** Inactivates cofactors Va and VIIIa.
  - **Tissue Factor Pathway Inhibitor (TFPI):** Inhibits the TF–VIIa–Xa complex.
  - Balanced by [[Fibrinolysis]] (plasmin-mediated fibrin degradation).
- **CPB relevance:** Blood exposure to non-endothelialized circuit surfaces (contact activation via Factor XII) and surgical cardiotomy suction (tissue factor exposure) intensely activates both pathways and [[Systemic Inflammatory Response Syndrome]], requiring potent systemic anticoagulation ([[Unfractionated Heparin]] or [[Bivalirudin]]) and [[Biocompatible Circuit Coatings]].

## Clinical Targets & Formulas
- **Core Common Pathway Reactions:**
  $$\text{Prothrombin (II)} \xrightarrow{Xa + Va + Ca^{2+} + \text{PL}} \text{Thrombin (IIa)}$$
  $$\text{Fibrinogen (I)} \xrightarrow{\text{Thrombin (IIa)}} \text{Fibrin Monomer} \xrightarrow{XIIIa + Ca^{2+}} \text{Cross-Linked Fibrin Clot}$$
- **Vitamin K-Dependent Factors:** Factors **II, VII, IX, X** (and regulatory Proteins **C** and **S**) — replenished acutely with [[Prothrombin Complex Concentrate]] (PCC) or FFP.
- **Critical Lab & Viscoelastic Targets (Post-CPB Hemostasis):**
  - **[[Activated Clotting Time]] (ACT):** Baseline $80\text{--}120\text{ s}$; CPB target $\ge 480\text{ s}$ (kaolin/celite); post-[[Protamine Sulfate]] target within $\pm 10\%$ of baseline.
  - **Fibrinogen (Clauss):** Target $\ge 150\text{--}200\text{ mg/dL}$ during active bleeding (treat with cryoprecipitate or [[Fibrinogen Concentrate]]).
  - **Ionized Calcium ($Ca^{2+}$, Factor IV):** Maintain $1.1\text{--}1.3\text{ mmol/L}$ ([[Calcium Homeostasis]]); required for tenase, prothrombinase, and fibrin stabilization.
  - **Core Temperature:** $\ge 36.0^\circ\text{C}$ (each $1^\circ\text{C}$ below $35^\circ\text{C}$ decreases clotting factor enzymatic activity by $\sim 10\%$).
  - **[[Thromboelastography]] (TEG) / [[Rotational Thromboelastometry]] (ROTEM):**
    - Prolonged $R$ time (TEG) or $CT$ (INTEM/EXTEM) $\to$ factor deficiency or residual heparin (compare heparinase cup / HEPTEM).
    - Low $\alpha$-angle or $FIBTEM\text{ }A10 < 8\text{--}10\text{ mm}$ $\to$ hypofibrinogenemia.
    - Low $MA$ (TEG) or $MCF$ (EXTEM) $\to$ platelet/fibrinogen deficit.

## Pearls & Pitfalls
- **Thrombin generation persists despite therapeutic ACT:** Even with ACT $> 480\text{ s}$ on [[Unfractionated Heparin]], continuous subclinical thrombin generation occurs via cardiotomy suction (tissue factor) and contact activation, driving consumptive coagulopathy and [[Fibrinolysis]].
- **Factor VII has the shortest half-life ($3\text{--}6\text{ h}$):** Explains why PT/INR rises first in liver dysfunction, warfarin therapy, or early dilutional coagulopathy, and why [[Recombinant Factor VIIa]] is reserved for refractory life-threatening post-CPB hemorrhage.
- **Lethal Triad of Coagulopathy:** [[Hypothermia Physiology]] ($< 35^\circ\text{C}$), metabolic acidosis ($\text{pH} < 7.20$ impairs Factor VIIa/TF and prothrombinase activity by $> 50\%$), and hypocalcemia ($Ca^{2+} < 0.9\text{ mmol/L}$) cripple the cascade even when factor levels are normal.
- **Factor XII deficiency paradox:** Causes dramatic prolongation of aPTT and [[Activated Clotting Time]] in vitro without causing clinical bleeding in vivo—precludes standard ACT-guided heparin monitoring on CPB (use anti-Xa or [[Heparin Management System]] instead).
- **Dilutional coagulopathy on CPB:** Prime volume hemodilution drops clotting factor levels by $\sim 30\text{--}50\%$, though hemostasis generally remains intact until individual factors fall below $\sim 30\%$ of normal (fibrinogen is typically the first factor to reach critical deficiency).
