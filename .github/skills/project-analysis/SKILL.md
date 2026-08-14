---
name: project-analysis
description: Structured elicitation protocol for reconstructing a software system from an owner's memory — question banks per memory file, prioritization order, and interview technique for extracting architecture, flows, numbers, failures, and tradeoffs. Use when ingesting a new project or deepening thin coverage.
---

# project-analysis

Protocol for interviewing the owner to reconstruct a system. Goal: maximize recall
value per question. Never ask what supplied material already answers.

## Priority order (when time is limited)

1. `02-flows` main request path — the single highest-value memory
2. `06-performance` headline numbers (traffic, p95, data size, cost)
3. `01-architecture` component list + state map
4. `07-reliability` incidents (they encode real system behavior under stress)
5. `09-decisions` top 3 tradeoffs
6. `03-data` schema + consistency
7. Everything else

## Technique

- Batch 3–6 questions; wait; write; continue. Never dump the full bank.
- Ask for **episodes**, not summaries: "walk me through the worst outage" beats
  "what were your failure modes". Episodic memory retrieves better and yields numbers.
- Chase every vague quantifier: "a lot of traffic" → "more like 1k/day or 100k/day?"
  Order-of-magnitude brackets unlock recall without inviting fabrication.
- Anchor numbers in artifacts: "do you remember what the Grafana panel showed?",
  "what was the AWS bill roughly?" — sourced recall becomes `[FACT]`/`[EST]` honestly.
- Follow the pain: hesitation, "that part was messy", or a laugh marks high-value
  memory. Drill there.
- Accept "I don't remember" instantly and move on. Record `[UNKNOWN]`. Pressing
  produces confabulation — the one failure mode this repository exists to prevent.
- Time-tag everything: systems change; ask "when was that true?"

## Question bank (per file)

### 00-system
What does it do in one sentence? Who used it and how many? Exact stack and versions?
What was YOUR part vs others'? Is it still running?

### 01-architecture
List every process/service/db/queue/cron in production. For each: why does it exist?
Where does state live — including in-memory and local disk? What breaks if each
component dies? Where do two things run concurrently, and what guards shared data?

### 02-flows
Walk me through the main request from client to response — every hop, sync or async,
what data is touched. Now the write path. Now: hop X times out — what does the user
actually see? What happened during a deploy — in-flight requests? migrations before
or after code? Was rollback ever exercised? What happens on cold start after a crash?

### 03-data
Every datastore and its size. Core tables, rough row counts, the columns that
mattered. Which indexes have a story? The query that dominated load? Where did
correctness need transactions — and where did you accept eventual consistency?
What was cached, TTL, what invalidated it? Any migration that went wrong?

### 04-infra
What machines exactly — instance types, counts, RAM/CPU? Utilization: squeezed or
idle? What was the traffic path from DNS to process? How did config and secrets reach
the process? Pipeline from merge to prod, and duration? Monthly bill, and what
dominated it?

### 05-mechanisms
What was genuinely hard to build? Anything you'd struggle to re-implement today
without notes? Custom algorithms, sync logic, protocols, sharding, ranking, ML
pipeline? For ML: model, size, training data, training compute, inference latency
and hardware, quality metric.

### 06-performance
Requests per day/second — normal and peak? Peak-to-normal ratio? p50/p95/p99?
Slowest endpoint? Where did time actually go on the critical path? First thing to
saturate, and at what load? What did 2× look like — measured or reasoned? Any
before/after optimization numbers? Ever load-tested?

### 07-reliability
Tell me about the worst incident — full story: trigger, cascade, detection,
mitigation, root cause, cost. Known SPOFs? What was backed up — and was restore
ever actually tested? What could you NOT see when things went wrong?

### 08-security
Where does untrusted input enter? Authn mechanics — tokens, lifetime, revocation?
Where was authz enforced — and where was it forgotten? How did secrets reach prod?
What do you KNOW was weak? Any incident or finding?

### 09-decisions
For each major tech: what else was considered and what was the ONE deciding factor?
What did that choice cost later? Still the right call? What was adopted with no
evaluation at all?

### 10-evolution
Major phases — rewrites, migrations, scaling steps, and why then? Biggest technical
mistake — honest root cause, what it cost, how it surfaced? What got built and thrown
away? Same problem today: keep what, change what, and what single change pays most?
