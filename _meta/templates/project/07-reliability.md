# 07 — Reliability

How the system failed, how it recovered, and how you knew anything was wrong.

## Failure mode inventory

Per component: what happens when it dies. Honest answers — "nobody knew" is a valid entry.

| Component fails | Immediate effect | Blast radius | Detection | Recovery (auto/manual, time) |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

## Single points of failure

Known SPOFs and whether that was a deliberate accepted risk or an oversight.

- [UNKNOWN]

## Incidents

The outages/near-misses worth remembering. Repeat block per incident.

### Incident: <short name> — <date> [UNKNOWN]

- **Impact:** [UNKNOWN] (duration, users affected, data lost)
- **Trigger:** [UNKNOWN]
- **Propagation:** [UNKNOWN] (how it cascaded, step by step)
- **Detection:** [UNKNOWN] (alert? user report? luck?)
- **Mitigation:** [UNKNOWN] (what actually stopped it)
- **Root cause:** [UNKNOWN] (the honest one, not the report one)
- **Permanent fix:** [UNKNOWN] (or "never fixed")

## Redundancy & degradation

- Replication / failover that actually existed (not planned): [UNKNOWN]
- Graceful degradation paths (feature flags, read-only mode, queues absorbing bursts): [UNKNOWN]
- Retry policies + idempotency (where retries were safe, where they weren't): [UNKNOWN]
- Timeouts & circuit breakers (values, and what happened without them): [UNKNOWN]

## Backup & restore

- What was backed up, how often, where: [UNKNOWN]
- **Was restore ever actually tested/performed?** [UNKNOWN]
- Time to restore + data-loss window (RTO/RPO in practice): [UNKNOWN]

## Observability

- Metrics/dashboards that existed: [UNKNOWN]
- Alerts (signal + threshold; noisy ones too): [UNKNOWN]
- Logging (structure, retention, cost): [UNKNOWN]
- Tracing: [UNKNOWN]
- The blind spot — what you couldn't see when it mattered: [UNKNOWN]
