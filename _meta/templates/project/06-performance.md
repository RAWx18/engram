# 06 — Performance

The numbers ledger — canonical home of every quantitative fact about this system
(see one-home-per-fact rule in [_meta/conventions.md](../../_meta/conventions.md)).
Plus: bottlenecks, saturation points, and the capacity model.

Goal: be able to mentally simulate "what happens if this doubles? triples? spikes? fails?"

## Numbers ledger

Never delete rows; supersede per conventions. Group rows by theme.

### Traffic & load

| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| Requests | [UNKNOWN] | | | |
| Peak vs normal ratio | [UNKNOWN] | | | |
| Concurrent users/connections | [UNKNOWN] | | | |
| Traffic shape (diurnal/spiky/flat) | [UNKNOWN] | | | |

### Latency

| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| p50 | [UNKNOWN] | | | |
| p95 | [UNKNOWN] | | | |
| p99 / worst case | [UNKNOWN] | | | |
| Slowest endpoint + its latency | [UNKNOWN] | | | |

### Data & state size

| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| Total data size | [UNKNOWN] | | | |
| Largest table/collection | [UNKNOWN] | | | |
| Growth rate | [UNKNOWN] | | | |

### Resources & cost

| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| CPU/RAM utilization | [UNKNOWN] | | | |
| Headroom (utilization vs capacity) | [UNKNOWN] | | | |
| Monthly cost | [UNKNOWN] | | | |

### Compute/ML workload (if any)

| Metric | Value | Condition | Period | Label / source |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

## Latency budget

Where time actually went on the critical path (one row per hop of the main flow).

| Hop | Typical time | Share | Label |
|---|---|---|---|
| [UNKNOWN] | | | |

## Bottlenecks & saturation points

What hit its limit first, at what level, and how you knew.

| Bottleneck | Saturates at | Symptom | Found how | Fixed? |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

## Capacity model (the 2×/10× simulation)

- At 2× load: [UNKNOWN] — what breaks first, what degrades
- At 10× load: [UNKNOWN] — what needs redesign, not just more machines
- Hard ceilings (connection limits, file descriptors, quota, single-writer, etc.): [UNKNOWN]

## Optimizations with before/after

Only ones with real numbers. `before → after (what changed)`.

- [UNKNOWN]

## Load/stress testing

Was it ever tested? Tool, scenario, result: [UNKNOWN]
