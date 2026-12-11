# Vault Cleanup Plan

Draft for discussion. We agree on this plan first, then complete one phase at a time. Each phase is its own commit, and no phase starts until the previous one is done and you've said go.

## Guiding rule: one top-level folder per interview round

Each top-level folder is one interview round, and these stay where they are:

| Round folder | Round |
|---|---|
| `DSA/` | Coding / DSA |
| `LLD/` | Low-level design |
| `HLD/` | System design |
| `Agentic/` | AI / agentic engineering |
| `AI Assisted Coding Rounds/` | AI-assisted (agentic) coding |
| `HR/` | Behavioural / HR |

Other top-level folders support the rounds without being rounds themselves: `Languages/` (Java, Python, Go internals), `Resume/`, and `Job Hunt/` (a separate private repo, ignored by the vault). **Decided:** they stay at the top level beside the rounds.

## Current state (one level deep)

- **Root:** `README.md`, `CONVENTIONS.md` (487 lines), `LLD and HLD Tracker.md`, plus stray files:
  - `prompt.md` (tracked; a personal note about postponing LLD/HLD)
  - `temp.md` (ignored by Git; a draft of the DSA Socratic coach prompt)
  - `Prep Timeline.html` (new, not committed)
- **Agentic/:** README, Syllabus and Coverage, Problem to Solution Map · `Topics/`(22) `Problems/`(17) `Drills/`(1)
- **HLD/:** README · `Topics/`(84) `Problems/`(2 notes + priority list + README) `bundles/`(generated, ignored by Git)
- **LLD/:** README, Idioms, Problem Catalog · `Code/` `Concurrency/`(21) `Foundations/`(12, plus `SOLID Principles/`(5)) `Patterns/`(14) `Problems/`(2 notes + README) `bundles/`(ignored)
- **DSA/:** README · `Concept Basis/`(28) `Ratta Sheet/`(11; the full list is still in a Google Doc) `Topics/`(one topic only)
- **Languages/:** `Java/`(30) `Python/`(33) `Go/`(23) `Cross-Language/`(6)
- **HR/:** 7 numbered notes + README
- **AI Assisted Coding Rounds/:** 3 notes + README
- **Resume/:** `resume.tex`, README, Fixes · `ClearTax/` `Delhivery/` `docs/`(15 work-system docs) `build/`(ignored)
- **Job Hunt/:** separate repo; `Daily/` holds 5 stray Agentic study scripts; `People/` and `Processes/` are nearly empty
- **Agent guidance:**
  - `.cursor/rules/obsidian-notes.mdc` is a Cursor-only summary of the conventions.
  - `.kiro/skills/aa/SKILL.md` is an unrelated "C compiler" skill.
  - There is no `CLAUDE.md` and no `.claude/skills/`.

### Done: course folders removed (12 Dec 2026)

- SOLID moved from `LLD/Sanket Singh Course/01 - SOLID Principles/` to `LLD/Foundations/SOLID Principles/`, with the same filenames, so the bare-name links from Patterns still resolve.
- The Simple Rule Engine walk (2 partial files) was deleted. It's still recoverable from Git history. The problem itself stays in `Problem Catalog.md` (study order #7).
- Both `Sanket Singh Course/` folders (LLD and HLD) are gone.
- Updated: `LLD/README.md`, `LLD/Foundations/README.md` (new SOLID table), the Object Modelling link, and the Catalog row (dropped "Already in progress").
- **Left for Phase 2:** `CONVENTIONS.md` still describes a `Course/` record layer: the folder tree around line 26, the record workflow around lines 77–118, the module note template, and an example link to the deleted Rule Engine note at line 239. Rewrite or remove that section when we tidy the guidance.

## Phases

### Phase 1: Root and stray-file triage (done 12 Dec 2026)
- Deleted `prompt.md`, `temp.md` (the DSA workflow recreates it as a paste buffer), `.kiro/skills/aa/`, and the Agentic study scripts and outputs in `Job Hunt/Daily/` (`_evalstats.py`, `_roofline.py`, `_terms.py`, `_weights.py`, `_out.txt`, `_terms.txt`).
- Moved `Prep Timeline.html` into a new root `Planning/` folder.

### Phase 2: Agent guidance foundation
- Write a short root `CLAUDE.md` that acts as a router, not a copy of the conventions:
  - which README and which `CONVENTIONS.md` section to read for each round folder
  - hard rules: never commit or push unless asked; Job Hunt privacy; how to move or rename notes and rewrite links; the "wire the links" Definition of Done
- Decide what happens to `.cursor/rules/obsidian-notes.mdc`: point it at `CLAUDE.md` or delete it.
- Optionally split `CONVENTIONS.md` by round if it's too long to load whole (to discuss).

### Phase 3: Lint pass (report only)
- A script lists broken wikilinks, orphan notes, missing or inconsistent frontmatter and tags, and empty or stub notes.
- The output is a findings file. Nothing is fixed in this phase.

### Phase 4: Structure decisions inside rounds
- Generated `bundles/` folders: keep them inside `HLD/` and `LLD/`, or move them to one ignored `_bundles/` folder.
- `DSA/Topics/`: fill it, fold it into Concept Basis, or remove it.
- Every move is followed by a link rewrite and a broken-link check.

### Phase 5: Fix lint findings
- Work folder by folder, one commit per folder.

### Phase 6: Skills, in the order they'll be needed
1. `/problem-note`: writes an HLD or LLD problem note to the Definition of Done. This comes first because problem notes are next.
2. `/bundle`: builds the NotebookLM bundle for a problem.
3. `/lint`: reruns the Phase 3 checks.
4. `/drill`, `/ratta`, `/coach`, plus moving the Ratta Sheet into the vault. These wait for the January setup weekend.

## Open questions
- Does `CONVENTIONS.md` keep a course-record workflow for future courses, or drop it?
- Should `CONVENTIONS.md` stay one file?
