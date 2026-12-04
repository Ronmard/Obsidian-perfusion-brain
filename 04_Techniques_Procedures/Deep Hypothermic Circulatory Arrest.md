---
domain: technique
tags:
  - perfusion
  - abcp
  - dhca
  - hypothermia
  - aortic-arch
  - cerebral-protection
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "2022 ACC/AHA Guideline for the Diagnosis and Management of Aortic Disease"
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Deep Hypothermic Circulatory Arrest

## Overview
- Complete cessation of systemic blood flow (**CPB pump off**) after profound systemic cooling (**$18\text{--}20^\circ\text{C}$** core temperature) to provide a **bloodless, motionless, clamp-free surgical field** while protecting the brain and visceral organs from ischemic injury via metabolic suppression.
- **Primary Clinical Indications:**
  - **[[Aortic Root, Arch & Great Vessel Anatomy|Aortic arch]]** reconstruction (acute Type A aortic dissection, arch aneurysms, hemiarch/total arch replacement).
  - Complex **[[Pediatric and Neonatal CPB|congenital heart surgery]]** (e.g., Norwood Stage I, interrupted aortic arch, anomalous pulmonary venous return).
  - Pulmonary thromboendarterectomy (**PTE**) for chronic thromboembolic pulmonary hypertension (CTEPH).
  - Selected giant intracranial aneurysms or cavoatrial tumor thrombectomy (e.g., renal cell carcinoma extending into the IVC/RA).
- **Physiological Mechanism:**
  - Governed by **[[Hypothermia Physiology]]** and the **[[Q10 Temperature Coefficient]]**: cerebral metabolic rate for oxygen ($\text{CMRO}_2$) declines exponentially with cooling, extending safe ischemic tolerance from $\sim 3\text{--}5\text{ min}$ at $37^\circ\text{C}$ to $\sim 30\text{--}40\text{ min}$ at $18^\circ\text{C}$.
  - Reduces excitotoxic glutamate release, attenuates intracellular **[[Calcium Homeostasis|calcium]]** influx, slows ATP depletion, and blunts inflammatory cascades.
- **Adjunctive Cerebral Perfusion:** Because isolated DHCA carries rising neurologic risk beyond $30\text{--}40\text{ min}$, modern aortic arch surgery frequently combines moderate-to-deep hypothermia ($20\text{--}28^\circ\text{C}$) with **[[Antegrade Cerebral Perfusion]]** (ACP) or **[[Retrograde Cerebral Perfusion]]** (RCP).

## Clinical Targets & Formulas
- **Metabolic Suppression Formula ([[Q10 Temperature Coefficient]]):**
  $$Q_{10} = \left(\frac{R_2}{R_1}\right)^{\frac{10}{T_2 - T_1}} \implies \frac{\text{CMRO}_2(T)}{\text{CMRO}_2(37^\circ\text{C})} = Q_{10}^{\frac{T - 37}{10}}$$
  - **Adult Brain $Q_{10}$:** **$\approx 2.2\text{--}2.5$** (cerebral metabolic rate drops by **$\sim 6\text{--}7\%$ per $1^\circ\text{C}$** decrease; at $18^\circ\text{C}$, $\text{CMRO}_2$ is **$\approx 15\text{--}20\%$** of normothermic baseline).
  - **Pediatric/Neonatal Brain $Q_{10}$:** Higher (**$\approx 2.8\text{--}3.6$**), yielding greater relative metabolic suppression at deep hypothermia.
- **Consensus Hypothermia Classification (Yan et al., 2013 Aortic Consensus):**
  - **Mild:** $28.1\text{--}34^\circ\text{C}$
  - **Moderate:** $20.1\text{--}28^\circ\text{C}$ (commonly paired with **[[Antegrade Cerebral Perfusion|ACP]]**)
  - **Deep:** **$14.1\text{--}20^\circ\text{C}$** (classic target for standalone DHCA: **$18\text{--}20^\circ\text{C}$**)
  - **Profound:** $\le 14^\circ\text{C}$
  - *(Note: Traditional CPB literature uses higher cutoffs: Mild $32\text{--}35^\circ\text{C}$, Moderate $28\text{--}32^\circ\text{C}$, Deep $18\text{--}28^\circ\text{C}$, Profound $< 18^\circ\text{C}$; see **[[Hypothermia Physiology]]**).*
- **Cooling Protocol & Targets:**
  - **Cooling Rate & Gradient:** Maintain arterial-to-venous (or heater-cooler water-to-blood) gradient **$\le 10^\circ\text{C}$** (typically $6\text{--}8^\circ\text{C}$) over **$\ge 20\text{--}30\text{ min}$** to ensure uniform brain/visceral cooling and avoid microbubble outgassing.
  - **Temperature Monitoring:** Dual core sites required — **nasopharyngeal (NP)** (best surrogate for brain temperature) and **bladder/rectal** (somatic/visceral core). Ensure NP reaches **$18\text{--}20^\circ\text{C}$** (or **EEG electrocerebral silence** / BIS $0$ for $\ge 3\text{--}5\text{ min}$).
  - **Safe Arrest Duration (Isolated DHCA at $18^\circ\text{C}$):**
    - **$< 30\text{ min}$:** Low risk of permanent neurologic dysfunction (PND).
    - **$30\text{--}45\text{ min}$:** Rising risk of temporary neurologic dysfunction (TND) and subtle cognitive deficits.
    - **$> 45\text{--}60\text{ min}$:** Exponentially higher risk of PND/stroke and visceral/spinal ischemia; strongly favors **[[Antegrade Cerebral Perfusion|ACP]]** or **[[Retrograde Cerebral Perfusion|RCP]]**.
