---
domain: emergency
tags:
  - perfusion
  - abcp
  - emergency
  - venous-air-lock
  - venous-drainage
  - crisis-management
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero LB, Beck JR. On Bypass: Advanced Perfusion Techniques (Humana Press, 2008)"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
  - "Cardiopulmonary Bypass: Principles and Practice (Hensley / Kaplan)"
---

# Venous Air Lock

## Overview
- **Venous Air Lock** is the abrupt loss or severe reduction of **gravity-siphon venous drainage** into the **[[Hard-Shell Venous Reservoir]]** caused by a large volume of air entering the venous drainage tubing, breaking the continuous fluid column required for siphon drainage.
- **Physics of Siphon Failure:**
  - Gravity venous drainage relies on an uninterrupted column of blood extending from the right atrium down to the venous reservoir ($\Delta h$).
  - When a substantial air column enters the venous line, the lower density of air compared to blood ($\rho_{\text{air}} \approx 0.0012\text{ g/mL}$ vs. $\rho_{\text{blood}} \approx 1.055\text{ g/mL}$) collapses the hydrostatic pressure gradient driving siphon flow, halting venous return while the arterial pump continues emptying the reservoir.
- **Common Causes:**
  - Loose or torn **right atrial / caval purse-string sutures** (classic cause during bicaval cannulation or right atriotomy).
  - **Atrial side-holes** of a two-stage or single **[[Venous Cannulae|venous cannula]]** inadvertently pulled partially outside the right atrium (especially during cardiac lifting/retraction for lateral/inferior wall CABG).
  - Unsnared **IVC/SVC** or open **right atrium** while venous drainage is active.
  - Loose tubing connections, cracked Y-connectors, or open stopcocks/sampling ports on the negative-pressure venous line.
  - **Excessive negative pressure** during **[[Vacuum-Assisted Venous Drainage|VAVD]]** or **[[Kinetic-Assisted Venous Drainage|KAVD]]** pulling air across a tight purse-string or open central venous line.
- **Immediate Crisis Response Algorithm:**
  1. **Alert the Surgical Team Immediately:** Announce *"Venous air lock — dropping flow!"*
  2. **Reduce Arterial Pump Flow Immediately:** Match arterial flow to declining venous return to **protect the [[Hard-Shell Venous Reservoir]] level** and prevent catastrophic **[[Massive Air Embolism]]** (never allow the reservoir to empty!).
  3. **Stop Air Entrainment at the Source:** Surgeon inspects and tightens purse-string sutures, repositions the **[[Venous Cannulae|venous cannula]]**, checks caval snares, or temporarily clamps the offending limb (e.g., SVC vs. IVC in bicaval cannulation).
  4. **Clear the Air Lock (Escalating Maneuvers):**
     - **Lift and "Walk" / Milk the Venous Tubing:** Elevate the venous tubing sequentially from the surgical field toward the reservoir ("walking the air down") so gravity advances the air bolus into the venous reservoir.
     - **Initiate or Increase [[Vacuum-Assisted Venous Drainage|VAVD]]:** Apply brief controlled vacuum (**$-20\text{ to }-40\text{ mmHg}$**) to the hard-shell reservoir to pull the air column rapidly into the reservoir (verify reservoir vent port is closed/regulated and positive/negative relief valve is active).
     - **Refill the Venous Line (Retrograde Fill / Re-Prime):** If gravity walking and VAVD fail (or in a closed **[[Soft-Shell Venous Reservoir]]** / **[[Kinetic-Assisted Venous Drainage|KAVD]]** circuit where air reaches the centrifugal pump), **clamp the venous line**, stop flow briefly if needed, **fill the venous line with crystalloid/blood** (via the **AV bridge**, **retrograde from the surgical field**, or a dedicated prime port), and release the clamp to re-establish a solid fluid column.
  5. **Restore Full Arterial Flow:** Once continuous venous drainage returns and reservoir volume stabilizes, smoothly return arterial flow to target **[[Cardiac Output and Cardiac Index|CI]]** / **[[DO2i]]**.

## Clinical Targets & Formulas
- **Hydrostatic Siphon Pressure (Gravity Drainage):**
  $$\Delta P_{\text{siphon}} = \rho \cdot g \cdot \Delta h$$
  - For blood ($\rho \approx 1.055\text{ g/cm}^3$): every **$10\text{ cm}$** of vertical height difference between the patient's right atrium and the venous reservoir blood level generates approximately **$7.8\text{ mmHg}$** of negative siphon pressure.
  - Standard operating table-to-reservoir height difference: **$\Delta h = 40\text{--}60\text{ cm}$** ($\approx 30\text{--}45\text{ mmHg}$ gravity siphon pressure).
- **Safe VAVD Assist Thresholds (When Clearing Air Lock):**
  - **Target Vacuum:** **$-20\text{ to }-40\text{ mmHg}$** (maximum **$-60\text{ mmHg}$** briefly; avoid $> -60\text{ to }-80\text{ mmHg}$ due to **[[Hemolysis on CPB|hemolysis]]**, microbubble entrainment across the oxygenator, and caval collapse).
- **Reservoir Safety Margin:**
  - Maintain **[[Hard-Shell Venous Reservoir]]** volume above the manufacturer's minimum operating level (typically **$\ge 200\text{--}300\text{ mL}$** in adults) and above the **[[Level Sensor]]** low-alarm threshold at all times during air-lock clearance.

## Pearls & Pitfalls
- **Never Chase a Venous Air Lock by Maintaining High Arterial Flow:** Keeping full arterial flow while venous return is blocked will drain the reservoir dry in **seconds** (e.g., at $5\text{ L/min} = 83\text{ mL/sec}$, a $300\text{ mL}$ reservoir empties in $< 4\text{ seconds}$), turning a recoverable **Venous Air Lock** into a fatal **[[Massive Air Embolism]]**.
- **[[Kinetic-Assisted Venous Drainage|KAVD]] & [[Soft-Shell Venous Reservoir]] Circuits Are Especially Vulnerable:** Because a **[[Centrifugal Pump]]** placed on the venous line will **de-prime (air-lock)** immediately when large air enters the pump head, KAVD requires stopping/clamping and actively de-airing the venous pump head, and soft-shell reservoirs require careful active purging to prevent air from passing to the arterial pump.
- **Persistent Air Bubbles Despite Tight Purse-Strings? Check Central Lines:** An open or uncapped **central venous catheter (CVC)**, **PA catheter introducer side-port**, or **dialysis catheter** exposed to negative venous siphon pressure can continuously entrain room air into the SVC/RA.
- **Remember the Reservoir Defoamer & Microemboli Risk:** Large volumes of venous air churned through the venous reservoir defoamer increase **gaseous microemboli (GME)** crossing to the arterial side—keep the **[[Arterial Line Filter]]** purge line open, verify the **[[Bubble Detector]]** is active, and avoid excessive VAVD negative pressure once the air lock is cleared.
- **Eliminate Dependent "Loops" in the Venous Line:** Excess venous tubing hanging below the reservoir inlet creates a **dependent U-trap** where air collects and resists gravity clearance—keep the venous line sloping continuously downward from table to reservoir.
