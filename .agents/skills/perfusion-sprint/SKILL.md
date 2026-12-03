---
name: perfusion-sprint
description: >-
  Run a focused knowledge-building sprint in the Cardiovascular Perfusion Obsidian vault.
  Use when the user asks to batch-create atomic perfusion notes for a domain or topic list
  (Topic Batch Mode), to process and triage rough notes from Scratchpad.md into
  structured atomic notes (Scratchpad Triage Mode), or to systematically crawl
  00_Maps_of_Content/Perfusion_MOC.md and create the next N missing atomic notes
  (MOC Crawl Mode).
---

# Perfusion Sprint

Execute structured knowledge sprints in the Cardiovascular Perfusion vault while strictly following `AGENTS.md` at the vault root.

## Prerequisites & Guardrails

1. Read `AGENTS.md` if it is not already in context. Every created or updated clinical note must follow its rules:
   - Pure clinical/academic reference only — **never** file patient identifiers, PHI, dates of service, or case logs. If any appear in `Scratchpad.md` or user input, omit them and alert the user.
   - Atomic architecture: one physiological mechanism/parameter, drug, hardware component, technique, emergency algorithm, anatomical structure, or pediatric/congenital topic per file.
   - Required YAML frontmatter (`domain`, `tags`, `status`, `sources`), where `domain` is one of `physiology | pharmacology | hardware | technique | emergency | anatomy | pediatric`.
   - Canonical `[[wikilinks]]` for all related drugs, parameters, anatomical structures, devices, techniques, and algorithms (even if the target note does not yet exist).
   - Concise, high-yield bullet points with exact LaTeX formulas, explicit clinical thresholds with units, and the three required headings (`## Overview`, `## Clinical Targets & Formulas`, `## Pearls & Pitfalls`).
2. Determine the requested mode from the user's prompt:
   - **Topic Batch Mode** when given a perfusion domain, ABCP exam section, or list of topics.
   - **Scratchpad Triage Mode** when asked to triage, process, clean, or atomize `Scratchpad.md`.
   - **MOC Crawl Mode** when asked to crawl `Perfusion_MOC.md` and create the next batch of missing notes in order.
   - If ambiguous, briefly ask which mode to run before editing files.

---

## Mode 1: Topic Batch Mode

Use when building out a batch of notes for a perfusion domain or topic list.

### Steps

1. **Inventory existing vault notes**:
   - Inspect `00_Maps_of_Content/Perfusion_MOC.md` and list existing files in the relevant folder(s) (`01_Physiology/`, `02_Pharmacology/`, `03_Hardware_Circuitry/`, `04_Techniques_Procedures/`, `05_Emergency_Algorithms/`, `06_Anatomy/`, `07_Pediatric_Congenital/`).
   - Align filenames with existing canonical `[[wikilink]]` names in `Perfusion_MOC.md` to avoid duplicate or fragmented links.
2. **Map each topic to its folder & domain**:
   - `01_Physiology/` → `domain: physiology`
   - `02_Pharmacology/` → `domain: pharmacology`
   - `03_Hardware_Circuitry/` → `domain: hardware`
   - `04_Techniques_Procedures/` → `domain: technique`
   - `05_Emergency_Algorithms/` → `domain: emergency`
   - `06_Anatomy/` → `domain: anatomy`
   - `07_Pediatric_Congenital/` → `domain: pediatric`
3. **Create or enrich atomic notes**:
   - For each topic, create `<Target_Folder>/<Canonical_Title>.md` (or update an existing `seed` note without losing valid content).
   - Populate `## Overview`, `## Clinical Targets & Formulas`, and `## Pearls & Pitfalls` with board-relevant precision, LaTeX equations, explicit clinical thresholds, authoritative `sources`, and dense cross-domain `[[wikilinks]]`.
   - Set `status: draft` for newly populated notes (or `verified` only if directly cross-checked against cited primary sources/guidelines).
4. **Update `00_Maps_of_Content/Perfusion_MOC.md`**:
   - Ensure every created note is linked under the appropriate ABCP board domain section so no note is orphaned.
   - Keep formatting consistent with the existing bullet hierarchy.

---

## Mode 2: Scratchpad Triage Mode

Use when distilling rough study notes from `Scratchpad.md` into the vault.

### Steps

1. **Read `Scratchpad.md`**:
   - Inspect all entries under `## Inbox`, `## Notes to Atomize`, or any freeform sections.
   - If `Scratchpad.md` has no actionable items, report that it is already clean and stop.
2. **Decompose into atomic concepts**:
   - Split multi-topic paragraphs or bullet dumps into discrete atomic concepts (one concept per target note).
   - Identify the target folder and canonical filename for each concept by checking existing vault files and `00_Maps_of_Content/Perfusion_MOC.md`.