- **Blood Gas & Hematologic Management:**
  - **Adults:** **[[Alpha-Stat vs pH-Stat Blood Gas Management|Alpha-stat]]** is standard to preserve **[[Cerebral Autoregulation]]** and minimize luxury perfusion / embolic load.
  - **Pediatrics / Neonates:** **[[Alpha-Stat vs pH-Stat Blood Gas Management|pH-stat]]** during cooling accelerates uniform brain cooling via $\text{CO}_2$-mediated cerebral vasodilation and shifts the **[[Oxyhemoglobin Dissociation Curve]]** rightward (often switching to alpha-stat during rewarming).
  - **Hematocrit:** Target **$22\text{--}26\%$** during deep hypothermia (balances $O_2$ delivery against hyperviscosity-induced microvascular sludging at $18^\circ\text{C}$).
  - **Anticoagulation:** Maintain **[[Activated Clotting Time|ACT]] $> 480\text{ s}$** (or institutional therapeutic heparin level via **[[Heparin Management System|HMS]]**) with an extra heparin bolus before circulatory arrest to prevent stasis thrombosis.
  - **Cerebral Oximetry ([[Cerebral Oximetry|NIRS]]):** Baseline $\text{rSO}_2$ monitored continuously; alert threshold is a **$> 20\%$ relative drop** from baseline or absolute **$< 50\%$**.
- **Rewarming Protocol (See [[Rewarming Protocol]]):**
  - After reinstituting CPB and meticulous de-airing, initiate **cold reperfusion** ($18\text{--}20^\circ\text{C}$) for **$5\text{--}10\text{ min}$** before active rewarming.
  - Rewarm slowly (**$\le 0.5^\circ\text{C/min}$**), keeping arterial outlet blood **$\le 37.0^\circ\text{C}$**, arterial-to-venous blood gradient **$\le 4^\circ\text{C}$** (once arterial temperature $> 30^\circ\text{C}$), and water-to-blood gradient **$\le 10^\circ\text{C}$** (typically $\le 6\text{--}8^\circ\text{C}$) to prevent cerebral hyperthermia and neurologic injury.

## Pearls & Pitfalls
- **Pre-Arrest Checklist (Perfusionist Critical Actions):**
  1. Confirm **NP temperature $18\text{--}20^\circ\text{C}$** (and EEG silence if monitored), **[[Activated Clotting Time|ACT]] $> 480\text{ s}$**, and **[[Corticosteroids on CPB|neuroprotective adjuncts]]** / topical head cooling (ice packs around head, avoiding corneal/eye pressure) per institutional protocol.
  2. Place patient in **Trendelenburg (head-down)** position before stopping the pump to minimize cerebral air entry.
  3. **Drain venous blood into the [[Hard-Shell Venous Reservoir|venous reservoir]]** as flow is reduced to zero, then **clamp both arterial and venous lines** simultaneously to prevent exsanguination into the reservoir or air entrainment into the arterial cannula.
  4. **Open the AV recirculation bridge** (recirculate blood through the **[[Hollow-Fiber Membrane Oxygenator|oxygenator]]** at $200\text{--}500\text{ mL/min}$ during arrest) so stagnant blood in the circuit does not clot or stratify thermally, and turn sweep gas low ($0.5\text{--}1.0\text{ L/min}$).
  5. **Start the DHCA timer** and call out elapsed arrest time every $5\text{--}10\text{ minutes}$ to the surgical team.
- **Avoid Premature Arrest Before Core Equilibration:** Rapid cooling with a large thermal gradient drops nasopharyngeal temperature faster than deep brain parenchyma or visceral organs, leading to upward temperature drift (**passive thermal drift / rebound warming**) during arrest and inadequate neuroprotection—always cool for at least **$20\text{--}30\text{ min}$** and verify venous blood temperature and **[[SvO2]]** ($> 85\text{--}95\%$ indicating metabolic suppression).
- **Severe Post-DHCA Coagulopathy:** Deep hypothermia profoundly impairs **[[Platelet Physiology and Dysfunction|platelet function]]** and enzymatic **[[Coagulation Cascade]]** kinetics, while prolonged CPB depletes fibrinogen and clotting factors—anticipate high bleeding risk, use **[[Thromboelastography|TEG]]** / **[[Rotational Thromboelastometry|ROTEM]]**, and prepare blood products (platelets, cryoprecipitate/**[[Fibrinogen Concentrate]]**, FFP/**[[Prothrombin Complex Concentrate]]**) plus antifibrinolytics (**[[Tranexamic Acid]]** or **[[Aminocaproic Acid]]**).
- **Glucose Control Is Critical:** Hyperglycemia ($> 180\text{ mg/dL}$) during cerebral ischemia exacerbates anaerobic **[[Lactate Metabolism|lactic acidosis]]** and worsens neurologic injury—manage tightly with **[[Insulin]]** infusion while avoiding hypoglycemia.
- **Meticulous De-Airing Before Resuming Antegrade Flow:** Before restoring full systemic CPB after arch repair, de-air the arch and head vessels (often via brief **[[Retrograde Cerebral Perfusion|RCP]]** or low-flow antegrade flushing with head-down positioning) to prevent catastrophic **[[Massive Air Embolism]]**.
