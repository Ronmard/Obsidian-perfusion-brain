---
domain: technique
tags:
  - perfusion
  - abcp
  - va-ecmo
  - ecmo
  - differential-hypoxemia
  - harlequin-syndrome
  - v-av-ecmo
  - technique
status: verified
sources:
  - "ELSO Guidelines for Adult Cardiac Failure (Extracorporeal Life Support Organization, 2021)"
  - "ELSO Red Book: Extracorporeal Life Support, 6th Ed."
  - "Rupprecht L, Lunz D, Philipp A, Lubnow M, Schmid C. Pitfalls in Percutaneous ECMO Cannulation (Heart Lung Vessel, 2015)"
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Differential Hypoxemia Management

## Overview
- **Differential Hypoxemia** (also termed **Harlequin Syndrome** or **North-South Syndrome**) is a life-threatening complication **unique to peripheral femoral [[Veno-Arterial ECMO Circuit|VA-ECMO]]** in which **deoxygenated blood ejected antegrade by a recovering native left ventricle** (traversing severely injured or non-ventilating lungs) perfuses the **coronary arteries, brain, and right upper extremity**, while **well-oxygenated retrograde ECMO blood** from the femoral arterial cannula perfuses only the **lower body**.
- **Pathophysiology — The Aortic "Mixing Cloud" (Watershed Zone):**
  - Two opposing bloodstreams collide in the aorta: (1) **antegrade native LV output** (poorly oxygenated in severe ARDS, cardiogenic pulmonary edema, pneumonia, or pulmonary hemorrhage) and (2) **retrograde oxygenated ECMO outflow** ascending from the iliac/femoral artery.
  - When native LV ejection is minimal, the mixing cloud sits near the **aortic root**, allowing oxygenated ECMO blood to perfuse the arch vessels and coronaries.
  - As **native LV contractility recovers** (or ECMO flow decreases) while **pulmonary gas exchange remains severely impaired**, the mixing cloud shifts **distally into the aortic arch or descending thoracic aorta**, depriving the **[[Coronary Artery Anatomy & Dominance|coronary arteries]]** and **[[Cerebral Circulation & Circle of Willis|cerebral circulation]]** of oxygen.
- **Classic Clinical Presentation:**
  - Dusky/cyanotic **head, neck, and right upper extremity** contrasted with pink, well-perfused lower extremities.
  - Desaturation on **right radial arterial blood gas / pulse oximetry** and falling **[[Cerebral Oximetry|bilateral cerebral NIRS]]** despite post-oxygenator $\text{PaO}_2 > 300\text{ mmHg}$ and normal lower-extremity/femoral $\text{SpO}_2$.

## Clinical Targets & Formulas
- **Mandatory Surveillance & Diagnostic Thresholds:**
  - **Right Radial Arterial Line (Mandatory Monitoring Site):** Closest accessible arterial site to the **brachiocephalic (innominate) artery** and aortic root; maintain **right radial $\text{SpO}_2 \ge 92\text{--}95\%$** and **$\text{PaO}_2 \ge 65\text{--}70\text{ mmHg}$**.
  - **Diagnostic Criteria:** **Right radial $\text{SpO}_2 < 90\%$** ($\text{PaO}_2 < 60\text{ mmHg}$) and/or **cerebral [[Cerebral Oximetry|NIRS]] $< 50\text{--}55\%$** (or $> 20\%$ drop from baseline) alongside normal lower-extremity/femoral or post-oxygenator saturation ($\text{SpO}_2\ 98\text{--}100\%$, $\text{PaO}_2 > 200\text{ mmHg}$).
  - **Proximal-to-Distal Anatomical Progression as Watershed Shifts Distally:**
    1. **Coronary arteries** (earliest — myocardial ischemia/arrhythmias can precede right radial desaturation).
    2. **Brachiocephalic (innominate) artery** → right carotid and right radial artery.
    3. **Left common carotid artery** → left cerebral hemisphere hypoxia.
    4. **Left subclavian artery** → left radial artery.
