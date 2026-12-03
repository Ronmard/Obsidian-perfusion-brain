---
domain: hardware
tags:
  - perfusion
  - abcp
  - reservoir
  - venous-drainage
  - vavd
  - hardware
  - circuitry
  - filtration
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Anticoagulation and Blood Conservation"
---

# Hard-Shell Venous Reservoir

## Overview
- **Rigid, open-to-atmosphere polycarbonate blood-collection chamber** positioned immediately downstream of the [[Venous Cannulae]] and upstream of the systemic arterial pump ([[Centrifugal Pump]] or [[Roller Pump]]), serving as the primary volume capacitor, gross air trap, and cardiotomy filtration hub of a standard adult CPB circuit.
- **Integrated Dual-Chamber Architecture:**
  - **Venous Section:** Receives systemic venous drainage (via gravity siphon or [[Vacuum-Assisted Venous Drainage]] [VAVD]); incorporates a **venous screen filter ($105\text{--}120\ \mu\text{m}$)** and **silicone-antifoam-coated defoaming sponge** to coalesce and vent entrained venous air bubbles to atmosphere.
  - **Cardiotomy Section:** Receives shed mediastinal blood from pump suckers and the [[Left Ventricular Vent]]; incorporates **depth filtration ($20\text{--}40\ \mu\text{m}$)** plus **antifoam defoaming** to remove bone wax, fat globules, fibrin, microaggregates, and entrained surgical air before merging into the main venous sump.
- **Clinical Advantages over [[Soft-Shell Venous Reservoir]]:**
  - Superior **gross air handling** (continuous passive venting to atmosphere).
  - Direct **graduated volume visualization** (typically **$3000\text{--}4500\text{ mL}$** adult capacity) and easy drug/fluid/blood administration via filtered luer ports.
  - Required platform for **[[Vacuum-Assisted Venous Drainage]] (VAVD)** (rigid housing resists collapse under negative pressure).
- **Primary Trade-Offs:**
  - Creates a **blood–air interface** that promotes complement activation, platelet consumption, and [[Systemic Inflammatory Response Syndrome]] (SIRS on CPB).
  - **Cannot collapse** when empty — if volume is depleted without a servo-linked [[Level Sensor]], the arterial pump will pull air directly into the circuit ([[Massive Air Embolism]]).

## Clinical Targets & Formulas
- **Gravity Venous Drainage (Hydrostatic Siphon Pressure):**
  $$\Delta P_{\text{gravity}} = \rho g h \approx 0.74\text{ mmHg per cm of vertical height}$$
  - Positioning the reservoir **$40\text{--}60\text{ cm}$ below the right atrium** generates **$\approx -30\text{ to }-45\text{ mmHg}$** of siphon drainage pressure (further governed by Poiseuille's Law; see [[Poiseuille Law and Cannula Pressure Drop]]).
- **Minimum Operating Level (MOL) & Safety Margin:**
  - Manufacturer-specified **minimum dynamic operating volume** is typically **$150\text{--}300\text{ mL}$** (varies by model and flow rate; higher flows require higher MOL to prevent **vortexing** and air entrainment).
  - **Clinical Reserve Rule (AmSECT Standard):** Maintain reservoir level at least **$\ge 200\text{--}500\text{ mL}$ above MOL** (roughly **$5\text{--}10\text{ seconds}$ of arterial pump flow** reaction time at $5\text{ L/min}$).
  - **[[Level Sensor]] Placement:** Affix the servo-regulated low-level sensor **above the MOL** so that arterial flow automatically slows or halts before air reaches the reservoir outlet.
- **VAVD Pressure & Positive/Negative Relief Valves (When Sealed for [[Vacuum-Assisted Venous Drainage]]):**
  - Target VAVD negative pressure: **$-20\text{ to }-40\text{ mmHg}$** (avoid exceeding **$-60\text{ to }-80\text{ mmHg}$** due to [[Hemolysis on CPB]], microbubble entrainment, and caval collapse / [[Venous Line Obstruction or Chattering]]).
  - **Mandatory Reservoir Pressure Monitoring & Relief Valves:**
    - Dedicated **negative-pressure relief valve** (typically opens at **$-80\text{ to }-100\text{ mmHg}$**) and **positive-pressure relief valve** (opens at **$+2\text{ to }+15\text{ mmHg}$**, typically **$+2\text{ to }+10\text{ mmHg}$**, device-dependent) to prevent catastrophic reservoir pressurization!

## Pearls & Pitfalls
- **Positive Pressurization of a Sealed VAVD Reservoir (Lethal Hazard):** When a hard-shell reservoir is sealed for [[Vacuum-Assisted Venous Drainage]], **sucker/vent air** pumped into the cardiotomy section enters the sealed headspace. If the vacuum line is **clamped, disconnected, or turned off** without venting the reservoir to atmosphere, positive pressure builds rapidly inside the reservoir and can force **retrograde air up the venous line into the right atrium/IVC** or **rupture the reservoir** — always keep a **positive-pressure relief valve** inline, monitor reservoir pressure continuously, and **remove the VAVD vent cap immediately** whenever VAVD is turned off.
- **Vortexing & Air Entrainment at Low Levels:** Even when reservoir volume appears slightly above zero, high arterial flow ($5\text{--}6\text{ L/min}$) can create a **drain vortex** at the bottom outlet that sucks air directly into the [[Centrifugal Pump]] or [[Roller Pump]] — keep level well above MOL and verify [[Level Sensor]] acoustic gel/adhesion and servo-interlock during the [[Pre-Bypass Safety Checklist]].
- **Never Run Without an Open Vent (Gravity Drainage):** Under standard gravity drainage, the **reservoir vent port must remain open to atmosphere** (via a sterile bacterial filter). An occluded vent pressurizes the reservoir as venous blood and cardiotomy air enter, immediately stopping venous drainage ([[Inadequate Venous Return]]) and risking retrograde venous air embolism.
- **Silicone Antifoam Embolization:** Excessive cardiotomy suction ("skimming" air-blood mixtures at high RPM) strips silicone antifoam particles from the defoaming sponge and accelerates [[Hemolysis on CPB]] and lipid microembolization — minimize sucker RPM, keep sucker tips submerged in blood, and route heavy shed blood to an [[Autotransfusion Cell Saver]] when feasible.
- **Reservoir Volume as Patient Hemodynamic Indicator:** A sudden, unexplained **drop in reservoir level** indicates occult bleeding (surgical field, pleural cavity, retroperitoneum), venous return obstruction ([[Malpositioned Venous Cannula]], [[Venous Air Lock]]), or sudden **vasodilation / [[Vasoplegic Syndrome]]** (increased venous capacitance). Conversely, sudden **volume gain** suggests vasoconstriction, fluid bolus from anesthesia, or rarely a [[Heater-Cooler Leak and Blood-to-Water Contamination]].
- **Never Allow Volatile Anesthetic Contact:** Polycarbonate reservoir housings will crack and leak on contact with liquid [[Isoflurane]] or [[Sevoflurane]] from the [[Gas Blender and Vaporizer]].
