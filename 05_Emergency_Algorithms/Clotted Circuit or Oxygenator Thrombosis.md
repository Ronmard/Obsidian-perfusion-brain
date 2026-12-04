---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - thrombosis
  - oxygenator
  - anticoagulation
  - crisis-management
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Anticoagulation During Cardiopulmonary Bypass (2018)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Clotted Circuit or Oxygenator Thrombosis

## Overview
- **Clotted Circuit or Oxygenator Thrombosis** is the acute, progressive formation of fibrin-platelet thrombus within the **[[Hollow-Fiber Membrane Oxygenator]]** (or **[[Polymethylpentene Oxygenator|PMP oxygenator]]**), **[[Hard-Shell Venous Reservoir]]**, **[[Arterial Line Filter]]**, or tubing during **[[Initiation of Cardiopulmonary Bypass|CPB]]** (or **[[Veno-Arterial ECMO Circuit|ECMO]]**), leading to **catastrophic flow obstruction**, **gas-exchange failure**, **circuit rupture**, and **systemic thromboembolism**.
- **Primary Etiologies:**
  - **Inadequate Anticoagulation:** Missed/infiltrated **[[Unfractionated Heparin]]** bolus, unrecognized **[[Antithrombin III Deficiency & Heparin Resistance|heparin resistance]]**, or falsely elevated **[[Activated Clotting Time|ACT]]** (e.g., severe hypothermia, hemodilution, or thrombocytopenia masking low heparin concentration).
  - **Premature Procoagulant Exposure:** Turning on cardiotomy suckers after **[[Protamine Sulfate]]** administration has begun, or administering **[[Recombinant Factor VIIa]]** / **[[Prothrombin Complex Concentrate|PCC]]** prior to complete separation from CPB.
  - **Stasis During Direct Thrombin Inhibitor Use:** Stagnant blood in the reservoir, cardioplegia circuit, or clamped limbs during **[[Bivalirudin]]** anticoagulation (local enzymatic cleavage by thrombin).
  - **Pathologic Hypercoagulability:** **[[Heparin-Induced Thrombocytopenia|HIT]]**, **cold agglutinins** (hemolysis/agglutination upon cooling), antiphospholipid syndrome, or prolonged low-flow states.
- **Early Recognition & Diagnostic Signs:**
  - **Rising Transmembrane Pressure Gradient ($\Delta P_{\text{oxy}}$):** Pre-oxygenator pressure ($P_{\text{pre}}$) climbs sharply while post-oxygenator arterial line pressure ($P_{\text{post}}$) stays normal or drops.
  - **Impaired Gas Exchange:** Declining post-oxygenator $\text{PaO}_2$ despite $\text{FiO}_2 = 1.0$, rising $\text{PaCO}_2$ despite high sweep gas flow, and falling **[[SvO2]]** / **[[Cerebral Oximetry|NIRS]]**.
  - **Visual & Laboratory Clues:** Dark/immobile clot or fibrin strands in the cardiotomy filter, oxygenator header, or arterial filter; sudden **[[Hemolysis on CPB]]** (pink/red urine, elevated plasma-free Hb); rapidly falling platelet count and fibrinogen with rising D-dimer.
- **Immediate Crisis Management Algorithm:**
  1. **Announce Emergency & Summon Help Immediately:** Alert surgeon and anesthesiologist (*"Suspected oxygenator/circuit thrombosis — transmembrane gradient rising to $X\text{ mmHg}$"*); call immediately for a **second perfusionist** and a **backup primed oxygenator/circuit**.
  2. **Assess Weanability Immediately:** Ask surgeon and anesthesiologist if the patient can be **safely weaned and separated from CPB immediately** (if surgical repair is complete or near-complete, resume ventilation, support with inotropes, and separate rather than performing an emergent changeout).
  3. **Verify & Escalate Anticoagulation (Without Delay):**
     - Draw immediate **[[Activated Clotting Time|ACT]]** (and **[[Heparin Management System|HMS]]** heparin concentration if available).
     - If inadequate heparinization is possible, immediately give a rescue **[[Unfractionated Heparin]]** bolus ($100\text{--}300\text{ U/kg}$ IV/pump) and consider **[[Antithrombin III Concentrate]]** ($500\text{--}1000\text{ IU}$) or FFP if **[[Heparin Resistance Management Algorithm|heparin resistance]]** is suspected.
     - If **cold agglutinins** are suspected (clotting triggered by cooling), **immediately warm** the blood and circuit to normothermia.
  4. **Protect the Patient & Prevent Embolization:**
     - **Do NOT force high pump RPMs** against a rising $P_{\text{pre}}$ (risks tubing blow-off, heat-exchanger/fiber rupture, and distal clot embolization).
     - Reduce arterial flow just enough to keep $P_{\text{pre}} < 300\text{--}350\text{ mmHg}$ while still maintaining perfusion; **cool the patient** if time/flow permits (unless cold agglutinins!) to lower **[[VO2i]]** (**[[Q10 Temperature Coefficient]]**).
     - Notify anesthesiologist to prepare for brief circulatory arrest (ventilate if heart ejecting, neuroprotective adjuncts, Trendelenburg).
  5. **Execute Emergent Changeout:**
     - If thrombosis is isolated to the oxygenator, execute **[[Oxygenator Failure and Changeout]]** (splice in a pre-primed, de-aired backup oxygenator).
     - If clot involves the **[[Hard-Shell Venous Reservoir]]**, pump raceway, or tubing extensively, perform a **complete circuit changeout** using a newly primed backup CPB circuit (never reuse clotted reservoir blood).
     - Discard all clotted components, verify therapeutic **[[Activated Clotting Time|ACT]]** ($\ge 480\text{ s}$) on the new circuit, de-air meticulously, and resume **[[Goal-Directed Perfusion|GDP]]**.

