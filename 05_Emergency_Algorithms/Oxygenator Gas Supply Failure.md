---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - oxygenator
  - gas-supply-failure
  - hypoxemia
  - crisis-management
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
---

# Oxygenator Gas Supply Failure

## Overview
- **Oxygenator Gas Supply Failure** is the sudden interruption, disconnection, contamination, or misdelivery of **sweep gas ($\text{O}_2$/air)** to the **[[Hollow-Fiber Membrane Oxygenator]]** (or **[[Polymethylpentene Oxygenator|PMP oxygenator]]** on ECMO), resulting in rapid **arterial hypoxemia**, **dark arterial blood**, falling **[[SvO2]]**, and **hypercapnia / respiratory acidosis**.
- **Differential Diagnosis (Gas Supply vs. Intrinsic Oxygenator Failure):**
  - **Gas Supply Failure (Most Common & Immediately Reversible):**
    - Disconnected, kinked, or cracked **sweep gas tubing** between the **[[Gas Blender and Vaporizer]]** and the oxygenator gas inlet.
    - **Wall $\text{O}_2$ pipeline failure** or accidental disconnection of the wall $\text{O}_2$ hose (or empty backup $\text{O}_2$ cylinder).
    - **Blender failure** (internal diaphragm rupture, $\text{FiO}_2$ dial accidentally set to $0.21$, or sweep flowmeter turned to $0\text{ L/min}$).
    - **Anesthetic vaporizer leak** (loose filler cap, misseated **[[Isoflurane]]/[[Sevoflurane]]** vaporizer, or cracked vaporizer mount bleeding off sweep gas upstream of the oxygenator).
    - **Obstructed gas inlet bacterial filter** (saturated with moisture/condensation).
  - **Intrinsic Oxygenator Failure (See [[Oxygenator Failure and Changeout]]):** True membrane thrombosis, plasma leakage ("wetting out"), or fiber bundle water-logging despite verified $100\%\ \text{O}_2$ sweep gas delivery directly into the gas inlet.
- **Immediate Crisis Response Algorithm (Rapid Systematic Trace — "Patient/Oxygenator Back to Wall"):**
  1. **Recognize & Announce Immediately:** Dark blood in arterial line, sudden drop in **[[Inline Blood Gas Monitor]]** $\text{PaO}_2$/$\text{SaO}_2$, falling **[[Cerebral Oximetry|cerebral NIRS]]**, rising $\text{PaCO}_2$, or low-pressure blender alarm. Announce *"Oxygenator hypoxemia — checking gas supply!"*
  2. **Bypass the Entire Gas System with Backup $100\%\ \text{O}_2$ (Fastest Definitive Fix):**
     - Immediately connect a **backup E-cylinder $\text{O}_2$ tank** (with dedicated regulator/flowmeter, verified full during **[[Pre-Bypass Safety Checklist]]**) **directly to the oxygenator gas inlet** (bypassing the wall supply, **[[Gas Blender and Vaporizer]]**, and anesthetic vaporizer) at **$4\text{--}6\text{ L/min}$ of $100\%\ \text{O}_2$**.
     - *Alternative if no E-cylinder is immediately within reach:* Use the **anesthesia machine's auxiliary $\text{O}_2$ flowmeter** connected directly to the oxygenator gas inlet.
  3. **Verify Immediate Visual & Monitor Response:**
     - Arterial line blood should brighten rapidly (within **$15\text{--}30\text{ seconds}$**) and **[[Inline Blood Gas Monitor]]** $\text{PaO}_2$ / $\text{SaO}_2$ should rebound.
     - Verify **exhaust gas flow** exiting the oxygenator gas outlet port (feel with gloved hand or check scavenging flow) to confirm patency through the fiber bundle.
  4. **Protect the Patient While Troubleshooting:**
     - **Reduce $\text{VO}_2$:** Begin **cooling** via **[[Heater-Cooler Unit]]** if hypoxemia is not immediately resolved, deepen anesthesia IV (**[[Propofol]]** / narcotics since volatile agent is bypassed), and maximize **[[Cardiac Output and Cardiac Index|pump flow]]** / hemoglobin (**[[DO2i]]**).
     - **Ventilate the Native Lungs** (if heart is ejecting or partial bypass/ECMO is present) with $\text{FiO}_2 = 1.0$.
  5. **Systematically Identify the Fault (Once Backup $\text{O}_2$ Restores Oxygenation):**
     - Check wall $\text{O}_2$ quick-connect & pressure gauge (**$50\text{ psi}$**).
     - Check **[[Gas Blender and Vaporizer]]** $\text{FiO}_2$ setting, flowmeter ball/tube, and vaporizer seating/cap.
     - Check inline **gas inlet filter** and tubing for kinks, water condensation, or disconnection.
     - If arterial blood remains dark **despite verified $100\%\ \text{O}_2$ directly into the oxygenator gas inlet**, diagnose intrinsic membrane failure and immediately execute **[[Oxygenator Failure and Changeout]]**.

