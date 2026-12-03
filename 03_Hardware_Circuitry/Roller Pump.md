---
domain: hardware
tags:
  - perfusion
  - abcp
  - pump
  - hardware
  - circuitry
  - positive-displacement
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
---

# Roller Pump

## Overview
- **Positive-displacement, occlusive peristaltic pump** consisting of two opposing rollers ($180^\circ$ apart) rotating inside a curved semicircular backing plate (**raceway**) that compresses flexible blood tubing to propel fluid forward.
- **Clinical Roles on CPB:**
  - **Systemic Arterial Pump:** Widely used in adult and especially [[Pediatric and Neonatal CPB]] (due to low priming volume, precise low-flow control, and no retrograde backflow when stopped).
  - **Auxiliary Pumps:** Universal standard for **cardiotomy suction**, **[[Left Ventricular Vent]]**, and **cardioplegia delivery** ([[Antegrade Cardioplegia Delivery]], [[Retrograde Cardioplegia Delivery]]).
- **Hemodynamic Characteristics:**
  - **Afterload-Independent Flow:** Delivers a fixed stroke volume per revolution regardless of downstream resistance (up to the point of tubing rupture or retrograde slip in under-occluded heads).
  - **No Retrograde Exsanguination at Zero RPM:** When properly occluded, the compressed raceway prevents backward blood flow from the patient when the pump is turned off (unlike a [[Centrifugal Pump]], which requires immediate line clamping).
  - **Tubing Materials:** Medical-grade **PVC** (standard CPB tubing; stiffens with hypothermia; proprietary low-spallation formulations such as **Tygon** offer improved durability) or **silicone** (superior flexibility during hypothermia and lower hemolysis, but higher spallation/tear risk over long runs).

## Clinical Targets & Formulas
- **Volumetric Flow Equation:**
  $$Q = \text{SV}_{\text{rev}} \times \text{RPM}$$
  where stroke volume per complete $360^\circ$ revolution ($\text{SV}_{\text{rev}}$) depends on tubing internal radius ($r$) and effective compressed raceway length ($L$):
  $$\text{SV}_{\text{rev}} = \pi r^2 L$$
  - Typical approximate outputs (standard $6\text{"}$ twin-roller head):
    - **$1/2\text{"}$ ID tubing:** $\approx 50\text{--}60\text{ mL/rev}$ (adult arterial).
    - **$3/8\text{"}$ ID tubing:** $\approx 25\text{--}35\text{ mL/rev}$ (small adult / pediatric arterial).
    - **$1/4\text{"}$ ID tubing:** $\approx 10\text{--}15\text{ mL/rev}$ (sucker, vent, cardioplegia, neonatal arterial).
- **Occlusion Setting Target ([[Pump Occlusion Calibration]]):**
  - **Just Non-Occlusive (Static Fluid Column Method):** **$1\text{ cm/min}$ drop** at a $75\text{--}100\text{ cm}$ hydrostatic fluid column (or $1\text{ inch/min}$ at $30\text{ inches}$).
  - **Dynamic Pressure Drop Method:** Pressurize outlet to $250\text{--}300\text{ mmHg}$ and adjust until pressure falls slowly ($\sim 1\text{ mmHg/sec}$ or stabilizes at $150\text{--}200\text{ mmHg}$ depending on institutional protocol).
- **Mandatory Safety Interlocks (AmSECT Standards):**
  - **[[Line Pressure Transducer]]:** Pre-oxygenator alarm at **$250\text{--}300\text{ mmHg}$**; servo-regulated auto-slow/cutoff at **$\le 300\text{--}350\text{ mmHg}$** ([[High Arterial Line Pressure Algorithm]]).
  - **[[Level Sensor]]:** Servo-linked to arterial roller pump to halt flow before the [[Hard-Shell Venous Reservoir]] empties.
  - **[[Bubble Detector]]:** Ultrasonic sensor on the arterial outlet servo-linked to stop the pump upon macro-bubble detection.
  - **Backup Manual Drive:** Hand crank immediately available on the heart-lung machine ([[Electrical Power Failure and Hand Cranking]]).

## Pearls & Pitfalls
- **Will Pump Unlimited Air ([[Massive Air Embolism]]):** Unlike a [[Centrifugal Pump]] (which de-primes and stops pumping upon entraining $30\text{--}50\text{ mL}$ of air), a roller pump will actively propel massive volumes of air into the patient if the reservoir runs dry — **never** bypass [[Level Sensor]] or [[Bubble Detector]] interlocks.
- **Line Rupture / Blowout Hazard:** Because it is positive-displacement, pumping against a clamped arterial line, kinked [[Arterial Cannulae]], or thrombosed [[Hollow-Fiber Membrane Oxygenator]] rapidly generates $> 600\text{--}1000\text{ mmHg}$, risking [[Arterial Line Disruption or Disconnection]] unless protected by a servo-regulated [[Line Pressure Transducer]].
- **Negative Pressure Cavitation & [[Hemolysis on CPB]]:** Pumping against an occluded inlet (clamped venous/suction line or empty reservoir) generates extreme negative pressure ($< -300\text{ mmHg}$), causing dissolved gas **cavitation** (microbubbles) and severe mechanical hemolysis.
- **Flow Display Accuracy Depends on Console Calibration:** The digital flow readout is **calculated** from $\text{RPM} \times \text{selected tubing ID}$ (not directly measured by an ultrasonic flow probe). Entering the wrong tubing ID on the console or running an under-occluded pump against high afterload produces falsely elevated flow readings (risking low [[DO2i]]).
- **Spallation & Tubing Creep:** Repetitive roller compression sheds microscopic plastic particles (**spallation**) from the inner tubing wall (captured by the [[Arterial Line Filter]]) and causes longitudinal tubing migration (**creep**) in the direction of rotation — secure raceway clamps tightly and inspect for wear during long cases ([[Pump Head or Raceway Failure]]).
- **Over-Occlusion vs Under-Occlusion Trade-off:** **Over-occlusion** increases mechanical [[Hemolysis on CPB]], platelet destruction, and raceway tubing rupture; **under-occlusion** causes retrograde regurgitant slip across the rollers, reducing true forward flow and generating high-shear hemolysis.
