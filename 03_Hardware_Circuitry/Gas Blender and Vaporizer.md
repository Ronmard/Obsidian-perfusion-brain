---
domain: hardware
tags:
  - perfusion
  - abcp
  - gas-blender
  - vaporizer
  - sweep-gas
  - hardware
  - circuitry
  - anesthesia
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "NFPA 99 Health Care Facilities Code (Medical Gas Pipeline Systems)"
---

# Gas Blender and Vaporizer

## Overview
- **Sweep Gas Delivery Assembly** supplying precisely blended oxygen/air (and optionally $CO_2$ and volatile anesthetic vapor) to the gas inlet of the [[Hollow-Fiber Membrane Oxygenator]] or [[Polymethylpentene Oxygenator]].
- **Air–Oxygen Gas Blender:**
  - Receives wall medical **$O_2$** (green hose in US, DISS/Chemetron fitting) and **medical air** (yellow hose in US) at **$50\text{ psi}$** ($\approx 345\text{ kPa}$); utilizes dual pressure-balancing chambers and a proportioning valve to deliver **$F_iO_2$ from $0.21$ to $1.00$** across a calibrated flowmeter (**$0.1\text{--}10\text{ L/min}$**).
  - Modern **electronic gas blenders** (e.g., Spectrum Medical, LivaNova) integrate closed-loop mass flow controllers, digital $F_iO_2$ analyzers, and automated [[Alpha-Stat vs pH-Stat Blood Gas Management]] / $CO_2$ titration.
- **Inline Components (Order from Wall to Oxygenator):**
  1. High-pressure wall hoses ($50\text{ psi}$) with **Diameter Index Safety System (DISS)** non-interchangeable fittings + backup **$O_2$ E-cylinder** on the heart-lung machine.
  2. **Gas Blender** ($F_iO_2$ control) and **Flowmeter** (sweep gas flow control, Thorpe tube or digital mass flowmeter).
  3. **Optional $CO_2$ Flowmeter / Carbogen** (for [[Alpha-Stat vs pH-Stat Blood Gas Management|pH-stat]] management during pediatric/DHCA cases; strictly limited to avoid accidental hypercapnia).
  4. **Agent-Specific Volatile Anesthetic Vaporizer** (e.g., [[Isoflurane]] or [[Sevoflurane]]) mounted **downstream** of the blender/flowmeter.
  5. **Inline $O_2$ Analyzer** (galvanic or paramagnetic; AmSECT Standard) and **hydrophobic $0.2\ \mu\text{m}$ bacterial/particulate gas filter** immediately before the oxygenator gas inlet.
  6. **Active/Passive Waste Anesthetic Gas (WAG) Scavenging** connected via an **open/atmospheric interface** to the oxygenator gas exhaust port.
- **Volatile Anesthetic Vaporizer:** Variable-bypass, temperature-compensated, agent-specific plenum vaporizer that splits sweep gas into a bypass stream and a vaporizing chamber saturated at the agent's vapor pressure, maintaining accurate delivered concentration ($0\text{--}5\%$ [[Isoflurane]], $0\text{--}8\%$ [[Sevoflurane]]) independent of ambient temperature.

## Clinical Targets & Formulas
- **Wall Pipeline Supply & Alarm Thresholds:**
  - Nominal supply pressure: **$50 \pm 5\text{ psi}$** ($345\text{ kPa}$).
  - **Pressure-Differential Alarm / Bypass Valve:** Triggers an audible reed alarm if $O_2$ and air supply pressures differ by **$> 10\text{--}20\text{ psi}$** (or if either gas fails), automatically switching to the remaining pressurized gas (if air fails, delivers $100\%\ O_2$; if $O_2$ fails, **delivers $21\%$ room air** — catastrophic if unrecognized).
- **Sweep Gas Control Principles:**
  - **$F_iO_2$ controls $P_aO_2$** (typical CPB start: **$F_iO_2 = 0.60\text{--}0.80$**, titrated to **$P_aO_2 = 150\text{--}250\text{ mmHg}$**).
  - **Sweep Gas Flow ($\dot{V}_{\text{sweep}}$) controls $P_aCO_2$:**
    $$P_aCO_2 \propto \frac{\dot{V}CO_2}{\dot{V}_{\text{sweep}}}$$
    - Initial adult CPB sweep: **$\approx 0.5:1\text{ to }1:1$** sweep-to-blood flow ratio (e.g., $2.5\text{--}4.0\text{ L/min}$ for $5\text{ L/min}$ blood flow), adjusted by [[Inline Blood Gas Monitor]] and ABGs to target **$P_aCO_2 = 35\text{--}45\text{ mmHg}$**.
