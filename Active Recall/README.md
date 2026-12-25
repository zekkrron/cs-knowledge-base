---
tags: [active-recall]
created: 2026-12-19
updated: 2026-12-24
---
# Active Recall

> [!abstract] One queue for everything: study, resume, HR and the job hunt. Say `/next`, do the task, say how it went. The queue's job is the **mix**; meeting deadlines is Akash's job, so nothing here tracks days, hours or pace.

| File | Holds | Limit |
|---|---|---|
| [[Active Recall/Queue\|Queue]] | Deferred tasks and the next tasks, in order | 20 tasks and 5 deferred, one line each |
| [[Active Recall/Studied\|Studied]] | Everything gone over at least once, plus resume and HR progress | One line per note or map |
| [[Active Recall/Profile\|Profile]] | Weak, improving and strong areas | 40 lines |
| README | These rules | Rules only, no progress |

## The mix: 34 slots

| Code | Type | Slots | One task |
|---|---|---|---|
| T | Theory recall | 6 | 5 map questions, or 2–3 subsections of one note. The two take turns |
| N | New theory | 3 | 4–5 subsections not studied yet |
| D | New design problem | 5 | The next 2–3 subsections, or "curate this problem" if it has no note |
| P | Design problem recall | 5 | 2–3 subsections of a finished design problem |
| R | Ratta Sheet | 5 | 2 questions from different sections, or 1 if it's Hard |
| J | Job hunt | 3 | The next step of the current plan (see below) |
| S | Structured DSA | 2 | 1 question from a Concept Basis main list |
| U | Unstructured DSA | 2 | 1 random LeetCode problem rated 1700–2200 (zerotrac list) with no answer saved yet; no topic or hint shown |
| H | Resume and HR | 2 | 1 resume bullet, or 1 HR essential |
| C | CP | 1 | 1 problem Akash picks, mostly from the CP31 sheet |

**Slot order**, repeated forever. No type comes twice in a row, and about every third task is DSA:

`T R D P J S N T D R P H U T D J R P N C T D P R J S T D H R P T N U`

- **Design problems go one at a time**, in the rotation Agentic → HLD → LLD. The next one starts only when every part of the current one is done.
- **Design problem recall has no review gap.** P slots cycle through the sections of finished design problems, least recently reviewed first, however few there are. Repeating the same problems is fine until more are finished.
- **LLD typing** is off until Akash asks for it. It then adds 1–2 extra slots, each a small piece of a finished LLD problem. Normal design problem recall stays.
- **When the Ratta Sheet is finished**, its slots become recall of solved Ratta questions. Until then they aren't recalled.
- A slot that can't be filled is skipped, not owed. Only Akash changes the mix.

## Theory or problem?

- **Problem** = a design problem note in `LLD/Problems/`, `HLD/Problems/` or `Agentic/Problems/`.
- **Theory** = everything else that gets studied, from **any folder, including ones added later**. Today: topic notes, problem to solution maps, Mini Designs, LLD foundations, patterns, concurrency and Idioms. Languages, AI Assisted Coding Rounds and the rest join as soon as they're studied. A new subject needs no rule change, only a line in Studied.
- DSA, resume, HR and job hunt tasks are neither; they have their own slots.

## Map questions and file sections

Theory recall has two kinds, and they're **completely separate**. Finishing a question never completes a file section, and finishing a section never completes a question. Studying something twice this way is fine.

- **Questions** come from the problem to solution maps (HLD and Agentic). Take 5 per task, each from a different map where possible, `strong` evidence first.
- **Skip a question that's mainly about theory not studied yet.** If it only touches some, give it anyway.
- **Questions have no review gap.** Shaky and forgotten ones return as in the table below. When every question is done, start again from the one recalled longest ago.
- **Everything else** (SOLID, patterns, Mini Designs and so on) has no map, so it's recalled only as file sections.
- **A new HLD or Agentic note gets its map questions when it's written:** realistic ones only, never one per section.

## Resume and HR

- **Resume:** one bullet per task. First **improve** every bullet (wording, numbers, is each claim defensible), then **answer** each one (how to explain it and handle follow-ups). After both, weaker bullets return.
- **HR essentials:** about yourself, why leaving, why this role, notice period and salary facts. They alternate with resume bullets until done.
- The HR stories and question bank wait until an interview is scheduled.

## Job hunt

A **plan** is the list of tasks one pipeline run produces in the Job Hunt repo. A plan can last about three days.

1. **No plan open:** run the pipeline.
2. **A plan is open:** do its next 3–4 items, applications first because postings close quickly.
3. **Akash's choice:** use the slot to improve the pipeline instead.

The pipeline runs again only when every item in the plan is done or dropped. Files in this repo say only "job hunt: next step" and the plan's date, **never a person, company or contact**.

## Feedback and when things return

The clock counts **tasks done, not days**, so time off never builds a backlog.

| Reply | Meaning | Those subsections return after |
|---|---|---|
| **solid** | Confident by the end, whether before or after rereading | The rest of the note, then the review gap below |
| **shaky** | Partly there | 40 tasks |
| **forgot** | Mostly gone | The next refill: they take the first recall slot (T or P) added at the end of the list |

- **Review gap** (theory recall only): 25 tasks between parts of the same note. After a full pass of a note: 100 tasks, then 200, then 400 at most.
- DSA, reading, resume, HR and job hunt tasks only need **done**; shaky or forgot is welcome.
- **Picking file recall:** forgotten subsections, then shaky ones that are due, then the most overdue notes, avoiding the subject used last.

## When a task can't be done now

| Akash says | What happens |
|---|---|
| **later** (reason optional) | Moves to Deferred and comes back after 3 more tasks |
| **later, need …** | Moves to Deferred and waits until he says that's available, then comes first |
| **part done** | The finished part is recorded; the rest moves to Deferred |
| **swap it** | Replaced by another task of the same type; the original goes back to its source for later |
| **drop it** | Removed. Only Akash drops a task |
| **I'm at the office / on my phone** | Tasks marked `(laptop)` are passed over where they sit until he says he's back |

- **No reply means not done.** A task stays on top until he says something, even across sessions.
- **Order is protected.** When part of a design problem is deferred, its later parts wait too. Other types carry on.
- **At most 5 deferred tasks**, not counting ones waiting for something he needs. When it's full, one must be finished or dropped before another is deferred.
- **On the third "later" for the same task**, ask once: make it smaller, swap it, or drop it?
- Deferring never counts as done and never changes the mix.

## Keeping it small

- A finished task's line is deleted from Queue. No log is kept; Git has the history.
- Studied updates a line in place. Once every section is covered, the section list becomes `all`.
- Profile merges similar weaknesses and drops one after it comes back solid twice.
- Results that belong elsewhere go there: ticks in [[Ratta Sheet]] and [[LLD HLD and Agentic Tracker]], solutions in `DSA/Answers/`, rows in [[Practice Log]], resume and HR text in their own folders, job hunt updates in the Job Hunt repo.
