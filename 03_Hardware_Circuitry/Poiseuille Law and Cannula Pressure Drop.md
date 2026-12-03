---
domain: hardware
tags:
  - perfusion
  - abcp
  - poiseuille-law
  - fluid-dynamics
  - pressure-drop
  - reynolds-number
  - cannulae
  - hemolysis
  - hardware
  - circuitry
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Mongero & Beck, On Bypass: Advanced Perfusion Techniques"
  - "Montoya JP et al., ASAIO Trans (1991) — Standardized M-Number for Cannula Performance"
  - "AmSECT Standards and Guidelines for Perfusion Practice (2023)"
---

# Poiseuille Law and Cannula Pressure Drop

## Overview
- **Core fluid-dynamics framework** describing the relationship between volumetric blood flow ($Q$), driving pressure gradient ($\Delta P$), blood viscosity ($\eta$), conduit length ($L$), and internal radius ($r$) across extracorporeal tubing, connectors, [[Arterial Cannulae]], [[Venous Cannulae]], and [[Cardioplegia Delivery Cannulae]].
- **Dominance of Internal Radius ($r^4$):** Because hydraulic resistance scales inversely with the **fourth power of internal radius**, the narrowest lumen in the circuit (almost always the **arterial cannula tip**) generates the vast majority of total arterial line resistance, peak jet velocity, and wall shear stress.
- **Laminar vs. Turbulent Flow:** Poiseuille's law strictly describes **steady, laminar flow** of a Newtonian fluid through a rigid cylindrical tube. At high CPB flows through narrow cannulae or abrupt step-down connectors, flow transitions to **turbulent flow** (predicted by the **Reynolds number**, $Re$), where $\Delta P$ escalates quadratically ($\Delta P \propto Q^2$) and drives mechanical erythrocyte trauma ([[Hemolysis on CPB]]) and cavitation.
- **Montoya M-Number:** A standardized dimensionless manufacturer index describing a cannula's pressure-flow resistance across varying flows and viscosities; a **lower M-number indicates lower resistance** (better flow capacity for a given $\Delta P$).

## Clinical Targets & Formulas
- **Hagen–Poiseuille Law (Laminar Flow):**
  $$Q = \frac{\Delta P \cdot \pi r^4}{8 \eta L} \qquad \Longleftrightarrow \qquad \Delta P = \frac{8 \eta L Q}{\pi r^4} \qquad \text{and} \qquad R = \frac{8 \eta L}{\pi r^4}$$
  - **Fourth-Power Impact:** Halving internal radius ($r \to 0.5r$) increases resistance and pressure drop **16-fold** ($2^4 = 16$). Stepping up venous tubing from $3/8\text{"}$ to $1/2\text{"}$ increases flow capacity by $(0.50 / 0.375)^4 \approx \mathbf{3.16\times}$ at an identical siphon gradient.
- **Reynolds Number ($Re$) — Laminar-to-Turbulent Transition:**
  $$Re = \frac{\rho v D}{\eta} = \frac{4 \rho Q}{\pi D \eta}$$
  - $\rho \approx 1.055\text{ g/cm}^3$ (whole blood density), $v = \frac{Q}{\pi r^2}$ (mean velocity), $D = 2r$ (internal diameter).
  - **Laminar flow:** $Re < 2000$ (parabolic velocity profile; $\Delta P \propto Q$).
  - **Transitional flow:** $2000 \le Re \le 4000$.
  - **Turbulent flow:** $Re > 4000$ (blunted profile, eddies, high wall shear stress; $\Delta P \propto Q^2$).
- **Bernoulli Principle (Orifice Acceleration & Kinetic Energy):**
  $$P_1 + \frac{1}{2}\rho v_1^2 + \rho g h_1 = P_2 + \frac{1}{2}\rho v_2^2 + \rho g h_2$$
  - As blood accelerates through a narrow cannula orifice ($v_2 \gg v_1$), local static pressure drops sharply, risking **gaseous cavitation** and high-velocity "sandblasting" of aortic atheroma.
- **French Sizing vs. Internal Lumen:**
  $$\text{Outer Diameter (mm)} = \frac{\text{French (Fr)}}{3}$$
  - French size specifies **outer diameter (OD)**, not internal diameter ($ID$); wall thickness directly alters $r^4$.
- **Clinical Pressure Drop & Viscosity Benchmarks:**
  - **Arterial Cannula $\Delta P$:** Target **$< 100\text{ mmHg}$** at full calculated CPB flow ($CI = 2.2\text{--}2.4\text{ L/min/m}^2$).
  - **Total Systemic Arterial Line Pressure ([[Line Pressure Transducer]]):** Maintain **$< 250\text{--}300\text{ mmHg}$** (alarm/servo-cutoff typically **$300\text{ mmHg}$**).
  - **Venous Siphon Driving Gradient:** $1\text{ cm H}_2\text{O} = 0.735\text{ mmHg}$ (typical $50\text{--}70\text{ cm}$ table-to-reservoir drop $\approx 37\text{--}51\text{ mmHg}$). If using [[Vacuum-Assisted Venous Drainage]] (VAVD), target **$-20\text{ to }-40\text{ mmHg}$** and avoid exceeding **$-60\text{ to }-80\text{ mmHg}$** of negative pressure.
  - **Temperature & Hematocrit Effect on Viscosity ($\eta$):** Whole blood $\eta \approx 3\text{--}4\text{ cP}$ at $37^\circ\text{C}$ ($Hct = 40\%$); **each $1^\circ\text{C}$ drop increases viscosity by $\approx 2\%$**, which is partially offset by CPB hemodilution ($Hct \approx 24\text{--}28\%$).

## Pearls & Pitfalls
- **Real-World Deviations from Poiseuille:** Whole blood is **non-Newtonian (shear-thinning)**—viscosity increases at low shear rates (stasis/rouleaux) and decreases at high shear rates. Furthermore, adult [[Arterial Cannulae]] tips routinely operate in **turbulent flow ($Re > 3000$)** at $4\text{--}6\text{ L/min}$, so doubling flow can **quadruple** cannula $\Delta P$.
- **Wall Thickness Matters More Than French Number:** A thin-walled, wire-reinforced $20\text{ Fr}$ cannula can have a larger $ID$ (and dramatically lower $\Delta P$) than a thick-walled $22\text{ Fr}$ PVC cannula—always verify the manufacturer's **pressure-flow curve** or **M-number** rather than assuming equal performance from French size alone.
- **Why Tubing Length Rarely Causes High Line Pressure:** Because $\Delta P$ is only linearly proportional to $L$ but inversely proportional to $r^4$, trimming $30\text{ cm}$ of $3/8\text{"}$ arterial tubing barely lowers line pressure—when troubleshooting [[High Arterial Line Pressure Algorithm]], suspect **cannula malposition/kink**, **undersized cannula**, **aortic wall abutment**, **[[Aortic Dissection on CPB]]**, or **oxygenator/filter thrombosis** first.
- **Deep Hypothermia + Polycythemia Trap:** During cooling for [[Deep Hypothermic Circulatory Arrest]] ($18\text{--}20^\circ\text{C}$), rising blood viscosity ($\eta$) significantly elevates arterial line pressure and slows gravity venous drainage ([[Hypothermia Physiology]])—adequate hemodilution ($Hct \approx 22\text{--}26\%$) preserves microvascular perfusion and reduces circuit resistance.
- **Connector Step-Downs & Kinks:** An internal lip on a mismatched connector or a partial tubing kink creates abrupt local narrowing, triggering **turbulence, elevated shear stress, [[Hemolysis on CPB]], and microbubble formation** even if total circuit length is short.
