---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - heater-cooler
  - heat-exchanger
  - crisis-management
  - infection-control
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "FDA Safety Communication: Mycobacterium chimaera Infections Associated with Heater-Cooler Devices (2015–2016)"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Heater-Cooler Leak and Blood-to-Water Contamination

## Overview
- **Heater-Cooler Leak / Heat Exchanger Failure** occurs when the barrier separating the non-sterile water bath of the **[[Heater-Cooler Unit]]** from the sterile blood path inside the **[[Hollow-Fiber Membrane Oxygenator]]** integrated heat exchanger (or cardioplegia heat exchanger) breaches, resulting in **blood-to-water** or **water-to-blood contamination**.
- **Direction of Leak (Pressure-Gradient Driven):**
  - **Blood-to-Water Leak (More Common During Full-Flow CPB):** Because blood-side pressure ($150\text{--}250\text{ mmHg}$) normally exceeds water-side pressure ($< 50\text{--}100\text{ mmHg}$), blood leaks into the water circuit—presenting as **pink/red discoloration of the water lines**, **falling reservoir volume** without surgical blood loss, or rising water tank level.
  - **Water-to-Blood Leak (Catastrophic):** Occurs whenever **water-side pressure exceeds blood-side pressure** (e.g., low/zero arterial pump flow, **[[Deep Hypothermic Circulatory Arrest|DHCA]]**, pre-bypass priming with water pump running, or excessive water pump pressure). Non-sterile hypotonic water enters the bloodstream, causing **massive osmotic [[Hemolysis on CPB|hemolysis]]**, **severe hyponatremia/hypo-osmolality**, **[[Severe Hyperkalemia on CPB|hyperkalemia]]**, **[[Systemic Inflammatory Response Syndrome|sepsis/endotoxemia]]** (including *Mycobacterium chimaera* or *Pseudomonas*), and **air embolism**.