## Clinical Targets & Formulas
- **Transmembrane Pressure Gradient ($\Delta P_{\text{oxy}}$):**
  $$\Delta P_{\text{oxy}} = P_{\text{pre-oxy}} - P_{\text{post-oxy}}$$
  - **Normal baseline:** Typically **$30\text{--}100\text{ mmHg}$** at full adult flow (device- and hematocrit-dependent).
  - **Action / Warning Threshold:** $\Delta P_{\text{oxy}}$ increasing **$> 50\text{--}100\%$ above baseline** at constant flow, **$\Delta P_{\text{oxy}} > 150\text{--}200\text{ mmHg}$**, or **$P_{\text{pre-oxy}} > 300\text{--}350\text{ mmHg}$**.
- **Flow-Normalized Oxygenator Resistance ($R_{\text{oxy}}$):**
  $$R_{\text{oxy}} = \frac{P_{\text{pre-oxy}} - P_{\text{post-oxy}}}{Q_{\text{pump}}}$$
  - Tracking $R_{\text{oxy}}$ ($\text{mmHg}\cdot\text{min/L}$) detects early progressive thrombosis even when pump flow ($Q_{\text{pump}}$) is being reduced.
- **Gas-Exchange Failure Criteria:**
  - Post-oxygenator **$\text{PaO}_2 < 150\text{--}200\text{ mmHg}$** on $\text{FiO}_2 = 1.0$ (after ruling out **[[Oxygenator Gas Supply Failure]]**).
  - Rising **$\text{PaCO}_2 > 45\text{--}50\text{ mmHg}$** despite maximal sweep gas flow.
- **Anticoagulation Targets:**
  - **[[Activated Clotting Time|ACT]]:** **$\ge 480\text{ s}$** (or $\ge 400\text{ s}$ with biocompatible coated circuits per institutional protocol) and whole-blood heparin concentration **$\ge 3.0\text{--}4.0\text{ U/mL}$** via **[[Heparin Management System|HMS]]**.

## Pearls & Pitfalls
- **Turn Off Cardiotomy Suckers BEFORE Protamine Starts:** Aspirating **[[Protamine Sulfate]]**-neutralized blood into the venous reservoir is the most common preventable cause of sudden, catastrophic CPB circuit thrombosis. Switch exclusively to the **[[Autotransfusion Cell Saver|cell saver]]** the moment the protamine test dose begins.
- **Pre- vs. Post-Oxygenator Pressure Pinpoints the Problem:**
  - **High $P_{\text{pre}}$ + Low/Normal $P_{\text{post}}$ (High $\Delta P$):** Obstruction is **inside the oxygenator** (thrombosis).
  - **High $P_{\text{pre}}$ + High $P_{\text{post}}$ (Normal $\Delta P$):** Obstruction is **downstream** of the oxygenator (clotted **[[Arterial Line Filter]]**, kinked arterial line, malpositioned cannula, or **[[Aortic Dissection on CPB]]** — follow **[[High Arterial Line Pressure Algorithm]]**).
- **Never Attempt to "Blast Through" a Clotted Oxygenator:** Cranking up RPMs to overcome high $\Delta P$ risks catastrophic tubing disconnection, membrane rupture, and showering fibrin emboli into the cerebral circulation.
- **Beware Bivalirudin Stagnation:** During **[[Bivalirudin]]** CPB (e.g., **[[HIT Management on CPB]]**), keep blood continuously circulating in the reservoir and shunt lines, avoid pooling blood in the chest or reservoir, and never let the circuit sit static after weaning without flushing/discarding.
- **Watch for Cold Agglutinin Disease:** If rapid fibrin/clot formation and severe hemolysis occur immediately upon cooling or cold cardioplegia delivery despite a therapeutic ACT, suspect **cold agglutinins** — immediately warm the patient and switch to warm continuous blood cardioplegia.
