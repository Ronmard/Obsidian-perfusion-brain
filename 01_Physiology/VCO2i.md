---
domain: physiology
tags:
  - perfusion
  - abcp
  - oxygen-transport
  - goal-directed-perfusion
  - metabolism
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "de Somer F, et al. O2 delivery and CO2 production during cardiopulmonary bypass as determinants of acute kidney injury. Crit Care. 2011."
  - "Ranucci M, et al. Goal-directed perfusion to reduce acute kidney injury: A randomized trial (GIFT). J Thorac Cardiovasc Surg. 2018."
---

# VCO2i

## Overview
- **Indexed Carbon Dioxide Production ($V CO_2i$):** Volume of $CO_2$ produced by systemic metabolism (or eliminated across the [[Hollow-Fiber Membrane Oxygenator]] exhaust port) per minute, normalized to **body surface area (BSA)** in $\text{mL/min/m}^2$.
- **Aerobic vs. Anaerobic $CO_2$ Generation:**
  - Under **aerobic metabolism**, $V CO_2i$ tracks [[VO2i]] proportionally via the **respiratory quotient ($RQ$)** ($V CO_2 / V O_2 \approx 0.8$ for a mixed diet; $1.0$ for pure carbohydrate).
  - Under **anaerobic metabolism** (when [[DO2i]] drops below $DO_{2\text{crit}}$), lactic acid is buffered by plasma bicarbonate ($H^+ + HCO_3^- \rightarrow H_2CO_3 \rightarrow H_2O + CO_2$), generating **excess non-aerobic $CO_2$** and driving $RQ > 1.0$.
- **Role in [[Goal-Directed Perfusion]]:** Real-time capnography on the oxygenator gas exhaust port enables continuous measurement of $V CO_2i$ and the **$DO_2i / V CO_2i$ ratio**, providing an early warning of occult tissue dysoxia and [[Acute Kidney Injury on CPB]] **before** serum lactate rises (see [[Lactate Metabolism]]).
- **Sweep Gas Control:** Because $CO_2$ elimination across a [[Hollow-Fiber Membrane Oxygenator]] is directly governed by **sweep gas flow** (via the [[Gas Blender and Vaporizer]]), $V CO_2i$ dictates the sweep-to-blood flow ratio needed to maintain target $P_aCO_2$ under [[Alpha-Stat vs pH-Stat Blood Gas Management]].

## Clinical Targets & Formulas
- **Oxygenator Exhaust Capnography Formula:**
  $$V CO_2 = \dot{V}_{\text{sweep}} \times F_{e}CO_2 \times 1000 \quad (\text{mL/min})$$
  $$V CO_2i = \frac{V CO_2}{\text{BSA}} \quad (\text{mL/min/m}^2)$$
  - $\dot{V}_{\text{sweep}}$ = oxygenator sweep gas flow rate ($\text{L/min}$, STPD-corrected).
  - $F_{e}CO_2$ = fractional concentration of $CO_2$ in the oxygenator exhaust gas ($P_{e}CO_2 / P_{\text{atm}}$).
- **Respiratory Quotient ($RQ$):**
  $$RQ = \frac{V CO_2}{V O_2} = \frac{V CO_2i}{V O_2i}$$
- **Normal & CPB Clinical Thresholds:**
  - **Normal resting normothermic $V CO_2i$:** $90\text{--}120\text{ mL/min/m}^2$ (typically $50\text{--}80\text{ mL/min/m}^2$ under general anesthesia and mild hypothermia on CPB).
  - **Critical $DO_2i / V CO_2i$ ratio (GDP threshold):** **$> 5.0\text{--}5.3$** (a ratio **$< 5.0$** strongly predicts anaerobic metabolism, hyperlactatemia, and postoperative [[Acute Kidney Injury on CPB]]).
  - **Anaerobic $RQ$ threshold:** **$RQ > 1.0$** (or sudden rise in $V CO_2i$ disproportionate to [[VO2i]] at constant sweep flow) indicates bicarbonate buffering of lactic acid.
  - **Typical normothermic CPB sweep-to-blood flow ratio:** $\sim 0.7\text{--}1.0 : 1$ (adjusted to keep $P_aCO_2 = 35\text{--}45\text{ mmHg}$).

## Pearls & Pitfalls
- **Why $DO_2i / V CO_2i$ beats [[DO2i]] alone:** During hypothermia ([[Hypothermia Physiology]]), metabolic demand drops, so a lower [[DO2i]] may still be adequate; conversely, during [[Rewarming Protocol]] or fever, $V CO_2i$ surges—monitoring $DO_2i / V CO_2i > 5.0$ dynamically indexes oxygen supply to real-time metabolic demand.
- **Exhaust port sampling pitfall:** Moisture condensation, partial obstruction, or room-air entrainment at the oxygenator exhaust port falsely lowers $F_{e}CO_2$ and underestimates $V CO_2i$; always ensure a dry, sealed capnography sampling line and never occlude the exhaust port (risk of [[Massive Air Embolism]] via transmembrane gas pressurization).
- **Transient washout artifacts:** Rapidly increasing sweep gas flow, administering [[Sodium Bicarbonate]], or opening a cross-clamp / rewarming peripheral vascular beds produces a **transient spike** in measured $V CO_2i$ from dissolved $CO_2$ washout rather than new aerobic metabolism—interpret trends over $3\text{--}5\text{ minutes}$ alongside [[Inline Blood Gas Monitor]] $P_aCO_2$.
- **[[Malignant Hyperthermia on CPB]] red flag:** An abrupt, unexplained, massive surge in exhaust $P_{e}CO_2$ and $V CO_2i$ refractory to escalating sweep gas flow (paired with falling [[SvO2]] and rising lactate/temperature) is the earliest perfusion sign of malignant hyperthermia.
- **[[Polymethylpentene Oxygenator]] vs. polypropylene:** Plasma leakage or water condensation inside hollow fibers impairs $CO_2$ diffusion and lowers exhaust $F_{e}CO_2$ while arterial $P_aCO_2$ rises—distinguish impaired oxygenator gas transfer ([[Oxygenator Failure and Changeout]]) from reduced metabolic $V CO_2i$ by checking an arterial blood gas.
