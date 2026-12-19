---
tags: [hld/prompt, status/done]
created: 2026-12-19
---
# Audio Overview Prompts

Upload one note as the NotebookLM source, then Studio → Audio Overview → customise, paste the matching prompt, generate. Use **Interactive mode → Join** to ask questions by voice.

**Topic notes and mini designs** (`Topics/`, `Mini Designs/`):

````text
Explain this system-design note to someone preparing for an SDE-3 interview at an Indian product company, following the note's own order, section by section. Do not reorder, skip or jump ahead.

1. Start with the abstract and "why it exists": the problem at scale that forces this building block into a design.
2. Then each section in order. For each mechanism, describe the request or data flow step by step (client, services, stores, queues), then why it works that way.
3. For every comparison or decision table, explain each option, the trade-off and when to pick it.
4. Keep every number the note gives (throughput per node, latency, storage) and say what decision each number drives.
5. If it is a mini design: walk its evolution ladder in order, for each step the trigger number, what breaks and the change.
6. Cover the Failure Modes: what fails, how you detect it and the fix.
7. End with the Interview Lines and two or three follow-up questions an interviewer would push, with short answers from the note.

Use only the uploaded source. Conversational, but precise.
````

**Problem notes** (`Problems/`): these use a **bundle** (the problem note plus the mini designs it links), built on request, and their own prompt. See [[HLD/Problems/README]] → *NotebookLM bundle*.
