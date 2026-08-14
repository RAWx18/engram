---
agent: memory-inbox
description: Process everything dropped in _memory-inbox/. Usage — /inbox <optional rough hints, e.g. which project the files belong to>
---

# Process the inbox

I dropped files into `_memory-inbox/`. Any text after the prompt name is a rough hint
(broken English fine) — e.g. which project the material belongs to, what to focus on,
or what to ignore. Hints guide classification; they never override the AGENTS.md rules.

Follow the `memory-inbox` agent procedure exactly:

1. Read everything in `_memory-inbox/` recursively (PDFs via read-only extraction);
   unreadable files go in the report as unprocessed — never guessed.
2. Classify: new project / update to existing / split across several. Genuinely
   ambiguous → ask me before writing.
3. Extract labeled facts into the owning project files. Update, don't duplicate;
   supersede, don't delete; conflicts preserved and registered.
4. Leave `_memory-inbox/` byte-for-byte untouched; never commit it.
5. Report per project: **added / corrected / uncertain / conflicting**, plus
   unprocessed and unused files. I empty the inbox myself.

My hints (may be empty):
