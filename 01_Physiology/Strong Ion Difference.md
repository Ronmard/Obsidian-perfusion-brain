---
domain: physiology
tags:
  - perfusion
  - abcp
  - acid-base
  - stewart-model
  - electrolytes
  - priming
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Stewart PA. Modern quantitative acid-base chemistry. Can J Physiol Pharmacol. 1983;61(12):1444-1461."
  - "Morgan TJ. The Stewart approach—one clinician's perspective. Clin Biochem Rev. 2009;30(2):41-54."
---

# Strong Ion Difference

## Overview
- **Strong Ion Difference (SID):** The primary metabolic independent variable in the **Stewart physicochemical acid-base model**, defined as the net electrical charge difference between completely dissociated strong cations ($\text{Na}^+$, $\text{K}^+$, $\text{Ca}^{2+}$, $\text{Mg}^{2+}$) and strong anions ($\text{Cl}^-$, $\text{Lactate}^-$) in plasma.
- **Stewart's Three Independent Determinants of Blood $\text{pH}$:**
  1. **$\text{PaCO}_2$:** Respiratory determinant (controlled via oxygenator sweep gas on CPB).
  2. **Strong Ion Difference ($\text{SID}$):** Primary metabolic determinant. Because plasma must maintain electrical neutrality, a **decreased $\text{SID}$** forces increased water dissociation ($\text{H}_2\text{O} \rightarrow \text{H}^+ + \text{OH}^-$), producing **metabolic acidosis**; an **increased $\text{SID}$** produces **metabolic alkalosis**.
  3. **Total Weak Non-Volatile Acids ($A_{\text{TOT}}$):** Primarily **serum albumin** and **inorganic phosphate**. Lowering $A_{\text{TOT}}$ (e.g., acute hypoalbuminemia from CPB hemodilution; see [[Cardiopulmonary Bypass SIRS & Hemodilution]]) causes a **hypoalbuminemic metabolic alkalosis**.
- **Dependent Variables:** Unlike the traditional [[Henderson-Hasselbalch Equation]] perspective, both $[\text{H}^+]$ ($\text{pH}$) and $[\text{HCO}_3^-]$ are mathematically *dependent* outputs of $\text{PaCO}_2$, $\text{SID}$, and $A_{\text{TOT}}$.
- **Perfusion Relevance:** Explains **hyperchloremic (dilutional) metabolic acidosis** caused by $0.9\%$ NaCl priming solutions, guides balanced crystalloid selection during [[Circuit Priming and Debubbling]] and [[Zero-Balance Ultrafiltration]] (ZBUF), and uncovers occult lactic acidosis masked by CPB hypoalbuminemia.

## Clinical Targets & Formulas
- **Apparent Strong Ion Difference ($\text{SID}_a$):**
  $$\text{SID}_a = ([\text{Na}^+] + [\text{K}^+] + [\text{Ca}^{2+}] + [\text{Mg}^{2+}]) - ([\text{Cl}^-] + [\text{Lactate}^-]) \quad (\text{mEq/L})$$
  - **Normal $\text{SID}_a$:** **$38\text{--}42\text{ mEq/L}$** (rapid bedside approximation: $[\text{Na}^+] - [\text{Cl}^-] \approx 35\text{--}38\text{ mEq/L}$).
- **Effective Strong Ion Difference ($\text{SID}_e$):** Sum of plasma buffer anions ($[\text{HCO}_3^-] + [\text{Alb}^-] + [\text{P}_i^-]$):
  $$\text{SID}_e = [\text{HCO}_3^-] + [\text{Albumin (g/L)}] \times (0.123 \times \text{pH} - 0.631) + [\text{P}_i\text{ (mmol/L)}] \times (0.309 \times \text{pH} - 0.469)$$
  - **Normal $\text{SID}_e$:** **$38\text{--}42\text{ mEq/L}$**.
- **Strong Ion Gap ($\text{SIG}$):** Quantifies **unmeasured strong anions** (ketoacids, sulfates, exogenous anions, unmetabolized gluconate):
  $$\text{SIG} = \text{SID}_a - \text{SID}_e$$
  - **Normal $\text{SIG}$:** **$0\text{--}2\text{ mEq/L}$** ($\text{SIG} > 2\text{ mEq/L}$ indicates accumulation of unmeasured strong anions).
- **Effective In-Vivo $\text{SID}$ of Common CPB Crystalloids:**
  - **$0.9\%$ Normal Saline** ($\text{Na}^+ 154$, $\text{Cl}^- 154$): $\text{SID} = \mathbf{0\text{ mEq/L}}$ $\rightarrow$ strongly acidifying (hyperchloremic acidosis).
  - **Lactated Ringer's** ($\text{Na}^+ 130$, $\text{Cl}^- 109$, $\text{Lactate}^- 28$): Effective $\text{SID} \approx \mathbf{28\text{ mEq/L}}$ (after hepatic lactate metabolism).
  - **Plasma-Lyte A / Normosol-R** ($\text{Na}^+ 140$, $\text{Cl}^- 98$, Acetate $27$, Gluconate $23$): Effective $\text{SID} \approx \mathbf{50\text{ mEq/L}}$ (mildly alkalinizing; prevents dilutional acidosis).
  - **Acid-Base Neutral Crystalloid $\text{SID}$:** **$\approx 24\text{ mEq/L}$** (offsets the simultaneous dilution of $A_{\text{TOT}}$ so arterial $\text{pH}$ remains unchanged).

## Pearls & Pitfalls
- **Why $0.9\%$ NaCl causes "pump acidosis":** Infusing a fluid with $\text{SID} = 0\text{ mEq/L}$ elevates plasma $[\text{Cl}^-]$ disproportionately to $[\text{Na}^+]$, narrowing plasma $\text{SID}$ and driving water dissociation into $\text{H}^+$—not because saline has a low pH in the bag.
- **How [[Sodium Bicarbonate]] works under Stewart:** Administering $\text{NaHCO}_3$ adds the strong cation $\text{Na}^+$ without $\text{Cl}^-$, directly **raising $\text{SID}$** (while $\text{HCO}_3^-$ adjusts as a dependent ion and excess $\text{CO}_2$ is cleared by the [[Hollow-Fiber Membrane Oxygenator]]).
- **Hypoalbuminemia masks metabolic acidosis on CPB:** Hemodilution drops serum albumin ($A_{\text{TOT}}$) at [[Initiation of Cardiopulmonary Bypass]], generating a hidden alkalizing effect ($\sim +2.5\text{ to }+3\text{ mEq/L}$ base excess per $1\text{ g/dL}$ drop in albumin) that can normalize arterial $\text{pH}$ despite severe hyperchloremia or early lactic acidosis (always trend arterial [[Lactate Metabolism]] directly).
- **Plasma-Lyte gluconate creates a benign, transient $\text{SIG}$:** Gluconate is metabolized more slowly than acetate and is unmeasured on standard blood gas panels, temporarily elevating $\text{SIG}$ on CPB without signifying tissue hypoxia or low [[DO2i]].
- **Avoid $0.9\%$ NaCl as [[Zero-Balance Ultrafiltration]] (ZBUF) replacement fluid:** High-volume ZBUF with normal saline strips $\text{HCO}_3^-$ and loads $\text{Cl}^-$, progressively collapsing $\text{SID}$; use balanced buffered crystalloids (Plasma-Lyte A or bicarbonate-buffered replacement) to maintain acid-base neutrality.
