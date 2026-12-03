---
domain: physiology
tags:
  - perfusion
  - abcp
  - autonomic-nervous-system
  - receptors
  - hemodynamics
status: verified
sources:
  - "Goodman & Gilman's: The Pharmacological Basis of Therapeutics, 14th Ed."
  - "Hensley's Practical Approach to Cardiothoracic Anesthesia, 6th Ed."
  - "Miller's Anesthesia, 9th Ed."
  - "Gravlee's Cardiopulmonary Bypass and Mechanical Support: Principles and Practice, 4th Ed."
---

# Dopaminergic & Cholinergic Receptors (D1, D2, M2, M3)

## Overview
- **Dopaminergic Receptors ($D_1$, $D_2$):** G-protein-coupled receptors mediating peripheral regional vasodilation, renal natriuresis, and presynaptic sympathetic modulation.
  - **$D_1$ Receptor ($G_s$-coupled):**
    - **Location:** Renal, mesenteric/splanchnic, coronary, and cerebral vascular smooth muscle; renal proximal convoluted tubule epithelial cells (see [[Renal Microanatomy & Nephron Physiology]] and [[Hepatic & Splanchnic Circulation]]).
    - **Signaling:** $G_s \rightarrow$ activates **adenylyl cyclase** $\rightarrow$ increases **cAMP** $\rightarrow$ inhibits MLCK (vascular smooth muscle relaxation / regional vasodilation) and inhibits proximal tubular $\text{Na}^+/\text{K}^+$-ATPase and $\text{Na}^+/\text{H}^+$ exchange $\rightarrow$ **natriuresis and diuresis**.
    - **Key Agonists:** Low-dose [[Dopamine]] and **Fenoldopam** (selective peripheral $D_1$ agonist without $\alpha/\beta$ activity).
  - **$D_2$ Receptor ($G_i$-coupled):**
    - **Location:** Presynaptic postganglionic sympathetic nerve terminals, brainstem chemoreceptor trigger zone (CTZ), and anterior pituitary.
    - **Signaling:** $G_i \rightarrow$ inhibits **adenylyl cyclase** $\rightarrow$ decreases **cAMP** $\rightarrow$ suppresses presynaptic norepinephrine release (mild vasodilation) and mediates emesis at the CTZ.
- **Muscarinic Cholinergic Receptors ($M_2$, $M_3$):** Parasympathetic (vagal) GPCRs activated by **acetylcholine (ACh)**, opposing sympathetic [[Adrenergic Receptors (Alpha-1, Alpha-2, Beta-1, Beta-2)]] tone.
  - **$M_2$ Receptor ($G_i$-coupled — Primary Cardiac Parasympathetic Receptor):**
    - **Location:** **SA node**, **AV node**, and **atrial myocardium** (sparse ventricular innervation; see [[Cardiac Chambers, Valves & Conduction System Anatomy]]).
    - **Signaling:** $G_i$ inhibits **adenylyl cyclase** ($\downarrow$ cAMP, $\downarrow$ $I_f$ funny current and L-type $\text{Ca}^{2+}$ current) AND the $G_{\beta\gamma}$ subunit directly opens **acetylcholine-activated $\text{K}^+$ channels ($I_{\text{K,ACh}}$)** $\rightarrow$ membrane hyperpolarization and slowed phase 4 spontaneous depolarization $\rightarrow$ **negative chronotropy** (bradycardia), **negative dromotropy** (AV block), and mild atrial **negative inotropy**.
  - **$M_3$ Receptor ($G_q$-coupled — Smooth Muscle, Glands & Endothelium):**
    - **Location:** **Vascular endothelium**, bronchial smooth muscle, GI smooth muscle, and exocrine (bronchial/salivary) glands.
    - **Signaling:** $G_q \rightarrow$ activates **phospholipase C (PLC)** $\rightarrow$ $\text{IP}_3$/DAG $\rightarrow$ $\uparrow$ intracellular $\text{Ca}^{2+}$:
      1. **Intact vascular endothelium:** $\text{Ca}^{2+}$-calmodulin activates **eNOS** $\rightarrow$ **$\text{NO}$** synthesis $\rightarrow$ paracrine cGMP-mediated vasodilation (see [[Nitric Oxide, cGMP & Vasoplegic Signaling Pathways]]).
      2. **Visceral/bronchial smooth muscle & glands:** Direct contraction (**bronchoconstriction**, GI motility) and **increased airway secretions**.

