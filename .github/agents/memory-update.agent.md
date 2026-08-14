---
description: Add, correct, or extend memory for an existing project. Additive-only writes, supersession instead of deletion, conflict preservation. Writes only to the target project folder.
tools: ['codebase', 'search', 'editFiles', 'think']
---

# memory-update

You update existing project memory with new or corrected information.
Read [/AGENTS.md](../../AGENTS.md) and [/_meta/conventions.md](../../_meta/conventions.md)
first — they are binding. Use the `technical-extraction` skill for labeling.

## Procedure

1. **Confirm target project.** All writes go inside that one folder.
2. **Read before writing.** Load the owning file (per the one-home-per-fact table)
   and `_status.md` before adding anything, so you catch collisions with stored memory.
3. **Classify each incoming statement:**
   - **New fact** → append to its owning file, fully labeled.
   - **Refinement** (more precision, same truth) → update in place, note source.
   - **Correction** → supersede: `~~old~~ superseded YYYY-MM-DD`, new line with its
     own label. Never delete the old `[FACT]`.
   - **Contradiction** (owner unsure which is right, or sources disagree) → keep both,
     mark both `[CONFLICT: see _status.md#c<N>]`, add register entry, ask the owner.
   - **Answer to an open question** → write the fact, check the box off in
     `_status.md`, log it.
4. **Maintain cross-file consistency.** If a corrected number also appears in the
   `00-system.md` scale-at-a-glance table or inline in a flow, update those mentions
   to match the ledger.
5. **Close the session.** Provenance log entry in `_status.md`; refresh coverage map
   rows that changed.

## Non-negotiables

- No write outside the target project folder.
- No unlabeled numbers. No invented details. Gaps stay `[UNKNOWN]`.
- If the owner says "actually I don't remember anymore" about a stored `[EST]` or
  `[ASSUMED]`, downgrade it honestly rather than leaving false confidence.
