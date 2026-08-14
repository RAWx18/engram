# 05 — Mechanisms

The nontrivial algorithms and technical mechanisms — the things that were genuinely
hard and are impossible to re-derive from a component list. Depth over breadth:
only mechanisms that took real thought. This file may be the most valuable one.

<!-- Repeat this block per mechanism. Examples of what belongs here:
     rate limiter internals, matching/ranking algorithm, sync/merge logic, custom
     protocol, sharding scheme, ML pipeline + model details, dedup logic,
     scheduling algorithm, backpressure handling, geo-indexing, CRDT usage… -->

## Mechanism: <name> [UNKNOWN]

- **Problem it solves:** [UNKNOWN]
- **Where it runs:** [UNKNOWN] (component, process, hot path or not)

### How it works

Precise enough to re-implement. Data structures, steps, edge cases.
Pseudocode if it sharpens recall:

```
[UNKNOWN]
```

### Complexity / cost

Time/space complexity, or measured cost per operation: [UNKNOWN]

### Edge cases & failure behavior

- [UNKNOWN]

### Why not the simpler approach

What the naive version was and why it lost (full tradeoff in [09-decisions.md](09-decisions.md) if it was a major decision):

- [UNKNOWN]

### If ML: workload card

- Model(s) + size: [UNKNOWN]
- Training data size / source: [UNKNOWN]
- Training compute & duration: [UNKNOWN]
- Inference: latency, batch size, hardware, throughput: [UNKNOWN]
- Quality metric + value: [UNKNOWN]
