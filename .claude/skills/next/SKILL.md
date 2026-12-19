---
name: next
description: Give Akash the next study task from the Active Recall queue, and record how the last one went. Use when he says "next", "what should I study", or replies "solid", "shaky", "forgot" or "done" to a task, says what he studied outside the queue, or stops the queue to study a new topic.
---

# Next study task

Read `Active Recall/README.md` (the rules), `Queue.md`, `Studied.md` and `Profile.md` first. The README decides the mix, intervals and limits; don't repeat or override it here.

## 1. Record the last task, if he gave feedback

The last task is the one you gave most recently; with no task given in this session, it's the top line of Queue. Ask only if it's unclear which task he means.

- **Every task:** delete its line from Queue and add 1 to *Tasks done*.
- **Theory or problem recall:** update the note's line in Studied (next section, passes, due, weak) from solid, shaky or forgot.
- **Expansion:** add the note to Studied, or extend its sections. First due: 25 tasks from now.
- **Design problem:** when its last subsections are done, tick it in `Planning/LLD HLD and Agentic Tracker.md`, add it to *Finished design problems* in Studied, and move *Current design problem* to the next unticked one in the Agentic → LLD → HLD rotation.
- **Ratta:** write each solution to `DSA/Answers/` using the file placement rules in `DSA/Answer Format.md`, link it from its row in `DSA/Ratta Sheet.md` and tick it. If the same question is listed twice, tick and link both rows. A tick always needs a written answer, so ask for his solution if he hasn't shared it. If he asks you to write it, use the answer format there.
- **Structured:** write the answer the same way and add its number to *Structured DSA* in Studied.
- **Unstructured:** write the answer the same way and add one row to `DSA/Practice Log.md`.
- **CP:** nothing else to record.
- **Profile:** change it only when the feedback shows something new.

## 2. Refill the queue

When fewer than 15 tasks are left, add tasks up to 20 by following the slot order from *Next slot to fill*, then update that number.

- Check that every note, section heading, Ratta row and Concept Basis number exists before adding it. Never invent one.
- **Recall** comes only from sections listed in Studied. Use a map question when its *Depth* links lead to studied sections; otherwise go straight to the subsections.
- **Design:** one problem at a time, its sections in order, skipping Evidence, Sources and Related Notes. If the problem has no note, the task is "Curate <problem>" (the `/problem-note` skill), and no other Design task is added until it's written.
- **Ratta:** only unticked rows that are actual questions, from sections not used in the last few tasks.
- **Structured:** only numbered main-list entries, never *Excluded as variations*.
- **Unstructured:** not in the Ratta Sheet, Concept Basis, Answers or Practice Log. Show only the name and link, never the topic.
- **Expansion:** sections not in Studied. Weak areas in Profile come first.

## 3. Give one task

Keep it short enough for a phone: the type, what to do, and links to the exact notes and sections. One task only.

- **Theory or problem recall:** 1–3 questions to answer from memory first, then the sections to check. Don't show the answers or quiz him; he recalls on his own and replies solid, shaky or forgot.
- **Reading (design, expansion):** the sections, and one line on what to look for.
- **DSA:** the question name with its LeetCode link when you're sure of it. No hints unless he asks.

## Other things he may say

- **"Skip"** or **"I already know this":** swap the task for another of the same type. If he knows it, update Studied.
- **Studied outside the queue:** update Studied, the tracker or the Ratta Sheet as if those tasks were done, and remove them from Queue. Don't change *Tasks done*.
- **A studied list** (ranges, notes or sections): add the lines to Studied, spread the due numbers so they don't all land together, then rebuild Queue from the slot of its top task.
- **A new topic:** pause the queue and study it with him. Agree on where the note goes, write it following `CONVENTIONS.md`, and add it to Studied. The queue resumes unchanged.
- **Starting LLD typing:** agree on what one task is, then add the slots to the README.

Never mention missed days or pace unless he asks. Never commit or push unless he asks.
