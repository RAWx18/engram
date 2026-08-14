# Copilot instructions

This repository is a long-term technical memory system, not documentation.

**Canonical rules live in [/AGENTS.md](../AGENTS.md). Read it before any read or write.**

Non-negotiables (summary — full definitions in AGENTS.md):

- Never invent technical details or numbers. Missing → `[UNKNOWN]`.
- Every number carries a label: `[FACT]` / `[EST]` / `[ASSUMED]` / `[UNKNOWN]` / `[CONFLICT]`,
  plus condition, time period, and source.
- Contradictions are preserved and flagged in the project's `_status.md`, never silently resolved.
- Corrections supersede (strikethrough + date); never delete a `[FACT]`.
- Write only inside the one project folder being worked on. `_meta/`, `.github/`, root files,
  and other projects are read-only unless explicitly requested.
- `_memory-inbox/` is temporary source material: read-only, gitignored, never committed,
  never modified or deleted by agents. Extract facts into project files instead.
- Quiz/revision sessions are strictly read-only.
- Blunt technical prose only. No resume, marketing, or storytelling language.