3. **Merge or create without duplication**:
   - **If the target note already exists**:
     - Read the existing file first.
     - Integrate only new, non-duplicate clinical facts, formulas, thresholds, pearls, or sources into the matching heading (`## Overview`, `## Clinical Targets & Formulas`, `## Pearls & Pitfalls`).
     - Preserve existing YAML frontmatter fields, custom tags, formatting style, and `[[wikilinks]]`.
   - **If the target note does not exist**:
     - Create the new atomic note in the matching domain folder following `AGENTS.md`.
     - Add its `[[wikilink]]` to the appropriate ABCP domain section in `00_Maps_of_Content/Perfusion_MOC.md`.
4. **Clean `Scratchpad.md`**:
   - Remove all processed items from `Scratchpad.md`.
   - Preserve the file's header callout and section headings (`## Inbox`, `## Notes to Atomize`), leaving any ambiguous or skipped items clearly noted for the user.

---

## Mode 3: MOC Crawl Mode

Use when systematically working through `00_Maps_of_Content/Perfusion_MOC.md` from top to bottom to fill in uncreated atomic notes.

### Steps

1. **Crawl `00_Maps_of_Content/Perfusion_MOC.md` in document order**:
   - Read `00_Maps_of_Content/Perfusion_MOC.md` from top to bottom and extract all `[[wikilinks]]` in their exact document order.
   - Check which extracted `[[wikilinks]]` do **not** yet have a matching `.md` file anywhere in `01_Physiology/` through `07_Pediatric_Congenital/`.
2. **Select the next `N` missing topics**:
   - Take the first `N` missing topics in exact MOC order.
   - Default to `N = 5` unless the user specifies a different number.
   - If no missing topics remain, report 100% completion and stop.
3. **Create atomic notes sequentially, one by one**:
   - For each selected topic in order:
     - Determine its target folder and `domain` value from its `Perfusion_MOC.md` section:
       - `1. Anatomy, Physiology & Pathophysiology` → `01_Physiology/` (`domain: physiology`)
       - `2. Pharmacology & Anticoagulation` → `02_Pharmacology/` (`domain: pharmacology`)
       - `3. Extracorporeal Instrumentation & Circuitry` → `03_Hardware_Circuitry/` (`domain: hardware`)
       - `4. Clinical Techniques, Procedures & Perfusion Conduct` → `04_Techniques_Procedures/` (`domain: technique`)
       - `5. Safety, Crisis Management & Emergency Algorithms` → `05_Emergency_Algorithms/` (`domain: emergency`)
       - `6. Surgical & Organ Anatomy` → `06_Anatomy/` (`domain: anatomy`)
       - `7. Pediatric CPB & Congenital Heart Disease` → `07_Pediatric_Congenital/` (`domain: pediatric`)
     - Create `<Target_Folder>/<Exact_MOC_Wikilink_Name>.md` strictly following every rule in `AGENTS.md`:
       - Valid YAML frontmatter (`domain`, `tags`, `status: draft`, `sources`).
       - Exact LaTeX formulas, explicit clinical thresholds/targets with units, all three required headings (`## Overview`, `## Clinical Targets & Formulas`, `## Pearls & Pitfalls`), and canonical `[[wikilinks]]` for cross-linking.
     - Verify the file exists on disk before moving on to the next topic.
4. **Print MOC progress summary**:
   - At the end of the run, report:
     - Total `[[wikilinks]]` in `00_Maps_of_Content/Perfusion_MOC.md`
     - How many are now complete (have a matching `.md` file)
     - The next 5 uncreated topics in MOC order (or note if fewer than 5 / none remain)

---

## Verification & Reporting

Before concluding any mode, verify:
- Every created/modified clinical note has valid YAML frontmatter and all three required headings from `AGENTS.md`.
- No newly created note is missing from `00_Maps_of_Content/Perfusion_MOC.md`.
- In Scratchpad Triage Mode, no processed items remain in `Scratchpad.md` and no existing note content was duplicated or overwritten.
- In MOC Crawl Mode, every newly created file was verified to exist sequentially and the MOC progress summary accurately reflects current vault completion.

Finish with a concise summary listing:
- Notes created (with clickable links)
- Existing notes updated (with clickable links)
- `Perfusion_MOC.md` links added (if applicable)
- Items cleared from (or left in) `Scratchpad.md` (if applicable)
- MOC Crawl progress summary: total links in `Perfusion_MOC.md`, count now complete, and the next 5 uncreated topics (in MOC Crawl Mode)