## Clinical Targets & Formulas
- **Gas Supply & Oxygenator Diagnostic Thresholds:**
  - **Wall Medical Gas Pipeline Pressure:** **$50\text{ psi}$** ($\pm 5\text{ psi}$; blender low-pressure alarm triggers when $\text{O}_2$/air differential exceeds $\sim 15\text{--}20\text{ psi}$).
  - **Backup E-Cylinder $\text{O}_2$ Tank Readiness (AmSECT Standard):** Full E-cylinder = **$2000\text{--}2200\text{ psi}$** ($\approx 660\text{ L}$); replace tank whenever pressure falls below **$500\text{--}1000\text{ psi}$**.
  - **Remaining E-Cylinder Runtime Formula:**
    $$\text{Minutes Remaining} \approx \frac{\text{Gauge Pressure (psi)} \times 0.28}{\text{Flow Rate (L/min)}}$$
    *(Example: A $1000\text{ psi}$ E-cylinder running at $5\text{ L/min}$ lasts $\approx 56\text{ minutes}$)*
  - **Inline Oxygen Analyzer Check:** Confirm **$\text{FiO}_2 = 1.0$** on sweep gas (a mandatory AmSECT safety device to detect hypoxic gas mixtures or blender failure).
  - **Expected Post-Oxygenator ABG on $100\%\ \text{O}_2$ Backup:**
    - Normal functioning membrane oxygenator: **$\text{PaO}_2 > 250\text{--}400\text{ mmHg}$** (typically **$> 300\text{ mmHg}$** at standard flows).
    - **Diagnostic Trigger for [[Oxygenator Failure and Changeout]]:** Post-oxygenator **$\text{PaO}_2 < 100\text{--}150\text{ mmHg}$** (or **$\text{SaO}_2 < 95\%$**) despite verified direct $100\%\ \text{O}_2$ sweep gas at $\ge 1:1$ gas-to-blood ratio.

## Pearls & Pitfalls
- **Never Occlude the Oxygenator Gas Exhaust Port:** While troubleshooting gas flow, **never block or clamp the gas exhaust port** to "test pressure"—pressurizing the gas phase above blood-phase pressure drives **massive gaseous emboli** across microporous polypropylene fibers directly into the arterial blood (**[[Massive Air Embolism]]**).
- **The Loose Vaporizer Cap Is a Classic Silent Culprit:** If an **[[Isoflurane]]** or **[[Sevoflurane]]** vaporizer is left uncapped, partially unseated, or leaking after refilling, **nearly $100\%$ of sweep gas escapes into the OR air** while the flowmeter bobbin still reads normal flow—bypassing the blender/vaporizer directly to the oxygenator inlet diagnoses and cures this instantly.
- **Remember to Switch to IV Anesthesia When Bypassing the Vaporizer:** Connecting backup $\text{O}_2$ directly to the oxygenator inlet **eliminates volatile anesthetic delivery**—alert anesthesia immediately to start IV **[[Propofol]]** / midazolam / narcotics to prevent **intraoperative awareness**.
- **Verify an Inline $\text{O}_2$ Analyzer Is Placed *Distal* to the Blender/Vaporizer:** Placing the $\text{O}_2$ analyzer downstream of the blender (and ideally near the oxygenator inlet) detects both **pipeline gas cross-connection** (e.g., $\text{N}_2\text{O}$ or medical air in the $\text{O}_2$ line) and internal **blender failure**.
- **Check the Gas Inlet Filter:** Moisture or inadvertent fluid backflow into a hydrophobic **bacterial gas inlet filter** can completely block sweep gas delivery even when the flowmeter and tubing appear intact—if in doubt, remove/replace the filter when attaching the backup $\text{O}_2$ line.
