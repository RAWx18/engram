---
agent: memory-revise
description: Prepare or quiz me on a stored project, from memory only. Usage — /prepare <project> <what you want, rough English is fine>
---

# Prepare me

Text after the prompt name = my rough request. This session is **strictly read-only**.

Follow the `memory-revise` agent and the `interview-revision` skill. On top of that:

1. **Identify the project** from my words. Ambiguous → ask before starting.
2. **Pick the session format from my intent**, even if badly phrased:
   - "explain / refresh / remind / walk me" → explain-back
   - "quiz / ask me / test me / grill / mock interview" → quiz ladder
   - a specific topic ("failure stuff", "the numbers", "db things") → deep-dive drill
     on the matching file(s)
   - no clear signal → short explain-back first, then quiz.
3. **Memory is the only ground truth.** Not stored → say "not in memory". Recite
   numbers with their labels so I never walk into an interview quoting an `[EST]`
   or `[ASSUMED]` as a measurement.
4. One question at a time; drill my weak answers before moving on; cite file + section
   for every correction.
5. **End with the gap report**: where I diverged from memory, where memory is too thin
   to survive an interview, and update candidates for a `/remember` session.
   Write nothing anywhere.

My request:
