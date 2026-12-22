# LLD

Low Level Design notes.

## Structure

```
LLD/
  README.md            this map
  Audio Prompts.md     NotebookLM Audio Overview prompts for theory notes and problem bundles
  LLD Idioms.md        small recurring code shapes, used across all problems
  Foundations/         craft topics, with SOLID Principles/ inside
  Patterns/            Creational/, Structural/, Behavioural/, Non GoF/
  Concurrency/         threads, locks, memory model, classic problems
  Problems/            problem notes, the procedure, and Problem Catalog.md (what to do, in order)
  Code/                Maven project with the code for every problem
  bundles/             generated NotebookLM bundles (ignored by Git)
```

## What each part covers

| Folder | What it covers |
|---|---|
| [[LLD/Concurrency/README\|Concurrency]] | Threads, locks, the Java memory model, concurrent collections, executors, classic concurrent problems |
| [[LLD/Foundations/README\|Foundations]] | Exception handling, value objects, object modelling, state machines, generics, collections, DI and layering, testability; SOLID principles in `SOLID Principles/` |
| `Patterns/` | Design patterns (creational, structural, behavioural) |
| [[LLD/Problems/README\|Problems]] | Researched LLD / machine-coding problem notes: V0, extension ladder E1–E4, review cards |
| `Code/` | Maven project with all LLD code: two self-contained packages per problem (`v0`, `full`) and JUnit tests. Run `.\mvnw.cmd test` inside it |
| [[Problem Catalog]] | Every LLD problem by archetype, market priority (Oct 2026) and study order |
| [[LLD Idioms]] | Small recurring code shapes (CAS claim, `compute` per key, strategy by key, injected clock...): signal, shape, problems that use it, depth link. Updated with every new problem |

## Audio Overview Prompts

NotebookLM prompts for theory notes and problem bundles: [[LLD/Audio Prompts|Audio Prompts]]. The bundle recipe is in [[LLD/Problems/README|Problems README]].
