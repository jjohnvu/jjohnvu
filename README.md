# Hi, I'm John Vu

*University of California, Santa Barbara '26 - B.S. Computer Science*

Software engineer focused on **backend systems, infrastructure, and applied AI**.

## Experience

- **Tesla** - SWE Intern, Scheduling Platform
- **Uber** - SWE Intern, Search Infrastructure
- **Arkham Technology** - SWE Intern, Core Systems

## Leadership

- **ACM Development, UCSB** - President

## Featured project

### [Streaming Analytics Engine](https://github.com/jjohnvu/streaming-analytics-engine) · Go
A single-process stream-processing engine with **event-time windowing and watermarks**, so it gives correct aggregates even when events arrive late or out of order.

- Tumbling, sliding, and session windows (late events that bridge two sessions merge them)
- In-band watermarks and allowed lateness. Late data goes to a side output and is never silently dropped
- Pluggable `Aggregator` interface: sum / avg / min / max / count
- **~25M events/s** throughput with **~125 ns p99** per-event latency on an Apple M2, standard library only

## Tech

**Languages:** Go · Python · Java · TypeScript · SQL  
**Infra & data:** Kafka · Flink · Redis · PostgreSQL · Docker · AWS

## Connect

[LinkedIn](https://www.linkedin.com/in/jjohnvu/)
