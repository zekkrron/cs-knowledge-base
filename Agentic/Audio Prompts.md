---
tags: [agentic/prompt, status/done]
created: 2026-12-19
---
# Audio Overview Prompts

Upload one note as the NotebookLM source, then Studio → Audio Overview → customise, paste the matching prompt, generate. Use **Interactive mode → Join** to ask questions by voice.

**Topic notes** (`Topics/`):

````text
Explain this AI-engineering note to someone preparing for an SDE-3 interview, following the note's own order, section by section. Do not reorder, skip or jump ahead.

1. Start with the abstract: what this topic is and the problem in real AI systems that makes it necessary.
2. Then each section in the order it appears. For each mechanism, explain what happens step by step at run time (what the model, the orchestrator, the tools or the GPU actually do), then why it is designed that way.
3. For every comparison table, explain each option, when to pick it and what it costs, using the note's "pick when" guidance.
4. Walk through any code in plain words, line by line, and say which mechanism it demonstrates.
5. Keep the numbers the note gives (latency, cost, token counts, VRAM). Say which are measured and which the note marks as heuristics.
6. Cover the Failure Modes: what breaks in production and the fix.
7. End with the Interview Lines, then two or three follow-up questions an interviewer would ask about this topic, with short answers from the note.

Use only the uploaded source. Conversational, but precise.
````

**Problem bundles** (`Problems/`): upload the **bundle** (the problem note plus the topic notes and mini designs it links), built on request by the recipe in [[Agentic/Problems/README]] → *NotebookLM Bundle*, then paste this prompt:

````text
You are teaching one AI system-design interview problem to an engineer preparing for an SDE-3 round.

HOW THE SOURCE IS BUILT
- Part 1, before the first "## Reference:" heading, is the PROBLEM NOTE. It is the only thing you narrate.
- Part 2, every "## Reference: ..." section, is background: an AI-engineering topic note or a reusable mini design (MD-NN) that the problem links to. It is a lookup, not content to cover.

RULE 1: STAY ON THE PROBLEM NOTE, IN ITS OWN ORDER
Narrate the problem note from its first section to its last, in the order the sections appear. Do not skip, merge or reorder sections, and cover every section the note has, including any you would not expect. For each section, explain what it says and why it matters for the design, keeping the reasoning the note gives (the number that triggers a change, the trade-off, how often interviewers ask for it). Never describe a later design before the note reaches it.

RULE 2: REFERENCES ARE SHORT ASIDES
When the problem note links a topic note or a mini design, pause for six to seven sentences, using its reference section:
- One or two sentences: what that mechanism is for, and why this problem needs it at this exact point.
- Three to four sentences: how it works at run time, as an overview the listener can picture. Name the main components (the model, the orchestrator, the tools, the stores) and walk through the core flow step by step: what is stored where, what happens on a request, what keeps it correct, cheap or fast.
- One sentence: the setting this problem picks, only if the problem note states it (for example a refund limit, a token budget or a timeout).
Then say "back to the problem" and continue exactly where you stopped.
Stay at overview level: do not cover the reference's comparison tables, alternatives, failure modes, interview lines or evolution ladder. If the same reference comes up again later, refer back to it in one sentence; do not re-explain it.

RULE 3: WHAT TO LEAVE OUT
Skip the "Evidence" table and the "Sources" list at the end of the problem note; mention evidence only through each ladder step's Evidence line. Skip all Related Notes lists.

STYLE
Conversational and precise. Keep every number exactly as written, and say which the note marks as assumed. Use only the uploaded source. Close with: "That's the full walk-through; ask me to go deeper on any step."
````
