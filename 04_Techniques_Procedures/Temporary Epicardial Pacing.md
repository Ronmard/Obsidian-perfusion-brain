---
domain: technique
tags:
  - perfusion
  - abcp
  - pacing
  - arrhythmias
  - technique
status: verified
sources:
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Kaplan's Cardiac Anesthesia, 8th Ed."
  - "Reade MC. Temporary Epicardial Pacing After Cardiac Surgery (Anaesthesia)"
---

# Temporary Epicardial Pacing

## Overview
- **Temporary Epicardial Pacing** uses fine insulated stainless-steel wires sutured onto the epicardial surface of the right atrium (RA) and/or right ventricle (RV) before **[[Weaning and Separation from CPB]]** or sternal closure to optimize **[[Heart Rate]]**, preserve atrioventricular (AV) synchrony ("atrial kick"), and treat post-CPB bradyarrhythmias or conduction block (see **[[Cardiac Chambers, Valves & Conduction System Anatomy]]**).
- **Wire Placement & Polarity:**
  - **Ventricular Wires (RV):** Typically placed on the anterior/diaphragmatic RV epicardium (exit skin to the **left** of midline by convention); essential after aortic/mitral/tricuspid valve surgery or septal myectomy due to high risk of AV block.
  - **Atrial Wires (RA):** Placed on the RA appendage or lateral wall (exit skin to the **right** of midline by convention); restore atrial contribution ($20\text{--}30\%$ of **[[Cardiac Output and Cardiac Index|cardiac output]]**) in stiff/hypertrophied ventricles.
  - **Bipolar vs. Unipolar:** Two wires per chamber allow bipolar pacing/sensing (lower capture thresholds, fewer skeletal muscle twitches); a single epicardial wire requires a subcutaneous skin ground wire (unipolar).
- **NBG Pacing Code Modes (Position I = Paced, II = Sensed, III = Response):**
  - **AAI:** Atrial pacing & sensing, inhibited by intrinsic atrial beats (best when sinus bradycardia occurs with **intact AV nodal conduction**).
  - **VVI:** Ventricular pacing & sensing, inhibited by intrinsic R-waves (backup for atrial fibrillation with slow ventricular response, or if atrial wires fail; loses AV synchrony).
  - **DDD:** Dual-chamber pacing & sensing with AV tracking/inhibition (gold standard when AV block or chronotropic incompetence exists with intact sinus/atrial rhythm; preserves atrial kick).
  - **DOO / VOO (Asynchronous):** Fixed-rate pacing with **sensing turned OFF**; used briefly when electrocautery causes electromagnetic interference (EMI) or oversensing inhibition—never leave on long-term due to **R-on-T** risk.
- **Troubleshooting & Wire Removal:**
  - Verify sensing and capture thresholds immediately post-CPB and daily in ICU.
  - **Loss of Capture:** Verify battery/cable connections, reverse polarity if needed, increase mA output, check for **[[Severe Hyperkalemia on CPB|hyperkalemia]]**, acidosis, ischemia, or antiarrhythmic toxicity (**[[Amiodarone]]**).
  - **Wire Removal Precautions:** Gently pull wires (typically POD $4\text{--}5$) only when anticoagulation is safe and coagulation labs are normalized; monitor closely for acute **[[Cardiac Tamponade]]** from epicardial/coronary vein laceration.

## Clinical Targets & Formulas
- **Capture & Sensing Threshold Targets:**
  - **Initial Capture Threshold:** **$< 1.0\text{--}2.0\text{ mA}$** (ideally $< 1.0\text{ mA}$ in ventricle; thresholds rise over days due to local epicardial fibrosis/inflammation).
  - **Output Setting (Safety Margin):** Set pulse generator output to **$2\text{--}3\times$ the capture threshold** (commonly **$5\text{--}10\text{ mA}$** in acute post-CPB period, or $20\text{ mA}$ maximum in emergencies).
  - **Sensing Threshold (Sensitivity):** Ventricular R-wave typically $> 5\text{ mV}$; atrial P-wave typically $> 1.5\text{--}2.0\text{ mV}$. Set sensitivity to **half ($50\%$) of the measured intrinsic threshold** (numerically *lower* mV setting = *more* sensitive; e.g., $2\text{--}3\text{ mV}$ ventricular, $0.5\text{--}1.0\text{ mV}$ atrial).
- **Rate & Timing Settings:**
  - **Target Rate:** Typically **$80\text{--}100\text{ bpm}$** post-CPB (higher rates optimize CO in fixed-stroke-volume states such as severe diastolic dysfunction or pediatric patients).
  - **AV Delay (DDD/DDI):** **$120\text{--}180\text{ ms}$** (short enough to preserve ventricular filling and avoid pacemaker-mediated tachycardia, long enough for complete atrial emptying).
- **Safe Wire Removal Coagulation Thresholds (Institutional Protocol):**
  - Typically **[[INR]] $< 1.5\text{--}2.0$**, platelets $> 50,000\text{--}100,000/\mu\text{L}$, and hold therapeutic **[[Unfractionated Heparin]]** ($4\text{--}6\text{ h}$ prior) or **[[Warfarin]]** / DOACs; have echo/bedside resuscitation ready for $2\text{--}4\text{ h}$ post-pull.

## Pearls & Pitfalls
- **DOO/VOO Mode + Intrinsic Rhythm = R-on-T Ventricular Fibrillation:** Asynchronous pacing ignores intrinsic QRS complexes; if a pacing spike lands on the vulnerable T-wave repolarization window, it can precipitate **VF/VT**—always restore demand mode (**DDD/VVI**) as soon as electrocautery is finished.
- **Undersensing vs. Oversensing:**
  - *Undersensing* (mV number set too high/insensitive): Pacemaker fails to see intrinsic beats and fires inappropriately (R-on-T risk) $\rightarrow$ **decrease** the mV sensitivity number.
  - *Oversensing* (mV number set too low/too sensitive): Electrocautery, myopotentials, or T-waves inhibit pacing inappropriately (asystole!) $\rightarrow$ **increase** the mV sensitivity number or switch transiently to **DOO/VOO**.
- **Atrial vs. Ventricular Wire Mistake:** Never connect ventricular wires to the atrial port (or vice versa) and always label exit sites (RA = Right, RV = Left); inadvertently pacing the ventricle at $90\text{ bpm}$ without sensing or in AAI-style assumption causes dyssynchrony or competitive arrhythmias.
- **Hyperkalemia Causes Pacing Non-Capture:** Following cardioplegic arrest, residual **[[Potassium Homeostasis|hyperkalemia]]** ($\text{K}^+ > 6.0\text{ mEq/L}$) elevates myocardial capture threshold and causes **failure to capture** despite high mA output—treat hyperkalemia immediately (calcium, insulin/glucose, **[[Conventional Ultrafiltration|ultrafiltration]]**) and keep **[[Isoproterenol]]** / **[[Epinephrine]]** / **[[Atropine]]** available.
- **Cut Flush Rather Than Pull Hard:** If strong resistance is met during epicardial wire removal, **never yank** (risks avulsing a coronary vein/bypass graft or causing **[[Cardiac Tamponade]]**)—apply gentle traction and cut the wire flush at the skin under tension so it retracts subcutaneously.
