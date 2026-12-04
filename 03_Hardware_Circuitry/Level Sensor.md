---
domain: hardware
tags:
  - perfusion
  - abcp
  - level-sensor
  - safety-devices
  - air-embolism
  - venous-reservoir
  - servo-regulation
  - hardware
  - circuitry
status: verified
sources:
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Level Sensor

## Overview
- **Mandatory primary safety device** (AmSECT Standard) affixed to the outer wall of a [[Hard-Shell Venous Reservoir]] to continuously monitor blood level and **automatically slow or stop (servo-regulate)** the systemic arterial [[Roller Pump]] or [[Centrifugal Pump]] before the reservoir empties.
- **First Line of Defense Against [[Massive Air Embolism]]:** Operates upstream of the [[Hollow-Fiber Membrane Oxygenator]], [[Arterial Line Filter]], and [[Bubble Detector]] to prevent air from ever entering the arterial pump head during sudden [[Inadequate Venous Return]], [[Venous Air Lock]], or [[Malpositioned Venous Cannula]].
- **Sensing Technologies:**
  - **Ultrasonic Level Sensor (Standard):** Piezoelectric crystal coupled to the clear polycarbonate reservoir wall (via acoustic gel or silicone pad) transmits ultrasound into the reservoir; distinguishes blood from air via acoustic impedance reflection across the inner wall.
  - **Optical / Capacitive Sensors:** Detect shifts in infrared light refraction or dielectric capacitance as the fluid meniscus drops below the sensor plane.
- **Two-Tier Alarm Architecture:**
  - **Yellow (Warning / Low-Level) Sensor:** Positioned higher on the reservoir wall to provide early audible/visual warning (and optional progressive pump slow-down) while ample reaction time remains.
  - **Red (Alert / Critical Minimum) Sensor:** Mandatory lower sensor **servo-interlocked** to immediately halt the arterial pump (and trigger an electronic arterial clamp if configured with a [[Centrifugal Pump]]).
- **Soft-Shell Reservoir Distinction:** A [[Soft-Shell Venous Reservoir]] collapses as volume drops rather than forming an air–fluid meniscus; it uses a **bag-collapse pressure switch** or negative venous-inlet pressure monitor instead of an ultrasonic wall level sensor.

## Clinical Targets & Formulas
- **Reservoir Reaction Time & Minimum Safe Volume:**
  $$t_{\text{empty}} = \frac{V_{\text{reservoir}}}{Q} \qquad \Longleftrightarrow \qquad V_{\text{min}} = Q \cdot t_{\text{reaction}}$$
  - **Clinical Benchmark:** At full adult flow $Q = 5.0\text{ L/min}$ ($83.3\text{ mL/s}$), a $500\text{ mL}$ reserve empties in just **$6.0\text{ seconds}$** if venous return abruptly ceases!
- **Blood Residence Time (De-Airing Efficiency):**
  $$\tau = \frac{V_{\text{reservoir}}}{Q}$$
  - Higher operating volume increases residence time $\tau$, allowing buoyant gaseous microemboli (GME) returning from the venous line and cardiotomy suction to rise and vent rather than being drawn into the pump outlet.
- **Placement & Alarm Thresholds (AmSECT / Manufacturer Standards):**
  - **Critical (Red) Sensor Position:** Always mount **at or above the manufacturer's Minimum Operating Level (MOL)**—typically **$200\text{--}400\text{ mL}$** in adult hard-shell reservoirs (**$30\text{--}100\text{ mL}$** in pediatric reservoirs).
  - **Warning (Yellow) Sensor Position (if dual-sensor):** Typically **$400\text{--}600\text{ mL}$** (providing $\approx 5\text{--}10\text{ s}$ of warning at full flow).
  - **Pre-Bypass Functional Check ([[Pre-Bypass Safety Checklist]]):** Verify intact gel/pad coupling (no external air pockets), exact height $\ge$ MOL, active servo-interlock, and perform a **wet functional test** (briefly raising the sensor above the prime level during recirculation to confirm immediate alarm and arterial pump auto-stop) before [[Initiation of Cardiopulmonary Bypass]].

## Pearls & Pitfalls
- **Leading Historical Cause of [[Massive Air Embolism]]:** Emptying the [[Hard-Shell Venous Reservoir]] with a **disabled, misplaced, or non-servo-regulated level sensor** remains the classic sentinel perfusion error—never disable or mute the servo-stop interlock during CPB.
- **Outlet Vortexing & Microemboli Below MOL:** Operating chronically at or below the manufacturer's MOL at high flows ($4\text{--}6\text{ L/min}$) generates a funnel vortex over the outlet port, entraining showers of **gaseous microemboli (GME)** that can slip past the [[Bubble Detector]] and increase postoperative neurocognitive injury.
- **False-Wet Failure Modes:** While a detached ultrasonic sensor safely alarms as "air/empty," **thick foam, clot, or dried blood coating the inner reservoir wall**—or mounting the sensor directly over an internal structural rib/baffle—can produce a **false-wet reading**. Visually monitor the reservoir level continuously rather than relying solely on electronics.
- **[[Centrifugal Pump]] Retrograde Flow on Level-Sensor Auto-Stop:** When the level sensor halts a non-occlusive [[Centrifugal Pump]], systemic arterial pressure immediately drives **retrograde flow** from the aorta back into the venous reservoir—**clamp the arterial line immediately** (or engage an automatic electronic arterial clamp).
- **Do Not Leave Sensor Lowered After [[Retrograde Autologous Priming]] (RAP) or Weaning:** If volume temporarily dips during RAP or [[Weaning and Separation from CPB]], adjust pump flow rather than sliding the Red sensor below the MOL, where it could be forgotten when full flow resumes.
