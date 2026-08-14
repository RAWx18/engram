# engineering-memory

Private long-term technical memory. Not a portfolio, not documentation. Purpose:
reconstruct the technical reality of past systems years later — precisely enough for
deep engineering interviews, system design discussions, and technical conversations.

Canonical rules: [AGENTS.md](AGENTS.md) · Writing conventions: [_meta/conventions.md](_meta/conventions.md)

## Projects

| Project | Status |
|---|---|

Per-project coverage detail lives in each project's `_status.md`.

## Structure

```
AGENTS.md                     canonical rules for all AI agents
_meta/
  conventions.md              labels, number format, one-home-per-fact, diagram rules
  templates/project/          12-file skeleton copied into each new project
_memory-inbox/                local drop zone (gitignored; only .gitkeep is tracked)
.github/
  agents/                     memory-inbox | memory-ingest | memory-update | memory-verify |
                              memory-revise
  skills/                     project-analysis | technical-extraction | consistency-check |
                              interview-revision
  prompts/                    /remember | /prepare | /new-project | /inbox
<project>/                    _status.md + 00-system … 10-evolution (fixed skeleton)
```

## Quick start: the memory inbox

Clone the repo, drop any files into `_memory-inbox/` (PDFs, Markdown, text, code,
notes, exports — any number, nested folders fine), then tell the agent:
**"Process the inbox."** It reads everything, decides whether the material is a new
project, an update to an existing one, or spans several, extracts labeled facts into
the right project files, and reports what was added, corrected, uncertain, or
conflicting. The inbox is never committed and never touched — empty it yourself
whenever you like.

## Slash prompts (the everyday interface)

Type the slash command in chat, then write whatever you want — rough, broken English
is fine; the prompt tells the agent to interpret intent, confirm the project, and ask
when unsure.

| Prompt | Does | Example |
|---|---|---|
| `/remember` | Add/correct facts for an existing project | `/remember gitmesh p95 was like 300ms peak i think, grafana` |
| `/prepare` | Explain or quiz me on a project (read-only) | `/prepare caracal grill me on failure stuff` |
| `/new-project` | Create a project + start ingestion interview | `/new-project foo old ml pipeline thing from 2022` |
| `/inbox` | Process files dropped in `_memory-inbox/` | `/inbox mostly drdo docs, ignore the zip` |

## How to use

- **Process dropped material**: `memory-inbox` → the quick start above.
- **Ingest a project**: use the `memory-ingest` agent → instantiates the template,
  extracts from supplied material, interviews for gaps.
- **Add / correct memory**: `memory-update` → additive writes, supersession instead of
  deletion, contradictions preserved and flagged.
- **Audit memory**: `memory-verify` → integrity checklist; writes only to `_status.md`.
- **Rehearse / quiz**: `memory-revise` → strictly read-only; grades answers against
  stored memory only; ends with a gap report.

## Core invariants

- No invented details or numbers. Missing = `[UNKNOWN]`.
- Every number: value, condition (normal/peak), period, `[FACT|EST|ASSUMED]` label, source.
- Facts are never deleted — corrections supersede with a date.
- One home per fact; other files link.
- An honest gap beats a plausible fabrication, always.
