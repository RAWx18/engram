# 02 — Flows

The "walk me through what happens when…" file. Every important flow: happy path,
then failure variants. Interviews live and die on this file.

Step format:
`N. <caller> → <callee>: <what happens>, <sync/async>, <data touched>, <latency if known>`

## Flow: <name the most important flow, e.g. "user request end-to-end">

**Trigger:** [UNKNOWN]

```mermaid
sequenceDiagram
    %% [UNKNOWN]
    Client->>API: request
```

Happy path:

1. [UNKNOWN]

Failure variants (what actually happens, not what should happen):

| Hop that fails | Behavior | User sees | Recovery |
|---|---|---|---|
| [UNKNOWN] | | | |

## Flow: <second flow — write path / async pipeline / background job>

**Trigger:** [UNKNOWN]

1. [UNKNOWN]

Failure variants:

| Hop that fails | Behavior | User sees | Recovery |
|---|---|---|---|
| [UNKNOWN] | | | |

<!-- Repeat the flow block for each distinct important flow: auth, ingestion,
     payment, ML inference, cache-miss path, etc. Delete none; add as many as real. -->

## Deployment flow

What actually happened between "merge" and "serving traffic".

1. [UNKNOWN]
- In-flight requests during deploy: [UNKNOWN]
- Migration ordering (schema vs code): [UNKNOWN]
- Rollback procedure (and was it ever exercised?): [UNKNOWN]

## Recovery flow

What happens after a crash / restart / region hiccup — startup ordering,
state rebuild, queue draining, thundering herd behavior.

1. [UNKNOWN]
