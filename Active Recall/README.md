---
tags: [active-recall]
created: 2026-12-19
updated: 2026-12-19
---
# Active Recall

> [!abstract] A queue that always knows the next small thing to study. Say `/next`, do the task, say how it went. The queue's job is the **mix**; meeting deadlines is Akash's job, so nothing here tracks days, hours or pace.

| File | Holds | Limit |
|---|---|---|
| [[Active Recall/Queue\|Queue]] | The next tasks, in order | 20 tasks, one line each |
| [[Active Recall/Studied\|Studied]] | Everything gone over at least once | One line per note |
| [[Active Recall/Profile\|Profile]] | Weak, improving and strong areas | 40 lines |
| README | These rules | One page |

## The mix: 25 slots

| Code | Type | Slots | One task |
|---|---|---|---|
| T | Theory recall | 6 | 1–2 map questions, or 2–3 subsections of one note |
| P | Problem recall | 1 | 2–3 subsections of a finished design problem |
| R | Ratta Sheet | 5 | 2 questions from different sections, or 1 if it's Hard |
| D | Current design problem | 5 | The next 2–3 subsections, or "curate this problem" if it has no note |
| S | Structured DSA | 3 | 1 question from a Concept Basis main list |
| U | Unstructured DSA | 3 | 1 problem rated about 1700–2200, with no topic or hint shown |
| E | Expansion | 1 | 4–5 subsections not studied yet |
| C | CP | 1 | 1 problem Akash picks, mostly from the CP31 sheet |

**Slot order**, repeated forever. It alternates DSA with everything else:

`T R D S T R D U T R E S T U D R T C D S P R T U D`

- **Once 8 design problems are finished**, slot 9 changes from T to P (5 theory, 2 problems).
- **LLD typing** is off until Akash asks for it. It then adds 1–2 extra slots, each a small piece of a finished LLD problem. Normal LLD problem recall stays.
- **When the Ratta Sheet is finished**, its slots become recall of solved Ratta questions. Until then they aren't recalled.
- A slot that can't be filled is skipped, not owed. Only Akash changes the mix.

## Theory or problem?

- **Problem** = a design problem note in `LLD/Problems/`, `HLD/Problems/` or `Agentic/Problems/`.
- **Theory** = everything else that gets studied, from **any folder, including ones added later**. Today: topic notes, problem to solution maps, Mini Designs, LLD foundations, patterns, concurrency and Idioms. Languages, Resume, HR, AI Assisted Coding Rounds and the rest join as soon as they're studied. A new subject needs no rule change, only a line in Studied.
- DSA questions are neither; they have their own slots.

## Feedback and when things return

The clock counts **tasks done, not days**, so time off never builds a backlog.

| Reply | Meaning | Those subsections return after |
|---|---|---|
| **solid** | Confident by the end, whether before or after rereading | The rest of the note, then the review gap below |
| **shaky** | Partly there | 40 tasks |
| **forgot** | Mostly gone | 10 tasks |

- **Review gap:** 25 tasks between parts of the same note. After a full pass of a note: 100 tasks, then 200, then 400 at most.
- DSA and reading tasks only need **done**; shaky or forgot is welcome.
- **Picking recall:** weak subsections that are due, then the most overdue notes, avoiding the subject used last.

## Keeping it small

- A finished task's line is deleted from Queue. No log is kept; Git has the history.
- Studied updates a line in place. Once every section is covered, the section list becomes `all`.
- Profile merges similar weaknesses and drops one after it comes back solid twice.
- Results that belong elsewhere go there: ticks in [[Ratta Sheet]] and [[LLD HLD and Agentic Tracker]], solutions in `DSA/Answers/`, rows in [[Practice Log]], new notes in their own folder.
