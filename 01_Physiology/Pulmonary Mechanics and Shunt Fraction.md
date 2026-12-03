---
domain: physiology
tags:
  - perfusion
  - abcp
  - pulmonary-physiology
  - shunt-fraction
  - gas-exchange
  - ecmo
status: verified
sources:
  - "West's Respiratory Physiology: The Essentials, 11th Ed."
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
---

# Pulmonary Mechanics and Shunt Fraction

## Overview
- **Pulmonary Mechanics:** Governed by the balance of **elastic recoil** (lung + chest wall compliance) and **airway resistance**; after CPB, lung compliance typically falls due to atelectasis, extravascular lung water (pulmonary edema from [[Systemic Inflammatory Response Syndrome]]), loss of surfactant, and sternotomy/pleurotomy effects.
- **Ventilation-Perfusion ($\dot{V}/\dot{Q}$) Matching:**
  - **Physiologic Shunt ($\dot{V}/\dot{Q} = 0$):** Perfused but unventilated alveoli—venous blood bypasses gas exchange and mixes directly into systemic arterial blood, causing **hypoxemia that is refractory to supplemental $\text{FiO}_2$**.
  - **Alveolar Dead Space ($\dot{V}/\dot{Q} = \infty$):** Ventilated but unperfused alveoli (e.g., pulmonary embolism, air embolism, overdistension from excessive PEEP, or during full CPB when pulmonary arterial flow ceases), impairing $\text{CO}_2$ elimination and widening the $\text{PaCO}_2 - \text{ETCO}_2$ gradient.
- **Hypoxic Pulmonary Vasoconstriction (HPV):** Local pulmonary arteriolar constriction in response to low alveolar $P_A\text{O}_2$ ($< 60\text{--}70\text{ mmHg}$), diverting blood away from poorly ventilated regions to reduce shunt; blunted by volatile anesthetics ([[Isoflurane]], [[Sevoflurane]]), [[Nitroglycerin]], [[Sodium Nitroprusside]], and systemic vasodilators.
- **Relevance to CPB & ECLS:**
  - During full CPB, bronchial arterial flow provides minimal lung perfusion while alveolar ventilation is typically held (or low-volume CPAP applied), predisposing to **absorption atelectasis** (especially at $\text{FiO}_2 = 1.0$) and increased postoperative shunt.
  - On [[Veno-Venous ECMO Circuit]], severe native lung shunt is bypassed by extracorporeal oxygenation (see [[VV-ECMO Management and Recirculation]]), whereas on [[Veno-Arterial ECMO Circuit]] with recovering LV ejection and poor lung function, severe pulmonary shunt drives **[[Differential Hypoxemia Management]] (Harlequin Syndrome)**.

## Clinical Targets & Formulas
- **Alveolar Gas Equation ($P_A\text{O}_2$):**
  $$P_A\text{O}_2 = \text{FiO}_2 \times (P_{\text{atm}} - P_{\text{H}_2\text{O}}) - \frac{\text{PaCO}_2}{RQ}$$
  - At sea level ($37^\circ\text{C}$): $P_{\text{atm}} = 760\text{ mmHg}$, $P_{\text{H}_2\text{O}} = 47\text{ mmHg}$, respiratory quotient $RQ \approx 0.8$.
  - **Alveolar-Arterial Gradient ($A\text{-}a$ gradient):** $P_A\text{O}_2 - \text{PaO}_2$ (normal on room air: **$5\text{--}15\text{ mmHg}$**, or $\approx \frac{\text{Age}}{4} + 4\text{ mmHg}$).
- **Classic Pulmonary Shunt Equation (Berggren Equation):**
  $$\frac{\dot{Q}_s}{\dot{Q}_t} = \frac{C_{c'}\text{O}_2 - C_a\text{O}_2}{C_{c'}\text{O}_2 - C_{\bar{v}}\text{O}_2}$$
  - $C_{c'}\text{O}_2$: Pulmonary end-capillary $\text{O}_2$ content (calculated using $P_A\text{O}_2$ and $S_{c'}\text{O}_2 \approx 100\%$).
  - $C_a\text{O}_2$: Systemic arterial $\text{O}_2$ content; $C_{\bar{v}}\text{O}_2$: Mixed venous $\text{O}_2$ content (see [[Oxygen Delivery & Consumption (DO2, VO2, O2ER)]]).
  - **Normal physiologic shunt:** **$2\text{--}5\%$** (from bronchial veins and cardiac Thebesian veins draining directly into the left heart).
  - **Significant shunt:** **$10\text{--}20\%$** (moderate hypoxemia); **$> 30\%$** (severe hypoxemia refractory to $\text{FiO}_2 = 1.0$, classic ARDS / [[Veno-Venous ECMO Circuit]] territory).
