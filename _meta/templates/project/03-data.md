# 03 — Data

Every byte of persistent and semi-persistent state: where it lived, its shape,
its size, and where consistency actually mattered.

## Datastore inventory

| Store | Engine + version | Role | Size | Growth rate | Label |
|---|---|---|---|---|---|
| [UNKNOWN] | | | | | |

## Schema — core entities

Real table/collection names, the columns that mattered, and rough row counts.
Full DDL only if it was interesting; otherwise the shape.

### <table/collection name> [UNKNOWN]

- Shape: [UNKNOWN]
- Rows: [UNKNOWN]
- Hot columns / access pattern: [UNKNOWN]

## Indexes that mattered

Only the ones with a story: added for a reason, missing and caused pain, or expensive.

| Index | Table | Why it exists / what it fixed | Cost |
|---|---|---|---|
| [UNKNOWN] | | | |

## Query patterns

The handful of queries that dominated load, and any that caused trouble.

- [UNKNOWN]

## Consistency & transactions

- Isolation level(s) actually used: [UNKNOWN]
- Multi-step operations needing atomicity, and how it was achieved: [UNKNOWN]
- Places eventual consistency was accepted, and the visible artifact of it: [UNKNOWN]
- Race conditions considered (or discovered the hard way — cross-link 10-evolution): [UNKNOWN]

## Caching

| Cache | What's cached | TTL / invalidation | Hit rate | Stampede protection |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

## Data lifecycle

Retention, TTL/archival, deletion (incl. user-data deletion), backup coverage
(restore procedure lives in [07-reliability.md](07-reliability.md)).

- [UNKNOWN]

## Migrations with a story

Schema/data migrations that were risky, slow, or went wrong.

- [UNKNOWN]
