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

## Rule: no content or information is lost

This rule applies to every phase. Moves and renames use `git mv`. Text that moves between files (for example, prompts leaving a README) is cut and pasted verbatim, then diff-checked. Nothing is deleted unless Akash names it in chat. Each move commit is checked before and after: same note count, every moved line still present somewhere, no broken links. Anything that would drop information, such as merging duplicates or dropping odd tags, is listed and asked about first, never done silently. The Google Doc is never touched.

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

### Phase 1.5: Folder structure, decided by discussion
Goal: agree on a target layout for every folder before writing agent guidance, since `CLAUDE.md` and the skills will point at these paths. We discuss one folder at a time; each discussion ends in a short structure block in that folder's README (what lives where, and what never goes there), then the moves, with links rewritten and checked. One commit per folder.

**First: a shared skeleton for round folders.** Most rounds already look alike: README, theory notes, problems, drills, generated output. Agree on common names and order (for example `Topics/`, `Problems/`, `Drills/`, `bundles/` ignored), so every round reads the same and the skills can rely on it.

**Then folder by folder, in this order:**
1. **`Planning/`** (done 19 Dec 2026): holds when to study and how far along it is; the round folders hold what to study. `LLD and HLD Tracker.md` moved in from the root and became `LLD HLD and Agentic Tracker.md` (46 problems, 44 open, three lists; the old week-by-week dates were dropped). `Prep Timeline.html` redrawn for the new plan. The drill log and `Frontier.md` ideas were replaced by `Active Recall/`. `plan.md` moves here once the cleanup ends.
2. **`LLD/`** (done 19 Dec 2026). Three layers: theory (Foundations with SOLID, Patterns, Concurrency), problems (Problems + Code), generated (bundles).
   - `Problem Catalog.md` moved into `Problems/`; audio prompt split out of the README into `Audio Prompts.md`.
   - `LLD Idioms.md` stays at the folder root (used across all problems). Theory folders stay separate, with no `Topics/` wrapper. SOLID notes keep their 01–05 numbers.
   - `CONVENTIONS.md` folder map corrected. It still names folders that don't exist (`Course/`, `Tech/`…); decide on them in Phase 2.
3. **`HLD/`** (moves done 19 Dec 2026). Layout:
   ```
   HLD/
   ├── README.md                  short map
   ├── Audio Prompts.md           moved out of README
   ├── Topics/                    concepts; folder numbers stay fixed
   ├── Mini Designs/              moved up from Topics/12 - Mini Designs/
   ├── Problem to Solution Map/   moved up from Topics/25 - Problem to Solution Map/
   ├── Problems/                  unchanged; numbers are creation order, not priority
   └── bundles/                   generated, ignored by Git, unchanged
   ```
   - **Checked:** all 89 notes present, 86 byte-identical, 3 READMEs edited on purpose, no newly broken links.
   - **Question Bank removed (19 Dec 2026):** sections A and C–F were already in the map. Section B (designs asked in light rounds) was not, so it moved word for word into `Problems/Interview Question Priority.md`. Number 13 stays empty and isn't reused.
   - **`15 - Out of Scope` stays as it is:** it lists what we decided not to study, not a backlog.