- **Stepwise Management Targets:**
  - **Step 1 — Optimize Native Pulmonary Oxygenation (Immediate):**
    - Increase ventilator **$\text{FiO}_2 \to 1.0$**, titrate **PEEP ($10\text{--}15\text{ cmH}_2\text{O}$)**, perform recruitment/bronchoscopy/suctioning, remove extravascular lung water via diuresis or **[[Conventional Ultrafiltration|ultrafiltration]]**, and establish **[[LV Unloading on VA-ECMO]]** if elevated LVEDP is driving pulmonary edema.
  - **Step 2 — Shift Mixing Cloud Proximally & Support $\text{DO}_2$:**
    - **Increase VA-ECMO blood flow** to push the watershed proximally toward the aortic root (monitor pulse pressure $\ge 10\text{--}15\text{ mmHg}$ to avoid LV distension).
    - Optimize **venous drainage** (reposition drainage cannula into RA/IVC-SVC junction to minimize native transpulmonary blood flow) and raise **Hb to $9\text{--}10\text{ g/dL}$** while minimizing $\text{VO}_2$ (sedation, paralysis, normothermia).
  - **Step 3 — Definitive Circuit Reconfiguration (Refractory Differential Hypoxemia):**
    - **Convert to V-AV ECMO (Veno-Arterio-Venous ECMO) — Preferred Peripheral Solution:**
      - Insert a **Y-connector** on the arterial return limb and add a **right internal jugular (IJ) venous return cannula** to deliver oxygenated blood directly into the right atrium/pulmonary circulation, pre-oxygenating native LV output.
      - **Mandatory Flow Split:** Place an adjustable **flow restrictor (Hoffman clamp)** and dedicated **ultrasonic flow sensor** on the **venous return branch** to balance:
        $$Q_{\text{total}} = Q_{\text{arterial}} + Q_{\text{venous}}$$
        - Typical split: **$Q_{\text{venous (IJ)}} = 1.5\text{--}2.0\text{ L/min}$** and **$Q_{\text{arterial (femoral)}} = 2.5\text{--}3.5\text{ L/min}$** ($Q_{\text{total}} \approx 4.5\text{--}5.5\text{ L/min}$).
    - **Relocate Arterial Return Cannula:** Convert femoral arterial return to **right axillary/subclavian artery** (via chimney graft) or **central ascending aorta** (delivers oxygenated blood directly to the proximal arch and coronaries).
    - **Convert to [[VV-ECMO Management and Recirculation|VV-ECMO]]:** If echocardiography confirms native biventricular recovery sufficient to sustain systemic perfusion without arterial support.

## Pearls & Pitfalls
- **Never Rely on a Left Radial or Femoral ABG on Femoral VA-ECMO:** A left radial or femoral arterial line can read **$\text{PaO}_2 = 350\text{ mmHg}$ ($\text{SpO}_2 = 100\%$)** while the **brain and heart suffer catastrophic hypoxic injury** because the mixing cloud sits between the brachiocephalic and left subclavian arteries—always sample from the **right radial artery** and monitor **bilateral cerebral [[Cerebral Oximetry|NIRS]]**.
- **Isolated Coronary Hypoxemia Can Precede Right Radial Desaturation:** Because the coronary ostia arise *proximal* to the brachiocephalic artery, a mixing cloud positioned right at the sinotubular junction can perfuse the myocardium with venous-level blood ($\text{SaO}_2\ 50\text{--}60\%$) while the right radial ABG remains acceptable—maintain high suspicion if unexplained ST changes, arrhythmias, or sudden LV deterioration occur.
- **The V-AV ECMO Venous Flow-Steal Hazard:** Because right atrial pressure ($5\text{--}10\text{ mmHg}$) is drastically lower than systemic arterial pressure ($70\text{--}80\text{ mmHg}$), an **unrestricted V-AV venous return limb steals $> 70\text{--}80\%$ of total pump flow**, precipitating sudden arterial hypoperfusion and shock—ALWAYS place a **Hoffman clamp** and **dedicated flow probe** on the venous limb (and monitor **plasma-free Hb** for clamp-induced **[[Hemolysis on CPB|hemolysis]]**).
- **Do Not Use Beta-Blockers to Deliberately Paralyze the LV:** Suppressing LV contractility to force the mixing cloud proximally risks acute **LV distension**, stasis thrombosis, and worsening pulmonary edema—treat the lungs, convert to **V-AV ECMO**, or relocate the arterial cannula instead.
- **Differential Hypoxemia Often Signals Cardiac Recovery:** Because Harlequin syndrome is triggered by improving native LV ejection against lagging lung recovery, always perform a bedside **echocardiogram** (see **[[VA-ECMO Management and Weaning]]**) to determine whether the patient can simply transition directly to **[[VV-ECMO Management and Recirculation|VV-ECMO]]**.
