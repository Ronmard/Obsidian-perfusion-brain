---
domain: physiology
tags:
  - perfusion
  - abcp
  - neuroprotection
  - autoregulation
  - cerebral-blood-flow
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Guyton and Hall Textbook of Medical Physiology, 14th Ed."
  - "STS/SCA/AmSECT Clinical Practice Guidelines for Cardiopulmonary Bypass"
---

# Cerebral Autoregulation

## Overview
- **Cerebral Autoregulation:** Intrinsic cerebrovascular mechanism that maintains relatively constant **cerebral blood flow ($CBF$)** across a broad range of **cerebral perfusion pressures ($CPP$)** by actively modulating pial and parenchymal arteriolar diameter (see [[Autoregulation of Organ Blood Flow]]).
- **Primary Regulatory Mechanisms:**
  - **Myogenic (Pressure) Autoregulation:** Arteriolar smooth muscle constricts as $CPP$ rises and dilates as $CPP$ falls, keeping $CBF$ flat between the **lower limit of autoregulation ($LLA$)** and **upper limit of autoregulation ($ULA$)**.
  - **Flow-Metabolism Coupling:** Local neuronal metabolic demand ($\text{CMRO}_2$) drives regional $CBF$ via interstitial $\text{H}^+$, $\text{K}^+$, adenosine, and nitric oxide ($\text{NO}$).
  - **Chemical ($\text{PaCO}_2$ and $\text{PaO}_2$) Reactivity:** $\text{CO}_2$ freely crosses the blood-brain barrier and alters perivascular $\text{pH}$; **hypercapnia** causes potent cerebral vasodilation and **hypocapnia** causes vasoconstriction. $\text{PaO}_2$ has minimal effect until severe hypoxemia ($\text{PaO}_2 < 50\text{--}60\text{ mmHg}$), which triggers marked vasodilation.
- **CPB-Specific Modifiers:**
  - **Blood gas management:** Under **alpha-stat** ([[Alpha-Stat vs pH-Stat Blood Gas Management]]), cerebral autoregulation and flow-metabolism coupling remain **intact** during hypothermia. Under **pH-stat**, adding $\text{CO}_2$ induces hypercapnic vasodilation ("luxury perfusion"), **abolishing pressure autoregulation** and rendering $CBF$ pressure-passive (increasing cerebral embolic load in adults, but aiding uniform brain cooling in [[Pediatric and Neonatal CPB]] and [[Deep Hypothermic Circulatory Arrest]]).
  - **Hypothermia:** Reduces $\text{CMRO}_2$ by **$\sim 6\text{--}7\%$ per $1^\circ\text{C}$** ($Q_{10} \approx 2.0\text{--}3.0$; see [[Hypothermia Physiology]]), lowering coupled $CBF$ under alpha-stat.
  - **Anesthetics:** Volatile agents ([[Isoflurane]], [[Sevoflurane]]) at **$> 1\text{ MAC}$** cause direct cerebral vasodilation and uncouple $CBF$ from $\text{CMRO}_2$; [[Propofol]] reduces both $\text{CMRO}_2$ and $CBF$ proportionally while preserving autoregulation.
  - **Venous outflow obstruction:** Elevated central venous pressure ($CVP$) from [[Malpositioned Venous Cannula]] or impaired [[Vacuum-Assisted Venous Drainage]] directly reduces $CPP$ and causes cerebral venous congestion.

## Clinical Targets & Formulas
- **Cerebral Perfusion Pressure ($CPP$):**
  $$CPP = MAP - \max(ICP,\ CVP)$$
  - Normal resting $CPP$: **$60\text{--}80\text{ mmHg}$** (normal $ICP < 15\text{ mmHg}$; during CPB, $CVP$ is often the effective downstream pressure).
