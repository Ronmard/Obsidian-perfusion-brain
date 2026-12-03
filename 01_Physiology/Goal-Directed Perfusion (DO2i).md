---
domain: physiology
tags:
  - perfusion
  - abcp
  - goal-directed-perfusion
  - oxygen-transport
  - cpb
status: verified
sources:
  - "Ranucci M, et al. Goal-directed perfusion to reduce acute kidney injury: A randomized trial (GIFT). J Thorac Cardiovasc Surg. 2018;156(5):1918-1927."
  - "de Somer F, et al. O2 delivery and CO2 production during cardiopulmonary bypass as determinants of acute kidney injury. Crit Care. 2011;15(4):R192."
  - "2024 EACTS/EACTAIC/EBCP Guidelines on Cardiopulmonary Bypass in Adult Cardiac Surgery"
  - "STS/SCA/AmSECT/SABM Update to the Clinical Practice Guidelines on Patient Blood Management (2021)"
---

# Goal-Directed Perfusion (DO2i)

## Overview
- Evidence-based perfusion management strategy that actively titrates CPB pump flow ($Q$), hemoglobin concentration, and oxygenation to keep indexed oxygen delivery ([[DO2i]]) above the critical anaerobic threshold ($DO_2i_{\text{crit}}$) throughout bypass.
- Replaces static BSA-based flow targets ($2.2\text{--}2.4\text{ L/min/m}^2$), which frequently under-deliver oxygen during [[Cardiopulmonary Bypass SIRS & Hemodilution]] or normothermic/rewarming phases.
- Primarily targets preservation of end-organ aerobic metabolism—especially renal medullary perfusion, which is exquisitely vulnerable to hypoxia—significantly reducing [[Acute Kidney Injury on CPB]] (AKIN Stage 1 reduction demonstrated in the multicenter GIFT randomized trial; Class I recommendation in EACTS/EACTAIC/EBCP guidelines).
- Integrates real-time [[Inline Blood Gas Monitor]] data (Hb/Hct, $S_aO_2$, $P_aO_2$, [[SvO2]]) with arterial pump flow and exhaust capnography ([[VCO2i]]) to guide dynamic flow adjustments, hemoconcentration, and blood conservation ([[Goal-Directed Perfusion]]).

## Clinical Targets & Formulas
- **Indexed Oxygen Delivery ($DO_2i$, in $\text{mL } O_2/\text{min/m}^2$):**
  $$DO_2i = Q_i \times \left[(1.34 \times \text{Hb} \times S_aO_2) + (0.0031 \times P_aO_2)\right] \times 10$$
  - Where $Q_i = \frac{\text{Pump Flow (L/min)}}{\text{BSA (m}^2\text{)}}$; if estimating from hematocrit, $\text{Hb} \approx \frac{\text{Hct}}{3}$.
- **Required Pump Flow Index ($Q_i$) to Meet a Target $DO_2i$:**
  $$Q_i = \frac{DO_2i_{\text{target}}}{C_aO_2 \times 10}$$
  - Example: At $\text{Hb} = 8.0\text{ g/dL}$, $S_aO_2 = 1.00$, $P_aO_2 = 200\text{ mmHg}$ ($C_aO_2 \approx 11.34\text{ mL/dL}$), maintaining $DO_2i = 280\text{ mL/min/m}^2$ requires $Q_i \approx 2.47\text{ L/min/m}^2$ (exceeding standard $2.2\text{--}2.4\text{ L/min/m}^2$).
- **Critical & Target Thresholds (Normothermic / Mild Hypothermic Adult CPB):**
  - **Critical threshold ($DO_2i_{\text{crit}}$):** $262\text{--}272\text{ mL/min/m}^2$ (duration/area-under-curve below threshold correlates strongly with postoperative AKI and hyperlactatemia).
  - **Clinical GDP target:** $DO_2i \ge 280\text{--}300\text{ mL/min/m}^2$ (GIFT trial target $\ge 280\text{ mL/min/m}^2$).
  - **$DO_2i / VCO_2i$ Ratio:** Target $> 5.0\text{--}5.3$ (de Somer et al., 2011 identified $< 5.3$ as an independent AKI cutoff; ratio $< 5.0\text{--}5.3$ signals anaerobic $CO_2$ generation from bicarbonate buffering of lactic acid).
  - **Indexed $CO_2$ Production ([[VCO2i]]):** Elevated $VCO_2i$ ($> 60\text{ mL/min/m}^2$ during mild hypothermia, or disproportionate rises during normothermia/rewarming that drive $DO_2i / VCO_2i < 5.0\text{--}5.3$) triggers assessment for inadequate $DO_2i$, light anesthesia, or hyperthermia.
  - **[[SvO2]] / [[O2ER]]:** Maintain $S_vO_2 \ge 70\text{--}75\%$ and $O_2ER < 30\%$ (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).

## Pearls & Pitfalls
- **Hierarchical intervention to defend $DO_2i$:** (1) Increase pump flow ($Q$) within safe [[Arterial Cannulae]] line pressure and venous return limits (using [[Vacuum-Assisted Venous Drainage]] if needed); (2) Minimize prime dilution via [[Retrograde Autologous Priming]] (RAP), [[Venous Antegrade Priming]] (VAP), and [[Conventional Ultrafiltration]] (CUF); (3) Transfuse PRBCs only if maximal achievable flow cannot sustain $DO_2i \ge 270\text{--}280\text{ mL/min/m}^2$; (4) Mildly lower temperature or deepen anesthesia to reduce [[VO2i]].
- **Avoid chasing $DO_2i$ with excessive arterial pressure:** High [[Mean Arterial Pressure]] driven by vasopressors ([[Phenylephrine]], [[Norepinephrine]]) does not increase $DO_2i$ and may impair renal/splanchnic microcirculation if pump flow is inadequate.
- **Calibration drift pitfall:** Inline optical Hb/Hct sensors drift during rapid hemodilution or temperature shifts; recalibrate against lab blood gas whenever $DO_2i$ hovers near $280\text{ mL/min/m}^2$ to avoid unnecessary PRBC transfusion or occult hypoperfusion.
- **Temperature modifies $DO_2i_{\text{crit}}$:** Deep or moderate hypothermia reduces [[VO2i]] via [[Hypothermia Physiology]], lowering the critical $DO_2i$ threshold; however, during [[Rewarming Protocol]], $VO_2i$ rises rapidly and $DO_2i$ must be restored $\ge 280\text{--}300\text{ mL/min/m}^2$ early.
- **Venous return is the bottleneck:** Inability to raise pump flow to achieve target $DO_2i$ is most often caused by [[Inadequate Venous Return]] or [[Malpositioned Venous Cannula]]—communicate immediately with the surgeon before defaulting to red cell transfusion.
