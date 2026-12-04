---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - power-failure
  - hand-cranking
  - crisis-management
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "NFPA 99 Health Care Facilities Code (Essential Electrical Systems & Red Outlets)"
  - "Mejak BL, Stammers A, Rauch E, Vang S, Viessman T. A Retrospective Study on Perfusion Incidents and Safety Devices (Perfusion, 2000)"
---

# Electrical Power Failure and Hand Cranking

## Overview
- **Electrical Power Failure** during cardiopulmonary bypass occurs due to hospital utility loss, OR circuit breaker trip, line isolation monitor (LIM) fault, unplugged power cord, or internal **heart-lung machine (HLM)** power supply/UPS failure—threatening immediate cessation of systemic blood flow, **[[Heater-Cooler Unit]]** operation, and electronic safety monitoring.
- **Layered Electrical Redundancy (Hospital & HLM):**
  1. **Hospital Emergency Generator ("Red Outlets"):** Per NFPA 99, critical life-support equipment (HLM, anesthesia machine) must be plugged into **emergency power (red) outlets** backed by hospital generators (automatic transfer switch activates within **$\le 10\text{ seconds}$**).
  2. **HLM Internal Battery Backup (UPS):** Modern heart-lung machines carry internal batteries providing **$30\text{--}90\text{ minutes}$** of runtime for the primary arterial pump and essential safety monitors (typically **excluding** the **[[Heater-Cooler Unit]]** and non-essential auxiliary pumps).
  3. **Manual Hand Cranking:** Ultimate mechanical fallback if both AC mains and internal battery fail, or if the arterial pump drive module itself dies (**[[Pump Head or Raceway Failure]]**).
