# AGENTS.md — Cardiovascular Perfusion Knowledge Vault

This file defines the permanent rules and conventions for maintaining this Obsidian vault. All AI agents and contributors must follow these rules strictly.

## 1. Scope & Privacy (Strict)
- **Pure clinical and academic reference only.**
- **NEVER** include patient identifiers, PHI, dates of service, institutional case numbers, or individual case logs anywhere in this vault (including `Scratchpad.md`).

## 2. Atomic Note Architecture
- **One concept per file.** Each clinical note must cover exactly one:
  - Physiological mechanism or parameter (`01_Physiology/`)
  - Drug or pharmacological agent (`02_Pharmacology/`)
  - Piece of hardware or circuit component (`03_Hardware_Circuitry/`)
  - Perfusion technique or clinical procedure (`04_Techniques_Procedures/`)
  - Emergency algorithm or crisis protocol (`05_Emergency_Algorithms/`)
  - Surgical or organ anatomy (`06_Anatomy/`)
  - Pediatric CPB concept, congenital heart defect, or surgical correction (`07_Pediatric_Congenital/`)
- Keep notes modular so they can be linked across domains without duplication.

## 3. Required YAML Frontmatter
Every clinical note (all files in `01_` through `07_`) **must** begin with the following YAML frontmatter:

```yaml
---
domain: physiology # physiology | pharmacology | hardware | technique | emergency | anatomy | pediatric
tags:
  - perfusion
  - abcp
status: seed # seed | draft | verified
sources:
  - ""
---
```

### Field Definitions
- `domain`: Exactly one of `physiology`, `pharmacology`, `hardware`, `technique`, `emergency`, `anatomy`, or `pediatric`.
- `tags`: Concise, lowercase keywords (use hyphens for multi-word tags, e.g., `goal-directed-perfusion`, `myocardial-protection`).
- `status`:
  - `seed`: Stub or initial outline.
  - `draft`: Populated with core content, pending clinical cross-check.
  - `verified`: Cross-checked against primary textbooks, peer-reviewed literature, or society guidelines (e.g., STS/SCA/AmSECT, ELSO, ABCP). **Re-verification rule:** If any clinical content in a `verified` note is subsequently modified (outside of a formal clinical verification pass), its `status` **must** be reverted back to `draft` for future re-verification.
- `sources`: List of authoritative references (textbooks, guidelines, landmark trials).

## 4. Wikilink Convention
- Wrap **every** related drug, physiological parameter, device, technique, or emergency protocol in `[[wikilinks]]`, **even if the target note does not exist yet** (e.g., `[[DO2i]]`, `[[Del Nido Cardioplegia]]`, `[[Retrograde Autologous Priming]]`, `[[Massive Air Embolism]]`).
- Use consistent, canonical Title Case note names (or standard clinical abbreviations like `[[DO2i]]`, `[[SvO2]]`, `[[ACT]]`, `[[DHCA]]`) so unresolved links automatically connect when notes are created.

## 5. Note Formatting & Required Structure
- Write in **concise, high-yield bullet points** optimized for rapid clinical recall and ABCP board preparation.
- Include **exact physiological formulas** (using LaTeX math syntax) and **explicit clinical thresholds/targets** with units.
- Every clinical note must use these three structured headings:

```markdown
## Overview
- Concise definition, mechanism of action, or clinical role.
- Key indications, contraindications, or physiological context with `[[wikilinks]]`.

## Clinical Targets & Formulas
- Exact equations, dosing ranges, flow/pressure targets, and alarm thresholds.

## Pearls & Pitfalls
- High-yield board pearls, common failure modes, troubleshooting tips, and edge cases.
```

## 6. Vault Directory Structure
| Path | Purpose | Domain Value |
| :--- | :--- | :--- |
| `00_Maps_of_Content/` | Index notes and ABCP domain maps (`Perfusion_MOC.md`) | — |
| `01_Physiology/` | Hemodynamics, oxygen transport, coagulation, acid-base, organ physiology | `physiology` |
| `02_Pharmacology/` | Anticoagulants, vasoactives, cardioplegia agents, blood conservation drugs | `pharmacology` |
| `03_Hardware_Circuitry/` | Pumps, oxygenators, cannulae, filters, monitors, MCS/ECMO devices | `hardware` |
| `04_Techniques_Procedures/` | CPB conduct, priming, myocardial protection, DHCA, blood management, ECLS | `technique` |
| `05_Emergency_Algorithms/` | Crisis checklists and failure-mode response algorithms | `emergency` |
| `06_Anatomy/` | Cardiovascular, cannulation, and organ microanatomy & surgical landmarks | `anatomy` |
| `07_Pediatric_Congenital/` | Pediatric CPB, congenital heart defects, and staged surgical corrections | `pediatric` |
| `Scratchpad.md` | Temporary inbox for raw study notes before distilling into atomic notes | — |

## 7. Agent Execution & Token Efficiency
- **Use subagents when valuable and token-efficient:** For multi-file batch edits, parallel note creation, or broad vault audits, delegate disjoint file sets to parallel subagents rather than loading dozens of files into the parent context.
- **Match model tier to clinical risk:**
  - Use **lightweight subagents (`flash`)** for mechanical multi-file edits, applying exact specs/reconciliations supplied by the parent model, or generating initial `status: draft` notes.
  - Keep **complex clinical reasoning, guideline conflict resolution, and clinical cross-checking** (e.g., promoting notes from `draft` to `verified` or nuanced ABCP board pharmacology/dosing) in the **stronger parent model** (or `inherit`/`pro` subagents).