4. **`Agentic/`** (done 19 Dec 2026): audio prompt split into `Audio Prompts.md`. `Topics/`, `Problems/`, `Drills/` (kept, though one file), the map and the syllabus stay where they are.
5. **`DSA/`** (in discussion; nothing moved yet). Draft layout:
   ```
   DSA/
   ├── README.md          short map: which practice type lives where
   ├── Ratta Sheet.md     the list you control (from the Google Doc): name · topic · source · sub-section · done (one tick) · link to answer
   ├── Answer Format.md   moved out of README
   ├── Coach Prompt.md    moved out of README
   ├── Concept Basis/     structured ideas, unchanged; links down to answers
   ├── Answers/           renamed from Ratta Sheet/; folder names follow Concept Basis
   │   └── Arrays/ Arrays 1.md, Arrays 2.md …   append-only, 20 questions per file
   ├── Practice Log.md    unstructured 1700–2200 practice: problem · rating · the trigger you missed
   └── maang.in/          renamed from Topics/ (Vivek Gupta's course, a practice source); Indexing/ layer removed
   ```
   - **Decided:**
     - Ratta and structured answers share one home, `Answers/`.
     - Answer files sit in topic folders. They are append-only, with N questions per file, never reordered or moved.
     - The Ratta Sheet is a list you control. The Google Doc stays read-only.
     - maang.in stays separate under its own name; its notes may link to Concept Basis.
     - 20 questions per answer file; keep `Practice Log.md` (decided 14 Dec).
   - **Ratta Sheet facts (14 Dec):**
     - The doc has 360 entries in 17 sections. The Design section is only a heading.
     - 34 are ticked. A tick means *solved*, not written down.
     - The vault has 21 written answers.
     - 15 ticked questions had no written answer. **Decided 19 Dec:** they were unticked and will be solved again, so the Gemini answers are no longer needed.
     - **One status only: a tick.** From now on, solving happens through Claude, which writes the answer as part of solving, so solved and written can't drift apart. Every ticked row now has a written answer.
   - **Cleanup during migration:**
     - Duplicates: Pow(x, n), Assign Cookies, Sort Colors, Merge Intervals, Reverse LL, Floor/Ceil in BST, cycle detection in directed graphs.
     - Entries that aren't questions belong in Concept Basis: complexity studies, subsequence theory, "requirements for a unique BT".
     - Odd tags: "IDK", and wrong difficulties on LC 238 and LC 143.
     - *House Robber III* has an answer in the vault but isn't on the list.
   - **Section mapping (decided 14 Dec):** each doc section maps to one `Answers/` folder named after its Concept Basis topic:
     - Arrays → `Arrays/`
     - String → `Strings/`
     - Binary Search → `Binary Search/`
     - Linked List → `Linked List/`
     - Recursion/Backtracking → `Backtracking/`
     - Bit Manipulation → `Bit Manipulation/`
     - Stack and Queue → `Stack and Queue/`
     - Sliding Window 2 Pointer → `Sliding Window/` or `Two Pointers/`, by each question's own tag
     - Heap → `Heap/`
     - Greedy → `Greedy/`
     - Binary Tree → `Binary Trees/`
     - Binary Search Tree → `Binary Search Trees/`
     - Graph → `Graphs/`
     - DP → `Dynamic Programming/`
     - Tries → `Tries/`
     - Searching Sorting → `Sorting & Custom Comparators/`
     - Internal Working → `Design/`

     Questions stay in their doc section's folder even when a narrower topic exists (DSU, Intervals); Concept Basis cross-links by idea. Retrieval goes through Claude, so the mapping only has to be consistent.
   - **Status:** done 14 Dec 2026.
     - The 21 answers moved to `Answers/` and the course notes to `maang.in/`.
     - The prompts were split out of the README verbatim.
     - `Ratta Sheet.md` was built from the doc export: all 360 entries and 34 ticks checked, 20 answer links, plus House Robber III under "Answers not on the list".
     - `CONVENTIONS.md` and the Cursor rule were updated.
     - Not yet done:
       - cleaning up duplicates and tags (needs Akash's OK first)
       - 9 existing broken links inside Concept Basis (left for Phase 3)
6. **`AI Assisted Coding Rounds/`** (settled 19 Dec 2026, no change) and **`HR/`** (done 19 Dec 2026): audio prompt split out; the 7 question notes (139 questions) moved unchanged into `Question Bank/`; `Stories.md` (10 slots) and `Direct Answers.md` (10 answers + fact sheet) added as empty templates for Akash to fill.
7. **Support folders**
   - **`Resume/`** (done 19 Dec 2026): `docs/` and the platform answer notes 00–07 moved into `Delhivery/Titan v1/`. `08 - Voice Agent` stays directly in `Delhivery/`. ClearTax is unchanged, `resume.tex` stays put (the Job Hunt build script reads it there), and the audio prompt has its own file. **Titan v2** gets its own folder when its notes are written; never mix it into v1.
   - **`Languages/`** (done 19 Dec 2026: audio prompt into its own file, nothing else moved) and **`Job Hunt/`** (proposed: no change; `People/` and `Processes/` are empty because applying hasn't started).
8. **Root** (done 19 Dec 2026): three files only. `README.md` (vault map added above the sync setup), `CONVENTIONS.md`, and `plan.md` until the cleanup ends. **Phase 1.5 is complete.**

### Active Recall (built 19 Dec 2026)
- New top-level folder `Active Recall/`: `README.md` (rules), `Queue.md`, `Studied.md`, `Profile.md`. Planning holds the goals; Active Recall decides the next task.
- Frequency-based mix of 30 slots covering study, resume, HR essentials and the job hunt, with no dates or daily schedule. Tasks can be deferred without being lost, and files stay a fixed size.
- Skills in `.claude/skills/`: `/next`, `/coach`, `/problem-note`.
- Studied list filled in on 19 Dec 2026 (68 theory notes, 2 design problems), so every task type is on. LLD typing is added when Akash asks.

### Phase 2: Agent guidance foundation
- Write a short root `CLAUDE.md` that acts as a router, not a copy of the conventions:
  - which README and which `CONVENTIONS.md` section to read for each round folder
  - hard rules: never commit or push unless asked; Job Hunt privacy; how to move or rename notes and rewrite links; the "wire the links" Definition of Done
- Decide what happens to `.cursor/rules/obsidian-notes.mdc`: point it at `CLAUDE.md` or delete it.
- Optionally split `CONVENTIONS.md` by round if it's too long to load whole (to discuss).

### Phase 3: Lint pass (report only)
- A script lists broken wikilinks, orphan notes, missing or inconsistent frontmatter and tags, and empty or stub notes.
- The output is a findings file. Nothing is fixed in this phase.

### Phase 4: Fix lint findings
- Work folder by folder, one commit per folder.

### Phase 5: Skills, in the order they'll be needed
1. `/problem-note` (built 19 Dec 2026): curates an LLD, HLD or Agentic problem note to the Definition of Done.
2. `/bundle`: builds the NotebookLM bundle for a problem.
3. `/lint`: reruns the Phase 3 checks.
4. `/next` and `/coach` (built 19 Dec 2026). `/next` replaces the planned `/drill` and `/ratta`.

## Open questions
- Does `CONVENTIONS.md` keep a course-record workflow for future courses, or drop it?
- Should `CONVENTIONS.md` stay one file?
