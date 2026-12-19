# Conventions

Authoritative spec for this vault. Agent reads this before writing anything.

---

## Voice

> [!important]
> Write every note in Akash's natural language — the way he would explain it to himself,
> not a textbook definition. The test: would the sentence connect in his head immediately?
>
> Bad: "Interchangeable algorithms swapped at runtime"
> Good: "You have a finite family of algorithms that all solve the same problem and you
> need to swap between them at runtime based on conditions — without the caller knowing"
>
> If something clicks better as an analogy, use the analogy. Precision is less important
> than immediate recognition.

---

## LLD Folder Structure

```
LLD/
  README.md         Map of the folder.
  Audio Prompts.md  NotebookLM Audio Overview prompt for theory notes.
  LLD Idioms.md     Small recurring code shapes, updated with every new problem.
  Foundations/      OOP mechanics, UML notation, relationship types, and the craft topics
    SOLID Principles/   One note per principle
  Patterns/
    Creational/
    Structural/
    Behavioural/
    Non GoF/
  Concurrency/      Threads, locks, races, deadlock
  Problems/         Researched LLD / machine-coding problem notes (format: "LLD Problems"
                    below) and Problem Catalog.md. Code lives in Code/, notes link to it.
  Code/             Maven project: plain-Java solutions, two self-contained packages per
                    problem (v0, full), JUnit tests. Source of truth for all LLD code.
  bundles/          Generated NotebookLM bundles, ignored by Git.
```

Named in older rules but not present today; to be kept or dropped in Phase 2 of `plan.md`:
`Course/` (record layer, one folder per module `NN - <Title>/` with ordered files such as
`01 - Problem Statement.md`), `Tech/Java/`, `Tech/Spring Boot/`, `Pattern Selection.md`,
`Interview Approach.md`.

---

## DSA Folder Structure

```
DSA/
  README.md         Map of the folder and which practice type lives where.
  Ratta Sheet.md    THE list of standard questions to memorise. One tick per solved question,
                    a link to its written answer, and the section → Answers/ folder mapping.
  Answer Format.md  How an answer is written: the prompt and the vault formatting rules.
  Coach Prompt.md   Socratic coach prompt for unstructured practice.
  Practice Log.md   Unstructured practice (1700–2200 rated): one row per problem.
  Concept Basis/    Structured: one file per topic, the minimal set of ideas, linking down to answers.
  Answers/          Every written answer. One folder per topic, named after the Concept Basis topic.
                    Files <Topic> 1.md, <Topic> 2.md … — append-only, 20 questions per file,
                    never reordered, never moved between files.
  maang.in/         Practice source: Vivek Gupta's course, one folder per course section, then topic.
                    Notes map each question to the thought process it teaches and may link to Concept Basis.
```

**Ratta Sheet source of truth:** `DSA/Ratta Sheet.md` since 14 Dec 2026 (imported from the Google Doc
"copy of ratta", which stays read-only). Content pasted in for conversion must be transcribed
**exactly as given**: no rewording, paraphrasing, or restructuring of the explanation text.
Only the heading structure and bold labels are imposed on top of it.

**Ratta Sheet answer format:** defined in one place, `DSA/Answer Format.md`. It holds the copyable prompt (Brute / Better / Optimal, each with Intuition, Explanation, Complexity, C++ Code) and the vault formatting rules the agent applies when transcribing.

---

## Two Layers

- **Record** (`Course/`) — the course as taught. Written once. Owns: outline, instructor's framing, full problem walkthrough, Akash's questions.
- **Concept notes** (everything else — `Patterns/`, `Principles/`, `Foundations/`, etc.) — one canonical note per concept.

**Write-once, link-everywhere:** a concept (a pattern, a principle, an OOP mechanism) is explained **once** in its own canonical note. Every other place that touches it just **links** to that note with `[[wikilinks]]` — it does NOT re-explain, re-summarise, or merge distilled copies of it. This keeps a single source of truth without the burden of re-distilling knowledge across modules.

Do not try to "accumulate" a concept by pulling paragraphs from many modules into one merged writeup. Just create the canonical note the first time the concept appears, and link to it thereafter.

**Naming:** Each module is a **folder** `NN - <Original OneNote Page Title>/`. NN = module position. One OneNote page = one module = one folder. Inside the folder, files are numbered `01 - <Topic>.md`, `02 - <Topic>.md`, etc. Split whenever a section grows large enough to deserve its own file — there is no fixed count. The first file is always `01 - Problem Statement.md` when the module starts with a problem.