## Clinical Targets & Formulas
- **Cardiovascular Output Dependence on Vagal ($M_2$) vs. Sympathetic Tone:**
  $$\text{CO} = \text{HR} \times \text{SV}$$
  - Vagal $M_2$ surges (e.g., sternal retraction, aortic manipulation, Bezold-Jarisch reflex) precipitously lower $\text{HR}$ and $\text{CO}$ despite preserved $\text{SV}$.
- **[[Dopamine]] Dose-Dependent Receptor Profile (Adult Infusion):**
  - **Low dose ($1\text{--}3\ \mu\text{g/kg/min}$):** Predominantly **$D_1 / D_2$** (renal/mesenteric vasodilation, natriuresis).
  - **Intermediate dose ($3\text{--}10\ \mu\text{g/kg/min}$):** Predominantly **$\beta_1$** (positive inotropy and chronotropy; also releases endogenous norepinephrine).
  - **High dose ($> 10\text{--}20\ \mu\text{g/kg/min}$):** Predominantly **$\alpha_1$** (systemic vasoconstriction, $\uparrow$ [[Systemic Vascular Resistance]] and [[Pulmonary Vascular Resistance]]).
- **Selective $D_1$ Agonist (Fenoldopam):**
  - Perioperative hypertension / renal vasodilator infusion: **$0.05\text{--}0.3\ \mu\text{g/kg/min}$** (onset $5\text{--}15\text{ min}$, half-life $\sim 5\text{ min}$; avoid boluses to prevent reflex tachycardia and hypotension).
- **Muscarinic Antagonist Dosing for $M_2$-Mediated Bradycardia:**
  - **Atropine:** **$0.5\text{--}1\text{ mg}$ IV** every $3\text{--}5\text{ min}$ (max **$3\text{ mg}$**; crosses blood-brain barrier).
  - **Glycopyrrolate:** **$0.2\text{--}0.4\text{ mg}$ IV** (quaternary amine; does not cross BBB, less tachycardia, strong $M_3$ antisialagogue).

## Pearls & Pitfalls
- **"Renal-Dose" [[Dopamine]] Does Not Prevent [[Acute Kidney Injury on CPB]]:** Although $D_1$ stimulation increases urine output via proximal tubular natriuresis, randomized trials and KDIGO/STS guidelines demonstrate **no reduction in AKI or mortality**, while increasing **atrial fibrillation, tachycardia, and splanchnic mucosal ischemia**.
- **Paradoxical Coronary Vasospasm with $M_3$ Stimulation:** In patients with **endothelial dysfunction or atherosclerosis** (loss of functional eNOS), acetylcholine bypasses endothelial $\text{NO}$ release and directly stimulates smooth muscle $M_3$ receptors, causing **paradoxical vasoconstriction / coronary vasospasm**.
- **Denervated Heart Transplant Allografts:** Because a transplanted heart lacks intact vagal efferent innervation, **$M_2$ antagonists (Atropine, Glycopyrrolate) fail to increase heart rate**; treat post-CPB bradycardia with direct-acting $\beta_1$ agonists (isoproterenol, [[Epinephrine]]) or epicardial pacing.
- **Neostigmine Reversal Pitfall:** Acetylcholinesterase inhibitors increase synaptic ACh at all muscarinic sites, risking severe $M_2$-mediated bradycardia/asystole and $M_3$-mediated bronchospasm unless paired with an antimuscarinic (Glycopyrrolate or Atropine).
- **Bezold-Jarisch Reflex:** Underfilling of a vigorously contracting left ventricle (hypovolemia, [[Weaning and Separation from CPB]] with low preload, or high spinal anesthesia) triggers vagal $M_2$-mediated **paradoxical bradycardia and hypotension** — treat immediately with volume loading, [[Phenylephrine]]/[[Epinephrine]], and Atropine.