- **Bohr-Enghoff Dead Space Equation ($V_D / V_T$):**
  $$\frac{V_D}{V_T} = \frac{\text{PaCO}_2 - P_E\text{CO}_2}{\text{PaCO}_2}$$
  - Normal $V_D / V_T$: **$0.25\text{--}0.35$** (anatomic dead space $\approx 2\text{ mL/kg}$); $V_D / V_T > 0.60$ predicts ventilator weaning failure.
- **Pulmonary Compliance & Driving Pressure:**
  $$C_{\text{stat}} = \frac{V_T}{P_{\text{plat}} - \text{PEEP}} \qquad C_{\text{dyn}} = \frac{V_T}{P_{\text{peak}} - \text{PEEP}} \qquad \Delta P = P_{\text{plat}} - \text{PEEP}$$
  - Normal static compliance ($C_{\text{stat}}$): **$60\text{--}100\text{ mL/cmH}_2\text{O}$** (intubated adult); $P_{\text{peak}} - P_{\text{plat}} > 5\text{ cmH}_2\text{O}$ indicates **elevated airway resistance** (bronchospasm, secretions, kinked ETT).
  - **Lung-protective ventilation targets (post-CPB / ARDS / VV-ECMO):** $V_T = 4\text{--}6\text{ mL/kg PBW}$, $P_{\text{plat}} \le 30\text{ cmH}_2\text{O}$, driving pressure $\Delta P < 15\text{ cmH}_2\text{O}$.
- **Oxygenation Severity ($\text{PaO}_2 / \text{FiO}_2$ Ratio — Berlin ARDS Criteria):**
  - Normal: **$> 400\text{ mmHg}$**; Mild ARDS: $200\text{--}300$; Moderate: $100\text{--}200$; Severe: **$< 100\text{ mmHg}$** ($\text{PaO}_2 / \text{FiO}_2 < 80\text{ mmHg}$ for $> 6\text{ h}$ is an ELSO criterion for [[Veno-Venous ECMO Circuit]]).

## Pearls & Pitfalls
- **True right-to-left shunt does NOT respond to increasing $\text{FiO}_2$:** Because shunted blood never contacts ventilated alveoli and non-shunted capillary hemoglobin is already nearly $100\%$ saturated, raising $\text{FiO}_2$ only adds minuscule dissolved $\text{O}_2$ ($0.0031 \times \text{PaO}_2$); definitive correction requires **alveolar recruitment (PEEP)**, treating pulmonary edema, or mechanical oxygenation.
- **Low [[SvO2]] amplifies hypoxemia in the presence of shunt:** Per the shunt equation, when $\dot{Q}_s / \dot{Q}_t$ is high (e.g., $30\%$), a drop in $C_{\bar{v}}\text{O}_2$ (from low cardiac output, anemia, or high [[VO2i]]) severely depresses $\text{PaO}_2$ because more desaturated venous blood is being mixed into the arterial circulation.
- **Hyperoxia during weaning worsens absorption atelectasis:** High $\text{FiO}_2$ ($1.0$) washes out alveolar nitrogen ("nitrogen splinting"), promoting rapid alveolar collapse; perform a controlled **recruitment maneuver** and titrate $\text{FiO}_2$ down once oxygenation stabilizes after [[Weaning and Separation from CPB]].
- **[[Modified Ultrafiltration]] (MUF) and [[Zero-Balance Ultrafiltration]] (ZBUF) improve post-CPB pulmonary mechanics:** Removing extravascular lung water and inflammatory mediators improves $C_{\text{stat}}$, lowers [[Pulmonary Vascular Resistance]], and reduces $\dot{Q}_s / \dot{Q}_t$, especially in [[Pediatric and Neonatal CPB]].
- **High $P_{\text{peak}}$ with normal $P_{\text{plat}}$ vs. both elevated:** High $P_{\text{peak}}$ + normal $P_{\text{plat}}$ = **airway resistance problem** (secretions, bronchospasm, ETT obstruction); high $P_{\text{peak}}$ + high $P_{\text{plat}}$ = **compliance problem** (pulmonary edema, pneumothorax, hemothorax, ARDS, or tight sternal closure).
