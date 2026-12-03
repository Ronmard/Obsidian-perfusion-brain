---
domain: physiology
tags:
  - perfusion
  - abcp
  - sirs
  - hemodilution
  - inflammation
  - cpb
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Day JRS, Taylor KM. The systemic inflammatory response syndrome and cardiopulmonary bypass. Int J Surg. 2005;3(2):129-140."
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
---

# Cardiopulmonary Bypass SIRS & Hemodilution

## Overview
- **CPB-Induced [[Systemic Inflammatory Response Syndrome]] (SIRS):** Complex humoral and cellular inflammatory cascade triggered by blood contact with non-endothelialized foreign surfaces ([[Hollow-Fiber Membrane Oxygenator]], tubing), mechanical shear stress, surgical trauma, ischemia-reperfusion injury, and splanchnic hypoperfusion/endotoxin translocation.
  - **Contact activation:** Factor XII $\rightarrow$ XIIa initiates the intrinsic [[Coagulation Cascade]], kallikrein–kinin system (bradykinin $\rightarrow$ vasodilation and capillary permeability), and [[Fibrinolysis]].
  - **Complement activation:** Predominantly via the **alternative pathway** ($C3a$, $C5a$, $C5b\text{-}9$ membrane attack complex) upon circuit contact; the **classical pathway** ($C4a$) surges post-CPB when [[Protamine Sulfate]]–[[Unfractionated Heparin]] complexes form.
  - **Cellular & cytokine amplification:** Neutrophil/monocyte activation and endothelial upregulation (ICAM-1, VCAM-1, P/E-selectins) release TNF-$\alpha$, IL-1$\beta$, IL-6, IL-8, reactive oxygen species (ROS), and inducible nitric oxide synthase (iNOS), driving capillary leak, interstitial edema, [[Vasoplegic Syndrome]], ARDS, and [[Acute Kidney Injury on CPB]].
- **Hemodilution on CPB:** Acute reduction in hematocrit, plasma proteins, and coagulation factors upon mixing patient blood volume (PBV) with crystalloid/colloid [[Circuit Priming and Debubbling]] volume and cardioplegia.
  - **Controlled benefits:** Decreases blood viscosity (counteracting hypothermia-induced hyperviscosity per [[Hypothermia Physiology]]), improves microvascular perfusion, reduces RBC shear/[[Hemolysis on CPB]], and conserves autologous red cell mass.
  - **Excessive harms:** Lowers $C_aO_2$ and [[DO2i]], dilutes platelets and coagulation factors (including [[Antithrombin III]]), and reduces plasma colloid osmotic pressure (COP), compounding SIRS-mediated interstitial edema via Starling forces.

## Clinical Targets & Formulas
- **Predicted Dilutional Hematocrit on CPB ($\text{Hct}_{\text{CPB}}$):**
  $$\text{Hct}_{\text{CPB}} = \frac{\text{PBV} \times \text{Hct}_{\text{pre}}}{\text{PBV} + \text{PV}}$$
  - Where $\text{PBV}$ = estimated patient blood volume ($\approx 65\text{ mL/kg}$ adult female, $70\text{--}75\text{ mL/kg}$ adult male, $80\text{--}85\text{ mL/kg}$ neonate/infant) and $\text{PV}$ = total asanguineous circuit prime volume (typically $800\text{--}1,500\text{ mL}$ in adults; reduced to $400\text{--}700\text{ mL}$ with miniaturized circuits or RAP).
- **Red Cell Mass Needed for Target Hct (Pediatric / Blood Prime Calculation):**
  $$\text{PRBC Volume (mL)} = \frac{\text{Hct}_{\text{target}} \times (\text{PBV} + \text{PV}) - (\text{PBV} \times \text{Hct}_{\text{pre}})}{\text{Hct}_{\text{PRBC}}}$$
  - Typical packed RBC unit $\text{Hct}_{\text{PRBC}} \approx 60\text{--}70\%$ (0.60–0.70); assumes PRBCs replace an equal volume of clear crystalloid prime (net-zero change in total prime volume $\text{PV}$).
- **Clinical Thresholds:**
  - **Nadir Hct / Hb on CPB:** Maintain $\text{Hct} \ge 21\text{--}24\%$ ($\text{Hb} \ge 7.0\text{--}8.0\text{ g/dL}$) and defend [[DO2i]] $\ge 280\text{ mL/min/m}^2$ ([[Goal-Directed Perfusion (DO2i)]]); nadir $\text{Hct} < 21\%$ independently increases AKI, stroke, and mortality.
  - **Plasma Colloid Osmotic Pressure (COP):** Normal $24\text{--}28\text{ mmHg}$; maintain $\ge 15\text{--}18\text{ mmHg}$ on CPB (falling $< 15\text{ mmHg}$ accelerates pulmonary and cerebral edema).
  - **[[Vasoplegic Syndrome]] Criteria (SIRS-driven):** $\text{MAP} < 60\text{--}65\text{ mmHg}$, $\text{CI} > 2.2\text{ L/min/m}^2$, $\text{SVR} < 800\text{ dyn}\cdot\text{s}\cdot\text{cm}^{-5}$ despite escalating [[Norepinephrine]]/[[Vasopressin]] (see [[Refractory Vasoplegia Algorithm]]).

## Pearls & Pitfalls
- **Prime reduction is first-line blood conservation:** Use [[Retrograde Autologous Priming]] (RAP), [[Venous Antegrade Priming]] (VAP), minimized tubing lengths, and [[Acute Normovolemic Hemodilution]] (ANH) to limit crystalloid hemodilution before resorting to allogeneic PRBCs (STS/SCA/AmSECT/SABM Class I).
- **Ultrafiltration targets both edema and cytokines:** [[Conventional Ultrafiltration]] (CUF) concentrates Hct/COP during CPB; [[Zero-Balance Ultrafiltration]] (ZBUF) and pediatric [[Modified Ultrafiltration]] (MUF) clear low-molecular-weight inflammatory mediators ($C3a$, $C5a$, IL-6, TNF-$\alpha$) and reverse post-CPB tissue edema.
- **Biocompatibility & suction management:** [[Biocompatible Circuit Coatings]] (heparin-bonded, phosphorylcholine, poly-2-methoxyethylacrylate) attenuate complement and platelet activation; minimizing cardiotomy suction (blood–air interface) and processing shed mediastinal blood via [[Autotransfusion Cell Saver]] markedly lowers SIRS and lipid microemboli.
- **Protamine triggers the second inflammatory wave:** Heparin–[[Protamine Sulfate]] complexes activate the classical complement pathway ($C4a$, $C5a$), releasing thromboxane $A_2$ and histamine—administer slowly via peripheral/central line while monitoring for [[Protamine Reaction Algorithm]] (pulmonary vasoconstriction and systemic hypotension).
- **[[Corticosteroids on CPB]] are not routine:** Large RCTs (DECS, SIRS trials) showed prophylactic high-dose steroids blunt cytokine levels but do not reduce major mortality/morbidity and increase postoperative hyperglycemia and infection risk; reserve for specific indications or pediatric protocols.
