---
name: technical-extraction
description: Rules for converting raw material (brain dumps, codebases, old docs, dashboards, chat logs) into labeled memory — epistemic labeling decisions, number normalization, fact routing to owning files, and inference discipline. Use whenever writing facts into project memory.
---

# technical-extraction

How raw input becomes stored memory. Binding alongside
[/_meta/conventions.md](../../../_meta/conventions.md).

## Labeling decision tree

For every extracted claim:

1. Owner stated it with confidence, or it comes from a measurement artifact
   (dashboard, bill, log, config) → `[FACT: <source>]`
2. Owner estimated ("roughly", "I think around") → `[EST: owner recollection]` —
   record the hedge, round to honest precision
3. You inferred it from code/config/docs without owner confirmation →
   `[ASSUMED: inferred from <artifact>]` + row in `_status.md` unconfirmed-inferences
4. Nobody knows → `[UNKNOWN]` — never a plausible default
5. Two sources disagree → both lines kept, both `[CONFLICT: see _status.md#c<N>]`,
   register entry, question to owner

## Extracting from a codebase (if the owner grants access)

Code tells you what was *written*, not what *ran in production* — hence `[ASSUMED]`.

High-yield artifacts, in order:
- `docker-compose` / k8s manifests / terraform → component inventory, instance shapes
- migrations folder → schema evolution timeline (dated!), index history
- config files → timeouts, pool sizes, TTLs, rate limits (exact values, greppable)
- CI pipeline files → deploy flow
- routes/handlers → flow skeletons for 02 (mark: code-derived, unverified against prod)
- `git log --follow` on hot files → evolution timeline candidates

Never derive *numbers about production behavior* (traffic, latency, size) from code.
Config constants (e.g. `pool_size=20`) are `[FACT: <file>]` — they were the config —
but "the pool was big enough" is a claim about production and needs the owner.

## Number normalization

- Preserve original phrasing precision: "a few hundred ms" → `~200–500 ms [EST]`,
  not `350 ms`.
- Always attach condition (normal/peak/event) and period. If the owner can't date it,
  bracket it: `(2022–2023, undated) `.
- Show derivations: `~35 GB/mo [EST: 50k req/day × ~23 KB]` — the derivation is
  itself memory and lets the future owner re-check the arithmetic.
- Unify units per conventions; never silently convert the owner's number in a way
  that changes its apparent precision.

## Routing (one home per fact)

Route per the table in conventions. Common misroutes to avoid:
- A latency number mentioned while describing a flow → ledger row in `06`, inline
  mention in `02` may repeat it but ledger is canonical.
- "We chose Postgres because…" mid-story → block or micro-decision in `09`;
  the architecture file gets the one-liner only.
- An outage mentioned in passing → incident block in `07`, even if thin; a dated
  thin incident beats a lost one.
- A mistake confessed mid-flow → `10-evolution` mistake block.

## Register enforcement

Strip on sight: resume verbs ("spearheaded", "leveraged"), marketing ("blazing fast",
"robust", "scalable" as adjectives without numbers), diplomatic softening ("suboptimal"
→ say what was wrong), storytelling filler. Keep: causality, mechanisms, numbers,
names, honest failure.
