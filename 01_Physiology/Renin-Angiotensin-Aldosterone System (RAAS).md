---
domain: physiology
tags:
  - perfusion
  - abcp
  - raas
  - hemodynamics
  - renal-physiology
  - vasoplegia
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Khanna A, English SW, Wang XS, et al. Angiotensin II for the Treatment of Vasodilatory Shock (ATHOS-3). N Engl J Med. 2017;377(5):419-430."
  - "Goodman & Gilman's: The Pharmacological Basis of Therapeutics, 14th Ed."
---

# Renin-Angiotensin-Aldosterone System (RAAS)

## Overview
- **Renin-Angiotensin-Aldosterone System (RAAS):** Primary neurohormonal cascade regulating long-term blood pressure, intravascular volume, electrolyte balance, and [[Systemic Vascular Resistance]] (SVR), with direct clinical relevance to renal autoregulation and post-CPB [[Vasoplegic Syndrome]].
- **Three Triggers for Renin Secretion (Renal Juxtaglomerular [JG] Cells):**
  1. **Decreased renal afferent arteriolar stretch** (low [[Mean Arterial Pressure]] / hypovolemia).
  2. **Decreased $\text{NaCl}$ delivery to the macula densa** in the distal convoluted tubule (tubuloglomerular feedback; see [[Renal Microanatomy & Nephron Physiology]]).
  3. **Sympathetic $\beta_1$-adrenergic stimulation** of JG cells (see [[Adrenergic Receptors (Alpha-1, Alpha-2, Beta-1, Beta-2)]]).
- **Enzymatic Cascade & Counter-Regulation:**
  - **Angiotensinogen** (liver) $\xrightarrow{\text{Renin}}$ **Angiotensin I (Ang I)** (inactive decapeptide).
  - **Ang I** $\xrightarrow{\text{ACE (pulmonary vascular endothelium)}}$ **Angiotensin II (Ang II)** (potent octapeptide vasoconstrictor).
  - **Dual Role of ACE (Kininase II):** In addition to generating Ang II, pulmonary endothelial **ACE degrades bradykinin** (a potent vasodilator acting via endothelial $\text{NO}$ and prostacyclin; see [[Nitric Oxide, cGMP & Vasoplegic Signaling Pathways]]).
  - **Counter-Regulatory ACE2 Axis:** **ACE2** cleaves Ang II into **Angiotensin-(1–7)**, which binds the **Mas receptor** to promote vasodilation, natriuresis, and anti-inflammatory signaling.
- **Angiotensin II Receptors & Aldosterone Effects:**
  - **$\text{AT}_1$ Receptor ($G_q$-coupled — dominant hemodynamic pathway):**
    - Systemic arteriolar vasoconstriction ($\uparrow$ [[Systemic Vascular Resistance]] and [[Mean Arterial Pressure]]).
    - **Preferential efferent glomerular arteriole vasoconstriction** $\rightarrow$ preserves glomerular hydrostatic pressure ($P_{GC}$) and **GFR** during hypotension.
    - Stimulates **adrenal zona glomerulosa** to secrete **aldosterone**, posterior pituitary to release **AVP** (see [[Vasopressin Receptors (V1, V2, V3)]]), and proximal tubule $\text{Na}^+/\text{H}^+$ exchange.
  - **$\text{AT}_2$ Receptor ($G_i$-coupled):** Counter-regulatory vasodilation ($\text{NO}$/cGMP) and antiproliferative remodeling.
  - **Aldosterone (Mineralocorticoid Receptor):** Upregulates **ENaC** and **$\text{Na}^+/\text{K}^+$-ATPase** in cortical collecting duct principal cells ($\text{Na}^+$ and water reabsorption, $\text{K}^+$ excretion; see [[Potassium Homeostasis]]) and $\text{H}^+$-ATPase in $\alpha$-intercalated cells ($\text{H}^+$ excretion).
- **CPB-Specific RAAS Perturbations:**
  - **Pulmonary Bypass Effect:** During full CPB, blood bypasses the pulmonary capillary bed (the primary site of endothelial **ACE**), blunting Ang I $\rightarrow$ Ang II conversion and impairing **bradykinin clearance** — exacerbating systemic vasodilation.
  - **Non-Pulsatile Flow & Hemodilution:** Triggers sustained renin surge during bypass, contributing to postoperative fluid retention and edema.

## Clinical Targets & Formulas
- **Renal Filtration & Glomerular Hemodynamics:**
  $$\text{GFR} = K_f \left[ (P_{GC} - P_{BS}) - (\pi_{GC} - \pi_{BS}) \right]$$
  $$\text{Filtration Fraction (FF)} = \frac{\text{GFR}}{\text{RPF}} \approx 0.20 \quad (20\%)$$
  - $\text{AT}_1$-mediated **efferent arteriole constriction** raises $P_{GC}$ and **increases FF**, defending GFR when renal perfusion pressure falls (blocked by ACE inhibitors and ARBs).
- **Synthetic Angiotensin II Dosing (FDA-Approved Clinical Protocol / Refractory Vasoplegia):**
  - **Initial infusion:** **$20\text{ ng/kg/min}$** IV (titrate every $5\text{ min}$ by up to $15\text{ ng/kg/min}$ to target [[Mean Arterial Pressure]] $\ge 65\text{--}75\text{ mmHg}$).
  - **Maximum dose (first $3\text{ hours}$):** **$80\text{ ng/kg/min}$** (ATHOS-3 study protocol permitted up to $200\text{ ng/kg/min}$); **maintenance maximum:** **$\le 40\text{ ng/kg/min}$** (lowest effective dose).
  - **Onset / Half-life:** Rapid onset ($< 5\text{ min}$), plasma half-life **$< 1\text{ min}$** (rapidly cleaved by tissue aminopeptidases).
- **Perioperative RAAS Modulation Benchmarks:**
  - **Preoperative ACEi / ARB Hold:** Commonly held **$24\text{ hours}$** prior to elective cardiac surgery (per institutional/SCA protocols) to reduce intraoperative and post-CPB [[Vasoplegic Syndrome]].
  - **Renal Perfusion Target on CPB:** Maintain [[Mean Arterial Pressure]] $\ge 60\text{--}65\text{ mmHg}$ (higher in chronic hypertension) and [[DO2i]] $\ge 280\text{ mL/min/m}^2$ to mitigate [[Acute Kidney Injury on CPB]].

## Pearls & Pitfalls
- **Preoperative ACE Inhibitors & Post-CPB [[Vasoplegic Syndrome]]:** Chronic ACE inhibition both suppresses endogenous Ang II and **elevates circulating bradykinin**; when the lungs are excluded from circulation during CPB, bradykinin clearance drops further, triggering profound, catecholamine-resistant hypotension (see [[Refractory Vasoplegia Algorithm]]).
- **High-Renin Vasoplegia Responds Best to Synthetic Angiotensin II:** Patients with elevated serum renin levels (indicating endogenous Ang II deficiency / ACE dysfunction during CPB) show the strongest blood pressure response and catecholamine-sparing effect from exogenous Angiotensin II.
- **ACEi/ARB + Hypotension = [[Acute Kidney Injury on CPB]]:** Blocking $\text{AT}_1$-mediated efferent arteriolar constriction eliminates the kidney's primary defense of $P_{GC}$ during low-flow or hypotensive CPB, precipitating sharp declines in GFR and oliguria.
- **Thrombotic Risk of Exogenous Angiotensin II:** In the ATHOS-3 trial, synthetic Angiotensin II was associated with a higher incidence of **venous and arterial thromboembolism** ($\sim 13\%$ vs. $5\%$ placebo) due to $\text{AT}_1$-mediated platelet activation and PAI-1 upregulation — ensure appropriate anticoagulation/VTE prophylaxis post-CPB.
- **Aldosterone & Post-Bypass Electrolytes:** Elevated RAAS tone combined with loop diuretics ([[Furosemide]]) drives renal $\text{K}^+$ and $\text{H}^+$ wasting, predisposing post-CPB patients to **hypokalemia** (arrhythmogenic) and **contraction metabolic alkalosis**.
