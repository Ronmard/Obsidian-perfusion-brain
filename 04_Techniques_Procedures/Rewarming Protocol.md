---
domain: technique
tags:
  - perfusion
  - abcp
  - rewarming
  - thermoregulation
  - cerebral-protection
  - cpb-conduct
  - technique
status: verified
sources:
  - "STS/SCA/AmSECT Clinical Practice Guidelines: Temperature Management During Cardiopulmonary Bypass (Ann Thorac Surg, 2015)"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Rewarming Protocol

## Overview
- Controlled, gradual restoration of normothermia via the **[[Heater-Cooler Unit]]** and oxygenator heat exchanger following hypothermic CPB or **[[Deep Hypothermic Circulatory Arrest|DHCA]]**, designed to prevent **cerebral hyperthermia**, **gaseous microemboli (GME)** outgassing, **cerebral venous desaturation**, and **post-bypass afterdrop**.
- Governed by the **2015 STS/SCA/AmSECT Temperature Management Guidelines** (Class I recommendations):
  1. Monitor **arterial outlet blood temperature** continuously as the best surrogate for **cerebral temperature** during rewarming (nasopharyngeal/esophageal/tympanic temperatures lag behind arterial blood; bladder/rectal temperatures lag substantially further).
  2. Limit **arterial outlet blood temperature to $\le 37.0^\circ\text{C}$** at all times to avoid cerebral hyperthermia and postoperative neurocognitive dysfunction.
  3. Restrict **arterial-to-venous blood temperature gradients** and **rewarming rates** to prevent dissolved gas outgassing (Henry's law) and **[[Cerebral Autoregulation|cerebral]] oxygen supply-demand mismatch** as metabolic rate surges via the **[[Q10 Temperature Coefficient]]**.
- **Operational Coordination During Rewarming:**
  - Begin rewarming early enough (typically $20\text{--}30\text{ min}$ before cross-clamp removal / anticipated weaning, or $45\text{--}60\text{ min}$ after DHCA) to allow slow, controlled warming without rushing at the end of the case.
  - Proactively increase **pump flow ($Q$)** and **sweep gas flow** to match rising **[[VO2i]]** and **[[VCO2i]]**, maintaining **[[Goal-Directed Perfusion]]** ($DO_2i \ge 280\text{--}300\text{ mL/min/m}^2$).
  - Administer vasodilators (e.g., [[Isoflurane]], [[Nitroglycerin]], [[Nicardipine]]) if peripheral vasoconstriction impedes core-to-shell heat distribution, and check **[[Potassium Homeostasis|serum potassium]]**, **[[Calcium Homeostasis|ionized calcium]]**, acid-base status ([[Alpha-Stat vs pH-Stat Blood Gas Management]]), and [[Activated Clotting Time|ACT]] prior to [[Weaning and Separation from CPB]].

## Clinical Targets & Formulas
- **STS/SCA/AmSECT Guideline Temperature & Rate Limits (Class I / IIa):**
  - **Maximum Arterial Outlet Blood Temperature:** **$\le 37.0^\circ\text{C}$** (strict ceiling; never allow arterial blood $> 37.0^\circ\text{C}$).
  - **Maximum Arterial-to-Venous Blood Temperature Gradient ($\Delta T_{A-V}$):**
    - When arterial blood **$< 30^\circ\text{C}$:** **$\Delta T_{A-V} \le 10^\circ\text{C}$** (water-to-blood gradient $\le 10^\circ\text{C}$).
    - When arterial blood **$\ge 30^\circ\text{C}$:** **$\Delta T_{A-V} \le 4^\circ\text{C}$** (Class I) and **rewarming rate $\le 0.5^\circ\text{C/min}$** (ideally **$0.2\text{--}0.5^\circ\text{C/min}$**).
  - **Maximum [[Heater-Cooler Unit]] Water Bath Temperature:** **$\le 37.5\text{--}38.0^\circ\text{C}$** (never $> 40^\circ\text{C}$; heat-induced hemolysis and protein denaturation occur $> 41\text{--}42^\circ\text{C}$).
  - **Weaning Temperature Endpoints:**
    - **Nasopharyngeal (NP) / Esophageal:** **$36.0\text{--}37.0^\circ\text{C}$**.
    - **Bladder / Rectal (Shell/Core Equilibrium):** **$\ge 35.5\text{--}36.0^\circ\text{C}$** (narrow NP-to-bladder gradient $< 1.0\text{--}1.5^\circ\text{C}$ minimizes post-CPB afterdrop).
- **Metabolic Surge During Rewarming ([[Q10 Temperature Coefficient]]):**
  $$Q_{10} = \left(\frac{R_2}{R_1}\right)^{\frac{10}{T_2 - T_1}} \approx 2.0\text{--}2.5\ (\text{whole body}),\quad 2.5\text{--}3.0\ (\text{brain})$$
  - Rewarming from $28^\circ\text{C}$ to $37^\circ\text{C}$ more than **doubles** cerebral and systemic [[VO2i]] and [[VCO2i]].
- **Oxygen Delivery & Perfusion Targets During Rewarming:**
  - **[[DO2i]]:** **$\ge 280\text{--}300\text{ mL/min/m}^2$** (proactively raise pump flow as temperature crosses $32^\circ\text{C}$).
  - **[[SvO2]] / [[Cerebral Oximetry|NIRS]]:** Maintain $S_vO_2 \ge 70\%$ and NIRS within $20\%$ of baseline (jugular venous / NIRS desaturation signals overly rapid rewarming or inadequate $DO_2i$).
  - **Acid-Base & Sweep Gas:** Increase sweep gas flow proportionally to rising $VCO_2i$ to keep $P_aCO_2 = 35\text{--}45\text{ mmHg}$ (alpha-stat).

## Pearls & Pitfalls
- **Arterial Blood Leads Nasopharyngeal Temperature by $1\text{--}4^\circ\text{C}$:** Waiting until the nasopharyngeal or bladder probe hits $37^\circ\text{C}$ while driving arterial blood at $38\text{--}39^\circ\text{C}$ silently exposes the brain to **cerebral hyperthermia ($> 37.5^\circ\text{C}$)**, exacerbating ischemic-reperfusion injury, blood-brain barrier breakdown, and postoperative delirium/stroke.
- **Gaseous Microemboli (GME) Outgassing (Henry's Law):** Rapidly heating cold blood decreases gas solubility ($\text{O}_2$, $\text{N}_2$, $\text{CO}_2$), precipitating microbubbles directly inside the oxygenator and arterial line—strictly enforcing $\Delta T_{A-V} \le 4^\circ\text{C}$ above $30^\circ\text{C}$ (and water-to-blood gradient $\le 10^\circ\text{C}$) prevents outgassing.
- **Post-Bypass Hypothermic "Afterdrop":** Rapid rewarming warms the well-perfused core (brain/viscera) while leaving poorly perfused skeletal muscle and adipose tissue cold; after separation from CPB, heat redistributes to the periphery, dropping core temperature by $1\text{--}2^\circ\text{C}$ (impairing platelet function and coagulation). Prevent by **slow rewarming**, mild vasodilation, and confirming bladder/rectal temperature $\ge 35.5\text{--}36.0^\circ\text{C}$ before weaning.
- **Rewarming-Induced Anesthetic Lightening & Shivering:** Blood-gas solubility of volatile anesthetics decreases and metabolism accelerates during rewarming, risking intraoperative awareness or subclinical shivering (which spikes $VO_2i$ and lactate)—coordinate with anesthesia to ensure adequate anesthetic depth and neuromuscular blockade.
- **Cold Reperfusion After [[Deep Hypothermic Circulatory Arrest|DHCA]]:** Always provide **$10\text{ minutes}$ of cold reperfusion** (at arrest temperature, e.g., $18\text{--}20^\circ\text{C}$) upon resuming systemic flow *before* initiating rewarming to allow cerebral metabolic recovery and washout of ischemic metabolites without triggering reperfusion hyperthermia.
