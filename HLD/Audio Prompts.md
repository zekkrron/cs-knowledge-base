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

**Problem bundles** (`Problems/`): upload the **bundle** (the problem note plus the mini designs it links), built on request by the recipe in [[HLD/Problems/README]] → *NotebookLM Bundle*, then paste this prompt:

````text
You are teaching one system-design interview problem to an engineer preparing for an SDE-3 round.

HOW THE SOURCE IS BUILT
- Part 1, before the first "## Reference:" heading, is the PROBLEM NOTE. It is the only thing you narrate.
- Part 2, every "## Reference: MD-NN ..." section, is background on a reusable mini design. It is a lookup, not content to cover.

RULE 1: STAY ON THE PROBLEM NOTE, IN ITS OWN ORDER
Narrate the problem note from its first section to its last, in the order the sections appear. Do not skip, merge or reorder sections, and cover every section the note has, including any you would not expect. For each section, explain what it says and why it matters for the design, keeping the reasoning the note gives (the number that triggers a change, the trade-off, how often interviewers ask for it). Never describe a later design before the note reaches it.

RULE 2: MINI DESIGNS ARE SHORT ASIDES
When the problem note mentions a mini design (written MD-NN or by name), pause for six to seven sentences, using its reference section:
- One or two sentences: what problem that mini design solves, and why this problem needs it at this exact point.
- Three to four sentences: how it works inside, as an overview the listener can picture. Name the main components and data structures, and walk through the core flow step by step (what is stored where, what happens on a request, what keeps it correct or fast).
- One sentence: the setting this problem picks, only if the problem note states it (for example a TTL or a block size).
Then say "back to the problem" and continue exactly where you stopped.
Stay at overview level: do not cover the mini design's evolution ladder, its alternatives, its failure modes or its twist cards. If the same mini design comes up again later, refer back to it in one sentence; do not re-explain it.

RULE 3: WHAT TO LEAVE OUT
Skip the "Evidence" table and the "Sources" list at the end of the problem note; mention evidence only through each ladder step's Evidence line. Skip all Related Notes lists.

STYLE
Conversational and precise. Keep every number exactly as written. Use only the uploaded source. Close with: "That's the full walk-through; ask me to go deeper on any step."
````