- **Immediate Crisis Management Algorithm:**
  1. **Verify & Communicate Immediately:** Alert surgeon and anesthesiologist (*"Suspected heat exchanger leak / blood-to-water contamination"*).
  2. **Stop Water Flow & Relieve Water-Side Pressure Immediately:**
     - **Turn OFF the [[Heater-Cooler Unit]] water pump** and **disconnect/drain the water lines** from the oxygenator (or cardioplegia heat exchanger) to drop water-side pressure to $0\text{ mmHg}$ (atmospheric)—preventing any water-to-blood ingress!
     - **NEVER clamp the water outlet line** while the water pump is running (this spikes water-side pressure and forces non-sterile water directly into the blood compartment).
  3. **Maintain Positive Blood-Side Pressure (Until Changeout):** Keep blood-side pressure higher than atmospheric pressure while preparing for immediate replacement.
  4. **Assess Contamination Severity:**
     - Check **plasma-free hemoglobin / gross hematuria** (massive osmotic **[[Hemolysis on CPB|hemolysis]]**), **serum $\text{Na}^+$ and $\text{K}^+$** (acute dilutional hyponatremia + hemolytic **[[Severe Hyperkalemia on CPB|hyperkalemia]]**), and **blood cultures**.
     - Inspect the **cardioplegia heat exchanger** separately if blood is only seen in the cardioplegia water loop (can clamp off and bypass/replace the cardioplegia coil without changing the main oxygenator).
  5. **Definitive Management:**
     - **If on CPB with significant time remaining or any suspicion of water-to-blood entry:** Perform an immediate **[[Oxygenator Failure and Changeout]]**.
     - **If near termination of CPB and normothermic** (pure minor blood-to-water leak with no water-to-blood ingress): May rapidly wean and separate from CPB with water lines disconnected, then manage post-bypass.
  6. **Treat Systemic Sequelae (If Water-to-Blood Contamination Occurred):**
     - Initiate **broad-spectrum empiric IV antibiotics** (covering Gram-negative waterborne pathogens like *Pseudomonas*, *Stenotrophomonas*, *Burkholderia*, and consult Infectious Disease for *Mycobacterium chimaera* risk).
     - Treat acute **[[Severe Hyperkalemia on CPB]]** (**[[Insulin]]**/dextrose, **[[Calcium Homeostasis|calcium]]**, **[[Zero-Balance Ultrafiltration|ZBUF]]**), **osmotic [[Hemolysis on CPB|hemolysis]]** (alkalinize urine with **[[Sodium Bicarbonate]]**, maintain high urine output with **[[Mannitol]]**/**[[Furosemide]]**), and **hyponatremia** (via **[[Zero-Balance Ultrafiltration|ZBUF]]** / **[[Conventional Ultrafiltration|CUF]]**).
     - Quarantine the **[[Heater-Cooler Unit]]** and defective oxygenator for biomedical investigation and FDA/manufacturer reporting.

## Clinical Targets & Formulas
- **Transmembrane / Heat-Exchanger Pressure Gradient Rule:**
  $$P_{\text{blood}} > P_{\text{water}} \quad \text{at all times during CPB}$$
  *(If $P_{\text{water}} > P_{\text{blood}}$, non-sterile hypotonic water crosses into the arterial blood stream)*
- **Water-Side Pressure Safety Limits:**
  - **Maximum rated heat-exchanger water-side pressure (manufacturer IFU):** Typically **$\le 15\text{--}30\text{ psi}$** ($\sim 775\text{--}1{,}550\text{ mmHg}$; device-specific).
  - **Safe operating water pressure at the heat exchanger:** Maintain **$P_{\text{water}} < P_{\text{blood}}$** (e.g., **$< 150\text{ mmHg}$** or **$< 2\text{--}3\text{ psi}$**, or use negative-pressure water-draw systems where supported) so any pinhole breach leaks blood-to-water rather than forcing non-sterile water into the bloodstream.
- **Pre-Bypass Pressure Testing Threshold:**
  - Run the **[[Heater-Cooler Unit]]** water circuit through the dry oxygenator heat exchanger for **$\ge 5\text{--}10\text{ minutes}$ BEFORE priming** with crystalloid/blood to visually detect any water droplets weeping into the blood compartment.
- **Acute Water-to-Blood Diagnostic Labs:**
  - Sudden drop in **serum $\text{Na}^+$** ($< 130\text{ mEq/L}$), acute **serum $\text{K}^+$ spike** ($> 5.5\text{--}6.0\text{ mEq/L}$), **pink/red plasma or urine** (plasma-free $\text{Hb} > 100\text{ mg/dL}$), and unexplained **uncorrectable metabolic acidosis**.

## Pearls & Pitfalls
- **Pre-Bypass Dry Water-Test Is Mandatory:** Always circulate water through the oxygenator and cardioplegia heat exchangers **before** adding prime solution—a pinhole leak is easily visible as water pooling in a dry blood chamber, whereas once primed it can be completely invisible until blood turns the water pink.
- **Never Clamp the Water Outlet Line:** If you suspect a leak and mistakenly clamp the water return line while the water pump is still running, water pressure spikes above blood pressure and converts a benign blood-to-water leak into a lethal **water-to-blood contamination**. Always **turn off the HCU first** and disconnect the quick-connect water lines.
- **Aerosolized *Mycobacterium chimaera* Risk (External Leak / Exhaust):** Even without a blood-to-water heat exchanger breach, contaminated **[[Heater-Cooler Unit]]** water tanks aerosolize *Mycobacterium chimaera* via cooling fans onto the sterile surgical field, causing delayed prosthetic valve endocarditis (months to years post-op). Always orient HCU exhaust **away from the surgical field** (or place outside the OR) and follow strict manufacturer disinfection protocols.
- **Check the Cardioplegia Heat Exchanger Independently:** Many circuits run a parallel water loop to the cardioplegia heat exchanger; a leak there can discolor the shared HCU water tank—isolating the cardioplegia loop avoids an unnecessary full **[[Oxygenator Failure and Changeout]]**.
- **Hypotonic Hemolysis vs. Mechanical Hemolysis:** Water-to-blood contamination produces sudden, massive **osmotic RBC lysis** accompanied by **acute hyponatremia** and **hyperkalemia**—this triad distinguishes a heat-exchanger breach from pump-head or suction-induced mechanical **[[Hemolysis on CPB|hemolysis]]**.
