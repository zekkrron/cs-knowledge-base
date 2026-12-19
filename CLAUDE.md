# CS Knowledge Base

Akash's private Obsidian vault for interview prep and the job hunt, synced with Git. The setup is finished: do the work, and suggest changes to the setup in one line rather than redesigning it.

## The daily work

Everything runs through one queue in `Active Recall/`. When Akash says "next", reports on a task, or asks what to do, use the `next` skill. It reads the queue files each time, so no background is needed from earlier chats.

- `/next`: the next task, and recording the last one. Replies: solid, shaky, forgot, done, later, part done, swap it, drop it.
- `/problem-note`: research and write an LLD, HLD or Agentic design problem.
- `/coach`: hints-only DSA coaching, only when he asks for it.

## Hard rules

- **Commit or push only when he asks.** This applies to this repo and to `Job Hunt/`.
- **Google Docs and Drive are read-only.** Never edit anything there.
- **Never lose content.** Ask before deleting notes or anything in them. Move text word for word.
- **`Job Hunt/` is a separate private repo.** Names, companies and contact details never go into this repo's files or commit messages.
- **Never send a message or submit an application** without his yes for that specific one. Never ask for, store or enter his passwords.
- **Never invent** a fact, number, source, or resume or HR story.
- He owns the deadlines. Don't bring up pace or missed days unless he asks.

## Working with him

- Keep replies short and plain. He's often on his phone.
- He recalls on his own. Don't quiz him or ask him to explain answers unless he asks.
- When something is worth keeping beyond this chat, put it in the right file.

## Where things are

Read the folder's README before adding or changing anything in it.

| Folder | What's there | Also read |
|---|---|---|
| `Active Recall/` | The queue, what's studied, weak areas | |
| `Planning/` | Design problem tracker and the timeline | |
| `DSA/` | Ratta Sheet, Concept Basis, written answers | `DSA/Answer Format.md` before writing an answer |
| `LLD/` | Foundations, patterns, concurrency, problems, Java code | `LLD/Problems/README.md` for problems |
| `HLD/` | Topics, Mini Designs, problem to solution map, problems | `HLD/Problems/README.md` for problems |
| `Agentic/` | AI engineering topics and practice designs | `Agentic/Problems/README.md` for problems |
| `AI Assisted Coding Rounds/` | Coding interviews with an AI assistant | |
| `Languages/` | Java, Python, Go | |
| `HR/` | Stories, direct answers, question bank | |
| `Resume/` | `resume.tex` and how to defend each bullet. Titan v1 only; never mix v2 into it | |
| `Job Hunt/` | Its own repo, with its own `README.md` and `SOP.md` | |

## Writing and moving notes

- `CONVENTIONS.md` is the writing guide: read *Voice*, *Formatting* and the template for that kind of note first.
- Explain a concept once, in its own note, and link to it everywhere else. Search before creating a note.
- Links use note names, so moving a note is safe but renaming isn't. After a rename, update every link to it, and use a folder path when two notes share a name (`[[HLD/README|HLD]]`).
- A new note is finished when its folder's README links to it and its own links resolve.
- Use `git mv` for moves. `temp.md` in the root is the place to paste things; Git ignores it.
