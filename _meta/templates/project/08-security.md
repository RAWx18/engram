# 08 — Security

Trust boundaries, authn/z mechanics, secrets, and the honest weakness list.

## Trust boundaries

Where untrusted data enters and where privilege changes.

```mermaid
flowchart LR
    %% [UNKNOWN] — mark boundaries between trust zones
    internet[Internet] -->|boundary| edge[Edge]
```

- [UNKNOWN] — one line per boundary: what crosses it, what validates it

## Authentication

- Mechanism (sessions/JWT/OAuth/mTLS/API keys) + library/provider: [UNKNOWN]
- Token/session lifetime, storage, revocation story: [UNKNOWN]
- Password/credential handling (hashing algo + params): [UNKNOWN]

## Authorization

- Model (RBAC/ownership checks/ACL/none): [UNKNOWN]
- Where enforced (middleware/per-handler/DB) — and where it was forgotten: [UNKNOWN]
- Multi-tenancy isolation (if any): [UNKNOWN]

## Input handling

- Validation approach at each entry point: [UNKNOWN]
- Injection surfaces (SQL/NoSQL/command/template) and defenses: [UNKNOWN]
- File upload / deserialization / SSRF surfaces: [UNKNOWN]

## Secrets

- How secrets were stored and reached processes: [UNKNOWN]
- Rotation (ever done? how painful?): [UNKNOWN]
- Anything that was in git / logs / env dumps that shouldn't have been: [UNKNOWN]

## Transport & data protection

- TLS termination point; internal traffic encrypted or not: [UNKNOWN]
- Encryption at rest: [UNKNOWN]
- PII/sensitive data inventory and where it flowed (incl. logs): [UNKNOWN]

## Known weaknesses (honest list)

Things known to be weak, accepted risks, and near-misses. This list is the point
of the file — it's what you'll be asked about.

- [UNKNOWN]

## Security incidents / pentest findings

- [UNKNOWN] (full incident narrative in [07-reliability.md](07-reliability.md) if it caused an outage)
