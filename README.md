# Hi, I'm John Vu

*University of California, Santa Barbara '26 - B.S. Computer Science*

Software engineer focused on **backend systems, infrastructure, and applied AI**.

## Experience

- **Tesla** - SWE Intern, Scheduling Platform
- **Uber** - SWE Intern, Search Infrastructure
- **Arkham Technology** - SWE Intern, Core Systems

## Leadership

- **ACM Development, UCSB** - President

## Projects

### [gh-flaky](https://github.com/jjohnvu/gh-flaky) · Go
A GitHub CLI extension that finds flaky CI jobs (jobs that fail and then pass on the same commit) and how much CI time they waste.

- On nats-io/nats-server, found 25 flaky jobs wasting 4h24m of CI time in two weeks
- Incremental SQLite cache and rate-limit-aware syncing: a 19-minute first sync of cli/cli drops to 36 seconds on the next run
- Install: `gh extension install jjohnvu/gh-flaky`

### [Streaming Analytics Engine](https://github.com/jjohnvu/streaming-analytics-engine) · Go
A single-process stream-processing engine with **event-time windowing and watermarks**, so it gives correct aggregates even when events arrive late or out of order.

- Tumbling, sliding, and session windows
- In-band watermarks and allowed lateness, with late data routed to a side output instead of silently dropped
- **~25M events/s** throughput with **~125 ns p99** per-event latency on an Apple M2, standard library only

## Tech

**Languages:** Go · Python · Java · TypeScript · SQL  
**Infra & data:** Kafka · Flink · Redis · PostgreSQL · Docker · AWS

## Connect

[LinkedIn](https://www.linkedin.com/in/jjohnvu/)
