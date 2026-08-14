# engineering-memory — Rules for AI Agents

This repository is a **long-term technical memory**, not documentation, not a portfolio.
The only success metric: the owner, years later, can reconstruct how a system actually
worked — precisely enough to answer deep engineering interview and design questions.

Read this file before any read or write in this repository. It is the canonical rule set.

## Hard rules (never violate)

1. **Never invent.** No technical detail, number, name, version, or behavior may be
   written unless it came from the owner, from material the owner supplied, or already
   exists in this repository. Missing information is written as `[UNKNOWN]`.
   Never fill gaps with "typical" or "industry standard" values from training data or
   the internet.
2. **Label everything quantitative or uncertain** using the epistemic labels defined in
   [_meta/conventions.md](_meta/conventions.md): `[FACT]`, `[EST]`, `[ASSUMED]`,
   `[UNKNOWN]`, `[CONFLICT]`.
3. **Contradictions are preserved, not resolved.** If new information disagrees with
   stored memory, keep both statements, mark both `[CONFLICT]`, log the pair in the
   project's `_status.md`, and ask the owner. Never pick a winner silently.
4. **Corrections are additive, never destructive.** To correct a value: strike the old
   one (`~~old~~ superseded YYYY-MM-DD`), append the new one with its own label and
   source. Never delete a `[FACT]`.
5. **Write scope is one project folder.** Only edit files inside the single project
   being worked on. `_meta/`, `.github/`, `README.md`, `AGENTS.md`, and other project
   folders are read-only unless the owner explicitly asks to change them.
   Sole exception: `memory-inbox` may write to each project folder its classification
   identifies, and must state the split in its report.
6. **Revision/quiz sessions are strictly read-only.** Zero writes, including `_status.md`.
7. **Register:** blunt technical prose. "We used X because Y; it broke when Z."
   No resume language, storytelling, marketing, hedging, or diplomatic framing.
   Mistakes are stated plainly with honest root causes.
8. **Inference from code is not fact.** Anything deduced from a codebase, config, or
   artifact (rather than stated by the owner) is labeled `[ASSUMED: inferred from <what>]`
   until the owner confirms it.
9. **`_memory-inbox/` is temporary source material, never repository content.**
   It is gitignored and read-only for agents: never modify, move, delete, or commit
   anything inside it. Facts are extracted into project files; sources are cited by
   document name + inbox date, never by inbox path.

## Repository structure

```
AGENTS.md                  — this file (canonical rules)
README.md                  — project index + usage
_meta/
  conventions.md           — labels, number format, naming, one-home-per-fact, diagram rules
  templates/project/       — canonical per-project template (12 files)
_memory-inbox/             — local drop zone for source material; gitignored except .gitkeep
.github/
  copilot-instructions.md  — pointer to this file
  agents/                  — memory-inbox, memory-ingest, memory-update, memory-verify,
                             memory-revise
  skills/                  — project-analysis, technical-extraction, consistency-check,
                             interview-revision
  prompts/                 — slash prompts: /remember, /prepare, /new-project, /inbox
<project-name>/            — one folder per project, flat at repo root, kebab-case
```

## Per-project files (fixed skeleton — never rename, never remove)

| File | Owns |
|---|---|
| `_status.md` | Provenance log, coverage, open questions, conflict register |
| `00-system.md` | System card, stack, scale-at-a-glance index, component inventory |
| `01-architecture.md` | Components, why each tech exists, state map, concurrency map |
| `02-flows.md` | Request/data/control flows, failure variants, deploy & recovery behavior |
| `03-data.md` | Storage, schemas, indexes, sizes, consistency, caching |
| `04-infra.md` | Topology, environments, instance types/counts, networking, CI/CD, cost |
| `05-mechanisms.md` | Nontrivial algorithms and technical mechanisms, in depth |
| `06-performance.md` | Numbers ledger, bottlenecks, saturation, capacity model |
| `07-reliability.md` | Failure modes, incidents, redundancy, backup/restore, observability |
| `08-security.md` | Trust boundaries, authn/z, secrets, known weaknesses |
| `09-decisions.md` | Tradeoff log: alternatives, deciding constraint, verdict today |
| `10-evolution.md` | Timeline of change, mistakes + root causes, redesign-today |

Every fact has exactly one home (table above and in `_meta/conventions.md`). Other files
link to it instead of restating it.

## Number format

```
<metric>: <value> <unit> (<condition>, <period>) [LABEL: source]
```

Example: `p95 API latency: 340 ms (peak, 2023-Q2) [FACT: Grafana dashboard]`

Condition is `normal`, `peak`, or a specific event. Period is when it was true, not when
it was written down. See [_meta/conventions.md](_meta/conventions.md) for table formats.

## Workflows

| Task | Agent | Skills used | Writes |
|---|---|---|---|
| Process dropped files ("process the inbox") | `memory-inbox` | project-analysis, technical-extraction | Project folder(s) the material belongs to; never `_memory-inbox/` |
| New project ingestion | `memory-ingest` | project-analysis, technical-extraction | Target project folder only |
| Add/correct information | `memory-update` | technical-extraction | Target project folder only |
| Audit memory quality | `memory-verify` | consistency-check | Target project's `_status.md` only |
| Explain / quiz / interview prep | `memory-revise` | interview-revision | Nothing (read-only) |

## Epistemic honesty beats completeness

An empty section marked `[UNKNOWN]` is correct memory. A plausible-sounding filled
section is corrupted memory. When ingesting, ask the owner targeted questions rather
than filling gaps by inference. It is always acceptable — and expected — to say
"this is not in memory."
