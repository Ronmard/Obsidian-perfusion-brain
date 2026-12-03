---
name: pdf-to-obsidian
description: >-
  Extract structured clinical information from PDFs (compendiums, drug tables,
  reference guides, or guidelines) into the Cardiovascular Perfusion Obsidian vault
  as both classification/group notes and individual atomic notes for items not
  already in the vault, then register all notes in 00_Maps_of_Content/Perfusion_MOC.md.
  Use when the user attaches or references a PDF and asks to ingest, extract, or
  organize its content into Obsidian by class and individual topic.
---

# PDF to Obsidian Ingestion

Extract clinical reference PDFs into the Cardiovascular Perfusion Obsidian vault using a structured **two-tier architecture** (Classification/Group Notes + Missing Individual Atomic Notes) while strictly following `AGENTS.md` at the vault root.

## Prerequisites & Guardrails

1. **Follow `AGENTS.md` strictly** on every created file:
   - **No PHI:** Pure clinical and academic reference only. Never store patient identifiers, dates of service, institutional case numbers, or case logs.
   - **Folder & Domain Mapping:**
     - `01_Physiology/` → `domain: physiology`
     - `02_Pharmacology/` → `domain: pharmacology`
     - `03_Hardware_Circuitry/` → `domain: hardware`
     - `04_Techniques_Procedures/` → `domain: technique`
     - `05_Emergency_Algorithms/` → `domain: emergency`
     - `06_Anatomy/` → `domain: anatomy`
     - `07_Pediatric_Congenital/` → `domain: pediatric`
   - **Required YAML Frontmatter:** `domain`, lowercase hyphenated `tags` (including `perfusion` and `abcp`), `status: draft`, and `sources` citing the PDF title plus relevant society guidelines/textbooks.
   - **Required Headings:** Every clinical note must contain `## Overview`, `## Clinical Targets & Formulas`, and `## Pearls & Pitfalls`.
   - **Formatting & Links:** Concise high-yield bullet points, exact LaTeX formulas, explicit clinical thresholds/targets with units, and canonical `[[wikilinks]]` for every related drug, pathway, device, lab test, reversal agent, and emergency protocol (even if the target note does not yet exist).
   - **Safe Filenames:** Use canonical Title Case names without `/` characters (use `and` or parentheses instead, e.g., `Factor XI and XIa Inhibitors.md`).

---

## Workflow

### Step 1: Audit PDF & Vault Inventory

1. **Extract every page of the PDF completely:**
   - Read all tables, headers, overview callouts, **footnotes** (which often contain secondary agents or critical warnings), and **summary/reference matrices** so no dosing, hold time, half-life, or safety warning is dropped.
   - Identify:
     - Each **Classification / Group** (e.g., drug classes, device categories, physiologic syndromes).
     - Every **Individual Item** belonging to each class (including notable footnote agents).
     - Any **Summary Matrix** values that augment individual class or item entries.
2. **Inventory the existing vault:**
   - Read `00_Maps_of_Content/Perfusion_MOC.md` to match existing section headings, bullet hierarchy (`- [[Note Name]]`), and canonical `[[wikilink]]` names.
   - List existing files in the target domain folder(s) (`01_` through `07_`) to determine:
     - Which **class notes** need to be created.
     - Which **individual items already exist** (do **not** overwrite their clinical content unless the user explicitly asks to merge/rewrite them, **but always add a non-destructive parent-class `[[wikilink]]` backlink** in their `## Overview` if not already present).
     - Which **individual items are missing** and need new atomic notes.
3. **Respect staged execution:**
   - When the PDF contains multiple classes and many individual items, **start with Phase 1 (Class Notes + MOC update) first and pause** for the user's go-ahead before running Phase 2—unless the user explicitly asks to create both class and individual notes in a single pass.

---

### Step 2: Phase 1 — Create Classification / Group Notes & Update MOC

1. **Create one file per classification/group** in the matching domain folder (`<Target_Folder>/<Class_Title>.md`):
   - **`## Overview`:**
     - Define the class mechanism, pathway/physiological role, and perioperative cardiac surgery/CPB relevance.
     - List every included agent/item in the class wrapped in `[[wikilinks]]` (including footnote agents).
     - Include a **compact Markdown comparison table** summarizing all items in that class (e.g., structure/route, target & pathway, monitoring, reversal/antidote, half-life/clearance).
   - **`## Clinical Targets & Formulas`:**
     - Include exact dosing, therapeutic lab targets, preoperative hold windows (incorporating any PDF summary matrix data), pharmacokinetics ($t_{1/2}$, clearance routes), and reversal formulas in LaTeX.
   - **`## Pearls & Pitfalls`:**
     - Capture high-yield board pearls, contraindications, circuit warnings, and all clinical warning footnotes from the PDF.
2. **Backlink pre-existing individual notes (non-destructive):**
   - For every individual item from the PDF that **already exists** in the vault, inspect its `## Overview` section and—if a link to its newly created parent class note is not already present—insert a concise parent-class `[[wikilink]]` (e.g., `belonging to [[<Class_Title>]]`) without altering or overwriting any existing clinical content.
3. **Update `00_Maps_of_Content/Perfusion_MOC.md`:**
   - Add each newly created class note under the matching section using the exact existing `- [[Note Name]]` formatting without disturbing existing links.
4. **Report Phase 1 completion:**
   - List all created class notes with clickable `file://` links.
   - Explicitly list which individual items from the PDF **already exist** (preserved intact, with parent-class backlinks added) vs. which are **missing** and queued for Phase 2.
   - If running in staged mode, pause and let the user trigger Phase 2.

---

### Step 3: Phase 2 — Create Missing Individual Atomic Notes & Update MOC

1. **Parallelize with subagents (1 subagent per 5 atomic notes):**
   - When creating individual atomic notes, delegate note creation to parallel `self` subagents at a ratio of **1 subagent per 5 atomic notes** (i.e., `ceil(N / 5)` subagents, each assigned up to 5 notes; e.g., 10 notes → 2 subagents of 5 notes each).
   - Provide each subagent with the exact extracted PDF facts, target file paths, and parent-class `[[wikilink]]` names, and instruct subagents **not** to edit `00_Maps_of_Content/Perfusion_MOC.md` so the parent agent can perform a single conflict-free MOC update after all subagents finish.
2. **Create one atomic note for each missing item** (`<Target_Folder>/<Canonical_Item_Name>.md`):
   - Skip items that already exist in the vault (unless the user explicitly requests merging new PDF facts into existing notes).
   - **`## Overview`:**
     - Define the item, brand/alternate names if relevant, mechanism of action, target/pathway, and cardiac surgery role.
     - **Link back to its parent class note** (e.g., `belonging to [[Direct Factor Xa Inhibitors (DOACs)]]`).
   - **`## Clinical Targets & Formulas`:**
     - Exact dosing, selectivity ratios/formulas (in LaTeX), monitoring assays, preoperative cessation windows, pharmacokinetics, and reversal/rescue protocols.
   - **`## Pearls & Pitfalls`:**
     - High-yield CPB/perioperative pitfalls, renal/hepatic traps, assay limitations, and emergency management cross-linked via `[[wikilinks]]`.
3. **Update `00_Maps_of_Content/Perfusion_MOC.md`:**
   - Add all newly created individual notes under the same MOC section in logical class order using the exact `- [[Note Name]]` formatting.

---

## Verification & Reporting

Before concluding each phase, verify:
- Every created file has valid YAML frontmatter, `status: draft`, exact `domain` value, and all three required headings (`## Overview`, `## Clinical Targets & Formulas`, `## Pearls & Pitfalls`).
- Every created file is linked in `00_Maps_of_Content/Perfusion_MOC.md` with matching exact spelling.
- All individual notes (both newly created and pre-existing) link back to their parent class note, and all class notes link out to every included item.
- No existing vault files had their clinical content overwritten unintentionally (only non-destructive parent-class backlinks added where missing) and no PHI was introduced.

Finish with a concise summary listing:
- Notes created (grouped by class, with clickable `file://` links)
- Pre-existing notes preserved intact
- Updated `Perfusion_MOC.md` section link
- Optional follow-up suggestions (e.g., newly referenced reversal agents or adjuncts from the PDF that do not yet have standalone notes)
