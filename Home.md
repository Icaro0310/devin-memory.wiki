# devin-memory

Anti-poisoning memory store for Devin: durable facts with provenance, versioning and a quarantine gate — agent memory can't be silently corrupted by a bad session or injected content.

## Why it exists

Memory that accepts anything is a liability: one bad session can write a persistent lie. devin-memory gates every ingest with provenance tracking and quarantines suspicious content.

## Install

```bash
pipx install devin-memory
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-memory` | memory store CLI |
| `devin-learning` | learning-loop runtime CLI |
| `devin-memory-mcp` | MCP server exposing the store |

## What it touches

**Reads:** session content at ingest.
**Writes:** versioned memory store with provenance and quarantine.

## Limitations

- Gate decisions are heuristic; the quarantine queue is the safety valve.
- The MCP server is optional — the store works standalone.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
