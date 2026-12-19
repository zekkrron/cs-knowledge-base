---
tags: [resume/delhivery, status/draft]
created: 2026-09-19
---
# Delhivery — Resume Defence

> [!abstract] How to answer the Delhivery bullets without inventing traffic. Start at [[00 - Ownership and How to Talk]]. ClearTax: [[ClearTax/README]].

## Structure

```
Delhivery/
  README.md            this map
  08 - Voice Agent.md  self-hosted calling agent (Dograh), not part of Titan
  Titan v1/            the agentic platform as built so far
    00 to 07           how to answer each bullet
    docs/              code-level writeups of the same platform
```

- **Titan v1** is everything these notes and the current resume say about the platform: Catalog, Gateway, MCP servers, agents, workflows, pause/resume, Ask AI.
- **Titan v2** is being built now and has no notes yet. When they're written, they go in their own `Titan v2/` folder and never into `Titan v1/`. Give them different file names from the v1 notes, because links find a note by its name.
- **Don't confuse the two meanings of "v2".** "v2 agent", `v2/chat` and `/v2/trigger` inside these notes are API and runtime versions **within Titan v1**, not Titan v2.

## Notes by resume bullet

| File | Resume ids | Deep docs |
|---|---|---|
| [[00 - Ownership and How to Talk]] | all | [[01-system-overview]] |
| [[01 - MCP Servers]] | `mcp-servers`, `dev-productivity` | [[07-mcp-servers]], [[10-client-integration-mcp]] |
| [[02 - Catalog and Gateway]] | `catalog-gateway` | [[02-tool-registry]], [[06-mcp-gateway]] |
| [[03 - Agents and Orion]] | `multi-agent`, `orion` | [[03-agents]], [[11-v2-agent-orchestration]], [[12-observability-langfuse]] |
| [[04 - Workflows]] | `workflows` (canvas / run) | [[04-workflows]], [[13-code-node-lambda-sandbox]], [[14-node-timeout-retry-errors]] |
| [[05 - Pause Resume]] | `workflows` (durable wait) | [[05-pause-resume]] |
| [[05 - Ask AI Search]] | `ask-ai` | [[09-ask-ai-search]] |
| [[06 - Supporting Modules]] | follow-ups | [[08-supporting-modules]] |
| [[07 - Langfuse]] | follow-up (not yours) | [[12-observability-langfuse]] |
| [[08 - Voice Agent]] | `voice-agent` | (self-contained) |
| (no note yet) | `narad` | Golang ticket listing API + RBAC permissions API |

> [!info] October 2026 resume update
> `orion` and `dev-productivity` were removed from `resume.tex`. Their notes ([[03 - Agents and Orion]], [[01 - MCP Servers]]) stay as interview material: Orion still appears inside the `workflows` bullet (₹1.5 per indent).

## Related Notes

- [[Resume/README]]