---

## Agent Extraction Procedure

The user says "convert module 12." The agent does everything below. Never ask the user where something belongs.

**Step 1** — Render the source (OneNote PDFs have no text layer, see [OneNote Conversion](#onenote-conversion)).

**Step 2** — Write the record notes inside `Course/NN - <Title>/`. Start with `01 - Problem Statement.md` if the module opens with a problem, then create additional numbered files (`02 - ...`, `03 - ...`) as sections grow. A module folder can hold as many files as needed — split on natural topic boundaries, not on length alone.

**Step 3** — Run the extraction checklist across the whole module:

| Look for | Destination |
|---|---|
| Design pattern taught or applied | `Patterns/{Creational,Structural,Behavioural}/<Name>.md` |
| Principle invoked or violated | `Principles/<Name>.md` |
| OOP mechanism, relationship type, UML | `Foundations/<Name>.md` |
| Naive solution + why it failed | *Motivation* section of the pattern note |
| Concurrency concern | `Concurrency/<Name>.md` |
| Java or Spring Boot idiom | `Tech/Java/` or `Tech/Spring Boot/` |
| Interview-relevant remark | `Interview Approach.md` |

Anything that matches nothing stays in the module note. That residue is correct.

**Step 4** — For each hit: search first. If a canonical concept note already exists, **link to it** — do not rewrite or merge new distilled content into it. Create the canonical note only if it does not exist yet.

**Step 5** — Cross-link both directions. Module note lists what it links to under `## Extracted To`. Each concept note lists the modules that reference it under `## Sources`.

**Step 6** — Update `README.md` of every folder touched. Report what was created, updated, skipped.

**Link, don't merge:** the canonical concept note is the single source of truth. Other notes link to it rather than duplicating or re-distilling its content. Only edit a concept note when the concept *itself* needs correcting or extending — not to fold in every module that happens to use it.

**Code:** link the course repo (`github.com/singhsanket143/Design-Patterns`). Inline only the 5–20 line teaching excerpt. Never transcribe boilerplate off screen photographs.

---

## Note Templates

### Pattern note

Two-part progressive structure: **Part 1** gets you *using* the pattern; **Part 2** gives the *architectural judgment*. The two vault-specific tails (Pattern-Specific Applications, Field Notes) and the wiring (Principles Served, Sources) sit after Part 2.

```
---
tags: [lld/patterns/behavioural, status/draft]
created: YYYY-MM-DD
---
# <Name> Pattern

> [!abstract] One sentence: the problem it exists to solve.

**External references:** links (e.g. refactoring.guru concept + language example)

## Part 1 — Core Framework

### Main Purpose
What it does + which principle(s) it promotes.

### Recognition Signal
> [!tip] The cue that says "use this pattern here" — in Akash's own words.
(= "signs you should apply this")

### How to Implement
The ordered steps.

### Key Code
Teaching excerpt only. When the pattern has runtime/environment nuance, split into
the two cases: Plain Java (no singletons) vs Spring Boot (singleton beans). Link repo
for full implementation.

### Beyond the Basics
The one core insight that unlocks the pattern (e.g. runtime polymorphism eliminating
the switch).

### Anti-Patterns & When NOT to Use
Common misuses + the case where the pattern is overkill.

## Part 2 — Architecture Deep Dive

### Pattern Synergy
Which patterns it pairs with and why (e.g. Strategy + Factory, "conservation of complexity").

### Confused With
Table comparing this pattern to the one it is most often mistaken for.

### Real-World Context
Concrete library/framework usages worth recognising.

### Advanced Nuances
Senior-level judgment: boundary decisions, concurrency/thread-safety, trade-offs.

## Pattern-Specific Applications
The vault's own worked cases (e.g. chess cross-combination). Optional.

## Field Notes
Orphan-but-important pointers that don't fit a clean section — kept as standalone
`[!note]` callouts.

## Principles Served
[[wikilinks]] to Principles/ notes.

## Sources
- [[NN - Module Title]] (introduced)
```

### Principle note

```
---
tags: [lld/principles, status/draft]
created: YYYY-MM-DD
---
# <Principle Name>

> [!abstract] What rule this enforces and why it exists.

## The Problem It Solves
What goes wrong without this principle.

## The Rule
One clear statement in plain language.

## Patterns That Embody This
[[wikilinks]] down to Patterns/ notes.

## Sources
```

### Module (record) note

Each file inside a module folder follows this template. The `# Title` should reflect
the file topic, not just repeat the folder name (e.g., `# Problem Statement`, `# Naive Solution`, `# The Refactor`).

```
---
tags: [source/lld-course, status/done]
created: YYYY-MM-DD
---
# <File Topic>

> [!abstract] What this file covers.

**Course repo:** <link>

## Content
(narrative, walkthrough, observations — whatever belongs here)

## Extracted To
- [[Pattern Name]] — why
- [[Principle Name]] — why
```

Cross-links from accumulators back to a module should point to the specific file:
`[[03 - Simple Rule Engine/01 - Problem Statement]]`.

### HLD topic note

Gold standard: [[HLD/Topics/06 - Caching/06 - Caching]]. Written to **teach on
a cold read**, not to cram: full sentences, one idea per section, `---` between major sections.
Terse crib material goes in the *Interview Lines* section at the end, not in the body.

```
---
tags: [hld/topics, status/draft]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
# <Topic>

> [!abstract] What this is
> Two or three sentences: what the topic is, and the single decision it helps you make.

---

## Why It Exists
The problem that forces this topic into a design. Plain prose.

---

## <Concept sections, in the order you'd explain them>
Each section: a short paragraph first, then a table / list / Mermaid only if it adds something.
Mechanisms get a diagram. Choices get a comparison table with a "pick when" column.

---

## Failure Modes
| Failure | What happens | Mitigation |

---

## Interview Lines
> [!tip] Say it like this
> The 3–6 sentences worth memorising, each one standalone.

## Related Notes
```

Rules:
- Every section opens with prose. No section is only bullets.
- Tables need a column that tells you **when** to pick each option.
- Callouts: `[!tip]` insight · `[!warning]` gotcha · `[!danger]` failure · `[!example]` numbers · `[!info]` context. At most one per section.
- Don't write "SDE-1 slice." Depth is organised by section, not by level.
- Keep every fact from the old note unless it's wrong. Rewriting is for shape, not deletion.

---

## HLD Problems and Mini Designs

This section governs `HLD/Problems/` and `HLD/Mini Designs/`. It overrides the HLD topic note template for those two folders.

### Ideology

- A real HLD round is not one question with one answer.
    + The interviewer moves the problem while you solve it: scales it 10x and 100x, swaps a requirement, kills a dependency, asks what it costs, or drags you into one component and never lets go.
    + So a note that holds one "final" architecture is useless. A note must hold a **simple working V0**, a **ladder** of upgrades with the number that triggers each one, and a **menu of twist cards** for follow-ups that are not on the ladder.
- **Level: SDE 3 only.** Every note assumes the hardest version of the round.
    + No "SDE 1 / SDE 2 / SDE 3" sections, tags, or comparisons anywhere.
    + Failure, cost and operations are written in, not left for the interviewer to ask.
- **Market: Indian product companies and similar markets.** Spikes are Indian spikes (IPL, Tatkal, Big Billion Day, a Coldplay sale, UPI month-end), and regulation is Indian regulation (RBI, NPCI, TRAI, DPDP) where it changes the design.
- **Two layers, write-once:**
    + **Mini Designs (MDs)** are reusable sub-systems that many problems are assembled from (rate limiter and waiting room, reservation with TTL, saga, hot-key shield, ID generator, baseline scaling, sharding, multi-region...). The generic mechanics, alternatives, numbers and failures live **only** in the MD.
    + **Problem notes** are one per interview question, even when two problems share most MDs. They carry the problem's own requirements, numbers, schema, V0, ladder and twists, and link to MDs instead of re-explaining them.
    + MDs link down to topic notes (`05 - Databases`, `21 - Redis`, `07 - Async Messaging`...) for theory. An MD explains how blocks are wired and tuned, not what Redis is.
- **Estimates exist to force a decision.** Write only the numbers that pick or break something. Each ladder step states the number that breaks the previous version.

> [!danger] Research is mandatory
> Before writing **any** new problem note or MD, do thorough internet research aimed at **SDE 3-level interviews in the Indian market**:
> - Recent interview reports (LeetCode Discuss, GeeksforGeeks, takeuforward, Glassdoor, company prep guides) for how the question is actually asked and which follow-ups come up.
> - Indian engineering blogs and incident write-ups (JioHotstar, Razorpay, PhonePe, Flipkart, Swiggy, Zomato, Zepto, Dream11, IRCTC, BookMyShow, CRED) for real scale numbers and real failure stories.
> - Regulators and official docs (RBI, NPCI, TRAI, DPDP Act, vendor docs) for any rule or number the design depends on.
> - Record every source with its date in the note's `## Sources` section. Never invent a number. If a number is an estimate, say so.
> - How the reports are tallied into ladder evidence and twist-card priority: `HLD/Problems/README.md`, *Researching and Prioritising a Problem*.

### Files

- MDs: `HLD/Mini Designs/MD-NN - <Name>.md`. `12 - Mini Designs.md` in the same folder is the index (catalog plus a problem → MD map).
- Problems: `HLD/Problems/NN - <Name>.md`, numbered in creation order. Priority lives in [[Interview Question Priority]], not in the file name.
- Tags: `hld/mini-designs` for MDs, `hld/problems` for problems, plus a `status/*` tag.

### Mini Design template

```
---
tags: [hld/mini-designs, status/draft]
created: YYYY-MM-DD
---
# MD-NN — <Name>

> [!abstract] What this is
> What the block solves, in two or three sentences, and the one decision that defines it.

## 1. What It Solves and Where It Appears
Prose on the problem class, then a table: Problem | How it uses this block (the parameters it sets).

## 2. Knobs
The settings that change between problems (TTL, key shape, consistency level, threshold...), with what each trades.

## 3. Evolution of the Block
The block's own V0 → Vn ladder. Each step: trigger number, what breaks, the change.

## 4. Core Mechanics
Data structures, algorithms, schema, Lua / SQL / pseudocode where it helps. Mermaid for flows.

## 5. Decision Tables
Alternatives with trade-offs and a "pick when" column.

## 6. Numbers to Know
Throughput per node, latencies, memory and storage sizing. Sourced.

## 7. Failure Modes
| Failure | What happens | Detect | Fix |

## 8. Twist Cards
Follow-ups that hit this block in any problem: what the interviewer says → the answer.

## 9. Operations and Cost
Metrics, alerts, the main cost driver.

## 10. Say It in One Minute
The explanation as you'd say it in the round.

## Sources
## Related Notes
```

### Problem note template

```
---
tags: [hld/problems, status/draft]
created: YYYY-MM-DD
---
# <Problem>

> [!abstract] Priority #N. Mini designs: MD-a (role) → MD-b (role) → ... The hard part, in one sentence.

> [!info] Map entries this problem uses
> [[<map file>#<entry heading>|<short label>]] · ... (one link per Problem to Solution Map entry the walk relies on, in the order the walk meets them)

---

## 1. Clarify Script
Questions to ask, the default assumption for each, and the twist card that applies if the answer differs.

## 2. Requirements
Functional (top 3–5), non-functional (quantified), out of scope.

## 3. Estimates That Drive V0
Only the numbers that pick something.

## 4. Entities, API, Schema

## 5. V0 — Simplest Design That Works
Mermaid diagram of V0, core flows, and what V0 can't handle.

## 6. Scale Ladder
### V1 — <name>
Trigger (the number and the maths) → what breaks → the change → the trade-off → MD link → Mermaid diagram of the whole system after this step.
(V2, V3, V4..., each ending with its own diagram)

## 7. Twist Cards
Problem-specific follow-ups across consistency, features, failures, cost, multi-region, compliance, abuse and Indian-scale spikes.
Each card: what the interviewer says → what it hits → the answer → which version it attaches to.
### Most asked
### Lower priority (recall / judgement)

## 8. Break It
| Failure | What you say |

## 9. Operations and Cost

## 10. One-Minute Close

## Evidence
| Follow-up | Reports | Count | Placed as | Deep dive? |

## Sources
## Related Notes
```

### Writing rules

- Follow the HLD topic note rules above (prose opens every section, "pick when" columns, Mermaid for mechanisms).
- A problem note never re-explains MD mechanics. It states the problem-specific choice and the numbers, then links the MD.
- An MD never carries one problem's numbers as if they were universal. Problem-specific numbers belong in the problem note; the MD gives ranges.
- **One Mermaid diagram per version, V0 and every ladder step.** Each ladder diagram shows the whole system as it stands after that step (not only the new boxes), so V0 → V1 → … reads as the board you'd redraw in the round. Keep earlier boxes and add the new ones.
- In a 45-minute round you reach V0 plus one or two ladder steps or twist cards. The rest of the note exists so that whichever way the interviewer turns, the answer is already written.
- **Map entries callout.** Under the abstract, link every [[25 - Problem to Solution Map]] entry the walk relies on, to the exact heading, with a short label. If the walk needs a symptom → options → default that has no map entry yet, add the entry to the right map file (with its evidence) rather than explaining it only in the problem note.
- **Evidence and Sources.** Every ladder step carries an `Evidence:` line with confidence; twist cards are split into *Most asked* and *Lower priority*; the `## Evidence` tally table sits before `## Sources`. Procedure: `HLD/Problems/README.md`, *Researching and Prioritising a Problem*.
- **A problem isn't done until its links are wired.** The checklist is in `HLD/Problems/README.md`, *Definition of Done*.

---

## LLD Problems

The complete procedure for LLD / machine-coding problems (ideology, V0 and extension ladder, research steps, code layout and driver rules, diagrams, note template, study order) lives in one place: `LLD/Problems/README.md`. Read it before writing or changing any LLD problem. As in HLD, every version gets a Mermaid diagram: V0 and each extension (E1–E4), plus the full version (rules in its §4). Every note also has a *50-Minute Cut* under its V0 section: what to type from V0 and what to say instead for a 45–60 minute discussion round (no separate code folder).

**Idioms rule:** every new or changed LLD problem updates `LLD/LLD Idioms.md`. Add the problem and version to the **Used in** line of each idiom its code uses (and the Index table), add a new entry for any recurring code shape that has none (Signal, Shape, Used in, Watch out, Depth), and list them in the note's §14 *Idioms Used*. A problem isn't done until this is updated (`LLD/Problems/README.md` §2 step 5).

---

## Formatting

**Frontmatter:** every note gets `tags` and `created`.
Tags: `lld/patterns/behavioural`, `lld/principles`, `source/lld-course`, `status/draft`, `status/mastered`.

**Callouts:** `[!abstract]` open · `[!tip]` key insight · `[!warning]` gotcha · `[!danger]` failure mode · `[!info]` context · `[!example]` worked example · `[!question]` unresolved

**Diagrams:** Mermaid first. `classDiagram` for LLD, `stateDiagram-v2` for state machines, `flowchart TD` default. Node labels 2–4 words. Excalidraw only when structure genuinely cannot be text.

**Prose — complete notes, not revision sheets:**
- Every sentence is a **bullet**. Nested bullets are the hierarchy. Long bullets are fine.
- **Never** a heading followed by a paragraph. Never shrink a note to 20% and call it “structured.”
- Tables, callouts, and diagrams sit *on top of* that outline — they do not replace it.
- These are notes you can learn from the first time, not a cheat-sheet for someone who already knows the topic.

**Nested bullet markers (so the eye can see depth):**
- Level 1: `-` at the left
- Level 2: four spaces, then `+` (deeper indent — Obsidian still draws a disc, but the nest sits further right)
- Level 3: eight spaces, then `-`
- There is no other CommonMark bullet that renders further right. Extra spaces are the only lever.

**Inline:** `==highlight==` sparingly · **bold** for terms · `code` for identifiers and complexity · link concepts inline with `[[Name]]` · end with `## Related Notes`.

---

## OneNote Conversion

Source notes are entirely freehand ink and screen photographs — no text layer in the PDF.

**Tooling** (`C:\Users\akash\onenote-tools\`, not in vault):
```powershell
python onenote_to_png.py "<file>.pdf" overview 35        # full page, low DPI, find content
python crop_region.py "<file>.pdf" 1 x0 y0 x1 y1 170 out.png  # region at readable DPI
```
Render overview at ~35 DPI, then crop ~16–20 regions per page at ~170 DPI.

**Rules:** handwriting → markdown · drawn diagrams → Mermaid · photographed slides → prose/tables · photographed code → link repo, inline excerpt only.

`*.pdf` is gitignored (~85 MB per page). Keep originals in OneDrive.

> [!warning] Screen photographs contain Akash's email and phone number in the meeting overlay. Repo is private. Do not make it public without checking first.
