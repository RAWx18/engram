# Conventions

Single source of truth for how memory is written. Referenced by every agent and skill.

## 1. Epistemic labels (mandatory on every number and every uncertain claim)

| Label | Meaning | Requires |
|---|---|---|
| `[FACT: <source>]` | Measured, observed, or directly known by the owner | Source: dashboard, log, bill, config, "owner recollection (confident)" |
| `[EST: <basis>]` | Owner's estimate | Basis: what the estimate was derived from |
| `[ASSUMED: <why>]` | Inferred by anyone (including AI) — not confirmed by owner | The inference chain, e.g. `inferred from docker-compose.yml` |
| `[UNKNOWN]` | Not in memory | Nothing. Never replace with a plausible value |
| `[CONFLICT: see _status.md#c<N>]` | Two stored statements disagree | Entry in the project's conflict register |

Rules:
- A number without a label is a bug. The `memory-verify` agent flags it.
- `[ASSUMED]` entries are promotion candidates: once the owner confirms, relabel to `[FACT: owner confirmation YYYY-MM-DD]`.
- Precision must match confidence: `~50k req/day [EST]` not `51,237 req/day [EST]`.

## 2. Number format

Inline:

```
<metric>: <value> <unit> (<condition>, <period>) [LABEL: source]
```

Table (preferred wherever ≥3 related metrics exist):

```markdown
| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| p95 API latency | 340 ms | peak | 2023-Q2 | [FACT: Grafana] |
| DB size | ~120 GB | normal | 2023-Q4 | [EST: from backup size] |
| Peak concurrent WS conns | [UNKNOWN] | — | — | — |
```

- **Condition**: `normal`, `peak`, or a named event (`launch day`, `incident 2023-05-12`).
  Capture normal AND peak whenever both are known — the gap between them is the capacity story.
- **Period**: when the value was true (quarter or date), never when it was written down.
- Ranges are fine: `2–4k rps`. Orders of magnitude are fine: `~10^7 rows`.
- Derived numbers show the derivation: `~35 GB/mo egress [EST: 50k req/day × ~23 KB avg response]`.
- Keep unit discipline: req/s vs req/day explicit; GiB vs GB; ms vs s.

## 3. Correction & supersession

Never delete a `[FACT]`. To correct:

```
~~p95 latency: 340 ms (peak, 2023-Q2) [FACT: Grafana]~~ superseded 2026-08-14
p95 latency: 410 ms (peak, 2023-Q2) [FACT: re-checked Grafana export]
```

To record a contradiction that cannot be resolved yet, keep both lines, label both
`[CONFLICT: see _status.md#c3]`, and add register entry `c3` in `_status.md`.

## 4. Naming

- Project folders: kebab-case, flat at repo root (`gitmesh/`, `drdo/`).
- Per-project files: the fixed skeleton in AGENTS.md. Never rename, never remove,
  never add numbered files. Overflow for one topic goes in `<project>/notes/<topic>.md`,
  linked from the owning skeleton file.
- Diagrams: Mermaid fenced blocks inline in the owning file. Binary images only if
  unavoidable, under `<project>/assets/`, and always accompanied by a text walkthrough
  in the file (text is greppable and durable; images alone are dead memory).

## 5. One home per fact (anti-duplication)

| Fact type | Only home |
|---|---|
| Numbers (traffic, latency, size, cost, counts) | `06-performance.md` numbers ledger |
| Scale-at-a-glance summary table | `00-system.md` (the ONLY sanctioned duplication; ~10 rows max, links into 06) |
| Schemas, indexes, data sizes, consistency choices | `03-data.md` |
| Why a technology was chosen / rejected alternatives | `09-decisions.md` |
| Incident narratives | `07-reliability.md` |
| Flow step-by-steps | `02-flows.md` |
| Mistakes & root causes, redesign-today | `10-evolution.md` |

Everywhere else: **link, don't restate.** `See [06-performance.md](06-performance.md#numbers-ledger)`.
A flow step may cite a latency inline for readability, but the ledger row is canonical
and the inline mention should match it.

## 6. Diagrams & flows

- Mermaid `flowchart` for component/architecture diagrams, `sequenceDiagram` for flows.
- Every diagram is followed by a numbered text walkthrough. The walkthrough is the
  memory; the diagram is an index into it.
- Flow walkthrough step format:
  `N. <caller> → <callee>: <what happens>, <sync/async>, <data touched>, <typical latency if known>`
- Every happy-path flow gets failure variants: what happens when each critical hop
  times out, errors, or returns garbage.

## 7. Register

- Blunt, dense, technical. Write for your future self who knows nothing but thinks fast.
- Concrete nouns: real service names, real table names, real queue names, real versions.
- Mistakes stated plainly: what was wrong, why it happened, what it cost. No softening.
- No section padding: an empty template section stays with `[UNKNOWN]` — a visible gap
  is future work; deleted sections hide the gap.