- **Normal Adult Cerebral Blood Flow ($CBF$) & Metabolism ($\text{CMRO}_2$):**
  - Global $CBF$: **$\sim 50\text{ mL/100 g/min}$** ($\sim 750\text{ mL/min}$, or **$\sim 15\%$** of [[Cardiac Output and Cardiac Index]]).
  - Gray matter $CBF$: $\sim 70\text{--}80\text{ mL/100 g/min}$; white matter $CBF$: $\sim 20\text{ mL/100 g/min}$.
  - Normal $\text{CMRO}_2$: **$3.0\text{--}3.5\text{ mL O}_2\text{/100 g/min}$** ($\sim 50\text{ mL O}_2\text{/min}$, or $\sim 20\%$ of total body [[VO2i]]).
  - **Ischemic thresholds:**
    - $CBF < 20\text{ mL/100 g/min}$: EEG slowing / electrical silence (functional ischemia).
    - $CBF < 10\text{--}12\text{ mL/100 g/min}$: Membrane ion pump failure and irreversible neuronal infarction.
- **Classic vs. Individualized Autoregulatory Plateau:**
  - Classic normotensive $MAP$ plateau: **$50\text{--}150\text{ mmHg}$** (modern CPB NIRS data show individual $LLA$ ranges widely from **$40\text{ to }90\text{ mmHg}$**, median $\sim 65\text{ mmHg}$).
- **$\text{PaCO}_2$ Reactivity:**
  $$\Delta CBF \approx 2\text{--}4\% \text{ (or } 1\text{--}2\text{ mL/100 g/min) per } 1\text{ mmHg } \Delta \text{PaCO}_2$$
  - Linear across $\text{PaCO}_2$ **$20\text{--}80\text{ mmHg}$**; hyperventilation to $\text{PaCO}_2 < 25\text{ mmHg}$ risks cerebral ischemia.
- **Real-Time Monitoring Thresholds on CPB:**
  - **[[Cerebral Oximetry]] (NIRS, $\text{rSO}_2$):** Maintain within **$\ge 80\%$ of baseline** (intervene if drop **$> 20\%$ relative** or absolute **$\text{rSO}_2 < 50\%$**).
  - **Cerebral Oximetry Index ($COx$):** Moving linear correlation coefficient between $MAP$ and $\text{rSO}_2$; **$COx < 0.3$** indicates intact autoregulation, whereas **$COx \ge 0.3$** indicates pressure-passive $CBF$ (below $LLA$ or above $ULA$).
  - **Target $MAP$ on CPB:** Generally **$60\text{--}80\text{ mmHg}$** (higher, **$70\text{--}85\text{ mmHg}$**, in chronic hypertension, carotid stenosis, or prior stroke; see [[Mean Arterial Pressure]]).

## Pearls & Pitfalls
- **Chronic hypertension shifts the entire autoregulation curve RIGHT:** Both $LLA$ and $ULA$ increase; maintaining a "routine" CPB $MAP$ of $50\text{--}55\text{ mmHg}$ can place a hypertensive patient below their $LLA$ and cause **bilateral watershed cerebral infarction**.
- **Rewarming is the highest-risk window for cerebral desaturation:** Rapid rewarming (see [[Rewarming Protocol]]) spikes $\text{CMRO}_2$ faster than $CBF$ recovers, causes cerebral hyperthermia (keep arterial outlet $\le 37^\circ\text{C}$), and impairs autoregulation—contributing to postoperative delirium and cognitive dysfunction.
- **Hemodilution increases $CBF$ via reduced blood viscosity:** Lower hematocrit decreases viscosity ($\eta$) and triggers hypoxic vasodilation to preserve cerebral [[DO2i]], but excessive hemodilution ($Hct < 21\text{--}24\%$) still compromises oxygen delivery and increases cerebral embolic exposure.
- **Check $CVP$ and head/neck venous drainage whenever $\text{rSO}_2$ falls unilaterally or bilaterally:** A kinked SVC cannula ([[Malpositioned Venous Cannula]]) or tight head positioning elevates $CVP$, silently slashing $CPP$ even when radial arterial $MAP$ looks normal.
- **Selective [[Antegrade Cerebral Perfusion]] (ACP) during [[Deep Hypothermic Circulatory Arrest]]:** Delivered at **$10\text{--}15\text{ mL/kg/min}$** targeting right radial/perfusate pressure **$50\text{--}70\text{ mmHg}$**; always confirm bilateral [[Cerebral Oximetry]] symmetry to rule out an incomplete Circle of Willis.
