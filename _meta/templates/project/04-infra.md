# 04 — Infra

What production physically was: machines, network, environments, pipeline, cost.

## Topology

| Component | Runs on (instance type / service tier) | Count | CPU/RAM | Region/AZ |
|---|---|---|---|---|
| [UNKNOWN] | | | | |

- Overprovisioned or squeezed? Actual utilization vs capacity: [UNKNOWN]

## Environments

| Env | Purpose | Diverged from prod how? |
|---|---|---|
| [UNKNOWN] | | |

## Networking & traffic path

Edge to app: DNS → CDN/LB → service. Ports, TLS termination point, internal
service discovery, VPC/subnet shape if relevant.

1. [UNKNOWN]

## Scaling behavior

- Scaling model (manual / auto; on what signal): [UNKNOWN]
- What actually happened under 2×–10× load (tested or experienced): [UNKNOWN]
- First component to fall over, and at what level: [UNKNOWN] (details in [06-performance.md](06-performance.md))

## CI/CD

- Pipeline: [UNKNOWN] (trigger → build → test → deploy; durations if known)
- Deploy frequency & duration: [UNKNOWN]
- Deploy mechanics (rolling/blue-green/in-place; details in [02-flows.md](02-flows.md#deployment-flow)): [UNKNOWN]

## Configuration & secrets distribution

How config and secrets reached processes (mechanism here; security posture in
[08-security.md](08-security.md)).

- [UNKNOWN]

## Cost

| Item | Cost/month | Period | Label |
|---|---|---|---|
| [UNKNOWN] | | | |

- Dominant cost driver and why: [UNKNOWN]
- Notable waste discovered: [UNKNOWN]
