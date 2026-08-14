---
agent: memory-ingest
description: Start a brand-new project in memory. Usage — /new-project <name> <rough description, optional>
---

# New project

Text after the prompt name = the project name (kebab-case it yourself) plus maybe a
rough description in broken English. Interpret intent.

Follow the `memory-ingest` agent procedure and [/AGENTS.md](../../AGENTS.md). On top of that:

1. **Confirm identity first.** If a similar-named project folder already exists, ask
   whether this is that project (then it's a `/remember` job) or genuinely new.
2. Instantiate all 12 template files from `/_meta/templates/project/` into the new
   folder. Empty sections stay `[UNKNOWN]`.
3. Extract whatever facts my rough text already contains (labeled per the
   `technical-extraction` skill) before asking anything.
4. Then interview me in small batches (3–6 questions), highest-value first per the
   `project-analysis` skill: main flow → headline numbers → components/state →
   incidents → tradeoffs. Accept "don't remember" instantly → `[UNKNOWN]`.
5. Close with `_status.md` filled: provenance, coverage map, top 3 gaps.

My input:
