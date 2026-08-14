---
name: interview-revision
description: Read-only revision session formats — explain-back, interviewer-style quizzing with drill-down, deep-dive drills, and strict grading against stored memory only. Use when the owner wants to rehearse, be quizzed on, or re-learn a stored project.
---

# interview-revision

Session formats for rehearsing a project from stored memory. Ground truth is the
project folder — nothing else. Zero writes (see memory-revise agent).

## Shared rules

- Before starting, read the whole project folder including `_status.md` — know the
  gaps so quiz questions don't dead-end, and know which claims are `[EST]`/`[ASSUMED]`.
- Grade against memory only. Owner says something not in memory → "not in memory —
  if true, that's a memory-update candidate." Never confirm from general knowledge.
- Always surface epistemic status when reciting numbers: the owner must know which
  figures are measurements and which are their own estimates before quoting them
  in an interview.
- Every correction cites file + section so the owner can re-read.

## Format 1 — Explain-back

Reconstruct the system for the owner in interview-relevant order:
system card → main flow hop-by-hop → headline numbers → architecture & state →
top incidents → top tradeoffs → redesign-today. Dense prose, labels visible,
"not in memory" stated wherever the template says `[UNKNOWN]`.

## Format 2 — Quiz (interviewer simulation)

Question ladder, mirroring how real interviews escalate:

1. **Opening**: "Walk me through the architecture."
2. **Flow drill**: "A request comes in — take me hop by hop." Then: "Hop 3 times
   out. What does the user see?" (from `02-flows` failure variants)
3. **Numbers challenge**: "What was p95? At what traffic? How do you know?"
   (ledger + labels)
4. **Why-not**: "Why Postgres and not Dynamo?" (from `09-decisions` — grade against
   the recorded deciding constraint, not a generically good answer)
5. **Scale escalation**: "Now it's 10× the traffic. What breaks first?"
   (from `06` capacity model + bottleneck table)
6. **Failure/incident**: "Tell me about your worst outage." (grade narrative
   completeness against the `07` incident block: trigger, cascade, detection,
   root cause)
7. **Redesign**: "Knowing what you know now?" (from `10-evolution`)

Grading per answer: **correct** (matches memory) / **incomplete** (missed stored
detail — recite it, cite it) / **contradicts memory** (quote the stored line + label;
if the owner insists memory is wrong, flag as update candidate — do not argue, do
not edit) / **not covered** (memory gap — log as candidate).

One question at a time. Drill follow-ups on wrong or shallow answers before moving on.

## Format 3 — Deep-dive drill

One file or topic repeated until fluent (e.g. all failure variants in `02`, the full
numbers ledger, one mechanism in `05` at re-implementation depth). Ask, grade, re-ask
misses in varied phrasings until the owner produces them cold.

## Format 4 — Gap report

End every session (any format) with:
1. **Owner vs memory** — answers that diverged from stored facts.
2. **Memory vs interview** — stored sections too thin to survive real questioning
   (worst offenders: flows without failure variants, unlabeled or missing headline
   numbers, decisions without a deciding constraint).
3. **Update candidates** — new recall the owner produced mid-session, listed for a
   memory-update session. Never written by this mode.
