---
tags: [lld/prompt, status/done]
created: 2026-12-19
---
# Audio Overview Prompts

Upload one note as the NotebookLM source, then Studio → Audio Overview → customise, paste the prompt, generate. Use **Interactive mode → Join** to ask questions by voice.

**Theory notes** (`Concurrency/`, `Foundations/`, `Patterns/`):

````text
Explain this low-level-design note to someone preparing for an SDE interview where they must write working Java, following the note's own order, section by section. Do not reorder, skip or jump ahead.

1. Start with the abstract: what problem in real code this idea solves, and what goes wrong without it.
2. Then each section in order. Explain the concept in plain words first, then how it shows up in code.
3. Walk through every code example line by line in plain words: what each line does and why it is written that way. Point out the exact line that would be a bug if written the naive way.
4. For concurrency notes: describe what each thread is doing at each step, where the race or the wait happens, and what makes the fix correct.
5. For pattern notes: the recognition signal (when to use it), how to implement it step by step, what it is confused with, and when it is overkill.
6. For every comparison table, explain each option and when to pick it.
7. End with the Interview Lines and two or three follow-up questions an interviewer would ask, with short answers from the note.

Use only the uploaded source. Conversational, but precise.
````

**Problem bundles** (`Problems/`): upload the **bundle** (the problem note plus its code), built on request by the recipe in [[LLD/Problems/README|Problems README]] → *NotebookLM bundle*, then paste this prompt:

````text
Explain this low-level design problem step by step, in this exact order, as if teaching someone preparing for an SDE interview:

1. The problem: what we are designing and what makes it hard.
2. The functional requirements, then the non-functional requirements, then what is out of scope.
3. The V0 design: the entities, which class owns which rule, and the class diagram, in plain words.
4. The V0 code: go through the files in order (model, then the strategy and pricing folders, then the service, then exceptions, then the demo). For each important class say what it does, then walk through its key methods line by line in plain words. Finish with a trace of one scenario through the code.
5. The extensions, one at a time (E1, E2, E3, E4). For each: the follow-up as an interviewer would ask it, why interviewers ask it, which classes are added and which are edited, and the code that changes.
6. Only after all extensions: the final full code, how all the pieces fit together, and how it differs from V0.
7. End with the most likely interview follow-up questions and short answers.

Use only the uploaded source. Keep it conversational, but do not skip steps or jump ahead to the final code early.
````
