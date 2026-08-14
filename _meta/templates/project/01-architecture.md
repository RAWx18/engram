# 01 — Architecture

Answers: what are the pieces, why does each exist, where does state live,
where does concurrency exist. Flows live in 02. Storage detail lives in 03.

## Component diagram

```mermaid
flowchart LR
    %% [UNKNOWN] — replace with real components and edges
    client[Client] --> api[API]
```

Walkthrough (the diagram is an index; this text is the memory):

1. [UNKNOWN]

## Why each major technology exists

One line each; the full alternatives-considered story lives in [09-decisions.md](09-decisions.md).

| Technology | Job it does here | The one reason it was picked |
|---|---|---|
| [UNKNOWN] | | |

## State map

Where state lives — including the state people forget (in-memory caches, sticky
sessions, local disk, cron state).

| State | Lives in | Lifetime | Lost on restart? | Shared across instances? |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

## Consistency boundaries

Where correctness depends on ordering/atomicity, and how it was enforced.

- [UNKNOWN] — e.g. "balance updates: single-row txn in Postgres, no cross-service txns anywhere"

## Concurrency map

Everywhere two things run at once and what protects shared data.

| Where | Concurrency model | Shared data at risk | Protection |
|---|---|---|---|
| [UNKNOWN] | | | |

## Coupling & blast radius

Which component failures take down which others. One line per hard dependency.

- [UNKNOWN] — e.g. "Redis down → auth still works (JWT), rate limiting fails open"