- **Vaporizer Output Relationship (Dalton's Law):**
  $$C_{\text{out}} = \frac{F_{\text{vc}} \cdot \left(\frac{P_{\text{vap}}}{P_{\text{atm}} - P_{\text{vap}}}\right)}{F_{\text{total}}}$$
  where $P_{\text{vap}}$ is agent saturated vapor pressure at $20^\circ\text{C}$ (**$240\text{ mmHg}$** for [[Isoflurane]], **$160\text{ mmHg}$** for [[Sevoflurane]]), $P_{\text{atm}} = 760\text{ mmHg}$, $F_{\text{vc}}$ is flow through the vaporizing chamber, and $F_{\text{total}}$ is total outlet gas flow ($F_{\text{bypass}} + F_{\text{vc}} + F_{\text{vap}}$).
  - Typical CPB maintenance: **$0.5\text{--}1.5\%$ [[Isoflurane]]** or **$1.0\text{--}2.0\%$ [[Sevoflurane]]** (titrated to BIS/sedation and [[Mean Arterial Pressure]]).
- **Minimum Sweep Flow for Vaporizer Accuracy:**
  - Maintain sweep flow **$\ge 0.5\text{--}1.0\text{ L/min}$** (check manufacturer spec) for accurate vaporizer output; below $0.25\text{--}0.5\text{ L/min}$, delivered volatile concentration drops below the dial setting.

## Pearls & Pitfalls
- **Mandatory Inline $O_2$ Analyzer (AmSECT Standard):** Never trust the blender dial alone — if wall $O_2$ pressure drops or the internal diaphragm fails, the blender bypasses to **medical air ($F_iO_2 = 0.21$)** while flow continues uninterrupted. Always calibrate and monitor an **inline $O_2$ analyzer with a low-$F_iO_2$ alarm** during [[Pre-Bypass Safety Checklist]] and throughout CPB ([[Oxygenator Gas Supply Failure]]).
- **Vaporizer Polycarbonate Cracking (CRITICAL):** Liquid volatile anesthetics ([[Isoflurane]], [[Sevoflurane]]) are potent **organic solvents** that rapidly craze, crack, and shatter **polycarbonate** circuit components (oxygenator housings, [[Hard-Shell Venous Reservoir]], connectors, flowmeters). Always mount the vaporizer **away from/below** polycarbonate components, fill carefully without spilling, and never tip a filled vaporizer (tipping floods the bypass channel and delivers lethal **$> 10\text{--}30\%$** liquid/vapor concentrations into the oxygenator).
- **Scavenging Port Must NEVER Be Pressurized or Directly Suctioned:** Connecting closed wall suction directly to the oxygenator gas exhaust creates negative gas-side pressure (pulling plasma through micropores), while an obstructed scavenger creates positive gas-side pressure (forcing sweep gas across micropores into arterial blood → [[Massive Air Embolism]]). Always verify an **open atmospheric relief port** on the scavenger interface.
- **PMP Oxygenators Do Not Transfer Volatile Anesthetics Well:** When using a [[Polymethylpentene Oxygenator]] (ECMO/ECLS), volatile agents from the vaporizer **do not cross** the solid PMP skin effectively — transition to **TIVA** ([[Propofol]]/opioids) and turn the vaporizer off.
- **Unintentional Gas Disconnect / Kinked Gas Line:** The single most common cause of sudden arterial desaturation ($S_aO_2$ / $P_aO_2$ crash) on CPB is a disconnected, kinked, or occluded sweep gas line or an empty $O_2$ tank — trace the entire gas path from wall outlet → blender → vaporizer → $0.2\ \mu\text{m}$ filter → oxygenator inlet immediately ([[Oxygenator Gas Supply Failure]]).
- **Do Not Use Nitrous Oxide ($N_2O$) on CPB:** $N_2O$ is $\approx 34\times$ more soluble than nitrogen and rapidly diffuses into intravascular microbubbles, expanding **gaseous microemboli** and worsening neurological injury.
