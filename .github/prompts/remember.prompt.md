---
agent: memory-update
description: Add or correct project memory from rough notes. Usage — /remember <project> <anything, rough English is fine>
---

# Remember this

Everything I typed after the prompt name is a rough note about one of my projects.
It may be broken English, half sentences, unordered, mixed topics. Interpret the
intent — never quote my phrasing back as if it were precise.

Follow the `memory-update` agent procedure and [/AGENTS.md](../../AGENTS.md). On top of that:

1. **Identify the project.** Match my words against existing project folders. No clear
   match → list candidates and ask; never guess. If I clearly mean a project with no
   folder yet, stop and point me to `/new-project`.
2. **Restate before writing.** Short list: "understood: …" — each item mapped to its
   owning file. Anything you couldn't parse: ask, don't drop it silently.
3. **Label my rough numbers honestly.** I sound sure → `[FACT: owner recollection
   (confident)]`. I hedge ("i think", "maybe", "like", "around", "-ish") →
   `[EST: owner recollection]`, rounded to honest precision. Missing condition/period
   → ask one short question, else record `(undated)`.
4. New fact → append. Correction → supersede (`~~old~~ + date`). Disagrees with stored
   memory and I didn't call it a correction → keep both, conflict register, ask me.
5. Finish with the standard report: **added / corrected / uncertain / conflicting**.

My note:
