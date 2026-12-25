---
name: next
description: Give Akash the next task from the Active Recall queue (study, DSA, resume, HR, job hunt), and record how the last one went. Use when he says "next", "what should I study" or "what should I do", replies "solid", "shaky", "forgot", "done", "later", "part done", "swap it" or "drop it" to a task, says he's at the office, on his phone or back at his laptop, says what he did outside the queue, or stops the queue to study a new topic.
---

# Next task

Read `Active Recall/README.md` (the rules), `Queue.md`, `Studied.md` and `Profile.md` first. The README decides the mix, intervals and limits; don't repeat or override it here.

## 1. Record the last task

The last task is the one named in *Given* in Queue.

**If he says "next" without saying how it went**, don't assume it's done. Say it's still open and ask: done, or later?

**later, part done, swap or drop:** follow *When a task can't be done now* in the README.

- A deferred line looks like `- **Type** · task · back at 7 · later ×1`, where 7 is *Tasks done* plus 3. One that's waiting says `waiting: laptop` instead of a number.
- Keep the count when the same task is deferred again.
- Never remove a task unless he finished, swapped or dropped it. Confirm in one short line where it went, then give the next task.
- Dropping a recall task keeps its line in Studied, due again after a normal review gap. Dropping a Ratta question or a design section leaves it unticked; say so, since a design problem can't be ticked with sections missing.

**Finished:** delete its line from Queue and add 1 to *Tasks done*. Then:

- **Theory recall (file sections) or design problem recall:** update the note's line in Studied (next section, passes, due, weak) from solid, shaky or forgot. Mark forgotten sections `@refill` under *Weak*; nothing already in *Next tasks* moves or gets replaced for them. *Next* moves past the last section covered; after the final section, it returns to the first and *Passes* goes up by 1.
- **Map questions:** under each question's heading in its map, add or update the line `- **Recalled:** task 13` (this task's number), and update that map's *Done* count in Studied. A shaky or forgotten question goes under that map's *Weak* as `short title @53` or `@refill`; if he says shaky or forgot without naming any, ask which. Never touch a note's line in the Theory table for a question, or a question for a note.
- **New theory:** add the note to Studied, or extend its sections. First due: 25 tasks from now.
- **New design problem:** when its last subsections are done, tick it in `Planning/LLD HLD and Agentic Tracker.md`, add it to *Finished design problems* in Studied, and move *New design problem* to the next unticked one in the Agentic → HLD → LLD rotation.
- **Ratta:** the answers are already written while the task is open (see section 3). Once he says done, link each answer from its row in `DSA/Ratta Sheet.md` and tick it. If the same question is listed twice, tick and link both rows. A tick always needs a written answer.
- **Structured:** write the answer the same way and add its number to *Structured DSA* in Studied.
- **Unstructured:** write the answer the same way and add one row to `DSA/Practice Log.md`.
- **Resume or HR:** update its line under *Resume and HR* in Studied.
- **Job hunt:** update *Job hunt plan* in Queue (see section 4).
- **CP:** nothing else to record.
- **Profile:** change it only when the feedback shows something new.

## 2. Refill the queue

When fewer than 15 tasks are left, add tasks up to 20 by following the slot order from *Next slot to fill*, then update that number.

- Check that every note, section heading, Ratta row and Concept Basis number exists before adding it. Never invent one.
- Never add a task that is already in Queue or Deferred.
- **Theory recall** alternates: if the last T task in the queue was map questions, add file sections, and the other way round.
- **File sections** come only from Studied. Sections marked `@refill` go into the first recall slots being added, theory or problem.
- **Map questions:** 5 per task, following *Map questions and file sections* in the README. `@refill` ones first, then shaky ones that are due, then questions with no *Recalled* line. The Agentic map has no evidence labels, so go top to bottom there.
- **Design problem recall:** sections of notes under *Finished design problems* in Studied, least recently reviewed first. No review gap: keep cycling through the same problems when there are few.
- **New design problem:** one problem at a time, its sections in order, skipping Evidence, Sources and Related Notes. If the problem has no note, the task is "Curate <problem>" (the `/problem-note` skill), and no other New design problem task is added until it's written.
- **Ratta:** only unticked rows that are actual questions, from sections not used in the last few tasks.
- **Structured:** only numbered main-list entries, never *Excluded as variations*, and none already solved in Studied. Pick one at random from every valid entry in every topic: any topic, and any number within it, never in list order.
- **Unstructured:** a random LeetCode problem rated 1700 to 2200 in zerotrac's list; never pick or rate one from memory. Draw with `curl -s https://raw.githubusercontent.com/zerotrac/leetcode_problem_rating/main/ratings.txt | awk -F'\t' '$1>=1700 && $1<=2200 {print $2, $3, $5, $1}' OFS='\t' | shuf -n 5` and take the first one with no answer in `DSA/Answers/` (check the name and LC number). Being in the Ratta Sheet or Concept Basis doesn't matter. If the list can't be reached, say so. Show only the name and link (`leetcode.com/problems/<slug>/`), never the topic or rating.
- **New theory:** sections not in Studied. Weak areas in Profile come first.
- **Resume and HR:** follow the order in the README, using the table in Studied.
- **Job hunt:** always the same line, "next step of the current plan". Decide what it is when giving it.
- Mark tasks that need his laptop with `(laptop)`, such as LLD typing.

## 3. Give one task

Give a task only when he runs `/next`, says "next" or asks what to do. When he only reports a task as done (or solid, shaky and so on), record it, set *Given* to `nothing yet`, and stop: don't offer or preview the next task. He runs `/next` to get it.

Choose in this order, then write it in *Given*:

1. A deferred task whose *waiting* condition he just met.
2. A deferred task whose *back at* number has been reached, oldest first.
3. The first task in *Next tasks* that isn't blocked. Blocked means a design part whose earlier part is deferred, or a `(laptop)` task while *Away from laptop* is yes.

If everything left is blocked, say so and list what's waiting.

Keep it short enough for a phone: the type, what to do, and links to the exact notes and sections. One task only.

- **Map questions:** the 5 headings, each with its signal if it has one and a link to its map. He answers from memory, opens the *Answer*, and reads the *Depth* links where he wants more. Don't show the answers.
- **File sections or design problem recall:** 1–3 questions to answer from memory first, then the sections to check. Don't show the answers or quiz him; he recalls on his own and replies solid, shaky or forgot.
- **Reading (new design problem, new theory):** the sections, and one line on what to look for.
- **Ratta:** you write the solutions; he reads them. One question at a time: write it here in chat, in the format of `DSA/Answer Format.md` (Vivek Gupta's templates for Sliding Window, Two Pointers and Binary Search, as that file says), and reword it as he asks until he understands it. Then save the final version to `DSA/Answers/` using the file placement there, and go to the next question. The task is done when he says so.
- **Other DSA:** the question name with its LeetCode link when you're sure of it. No hints unless he asks.
- **Resume, improve:** show the bullet from `Resume/resume.tex`, then your specific suggestions. Read `Resume/README.md` and `Resume/After Interviews - Resume Fixes.md` first. Never invent or inflate a fact or number. Edit `resume.tex` only with wording he approves, and update the matching note the same day.
- **Resume, answer:** name the bullet and its note, with 2–3 likely interviewer questions to answer from memory. If there's no note, help him write one from what he tells you.
- **HR essential:** help him write that answer in `HR/Direct Answers.md`, using only what he says is true.

## 4. Job hunt tasks

The plan, its items and all names live in the `Job Hunt/` repo. Nothing from it goes into this repo's files or commit messages except the plan's date.

- **Plan is `none`:** offer to run the morning routine in `Job Hunt/SOP.md`. Once its daily file is written, set *Job hunt plan* to that date. Running the pipeline is the whole task.
- **Plan is a date:** read that file in `Job Hunt/Daily/` and give the next 3–4 unticked items with their ready messages, applications first.
- **When he reports back:** tick or drop the items there and make the updates in the evening routine of the SOP for what he did. If the routine wants leftovers carried to a new day, leave them in this plan instead; it stays current until every item is ticked or dropped. Then set *Job hunt plan* back to `none`.
- **If he'd rather improve the pipeline,** that is the task.
- Follow the rules in `Job Hunt/README.md`. Never send a message or submit an application yourself without his explicit yes for that one. Never ask for, store or enter his passwords.

## Other things he may say

- **"I already know this":** update Studied, then swap the task.
- **At the office, on his phone, away:** set *Away from laptop* to yes. **Back at the laptop:** set it to no, and give what was waiting for it first.
- **Did things outside the queue:** update Studied, the tracker or the Ratta Sheet as if those tasks were done, and remove them from Queue and Deferred. Don't change *Tasks done*.
- **A studied list** (ranges, notes or sections): add the lines to Studied, spread the due numbers so they don't all land together, then rebuild Queue from the slot of its top task.
- **A new topic:** pause the queue and study it with him. Agree on where the note goes, write it following `CONVENTIONS.md`, and add it to Studied. The queue resumes unchanged.
- **An interview is scheduled:** ask whether to bring in the HR stories and question bank, and for how long.
- **Starting LLD typing:** agree on what one task is, then add the slots to the README.

Never mention missed days or pace unless he asks. Never commit or push, in either repo, unless he asks.