- **Immediate Crisis Response Sequence:**
  1. **Verify Arterial Flow & Battery Transfer:** Check if the HLM seamlessly switched to **internal battery**. Announce clearly to the OR team (*"Power failure on HLM — running on battery / initiating hand cranking"*).
  2. **Conserve Battery Power Immediately (If on UPS):** Turn off non-essential pumps (e.g., unused suckers/vents), dim console displays, and unplug/isolate high-draw devices (never rely on HLM battery for **[[Heater-Cooler Unit]]**).
  3. **If Arterial Pump Stops Completely (No Battery / Console Dead):**
     - **Clamp the arterial line immediately** if using a **[[Centrifugal Pump]]** (prevents rapid retrograde exsanguination into the reservoir!).
     - **Turn OFF the arterial pump power switch** (prevents sudden hazardous torque/injury to the operator's wrist if power unexpectedly returns!).
     - **Attach the hand crank** (to the **[[Roller Pump]]** hub or transfer the **[[Centrifugal Pump]]** cone onto its dedicated manual hand-crank drive).
     - **Confirm forward rotation direction** (check the printed directional arrow on the pump head), unclamp the arterial line once forward pressure/flow is generated, and **begin steady hand cranking** while monitoring **[[Hard-Shell Venous Reservoir|venous reservoir]]** level visually.
  4. **Troubleshoot Power Source (Second Person / Circulator):**
     - Check the HLM **main circuit breaker / resettable fuse** and power cord plug at the wall.
     - Plug into a **different red emergency outlet** on a separate branch circuit (or use a heavy-duty hospital-grade extension cord from an adjacent OR's red outlet).
     - Activate **emergency lighting / flashlight** (mandatory at HLM per AmSECT standards) if OR overhead lights are out.
  5. **Protect the Patient & Plan Completion:**
     - Call for a **second perfusionist** immediately (hand cranking is physically exhausting; rotate operators every **$2\text{--}5\text{ minutes}$**).
     - Maintain **[[Gas Blender and Vaporizer|gas flow]]** (pneumatic blenders operate independently of electricity—verify wall $\text{O}_2$ / E-cylinder supply!).
     - If power cannot be restored, coordinate with the surgeon to **expedite surgical completion** or **cool/stabilize** while swapping to a backup HLM console.

## Clinical Targets & Formulas
- **Manual Hand-Cranking RPM Requirement ([[Roller Pump]]):**
  $$\text{RPM}_{\text{target}} = \frac{Q_{\text{target}}\ (\text{mL/min})}{\text{SV}_{\text{rev}}\ (\text{mL/rev})}$$
  - Example ($1/2\text{"}$ ID raceway, standard $6\text{"}$ twin-roller head, $\text{SV}_{\text{rev}} \approx 55\text{ mL/rev}$):
    - For **$4.0\text{ L/min}$**: $\text{RPM} \approx 73\text{ RPM}$ ($\sim 1.2\text{ turns/sec}$ — fatiguing over time; rotate operators every $2\text{--}5\text{ min}$).
    - For **$2.5\text{ L/min}$** (reduced flow under mild hypothermia): $\text{RPM} \approx 45\text{ RPM}$ ($\sim 0.75\text{ turns/sec}$ — sustainable with rotation).
  - Example ($3/8\text{"}$ ID raceway, standard $6\text{"}$ twin-roller head, $\text{SV}_{\text{rev}} \approx 30\text{ mL/rev}$):
    - For **$4.0\text{ L/min}$**: $\text{RPM} \approx 133\text{ RPM}$ ($\sim 2.2\text{ turns/sec}$ — very tiring manually; rotate frequently and consider reducing metabolic demand under mild hypothermia or swapping to a backup console).
- **Centrifugal Hand-Crank Gear Ratio:**
  - Manual centrifugal hand-crank drives use a **step-up gear ratio** (typically **$15:1$ to $30:1$**), so cranking at **$60\text{--}100\text{ RPM}$** generates **$1{,}500\text{--}3{,}000\text{ RPM}$** at the cone impeller to overcome patient **[[Mean Arterial Pressure|MAP]]** ($50\text{--}70\text{ mmHg}$).
- **Emergency Power Standards:**
  - **Hospital generator transfer time (NFPA 99):** **$\le 10\text{ seconds}$**.
  - **HLM internal battery minimum runtime:** Verify **$100\%$ charge** during **[[Pre-Bypass Safety Checklist]]** (typically **$\ge 30\text{--}60\text{ minutes}$** at normal load).
- **Safety Interlock Loss:** During manual hand cranking, **all electronic safety servos are disabled**—visually maintain **[[Hard-Shell Venous Reservoir]]** level above minimum operating volume (typically **$\ge 300\text{--}500\text{ mL}$**) to prevent **[[Massive Air Embolism]]**.

## Pearls & Pitfalls
- **ALWAYS Turn Off the Pump Power Switch Before Hand Cranking:** If AC power abruptly returns while the hand crank is engaged and the pump switch is left ON, the motorized crank can spin violently, **breaking the operator's wrist** or shearing the pump drive.
- **Never Hand-Crank Without Checking Rotation Direction:** Under crisis stress, cranking a **[[Roller Pump]]** backward will **exsanguinate the aorta** and entrain massive air across the cannula—always confirm blood is moving *toward* the oxygenator/arterial line.
- **Electronic Monitors May Die Too:** Without power, the **[[Level Sensor]]**, **[[Bubble Detector]]**, **[[Line Pressure Transducer]]** auto-shutoff, and **[[Inline Blood Gas Monitor]]** may be offline—rely on visual blood color, manual reservoir level surveillance, and anesthesia's arterial line trace for **[[Mean Arterial Pressure|MAP]]**.
- **Test Battery & Locate Hand Cranks Before Every Case:** As part of the **[[Pre-Bypass Safety Checklist]]**, verify the HLM is plugged into a **red emergency outlet**, confirm full battery charge, and physically confirm that the **hand crank** and **flashlight** are mounted on the console.
- **Line Isolation Monitor (LIM) Alarm Is NOT a Power Loss:** A LIM alarm ($> 2\text{--}5\text{ mA}$ hazard current) warns of a **first electrical fault** (loss of electrical isolation), **not** an immediate loss of power—do **not** unplug the HLM! Identify and unplug the *last* non-essential device plugged in (often the **[[Heater-Cooler Unit]]** or warming blanket) to clear the fault.