- **Prefer deterministic scripts for mechanical tasks:** Use local Python/shell scripts for bulk wikilink normalization, frontmatter validation, and orphan checks instead of spending LLM tokens on repetitive search-and-replace work.
- **Avoid write conflicts:** Always assign strictly disjoint file sets to parallel subagents, and keep shared index updates (e.g., `00_Maps_of_Content/Perfusion_MOC.md`) in the parent agent after subagents complete.

## 8. Vault Maintenance Backlog
*(Active work items — update progress or remove each item once resolved.)*

- [x] **Systematic Clinical Verification Pass (`draft` → `verified`, 389 / 389 verified — 100% Complete):**
  - **Workflow:** Verify notes top-down following `00_Maps_of_Content/Perfusion_MOC.md` in subsection batches (using the stronger parent model per Section 7). **Always report any clinical inaccuracies or discrepancies to the user before making edits.**
  - **Completed:**
    - [x] `01_Physiology/` — Oxygen Transport & Metabolism (9/9 verified)
    - [x] `01_Physiology/` — Cardiovascular & Hemodynamic Physiology (17/17 verified)
    - [x] `01_Physiology/` — Acid-Base, Electrolytes & Thermoregulation (10/10 verified)
    - [x] `01_Physiology/` — Hematology & Coagulation Physiology (21/21 verified)
    - [x] `01_Physiology/` — Organ-Specific & Congenital Pathophysiology (7/7 verified)
    - [x] `01_Physiology/` — Autonomic Receptors & Humoral Signaling (5/5 verified) — **`01_Physiology/` 100% complete (69/69)**
    - [x] `02_Pharmacology/` — Anticoagulation & Reversal (27/27 verified)
    - [x] `02_Pharmacology/` — Antiplatelet Agents & Reversal (20/20 verified)
    - [x] `02_Pharmacology/` — Antifibrinolytics & Hemostatic Agents (22/22 verified)
    - [x] `02_Pharmacology/` — Vasopressors, Inotropes & Vasodilators (37/37 verified)
    - [x] `02_Pharmacology/` — Antiarrhythmic Agents (26/26 verified)
    - [x] `02_Pharmacology/` — Cardioplegia & Myocardial Protection Agents (10/10 verified)
    - [x] `02_Pharmacology/` — Anesthetics, Diuretics & Adjuncts (36/36 verified) — **`02_Pharmacology/` 100% complete (178/178)**
    - [x] `03_Hardware_Circuitry/` — Blood Pumps (3/3 verified)
    - [x] `03_Hardware_Circuitry/` — Gas Exchange & Thermal Regulation (4/4 verified)
    - [x] `03_Hardware_Circuitry/` — Reservoirs, Cannulae & Tubing (11/11 verified)
    - [x] `03_Hardware_Circuitry/` — Safety Devices, Filtration & Blood Processing (8/8 verified)
    - [x] `03_Hardware_Circuitry/` — Monitoring & Diagnostics (6/6 verified)
    - [x] `03_Hardware_Circuitry/` — Mechanical Circulatory Support Hardware (6/6 verified) — **`03_Hardware_Circuitry/` 100% complete (38/38)**
    - [x] `04_Techniques_Procedures/` — Circuit Preparation & Blood Conservation (9/9 verified)
    - [x] `04_Techniques_Procedures/` — Conduct of Cardiopulmonary Bypass (12/12 verified)
    - [x] `04_Techniques_Procedures/` — Myocardial Protection Techniques (5/5 verified)
    - [x] `04_Techniques_Procedures/` — Special Perfusion Procedures (10/10 verified)
    - [x] `04_Techniques_Procedures/` — ECLS & Mechanical Circulatory Support Management (6/6 verified) — **`04_Techniques_Procedures/` 100% complete (42/42)**
    - [x] `05_Emergency_Algorithms/` — Air & Gas Embolism (4/4 verified)
    - [x] `05_Emergency_Algorithms/` — Hardware, Power & Circuit Failures (6/6 verified)
    - [x] `05_Emergency_Algorithms/` — Cannulation & Surgical Crises (5/5 verified)
    - [x] `05_Emergency_Algorithms/` — Anticoagulation, Coagulopathy & Reaction Crises (8/8 verified)
    - [x] `05_Emergency_Algorithms/` — Hemodynamic & Metabolic Emergencies (4/4 verified) — **`05_Emergency_Algorithms/` 100% complete (27/27)**
    - [x] `06_Anatomy/` — Cardiovascular & Cannulation Anatomy (6/6 verified)
    - [x] `06_Anatomy/` — Major Organ Systems & Microanatomy (6/6 verified) — **`06_Anatomy/` 100% complete (12/12)**
    - [x] `07_Pediatric_Congenital/` — Neonatal Physiology & Pediatric CPB Conduct (3/3 verified)
    - [x] `07_Pediatric_Congenital/` — Acyanotic & Cyanotic Congenital Lesions (16/16 verified)
    - [x] `07_Pediatric_Congenital/` — Single-Ventricle Pathway & Staged Palliation (4/4 verified) — **`07_Pediatric_Congenital/` 100% complete (23/23)**
