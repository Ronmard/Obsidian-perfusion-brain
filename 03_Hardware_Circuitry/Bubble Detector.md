---
domain: hardware
tags:
  - perfusion
  - abcp
  - bubble-detector
  - air-embolism
  - ultrasound
  - safety-devices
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

# Bubble Detector

## Overview
- **Mandatory ultrasonic safety device** (AmSECT Standard) clamped onto the systemic arterial line (and frequently the cardioplegia delivery line) to detect intraluminal gas bubbles and **automatically stop (servo-regulate)** the arterial [[Roller Pump]] or [[Centrifugal Pump]] before air reaches the patient's aorta, preventing catastrophic [[Massive Air Embolism]].
- **Operating Principle (Ultrasonic Attenuation):**
  - Paired **piezoelectric transducers** (transmitter and receiver) transmit continuous or pulsed high-frequency ultrasound ($1\text{--}2\text{ MHz}$) across the blood-filled PVC tubing.
  - Liquid blood and crystalloid prime transmit ultrasound with minimal loss; when a gas bubble enters the acoustic beam, the extreme **acoustic impedance mismatch** between blood and air reflects $> 99.9\%$ of the wave, producing an abrupt signal drop at the receiver that triggers an audible/visual alarm and **servo-stop**.
- **Circuit Placement:**
  - Mounted **distal to the [[Hollow-Fiber Membrane Oxygenator]] and [[Arterial Line Filter]]** (to catch air that escaped or originated in the oxygenator/filter) and **well upstream of the [[Arterial Cannulae]]** so that tubing transit distance exceeds the pump's stopping distance.
  - Also deployed on cardioplegia lines (upstream of [[Cardioplegia Delivery Cannulae]]) to prevent coronary artery air embolism.

## Clinical Targets & Formulas
- **Acoustic Impedance & Reflection Coefficient:**
  $$Z = \rho c \qquad \text{and} \qquad R = \left(\frac{Z_{\text{air}} - Z_{\text{blood}}}{Z_{\text{air}} + Z_{\text{blood}}}\right)^2$$
  - $Z_{\text{blood}} \approx 1.6 \times 10^6\text{ kg/(m}^2\cdot\text{s)}$ vs. $Z_{\text{air}} \approx 400\text{ kg/(m}^2\cdot\text{s)}$ $\implies R \approx 0.999+$ (near-complete reflection at any blood–gas interface).
- **Arterial Line Velocity & Safe Stopping Distance:**
  $$v_{\text{line}} = \frac{Q}{\pi r^2} \qquad \text{and} \qquad d_{\text{stop}} = v_{\text{line}} \cdot t_{\text{response}}$$
  - **Clinical Benchmark:** At $Q = 5.0\text{ L/min}$ ($83.3\text{ mL/s}$) through $3/8\text{"}$ ID tubing ($A \approx 0.71\text{ cm}^2$), blood travels at **$v \approx 117\text{ cm/s}$ ($\approx 1.2\text{ m/s}$)**. Even a $0.3\text{ s}$ detection-plus-pump-coast-down delay advances an air bolus **$\approx 35\text{ cm}$** downstream—mandating detector placement near the pump/ALF outlet rather than near the patient.
- **Detection Thresholds & Safety Requirements:**
  - **Macro-Air Detection Threshold:** Single-bubble diameter threshold is typically **$\ge 300\text{--}500\ \mu\text{m}$** in adult $3/8\text{"}$ tubing (pediatric/neonatal inserts for $1/4\text{"}$ or $3/16\text{"}$ tubing are calibrated tighter at **$\approx 200\text{--}300\ \mu\text{m}$**); systems with cumulative or gross-bolus alarms additionally trigger at **$\ge 0.05\text{--}0.1\text{ mL}$** ($50\text{--}100\ \mu\text{L}$) of total air.
  - **Servo-Interlock (Mandatory):** Must be actively **servo-regulated** to halt the arterial pump immediately upon alarm (and close an automatic arterial line clamp when paired with a [[Centrifugal Pump]]).
  - **Pre-Bypass Verification ([[Pre-Bypass Safety Checklist]]):** Confirm matching tubing-size insert, intact acoustic coupling, audible alarm, and **functional pump auto-stop** during wet recirculation prior to [[Initiation of Cardiopulmonary Bypass]].

## Pearls & Pitfalls
- **Never Disable Servo-Regulation:** Turning off or overriding the bubble detector interlock during CPB is a critical safety violation. Repeated alarms demand immediate investigation of the air source (low [[Hard-Shell Venous Reservoir]] level, [[Venous Air Lock]] traversing the oxygenator, excessive [[Vacuum-Assisted Venous Drainage]] negative pressure, loose pre-pump luer/connector, or oxygenator fiber rupture).
- **[[Centrifugal Pump]] Retrograde Exsanguination on Auto-Stop:** While a stopped [[Roller Pump]] remains occlusive, an auto-stopped **[[Centrifugal Pump]]** is non-occlusive—systemic arterial pressure immediately drives **retrograde flow** from the aorta back into the venous reservoir. Always **clamp the arterial line immediately** upon auto-stop (or use a servo-linked electronic arterial clamp).
- **False Alarms from Poor Acoustic Coupling:** External air gaps between the PVC tubing and sensor face (wrong tubing insert size, dry/cracked gel on gel-coupled transducers, or tubing not fully seated in the sensor jaw) cause false-positive pump stops—verify firm seating and coupling before bypass.
- **Does Not Replace the [[Arterial Line Filter]] for Microbubbles:** Arterial bubble detectors arrest **gross/macro-air** ($\ge 300\ \mu\text{m}$) but do **not** stop showers of fine gaseous microemboli ($20\text{--}100\ \mu\text{m}$); GME prevention still relies on the [[Arterial Line Filter]], [[Level Sensor]], proper [[Circuit Priming and Debubbling]], and avoiding excessive VAVD.
- **Post-Trigger Recovery Protocol:** When a true air alarm stops the pump, **clamp the arterial line immediately**, visually inspect the distal line to confirm whether air reached the patient (if yes, execute [[Massive Air Embolism]] and [[Retrograde Cerebral Perfusion for Air Embolism]]), eliminate the air entry source, and **recirculate/debubble** via the AV bridge or filter purge port before resuming flow.
